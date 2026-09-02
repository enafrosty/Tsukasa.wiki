# Boot & Hardware Bringup

This document describes how Tsukasa boots from bare metal (or virtual machine), initializes CPU control registers, installs descriptor tables, configures interrupt routing, sets up hardware timers, and probes system buses.

---

## 🚀 Bootloader Handoff

Tsukasa supports two distinct boot protocols:

### 1. Limine Boot Protocol (`x86_64`)
The primary 64-bit kernel is booted via **Limine** (configured in `limine.conf`). Limine provides:
- **Long Mode Handoff:** The CPU is already in 64-bit Long Mode with paging enabled.
- **Higher-Half Direct Map (HHDM):** Limine maps all physical RAM starting at `hhdm_offset` (typically `0xFFFF800000000000`).
- **Memory Map Response:** A complete list of all physical memory regions (usable, reserved, ACPI, bootloader reclaimable).
- **Framebuffer Response:** Pre-configured linear framebuffer with base address, width, height, pitch, and pixel format (e.g. 32-bit RGBX).
- **Module Response:** Loaded ramdisk (`initrd.img`) address and size.
- **SMP Response:** Information about available CPU cores for multiprocessing.

### 2. Multiboot v1 Protocol (`i386`)
The legacy 32-bit kernel is booted via **GRUB** (configured in `grub.cfg` and `boot.s`).
- Multiboot magic `0x1BADB002` header.
- GRUB passes pointer to `multiboot_info` containing memory map, VBE framebuffer info, and module pointers.

---

## ⚙️ Early Assembly Entry (`entry.asm`)

In the x64 path, control lands at `_start` in `arch/x86_64/boot/entry.asm`:

1. Verifies that the CPU is in Long Mode.
2. Sets up a preliminary 64-bit kernel stack (`_kernel_stack_top`).
3. Normalizes CPU flags: clears Direction Flag (`DF`), Trap Flag (`TF`), and Nested Task (`NT`).
4. Extracts pointers from the Limine response structures into a standardized `struct tsukasa_boot_info`.
5. Calls `kernel_main_x64(&boot_info)`.

---

## 🏛️ CPU Descriptor Tables (GDT, IDT, TSS)

Tsukasa configures custom Global Descriptor Tables (GDT), Task State Segments (TSS), and Interrupt Descriptor Tables (IDT) in `arch/x86_64/cpu/gdt.c` and `idt.c`.

### Global Descriptor Table (GDT) Layout
The 64-bit GDT defines 5 core segment descriptors plus a 16-byte TSS descriptor:

| Index | Selector | Description | DPL (Privilege) | Type |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `0x00` | Null Descriptor | 0 | Unused |
| `1` | `0x08` | Kernel 64-bit Code Segment | 0 (Kernel) | Execute/Read (64-bit) |
| `2` | `0x10` | Kernel Data Segment | 0 (Kernel) | Read/Write |
| `3` | `0x18` | User Data Segment | 3 (Userspace) | Read/Write |
| `4` | `0x20` | User 64-bit Code Segment | 3 (Userspace) | Execute/Read (64-bit) |
| `5-6`| `0x28` | Task State Segment (TSS) | 0 (Kernel) | 64-bit TSS (16 bytes) |

### Task State Segment (TSS)
The TSS is essential in x86_64 for privilege level transitions (Ring 3 $\rightarrow$ Ring 0). Tsukasa configures:
- `rsp0`: Points to the top of the current task's kernel stack. When a user process triggers a syscall or interrupt, the CPU hardware automatically loads `RSP` from `rsp0`.
- `ist1` (Interrupt Stack Table): Configured for dedicated Double Fault (`#DF`) exception stack recovery.

### Interrupt Descriptor Table (IDT)
The IDT contains 256 entries (`gate_descriptor_t`), pointing to assembly interrupt service routine (ISR) stubs in `arch/x86_64/cpu/isr.asm`:
- **Vectors 0–31:** CPU Exceptions (e.g. `#DE` Divide Error, `#PF` Page Fault, `#GP` General Protection Fault, `#DF` Double Fault).
- **Vectors 32–47:** Hardware IRQs (re-mapped from 8259 PIC / APIC).
- **Vector 0x80 (128):** Legacy 32-bit software interrupt gateway (`int 0x80`).

---

## ⚡ Interrupt Handling & Hardware IRQs

### Dual 8259 PIC (Programmable Interrupt Controller)
To prevent hardware IRQs from colliding with CPU exceptions (0x00–0x1F), `drv/pic.c` remaps the Master and Slave 8259 PICs:
- **Master PIC (Ports 0x20 / 0x21):** Remapped from vector `0x08` to `0x20` (IRQs 0–7 $\rightarrow$ INT 32–39).
- **Slave PIC (Ports 0xA0 / 0xA1):** Remapped from vector `0x70` to `0x28` (IRQs 8–15 $\rightarrow$ INT 40–47).

```
IRQ 0  (INT 32) -> PIT 8254 Timer Tick (Preemptive Scheduler)
IRQ 1  (INT 33) -> PS/2 Keyboard Input
IRQ 4  (INT 36) -> COM1 Serial Port Data
IRQ 8  (INT 40) -> RTC Real-Time Clock
IRQ 11 (INT 43) -> PCI Network Interface (E1000 / VirtIO)
IRQ 12 (INT 44) -> PS/2 Mouse Input
IRQ 14 (INT 46) -> Primary ATA IDE Controller
IRQ 15 (INT 47) -> Secondary ATA IDE Controller
```

### Local APIC & SMP Bringup
- `drv/lapic.c` detects and initializes the Local Advanced Programmable Interrupt Controller (LAPIC).
- `sys/smp.c` configures Bootstrap Processor (BSP) structures and enumerates Application Processors (APs) reported by Limine.

---

## ⏱️ Timers & Real-Time Clock

### Programmable Interval Timer (PIT 8254)
`drv/pit.c` initializes the Intel 8254 PIT in Mode 3 (Square Wave Generator) on Channel 0 (Port `0x40`).
- Base Oscillator Frequency: $1,193,182\text{ Hz}$.
- Tsukasa configures a divisor for **$100\text{ Hz}$** ($10\text{ ms}$ interval).
- Each timer tick increments the system `process_ticks()` counter and triggers `process_schedule_tick()` for preemptive scheduling.

### Motorola MC146818 RTC (Real-Time Clock)
`drv/rtc.c` reads CMOS registers (Ports `0x70` and `0x71`) to obtain UTC wall time:
- Reads Year, Month, Day, Hour, Minute, Second.
- Handles BCD (Binary Coded Decimal) conversion and 12/24-hour mode translation.
- Provides UTC timestamps for filesystem metadata, logs, and GUI clock display.

---

## 🔍 PCI Bus Enumeration

`dev/pci.c` implements standard PCI Type 1 Configuration Space access via I/O ports `0xCF8` (Configuration Address) and `0xCFC` (Configuration Data).
- Scans all 256 buses, 32 devices per bus, and 8 functions per device.
- Reads Vendor ID, Device ID, Class/Subclass, Header Type, Interrupt Line, and Base Address Registers (BAR0–BAR5).
- Automatically detects:
  - **Intel 82540EM / 82545EM Gigabit Ethernet:** Vendor `0x8086`, Device `0x100E` / `0x100F`
  - **VirtIO Network Device:** Vendor `0x1AF4`, Device `0x1000`
  - **IDE / ATA Controllers:** Class `0x01`, Subclass `0x01`

---

## 📡 Early Diagnostic Serial Port

`drv/serial.c` initializes the standard PC COM1 serial port at I/O base `0x3F8`:
- Baud Rate: **$115200\text{ baud}$** (Divisor `1`).
- Line Protocol: **8N1** (8 data bits, no parity, 1 stop bit).
- FIFO enabled with 14-byte threshold.
- Integrated with `include/kprintf.h` so all kernel log messages (`[boot]`, `[pmm]`, `[vfs]`, etc.) stream to the host terminal when running QEMU with `-serial stdio`.
