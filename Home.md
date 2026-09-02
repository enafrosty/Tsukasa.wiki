# Welcome to the Project Tsukasa Wiki

![Tsukasa Wallpaper Banner](https://w0.peakpx.com/wallpaper/235/811/HD-wallpaper-anime-tonikawa-over-the-moon-for-you-tsukasa-yuzaki.jpg)

Welcome to the comprehensive technical documentation and wiki for **Project Tsukasa** — a modern, freestanding, hobby operating system built from scratch in C and Assembly for x86 architectures.

---

## 🌟 What is Tsukasa?

Tsukasa is an exploration into modern operating system design, combining a robust low-level microkernel foundation with a rich graphical user environment. Written entirely without standard C library dependencies (`nostdlib` / `-ffreestanding`), Tsukasa demonstrates end-to-end systems engineering: from bootloader handoff and 4-level page table management to a custom compositing window manager and native networking stack.

### Key Highlights
- **Dual Architecture Pipeline:** Modern 64-bit (`x86_64`) foundation booted via **Limine** alongside a legacy 32-bit (`i386`) **GRUB / Multiboot v1** path.
- **Preemptive Multi-Priority Scheduler:** Priority-queued preemptive task scheduler supporting 256 priority bands, per-process timeslices, POSIX signals, and thread synchronization.
- **Advanced Memory Management:** Physical bitmap page manager, 4-level x86_64 Virtual Memory Manager (VMM) with Higher-Half Direct Mapping (HHDM), and an $O(1)$ Two-Level Segregated Fit (**TLSF**) kernel heap.
- **POSIX Virtual File System (VFS):** Full file-descriptor abstraction, pipe IPC, memory-mapped files (`mmap`), and modular filesystem drivers for **FAT12** (initrd ramdisk), **FAT32** (ATA IDE hard disks), **MemFS** (`/tmp`), and dynamic **procfs** / **sysfs**.
- **Compositing Desktop Environment:** True-color 32-bit linear framebuffer rendering engine with dirty-region compositing, alpha blending, dynamic window management, custom taskbar, start menu, and an Alt+Space quick launcher.
- **Integrated Networking Stack:** Unified NIC abstraction supporting **Intel E1000 Gigabit** and **VirtIO Net** PCI devices, coupled with a ported **lwIP** network stack providing DHCP, DNS, ICMP (Ping), TCP/UDP sockets, and Telnet.
- **Userspace C Runtime & SDK:** Freestanding POSIX-like userland runtime with `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<libui.h>`, and a full suite of graphical and command-line applications.

---

## 📚 Wiki Navigation

Explore the detailed architecture and implementation manuals below:

### 🏛️ System & Architecture
- **[The Project](The-Project):** Name origin, history, design philosophy, specifications, and project links.
- **[Architecture Overview](Architecture-Overview):** High-level kernel design, dual-architecture strategy, boot stages, and memory map layout.
- **[Build & Run Guide](Build-and-Run-Guide):** Toolchain setup, compilation targets, QEMU runtime commands, and boot diagnostics.

### ⚙️ Kernel Subsystems
- **[Boot & Hardware Bringup](Boot-and-Hardware-Bringup):** Limine boot protocol, GDT/IDT/TSS setup, 8259 PIC & Local APIC, PIT 8254 timer, RTC clock, and PCI bus enumeration.
- **[Memory Management](Memory-Management):** Physical Memory Manager (PMM), 4-level VMM paging, TLSF dynamic heap allocator, and per-process virtual address spaces.
- **[Processes & Scheduler](Process-and-Scheduler):** Process/thread data structures, POSIX state machine, preemptive priority scheduler, context switching assembly, signals, and lifecycle management.
- **[Virtual Filesystem & Storage](Virtual-Filesystem-and-Storage):** VFS layer, file descriptors, pipes, FAT12, FAT32 ATA disk driver, MemFS, procfs, and sysfs.
- **[Syscall ABI Reference](Syscall-ABI):** Complete documentation of the multiplexed Tsukasa system call interface (`SYS_GUI`, `SYS_FS`, `SYS_SYSTEM`, etc.).

### 🎨 Graphics & User Experience
- **[Graphics & Window Manager](Graphics-and-Window-Manager):** Framebuffer blitting, dirty-region compositor, Window Manager (WM), Desktop Shell, and Alt+Space fuzzy launcher.
- **[Userland Runtime & SDK](Userland-Runtime-and-SDK):** Freestanding C runtime library, `libui` toolkit, and built-in applications (Notepad, File Manager, Calculator, Terminal, Settings, Diagnostics, Network, CLI utilities).

### 🌐 Connectivity & Networking
- **[Networking Stack](Networking-Stack):** Intel E1000 & VirtIO NIC drivers, lwIP TCP/IP stack port, DHCP, DNS resolution, sockets, and network utilities.

---

## 🚀 Quick Look: Tsukasa at a Glance

| Feature | Implementation | Details |
| :--- | :--- | :--- |
| **Primary Architecture** | `x86_64` (Long Mode) | Limine Boot Protocol v2, Higher-Half Direct Map (HHDM) |
| **Secondary Architecture** | `i386` (Protected Mode) | GRUB Multiboot v1, 32-bit identity/higher mapping |
| **Physical Memory Allocator** | Bitmap Frame Allocator | 4 KiB frame granular tracking with reserved range filtering |
| **Virtual Memory Manager** | 4-Level Paging | PML4 $\rightarrow$ PDPT $\rightarrow$ PD $\rightarrow$ PT, fine-grained access bits |
| **Kernel Heap** | Two-Level Segregated Fit (TLSF) | $O(1)$ constant time complexity, self-healing header validation |
| **Scheduling Model** | Preemptive Multi-Level Priority | 256 priority levels, round-robin timeslicing, assembly context swap |
| **IPC Mechanisms** | Pipes & Shared Memory (SHM) | Per-process page-mapped SHM segments and streaming ring buffers |
| **Filesystems** | VFS Layer | FAT12 (`/`), MemFS (`/tmp`), FAT32 (`/disk`), Procfs (`/proc`), Sysfs (`/sys`) |
| **Graphics Subsystem** | Custom 32-bit Compositor | Linear framebuffer, dirty rectangle optimization, alpha blending |
| **Network Stack** | lwIP 2.x + PCI NIC Drivers | Intel 8254x Gigabit & VirtIO Net, DHCP, DNS, TCP, UDP, ICMP |

---

*Authored by [@enafrosty](https://github.com/enafrosty) • Project Repository: [github.com/enafrosty/Tsukasa](https://github.com/enafrosty/Tsukasa)*
