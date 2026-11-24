# Boot and Hardware Bringup

This page covers how Tsukasa boots via Limine v8, configures `x86_64` descriptor tables and fault-recovery stacks, discovers platform topology via ACPI, routes interrupts via IOAPIC and dynamic vectors, and enumerates PCIe/storage hardware.

---

## Bootloader Handoff (Limine Protocol v8)

Tsukasa boots in **64-bit Long Mode** via Limine v8 (`limine.conf`), supporting both **Legacy BIOS** and **UEFI** (`BOOTX64.EFI`):
* **Long Mode & Paging:** Enters the kernel directly in 64-bit Long Mode with initial higher-half mappings active.
* **Higher-Half Direct Map (HHDM):** Physical memory mapped linearly at `hhdm_offset` (e.g. `0xFFFF800000000000`).
* **Memory Map:** Usable RAM, bootloader-reclaimable regions, ACPI reclaimable tables, and reserved ranges.
* **Framebuffer:** 32bpp linear framebuffer physical base, resolution (default `1280x800`), pitch, and channel masks.
* **RSDP (`LIMINE_RSDP_REQUEST`):** Physical pointer to ACPI RSDP tables for BIOS and UEFI systems alike.
* **Boot Modules (`BootFS`):** `initrd.tar.lz4` (root filesystem archive), plus `tsukasa_x64.elf`, `limine-bios.sys`, and `bootblob.bin` when installing from live ISO to disk.
* **SMP Response:** Enumerates APs and Local APIC IDs.

During early entry (`arch/x86_64/boot/entry.asm` and `arch/x86_64/boot/boot_info.c`), the kernel sets up its initial stack, clears `DF`/`TF`/`NT`, unpacks Limine responses and command-line parameters (including `root=/dev/*` or `root=PARTUUID=*` and QEMU `fw_cfg` selftest flags), and jumps to `kernel_main_x64()`.

---

## CPU Descriptor Tables & Exception Isolation

Configured in `arch/x86_64/cpu/gdt.c`, `idt.c`, and `isr.asm`:

### Global Descriptor Table (GDT)
| Index | Selector | Description | Privilege |
| :--- | :--- | :--- | :--- |
| `0` | `0x00` | Null Descriptor | - |
| `1` | `0x08` | Kernel 64-bit Code Segment | Ring 0 |
| `2` | `0x10` | Kernel Data Segment | Ring 0 |
| `3` | `0x18` | User Data Segment | Ring 3 |
| `4` | `0x20` | User 64-bit Code Segment | Ring 3 |
| `5-6` | `0x28` | BSP 64-bit TSS (16 bytes) | Ring 0 |
| `7+` | `0x38+` | Per-AP 64-bit TSS descriptors | Ring 0 |

### Task State Segment (TSS) & `IST1` Fault Stacks
* **`rsp0`**: Updated on every context switch to the active task's kernel stack top for Ring 3 -> Ring 0 transitions.
* **`ist1`**: Every CPU core (BSP static `16 KiB` `bsp_ist1_stack` and per-AP `IST1` stacks) dedicates Interrupt Stack Table slot 1 (`IST1`) to **Double Fault (`#DF`, vector 8)** and **NMI (vector 2)** so kernel stack overflows report a clean fault instead of triple-faulting.

### Interrupt Descriptor Table (IDT) & Ring-3 Isolation
* **Vectors `0..31` (CPU Exceptions):** Ring-3 faults (`(cs & 3) == 3`) such as `#PF`, `#GP`, `#UD`, `#DE`, or `#SS` isolate cleanly to the offending userspace process (logging diagnostic context and delivering the fatal signal) without panicking the kernel.
* **Vectors `32..47` (`0x20..0x2F`):** Legacy 8259 PIC IRQs (masked once IOAPIC routing is active).
* **Vector `64` (`0x40`):** Dedicated software yield interrupt used by `process_yield()`, decoupled from PIT IRQ 0 (`0x20`) so yielding never forges timer ticks.
* **Vectors `80..239` (`0x50..0xEF`):** Dynamically allocated hardware IRQ, MSI, and MSI-X vectors managed by `drv/irq.c`.
* **Vector `128` (`0x80`):** Legacy software `int 0x80` syscall gate (alongside primary `SYSCALL`/`SYSRET` MSR entry).

---

## ACPI, APIC, Timers & SMP

### ACPI Parser (`drv/acpi.c`)
* Validates the Limine-provided RSDP and parses `RSDT` / `XSDT`.
* **`MADT`:** Enumerates all Local APICs, I/O APIC base addresses/GSI bases, and Interrupt Source Overrides (ISOs).
* **`FADT`:** Extracts `PM1a`/`PM1b` control blocks and DSDT `_S5_` sleep state values for clean `poweroff` / ACPI shutdown and reset registers for `reboot`.
* **`MCFG`:** Extracts PCI Express ECAM memory-mapped configuration segments (`pci_read_ext32` / `pci_write_ext32`).

### Multi-I/O APIC & Local APIC (`drv/ioapic.c`, `drv/lapic.c`, `drv/irq.c`)
* **`ioapic_init()`**: Initializes all I/O APICs reported in `MADT`, programs GSI redirection entries (respecting MADT overrides and polarity/trigger modes), and masks the legacy 8259 PIC (`drv/pic.c` remains as fallback).
* **Dynamic Vector Allocator (`drv/irq.c`)**: `irq_alloc_vector()` / `irq_alloc_vectors(n)` allocate contiguous vectors in `0x50..0xEF` for I/O APIC GSIs, PCI INTx lines, MSI, and MSI-X handlers, acknowledging at the Local APIC (`EOI`).

### SMP & System Timers
* **SMP (`sys/smp.c`):** Brings all Application Processors (APs) online with per-CPU `cpu_state_t`, `IA32_PAT`, GDT/TSS (`IST1`), IDT, and Local APIC, then places APs into `work_queue_drain_loop()`.
* **PIT 8254 (`drv/pit.c`):** Channel 0 configured at `100 Hz` (`10 ms` tick) driving preemptive scheduling and sleep/timer accounting.
* **CMOS RTC (`drv/rtc.c`):** Provides wall-clock UTC date/time.

---

## PCIe Bus, Display & Storage Controllers

### PCI / PCIe Enumeration (`dev/pci.c`, `dev/pci.h`)
* Enumerates buses via PCIe **ECAM** (from ACPI `MCFG`, supporting 4 KiB extended config space) with legacy `0xCF8`/`0xCFC` Type 1 fallback.
* Decodes 32-bit and 64-bit BARs (`pci_get_bar`), searches PCI capability lists (`pci_find_capability`), and programs **MSI** (`pci_enable_msi`) and **MSI-X** (`pci_enable_msix`).

### Linear Framebuffer (`drv/fb.c`)
* Maps the Limine 32bpp framebuffer into kernel virtual space and Ring-3 `/dev/fb0` `mmap` calls using **PAT Write-Combining (`MMU_FLAG_WC`)** when supported by the CPU.

### Storage Controllers
`vfs_init()` probes modern PCI DMA controllers first, keeping legacy ATA PIO as a fallback:
1. **AHCI SATA (`drv/ahci.c`):** IRQ + DMA FIS/PRDT transfers on SATA ports (`/dev/sda`, `/dev/sdb`, ...).
2. **VirtIO-blk (`drv/virtio_blk.c`):** IRQ + split VirtQueue DMA block transfers (`/dev/vda`, ...).
3. **NVMe (`drv/nvme.c`):** Admin + I/O Submission/Completion Queue DMA with MSI/MSI-X or IOAPIC IRQ (`/dev/nvme0n1`, ...).
4. **Legacy ATA PIO (`drv/ata.c`):** Used only when no PCI storage controller yields block devices (`/dev/hda`, ...).

---

## Early Serial & Diagnostics

* **COM1 (`0x3F8`, `115200 8N1`, `drv/serial.c`):** Streams `[boot:x64]`, `[vfs]`, `[init]`, `[selftest]`, and symbolicated fault backtraces (`lib/ksymbols.c`, `lib/backtrace.c`) to `-serial stdio`.
* **COM2 (`0x2F8`, optional `GDBSTUB=1`):** Remote GDB debugging stub (`sys/gdbstub.c`).
