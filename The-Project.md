## About the Project

### Name Origin
**Tsukasa** is named after the character **Tsukasa Yuzaki** (由崎 司) from the Japanese anime and manga series *Tonikaku Kawaii* (トニカクカワイイ / *TONIKAWA: Over the Moon for You*).

![Tsukasa Yuzaki](https://animehunch.com/wp-content/uploads/2023/02/Tonikaku-Kawaii-1.jpg)

### History & Motivation
The project was officially initialized in **mid-April 2025** by [@enafrosty](https://github.com/enafrosty). It serves as both a playground for systems-level development and a functional custom OS environment on modern architecture.

The project was born out of a desire to build a complete operating system from the ground up without relying on third-party standard libraries or runtime dependencies. Everything from CPU descriptor tables and memory management to the graphical window manager, desktop environment, and TCP/IP networking has been engineered from bare metal.

---

## Project Links & Contacts

- **GitHub Repository:** [github.com/enafrosty/Tsukasa](https://github.com/enafrosty/Tsukasa)
- **Tsukasa Project Website:** [tsukasa.heyfrosty.space](https://tsukasa.heyfrosty.space)
- **Creator's Main Website:** [heyfrosty.space](https://heyfrosty.space)
- **Creator's GitHub Profile:** [github.com/enafrosty](https://github.com/enafrosty)
- **Support & Inquiries Email:** [iyad@heyfrosty.space](mailto:iyad@heyfrosty.space)

---

## Key Specifications

* **Target Architecture:** Primary 64-bit (`x86_64`) Limine boot path with legacy 32-bit (`i386`) GRUB/Multiboot compatibility.
* **Core Subsystems:** Preemptive priority-based scheduler, virtual filesystem (VFS) layout, shared memory (SHM) IPC, Unix domain sockets (`AF_UNIX`), and fast user-space mutexes (futex).
* **Display Server:** Project Vanilla client-server display server and compositing desktop environment running on `/dev/fb0` with TrueType typography.
* **Networking:** Native PCI NIC drivers (Intel E1000 Gigabit and VirtIO Net) integrated with a port of the lwIP stack for DHCP, DNS, Ping, and TCP/UDP communication.
* **Runtime Environment:** Standalone, freestanding C standard library (`tsukasa-libc`), coreutils suite (`tsukasa-coreutils`), and ported third-party software (Doom, Lua 5.4, TCC).

---

## Architectural Principles

1. **Freestanding by Design:** No external runtime dependencies (`-nostdlib`, `-ffreestanding`). Tsukasa provides its own memory management, string operations, formatted I/O, and mathematical routines.
2. **Deterministic Memory Management:** Predictable allocation behavior using an Two-Level Segregated Fit (TLSF) heap manager backed by a bitmap frame allocator and a SLAB object cache.
3. **Strict Isolation and Safety:** Memory protection via x86_64 4-level paging, user/kernel boundary enforcement, and exception recovery.
4. **Decoupled Graphics Architecture:** Clear separation of mechanism in the kernel (`/dev/fb0`, `/dev/input/event0`) and policy in userspace (`vanilla_srv`).
5. **POSIX Familiarity:** A POSIX-compatible Virtual File System layer offering standard system calls (`open`, `read`, `write`, `close`, `stat`, `mmap`, `pipe`, `dup2`, `socket`, `futex`).

---

## Developmental Roadmap and Phases

Tsukasa was constructed through a structured phased milestone architecture:

* **Phase 1: Boot and Hardware Bringup**: Dual boot paths (i386 Multiboot / x86_64 Limine HHDM), GDT, IDT, TSS, ISR handling, PMM, TLSF heap, and COM1 serial logging.
* **Phase 2: GUI Subsystem & ABI Freeze**: Linear framebuffer initialization, Window Manager (WM), Desktop Shell, and the `SYS_GUI` multiplexed syscall interface.
* **Phase 3: Paging and Virtual Memory**: 4-level page tables, page fault handlers, per-process address spaces (`vm_space_t`), and hardware I/O remapping.
* **Phase 4: Virtual File System (VFS)**: File descriptors, pipes, file-backed/anonymous `mmap`, FAT12 initrd, FAT32 ATA disk driver, MemFS (`/tmp`), and procfs/sysfs.
* **Phase 5: Process Control and Scheduling**: Process Control Blocks (`process_t`), multi-level priority preemptive scheduler, assembly context switching, POSIX signals, and Shared Memory (SHM).
* **Phase 6: Standalone C Library (tsukasa-libc)**: Standalone C standard library (`libc.a`, `libm.a`), `crt0.o`, and application linker scripts.
* **Phase 7: Project Vanilla Display Server**: Decoupled client-server display server daemon (`vanilla_srv`), dirty-rectangle compositor, TrueType typography (`stb_truetype`), and desktop apps.
* **Phase 8: Tsukasa Coreutils and tsh Shell**: Complete POSIX command-line suite and interactive shell with history and pipes.
* **Phase 9: Storage Tools and Third-Party Ports**: `tsukasa-disktools` (`fdisk`, `mkfs.fat32`, `mkfs.ext2`, `installer`) and ports of Doom, Lua 5.4, and TCC.
* **Phase 10: Multi-Core SMP and Kernel Hardening (Beta 1.1)**: Multi-core SMP idle loops, architectural IRQ spinlocks, TLSF index guards, atomic wait queues, and bidirectional VFS pipe signaling.

