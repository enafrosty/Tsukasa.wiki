# Welcome to the Project Tsukasa Wiki

![Tsukasa Wallpaper Banner](https://w0.peakpx.com/wallpaper/235/811/HD-wallpaper-anime-tonikawa-over-the-moon-for-you-tsukasa-yuzaki.jpg)

Welcome to the technical documentation and wiki for Project Tsukasa, a freestanding operating system built from scratch in C and x86_64 assembly for PC architectures.

---

## What is Tsukasa?

Tsukasa is an exploration into modern operating system design, combining a monolithic kernel foundation with a decoupled client-server graphical user environment. Written without third-party runtime dependencies (`-nostdlib` and `-ffreestanding`), Tsukasa implements complete system functionality: from Limine bootloader handoff and 4-level page table management to a custom compositing window manager, standalone C standard library, userland utility suite, and network stack.

### Key Highlights
* Dual Architecture Pipeline: 64-bit (`x86_64`) foundation booted via Limine alongside a legacy 32-bit (`i386`) GRUB / Multiboot v1 compatibility path.
* Preemptive Multi-Priority Scheduler: Priority-queued preemptive task scheduler supporting 256 priority bands, per-process timeslices, POSIX signals, work queues, wait queues, and fast user-space mutexes (futex).
* Advanced Memory Management: Physical bitmap page manager, 4-level x86_64 Virtual Memory Manager (VMM) with Higher-Half Direct Mapping (HHDM), Two-Level Segregated Fit (TLSF) dynamic kernel heap, and a SLAB allocator for kernel object caching.
* POSIX Virtual File System (VFS): File descriptor abstraction, Unix domain sockets (`AF_UNIX`), pipes, shared memory (`shm`), and modular filesystem drivers for FAT12 (initrd ramdisk), FAT32 (ATA IDE hard disks), MemFS (`/tmp`), DevFS (`/dev`), dynamic procfs, and sysfs.
* Project Vanilla Display Server: Standalone display server daemon communicating with applications over Unix domain sockets. Includes a dirty-rectangle compositor, Z-order window management, TrueType font rendering with stb_truetype, BMP wallpaper scaling, a system taskbar, application launcher, and host emulation harness.
* Standalone C Library (`tsukasa-libc`): Freestanding POSIX standard C library implementing stdio, stdlib, string, math, unistd, fcntl, sys/socket, sys/mman, sys/wait, and application crt0 startup.
* Core Utilities (`tsukasa-coreutils`): Suite of standalone command-line tools including ls, cat, cp, mv, rm, mkdir, grep, head, tail, wc, cut, sort, uniq, uname, ps, kill, free, date, sysfetch, poweroff, reboot, and the interactive tsh shell.
* Third-Party Port Ecosystem: Native ports of Doom (via doomgeneric), Lua 5.4.7, and Tiny C Compiler (TCC).

---

## Wiki Navigation

Explore the architecture and implementation documentation below:

### System and Architecture
* [The Project](The-Project): Name origin, history, design philosophy, specifications, and project links.
* [Architecture Overview](Architecture-Overview): High-level kernel design, dual-architecture strategy, boot stages, and memory map layout.
* [Build and Run Guide](Build-and-Run-Guide): Toolchain setup, compilation targets, QEMU runtime commands, and boot diagnostics.

### Kernel Subsystems
* [Boot and Hardware Bringup](Boot-and-Hardware-Bringup): Limine boot protocol, GDT/IDT/TSS setup, 8259 PIC, I/O APIC, Local APIC, PIT 8254 timer, RTC clock, and PCI bus enumeration.
* [Memory Management](Memory-Management): Physical Memory Manager (PMM), 4-level VMM paging, TLSF dynamic heap allocator, SLAB allocator, and per-process virtual address spaces.
* [Processes and Scheduler](Process-and-Scheduler): Process and thread control blocks, POSIX state machine, preemptive priority scheduler, context switching assembly, futex synchronization, and signals.
* [Virtual Filesystem and Storage](Virtual-Filesystem-and-Storage): VFS layer, file descriptors, Unix domain sockets, pipes, FAT12, FAT32 ATA disk driver, MemFS, DevFS, procfs, sysfs, and tsukasa-disktools.
* [Syscall ABI Reference](Syscall-ABI): Documentation of the flat POSIX system call interface and legacy multiplexed dispatchers.

### Graphics and Userland
* [Graphics and Window Manager](Graphics-and-Window-Manager): Project Vanilla display server architecture, IPC protocol, compositor, blitter, TrueType typography, and desktop shell.
* [Userland Runtime and SDK](Userland-Runtime-and-SDK): Standalone tsukasa-libc implementation, userland crt0, tsukasa-coreutils suite, interactive tsh shell, and third-party software ports (Doom, Lua, TCC).

### Connectivity and Networking
* [Networking Stack](Networking-Stack): Intel E1000 and VirtIO NIC drivers, lwIP TCP/IP stack port, DHCP, DNS resolution, sockets, and network utilities.

---

## Tsukasa at a Glance

| Feature | Implementation | Details |
| :--- | :--- | :--- |
| Primary Architecture | x86_64 (Long Mode) | Limine Boot Protocol v8, Higher-Half Direct Map (HHDM) |
| Secondary Architecture | i386 (Protected Mode) | GRUB Multiboot v1, 32-bit identity and higher mapping |
| Physical Memory Allocator | Bitmap Frame Allocator | 4 KiB frame granular tracking with reserved range filtering |
| Virtual Memory Manager | 4-Level Paging | PML4 -> PDPT -> PD -> PT, fine-grained access bits |
| Kernel Heap | Two-Level Segregated Fit (TLSF) | Constant-time allocation with SLAB object caches |
| Scheduling Model | Preemptive Multi-Level Priority | 256 priority levels, round-robin timeslicing, assembly context swap |
| Synchronization | Futex & Wait Queues | Fast user-space mutexes, kernel wait queues, and work queues |
| IPC Mechanisms | Sockets, Pipes, Shared Memory | Unix domain sockets (AF_UNIX), page-mapped SHM, and VFS pipes |
| Filesystems | VFS Layer | FAT12 (`/`), MemFS (`/tmp`), FAT32 (`/disk`), DevFS (`/dev`), Procfs, Sysfs |
| Display Server | Project Vanilla | Client-server compositor, Unix socket IPC, TTF typography, desktop shell |
| C Standard Library | tsukasa-libc | Freestanding libc with math, stdio, stdlib, memory, and syscall wrappers |
| Userland Utilities | tsukasa-coreutils | Full POSIX CLI suite (ls, cat, grep, ps, etc.) and tsh interactive shell |
| Network Stack | lwIP 2.x + PCI NIC Drivers | Intel 8254x Gigabit and VirtIO Net, DHCP, DNS, TCP, UDP, ICMP |

---

Authored by @enafrosty | Project Repository: https://github.com/enafrosty/Tsukasa

