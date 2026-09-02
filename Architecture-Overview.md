# Architecture Overview

Tsukasa is designed as a modular, monolithic kernel with structured abstraction boundaries between the architecture-specific hardware layers, core kernel primitives, virtual filesystem, graphical compositor, and userspace applications.

---

## 🏗️ System Architecture Diagram

```
+-------------------------------------------------------------------------+
|                          Userspace Applications                         |
|  [Notepad] [File Manager] [Settings] [Calculator] [Terminal] [Network]  |
|  [CLI Tools: sysfetch, cat, grep, sort, date, man, ping, net, telnet]   |
+-------------------------------------------------------------------------+
                                    |
                                    | POSIX-like C Runtime (libui, libwidget, libc)
                                    v
+-------------------------------------------------------------------------+
|                         Tsukasa Syscall Gateway                         |
|  SYS_YIELD | SYS_EXIT | SYS_SHM_* | SYS_GUI | SYS_FS | SYS_SYSTEM       |
+-------------------------------------------------------------------------+
                                    |
  +---------------------------------+---------------------------------+
  |                                 |                                 |
  v                                 v                                 v
+-----------------------+ +-----------------------+ +-----------------------+
|   Process & Sched     | |  Virtual File System  | |  Graphics & Desktop   |
|  - Preemptive Sched   | |  - VFS Router & FD    | |  - Window Manager     |
|  - Process/Thread PCB | |  - FAT12 (initrd)     | |  - Compositing Engine |
|  - Signals & SHM IPC  | |  - FAT32 (ATA Disks)  | |  - Desktop Shell      |
|  - Address Spaces     | |  - MemFS, Procfs, Sys | |  - Alt+Space Launcher |
+-----------------------+ +-----------------------+ +-----------------------+
                                    |
  +---------------------------------+---------------------------------+
  |                                 |                                 |
  v                                 v                                 v
+-----------------------+ +-----------------------+ +-----------------------+
|   Memory Management   | |   Hardware Drivers    | |   Networking Stack    |
|  - Physical PMM       | |  - Dual 8259 PIC/APIC | |  - Intel E1000 Driver |
|  - 4-Level VMM (x64)  | |  - PIT 8254 & RTC     | |  - VirtIO Net Driver  |
|  - TLSF Dynamic Heap  | |  - PS/2 Keyboard/Mouse| |  - lwIP TCP/IP Stack   |
|  - HHDM Translation   | |  - ATA IDE PIO & PCI  | |  - DHCP, DNS, Sockets |
+-----------------------+ +-----------------------+ +-----------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|                  Hardware Layer / Emulated Platform                     |
|           x86_64 Long Mode (Limine)  /  i386 Protected Mode (GRUB)      |
+-------------------------------------------------------------------------+
```

---

## 🔄 Dual-Architecture Philosophy

Tsukasa implements a dual-architecture build and execution model:

### 1. `x86_64` (Modern Foundation Path — Primary)
- **Bootloader:** [Limine Bootloader](https://github.com/limine-bootloader/limine) (Protocol v2).
- **Executable Format:** ELF64 (`tsukasa_x64.elf`).
- **CPU Mode:** 64-bit Long Mode with 4-level paging (PML4).
- **Memory Model:** Higher-Half Direct Map (HHDM) where all physical memory is directly mapped into higher-half virtual addresses.
- **Features Active:** Preemptive scheduling, multi-threaded tasks, VFS with ATA FAT32, lwIP networking, 32-bit linear framebuffer compositor, userspace application registry.

### 2. `i386` (Legacy Protected Mode Path — Secondary)
- **Bootloader:** GNU GRUB via Multiboot v1.
- **Executable Format:** Flat 32-bit ELF (`tsukasa.bin`).
- **CPU Mode:** 32-bit Protected Mode.
- **Paging:** 2-level 32-bit page tables (Page Directory + Page Tables).
- **Features Active:** PMM, TLSF heap, GDT/IDT/TSS, basic framebuffer drawing, legacy task switcher, FAT12 initrd.

---

## ⚙️ Kernel Initialization Sequence (`x86_64`)

When the Limine bootloader loads `tsukasa_x64.elf`, execution proceeds through a deterministic multi-stage boot sequence defined in `arch/x86_64/kernel_main.c`:

```
   1. serial_init()
      Early COM1 serial port initialization (115200 8N1) for diagnostic output.
          |
   2. vmm_x64_init(boot_info->hhdm_offset)
      Registers the Limine Higher-Half Direct Map (HHDM) base address.
          |
   3. pmm_init(boot_info)
      Parses the Limine memory map, marks usable RAM, reserves low memory and kernel image.
          |
   4. heap_init()
      Initializes the Two-Level Segregated Fit (TLSF) allocator with an initial 1 MiB pool.
          |
   5. gdt_init_x64() & idt_init_x64()
      Installs 64-bit GDT, Kernel/User Code/Data segments, TSS, and 256-vector IDT.
          |
   6. lapic_init() & smp_init_bsp()
      Probes Local APIC and prepares Symmetric Multiprocessing structures.
          |
   7. fb_init(boot_info)
      Sets up 32-bit linear framebuffer and maps framebuffer MMIO range.
          |
   8. rtc_init(), pic_init(), pit_init(100), pci_init()
      Initializes RTC wall clock, remaps 8259 PIC (IRQs 32-47), sets PIT to 100 Hz, scans PCI bus.
          |
   9. network_init()
      Probes for supported network cards (Intel E1000, VirtIO Net) on PCI buses.
          |
  10. vfs_init(boot_info)
      Mounts root `/` (FAT12 initrd), `/tmp` (MemFS), `/proc` (procfs), and `/sys` (sysfs).
          |
  11. process_init() & tty_init()
      Initializes process table, thread structures, scheduler queues, and virtual TTYs.
          |
  12. user_apps_register_all()
      Registers built-in GUI apps and CLI commands into the executable registry.
          |
  13. Spawn Initial Processes
      - Desktop Compositor Process (`desktop_process_entry`)
      - Network Bootstrap Process (`network_bootstrap_entry` -> lwIP initialization & DHCP)
      - Shell Init (`/bin/shinit`) & Self-test verification workers
          |
  14. sti && process_start_scheduler()
      Enables hardware interrupts and transfers control to the preemptive scheduler.
```

---

## 🗺️ Virtual Address Space Layout (`x86_64`)

Tsukasa uses standard x86_64 canonical higher-half address partitioning:

| Virtual Address Range | Description | Permissions |
| :--- | :--- | :--- |
| `0x0000_0000_0000_0000` – `0x0000_7FFF_FFFF_FFFF` | **Userspace Range** (Code, Data, Heap, Stack, SHM) | User / Supervisor (R/W/X) |
| `0x0000_0000_0040_0000` | Default Userspace Program Entry / Load Base | User (R-X) |
| `0x0000_7FFF_F000_0000` | Userspace Stack Top (8 MiB default) | User (RW-) |
| `0xFFFF_8000_0000_0000` – `0xFFFF_8FFF_FFFF_FFFF` | **Higher-Half Direct Map (HHDM)** (Physical RAM offset) | Supervisor (RW-) |
| `0xFFFF_FFFF_8000_0000` – `0xFFFF_FFFF_8FFF_FFFF` | **Kernel Code & Static Data** (`.text`, `.rodata`, `.data`, `.bss`) | Supervisor (R-X / RW-) |
| `0xFFFF_FFFF_9000_0000`+ | **Kernel Heap & Dynamic Memory Pools** (TLSF) | Supervisor (RW-) |
| `0xFFFF_FFFF_F000_0000`+ | **MMIO Regions** (Framebuffer, LAPIC, E1000 BARs) | Supervisor (Device RW-) |

---

## 🧩 Core Subsystem Summary

1. **Kernel Core & CPU:** Descriptor setup (GDT/IDT/TSS), interrupt routing (PIC & LAPIC), timer handling (PIT 8254 & RTC), and SMP structures.
2. **Memory Subsystem:** PMM bitmap allocator tracking physical pages, 4-level x64 paging with fine-grained access control, and TLSF dynamic heap allocator.
3. **Process & Scheduler:** PCB/TCB data structures, 256-level priority queue, round-robin time slicing, assembly context switcher, and signal subsystem.
4. **VFS & Storage:** Unified file descriptor layer supporting POSIX operations, FAT12 ramdisk root, FAT32 hard drives, in-memory MemFS, and pseudo-filesystems (`/proc`, `/sys`).
5. **Graphics & Window Manager:** Framebuffer graphics driver, blitter, anti-aliased font renderer, damage-rect compositor, Z-order window manager, Tsukasa Desktop Shell, and Alt+Space quick launcher.
6. **Network Stack:** PCI NIC drivers (Intel E1000 & VirtIO Net), lwIP TCP/IP stack port, DHCP auto-configuration, DNS lookup, and socket APIs.
7. **Userspace Runtime:** Custom freestanding C standard library, `libui` widget toolkit, shell, and built-in application suite.
