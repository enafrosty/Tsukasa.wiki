# Boot and Hardware Bringup

This document describes how Tsukasa boots from hardware or emulator handoff, initializes CPU control registers, installs descriptor tables, configures interrupt routing via ACPI and APIC, sets up hardware timers, and probes system buses.

---

## Bootloader Handoff

Tsukasa supports two boot protocols:

### 1. Limine Boot Protocol (x86_64)
The primary 64-bit kernel is booted via Limine (configured in `limine.conf`). Limine provides:
* Long Mode Handoff: The CPU enters kernel code in 64-bit Long Mode with paging enabled.
* Higher-Half Direct Map (HHDM): Physical memory is mapped linearly starting at the base address provided in `hhdm_offset` (typically `0xFFFF800000000000`).
* Memory Map Response: Provides physical memory ranges categorized as usable RAM, reserved space, ACPI tables, and bootloader-reclaimable memory.
* Framebuffer Response: Provides physical linear framebuffer parameters: base address, width, height, pitch, and pixel color masks.
* Module Response: Provides memory location and length for `initrd.img`.
* SMP Response: Enumerates available CPU cores for multiprocessor tracking.

### 2. Multiboot v1 Protocol (i386)
The legacy 32-bit kernel is booted via GRUB (configured in `grub.cfg` and `boot.s`) using standard Multiboot v1 headers.

---

## Early Assembly Entry (`entry.asm`)

In the x86_64 path, execution begins at `_start` in `arch/x86_64/boot/entry.asm`:
1. Validates Long Mode execution state.
2. Initializes the preliminary 64-bit kernel stack (`_kernel_stack_top`).
3. Clears CPU flags (Direction Flag, Trap Flag, Nested Task).
4. Unpacks the Limine response structures into `struct tsukasa_boot_info`.
5. Calls `kernel_main_x64(&boot_info)`.

---

## CPU Descriptor Tables (GDT, IDT, TSS)

Tsukasa configures Global Descriptor Tables, Task State Segments, and Interrupt Descriptor Tables in `arch/x86_64/cpu/gdt.c` and `idt.c`:

### Global Descriptor Table (GDT) Layout
| Index | Selector | Description | Privilege | Type |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `0x00` | Null Descriptor | 0 | Unused |
| `1` | `0x08` | Kernel 64-bit Code Segment | 0 (Kernel) | Execute/Read (64-bit) |
| `2` | `0x10` | Kernel Data Segment | 0 (Kernel) | Read/Write |
| `3` | `0x18` | User Data Segment | 3 (User) | Read/Write |
| `4` | `0x20` | User 64-bit Code Segment | 3 (User) | Execute/Read (64-bit) |
| `5-6`| `0x28` | Task State Segment (TSS) | 0 (Kernel) | 64-bit TSS (16 bytes) |

### Task State Segment (TSS)
Configures `rsp0` to point to the active task's kernel stack. When a privilege transition occurs from Ring 3 to Ring 0 via system calls or hardware interrupts, the processor loads its stack pointer from `rsp0`. An Interrupt Stack Table (`ist1`) is reserved for Double Fault (`#DF`) recovery.

### Interrupt Descriptor Table (IDT)
Contains 256 interrupt gates pointing to assembly stubs in `arch/x86_64/cpu/isr.asm`:
* Vectors 0 to 31: Hardware and CPU exceptions (`#DE`, `#PF`, `#GP`, `#DF`).
* Vectors 32 to 47: Re-mapped legacy PIC hardware interrupts.
* Vectors 48 to 255: APIC interrupts, IPIs, and device vectors.

---

## Interrupt Architecture: ACPI, APIC, and PIC

### ACPI Parser (`drv/acpi.c`)
Probes the Root System Description Pointer (RSDP) passed by Limine:
* Parses the RSDT/XSDT root tables.
* Reads the Multiple APIC Description Table (MADT) to enumerate Local APICs, I/O APICs, and Interrupt Source Overrides.
* Reads the Fixed ACPI Description Table (FADT) to retrieve hardware power management ports (PM1a control register for ACPI shutdown).

### I/O APIC and Local APIC (`drv/ioapic.c`, `drv/lapic.c`)
* Local APIC: Configured for timer calibration, spurious vector handling, and Inter-Processor Interrupts (IPI).
* I/O APIC: Routes PCI and motherboard hardware interrupt pins directly to CPU interrupt vectors, avoiding IRQ sharing bottlenecks.

### Dual 8259 PIC Fallback (`drv/pic.c`)
On legacy platforms or prior to APIC routing, the 8259 PICs are remapped to prevent vector conflicts with exceptions:
* Master PIC (Ports `0x20` / `0x21`): Vectors `0x20` to `0x27` (IRQs 0 to 7).
* Slave PIC (Ports `0xA0` / `0xA1`): Vectors `0x28` to `0x2F` (IRQs 8 to 15).

---

## Timers and Real-Time Clock

### Programmable Interval Timer (PIT 8254)
`drv/pit.c` configures Channel 0 in Mode 3 (Square Wave Generator) with a divisor generating a 100 Hz timer tick (10 ms period). Each tick triggers the preemptive scheduler and updates process execution accounting.

### Real-Time Clock (RTC)
`drv/rtc.c` accesses CMOS registers (ports `0x70` and `0x71`) to retrieve real-time UTC year, month, day, hour, minute, and second, translating BCD values for the VFS and `date` utility.

---

## PCI Bus Enumeration and Block Storage

### PCI Configuration Access (`dev/pci.c`)
Implements standard Type 1 configuration space access over I/O ports `0xCF8` and `0xCFC`, scanning all 256 buses to detect:
* Intel 82540EM / 82545EM Gigabit Ethernet NICs
* VirtIO Network adapters
* IDE / ATA controllers

### Block Device Subsystem (`drv/blockdev.c`, `drv/diskmgr.c`)
Provides a uniform abstraction layer for block-oriented storage devices. Integrates the ATA driver (`drv/ata.c`) to expose raw disk devices under `/dev/ata0` and partitions under `/dev/ata0p1`.

---

## Early Diagnostic Serial Port

`drv/serial.c` initializes the COM1 UART at `0x3F8` with 115200 baud, 8 data bits, no parity, and 1 stop bit. Kernel messages formatted via `include/kprintf.h` write synchronously to this port for debugging via QEMU's `-serial stdio`.

