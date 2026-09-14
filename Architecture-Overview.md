# Architecture Overview

Tsukasa is designed as a modular monolithic kernel with structured abstraction boundaries between the architecture-specific hardware layers, core kernel primitives, virtual filesystem, graphical display server, and userspace applications.

---

## System Architecture Diagram

```text
+-------------------------------------------------------------------------+
|                          Userspace Applications                         |
|   Vanilla Desktop: [terminal] [calc] [filemgr] [notepad] [settings]     |
|   Coreutils:       [ls] [cat] [grep] [ps] [kill] [tsh shell] ...        |
|   Ports:           [Doom] [Lua 5.4] [TCC]                               |
+-------------------------------------------------------------------------+
                                    |
                                    | Standard C Library (tsukasa-libc)
                                    v
+-------------------------------------------------------------------------+
|                         Tsukasa Syscall Gateway                         |
|   POSIX Syscall Table (sys_read, sys_write, sys_open, sys_socket, etc.) |
|   Legacy Multiplexers (SYS_GUI, SYS_FS, SYS_SYSTEM, SYS_SHM_*)          |
+-------------------------------------------------------------------------+
                                    |
  +---------------------------------+---------------------------------+
  |                                 |                                 |
  v                                 v                                 v
+-----------------------+ +-----------------------+ +-----------------------+
|   Process & Sched     | |  Virtual File System  | |  Vanilla Display Srv  |
|  - Preemptive Sched   | |  - VFS Router & FD    | |  - Client-Server IPC  |
|  - Process/Thread PCB | |  - FAT12 (initrd)     | |  - Compositing Engine |
|  - Futex Mutexes      | |  - FAT32 & DevFS      | |  - Window Manager     |
|  - Signals & SHM IPC  | |  - MemFS, Procfs, Sys | |  - TTF Vector Fonts   |
+-----------------------+ +-----------------------+ +-----------------------+
                                    |
  +---------------------------------+---------------------------------+
  |                                 |                                 |
  v                                 v                                 v
+-----------------------+ +-----------------------+ +-----------------------+
|   Memory Management   | |   Hardware Drivers    | |   Networking Stack    |
|  - Physical PMM       | |  - ACPI & I/O APIC    | |  - Intel E1000 Driver |
|  - 4-Level VMM (x64)  | |  - PIT 8254 & RTC     | |  - VirtIO Net Driver  |
|  - TLSF Heap & SLAB   | |  - PS/2 Keyboard/Mouse| |  - lwIP TCP/IP Stack   |
|  - HHDM Translation   | |  - ATA IDE Blockdev   | |  - Sockets, DHCP, DNS |
+-----------------------+ +-----------------------+ +-----------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|                  Hardware Layer / Emulated Platform                     |
|           x86_64 Long Mode (Limine)  /  i386 Protected Mode (GRUB)      |
+-------------------------------------------------------------------------+
```

---

## Dual-Architecture Philosophy

Tsukasa implements a dual-architecture build and execution model:

### 1. `x86_64` (Modern Foundation Path : Primary)
* Bootloader: Limine Bootloader (Protocol v8).
* Executable Format: ELF64 (`tsukasa_x64.elf`).
* CPU Mode: 64-bit Long Mode with 4-level paging (PML4).
* Memory Model: Higher-Half Direct Map (HHDM) where physical memory is mapped into higher-half virtual addresses.
* Features Active: Preemptive scheduling, multi-threading, futexes, Unix sockets, VFS with ATA FAT32 and DevFS, lwIP networking, Project Vanilla display server, standalone coreutils, and ported software.

### 2. `i386` (Legacy Protected Mode Path : Secondary)
* Bootloader: GNU GRUB via Multiboot v1.
* Executable Format: Flat 32-bit ELF (`tsukasa.bin`).
* CPU Mode: 32-bit Protected Mode.
* Paging: 2-level 32-bit page tables.
* Features Active: PMM, TLSF heap, GDT/IDT/TSS, basic framebuffer drawing, legacy task switcher, FAT12 initrd.

---

## Kernel Initialization Sequence (`x86_64`)

When Limine loads `tsukasa_x64.elf`, execution proceeds through a deterministic boot sequence in `arch/x86_64/kernel_main.c`:

```text
   1. serial_init()
      Early COM1 serial port initialization (115200 8N1) for diagnostic output.
          |
   2. vmm_x64_init(boot_info->hhdm_offset)
      Registers the Limine Higher-Half Direct Map (HHDM) base address.
          |
   3. pmm_init(boot_info)
      Parses the Limine memory map, marks usable RAM, reserves low memory and kernel image.
          |
   4. heap_init() & slab_init()
      Initializes the Two-Level Segregated Fit (TLSF) heap allocator and SLAB object caches.
          |
   5. gdt_init_x64(), idt_init_x64(), syscall_init_x64()
      Installs 64-bit GDT, TSS, IDT, and sets up MSRs for the SYSCALL/SYSRET instructions.
          |
   6. acpi_init() & ioapic_init()
      Parses MADT/FADT tables, configures I/O APIC routing, and fallbacks to 8259 PIC.
          |
   7. fb_init(boot_info)
      Maps 32-bit linear framebuffer and initializes video device nodes.
          |
   8. rtc_init(), pit_init(100), pci_init()
      Initializes RTC clock, sets PIT timer tick to 100 Hz, and scans PCI buses.
          |
   9. blockdev_init() & diskmgr_init()
      Initializes block device subsystem and probes ATA drives and partition tables.
          |
  10. network_init()
      Probes for supported network cards (Intel E1000, VirtIO Net) on PCI buses.
          |
  11. vfs_init(boot_info)
      Mounts root `/` (FAT12 initrd), `/tmp` (MemFS), `/dev` (DevFS), `/proc`, and `/sys`.
          |
  12. process_init(), futex_init(), tty_init()
      Initializes process control structures, futex hash queues, and virtual terminals.
          |
  13. Spawn Initial Processes
      - Project Vanilla Display Server (`/VSRV.ELF` or built-in desktop daemon)
      - Network Bootstrap Process (lwIP initialization & DHCP lease)
      - Interactive Shell Init (`/TSH.ELF`)
          |
  14. sti && process_start_scheduler()
      Enables hardware interrupts and transfers control to the preemptive scheduler.
```

---

## Virtual Address Space Layout (`x86_64`)

Tsukasa uses standard x86_64 canonical higher-half address partitioning:

| Virtual Address Range | Description | Permissions |
| :--- | :--- | :--- |
| `0x0000_0000_0000_0000` to `0x0000_7FFF_FFFF_FFFF` | Userspace Range (Code, Data, Heap, Stack, SHM) | User / Supervisor (R/W/X) |
| `0x0000_0000_0040_0000` | Default Userspace Program Entry / Load Base | User (R-X) |
| `0x0000_7FFF_F000_0000` | Userspace Stack Top (8 MiB default) | User (RW-) |
| `0xFFFF_8000_0000_0000` to `0xFFFF_8FFF_FFFF_FFFF` | Higher-Half Direct Map (HHDM) (Physical RAM offset) | Supervisor (RW-) |
| `0xFFFF_FFFF_8000_0000` to `0xFFFF_FFFF_8FFF_FFFF` | Kernel Code & Static Data (`.text`, `.rodata`, `.data`, `.bss`) | Supervisor (R-X / RW-) |
| `0xFFFF_FFFF_9000_0000`+ | Kernel Heap & Dynamic Memory Pools (TLSF) | Supervisor (RW-) |
| `0xFFFF_FFFF_F000_0000`+ | MMIO Regions (Framebuffer, LAPIC, E1000 BARs) | Supervisor (Device RW-) |


---

## Core Subsystem Summary

1. **Kernel Core & CPU:** Descriptor setup (GDT/IDT/TSS), interrupt routing (PIC & LAPIC), timer handling (PIT 8254 & RTC), and SMP structures.
2. **Memory Subsystem:** PMM bitmap allocator tracking physical pages, 4-level x64 paging with fine-grained access control, and TLSF dynamic heap allocator.
3. **Process & Scheduler:** PCB/TCB data structures, 256-level priority queue, round-robin time slicing, assembly context switcher, and signal subsystem.
4. **VFS & Storage:** Unified file descriptor layer supporting POSIX operations, FAT12 ramdisk root, FAT32 hard drives, in-memory MemFS, and pseudo-filesystems (`/proc`, `/sys`).
5. **Graphics & Window Manager:** Framebuffer graphics driver, blitter, anti-aliased font renderer, damage-rect compositor, Z-order window manager, Tsukasa Desktop Shell, and Alt+Space quick launcher.
6. **Network Stack:** PCI NIC drivers (Intel E1000 & VirtIO Net), lwIP TCP/IP stack port, DHCP auto-configuration, DNS lookup, and socket APIs.
7. **Userspace Runtime:** Custom freestanding C standard library, `libui` widget toolkit, shell, and built-in application suite.
