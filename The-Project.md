## - About the Project

### Name Origin
**Tsukasa** is named after the character **Tsukasa Yuzaki** (由崎 司) from the Japanese anime and manga series *Tonikaku Kawaii* (トニカクカワイイ / *TONIKAWA: Over the Moon for You*).

![Tsukasa Yuzaki](https://animehunch.com/wp-content/uploads/2023/02/Tonikaku-Kawaii-1.jpg)

### History & Motivation
The project was officially initialized in **mid-April 2025** by [@enafrosty](https://github.com/enafrosty). It serves as both a playground for systems-level development and a fully functional custom OS environment on modern architecture.

The project was born out of a desire to build a complete operating system from the ground up without relying on third-party standard libraries or runtime dependencies. Everything from the CPU descriptor tables and memory management to the graphical window manager, desktop environment, and TCP/IP networking has been engineered from bare metal.

---

## - Project Links & Contacts

- **GitHub Repository:** [github.com/enafrosty/Tsukasa](https://github.com/enafrosty/Tsukasa)
- **Tsukasa Project Website:** [tsukasa.heyfrosty.space](https://tsukasa.heyfrosty.space)
- **Creator's Main Website:** [heyfrosty.space](https://heyfrosty.space)
- **Creator's GitHub Profile:** [github.com/enafrosty](https://github.com/enafrosty)
- **Support & Inquiries Email:** [iyad@heyfrosty.space](mailto:iyad@heyfrosty.space)

---

## - Key Specifications

- **Target Architecture:** Dual-architecture support (legacy `i386` GRUB/Multiboot and modern `x86_64` Limine paths).
- **Core Subsystems:** Preemptive priority-based scheduler, virtual filesystem (VFS) layout, shared memory (SHM) IPC, and dynamic graphics blending.
- **GUI Environment:** Lightweight, window-managed workspace running directly on standard framebuffer architectures with dirty-rect compositing.
- **Networking:** Native PCI NIC drivers (Intel E1000 Gigabit and VirtIO Net) integrated with a port of the lwIP stack for DHCP, DNS, Ping, and TCP/UDP communication.
- **Runtime Environment:** Standalone, freestanding C runtime and SDK (`libui`, `libwidget`, `libc` replacements) supporting graphical and command-line applications.

---

## - Architectural Principles

1. **Freestanding by Design:** No external runtime dependencies (`-nostdlib`, `-ffreestanding`). Tsukasa provides its own memory management, string operations, formatted I/O, and mathematical routines.
2. **Deterministic Memory Management:** Predictable allocation behavior using an $O(1)$ Two-Level Segregated Fit (TLSF) heap manager backed by a bitmap frame allocator.
3. **Strict Isolation & Safety:** Memory protection via x86_64 4-level paging, user/kernel boundary enforcement, and robust exception recovery.
4. **Responsive Compositing:** Framebuffer graphics powered by an asynchronous event queue, dirty-rectangle damage tracking, and low-latency blitting.
5. **POSIX Familiarity:** A POSIX-compatible Virtual File System layer offering familiar system calls (`open`, `read`, `write`, `close`, `stat`, `mmap`, `pipe`, `dup2`, `fork`/`exec` abstractions).

---

## - Developmental Roadmap & Phases

Tsukasa was constructed through a structured phased milestone architecture:

* **Phase 1: Boot & Hardware Bringup** — Dual boot paths (i386 Multiboot / x86_64 Limine HHDM), GDT, IDT, TSS, ISR handling, PMM, TLSF heap, and COM1 serial logging.
* **Phase 2: GUI Subsystem & ABI Freeze** — Linear framebuffer initialization, Window Manager (WM), Desktop Shell, and the `SYS_GUI` multiplexed syscall interface.
* **Phase 3: Paging & Virtual Memory** — 4-level page tables, page fault handlers, per-process address spaces (`vm_space_t`), and hardware I/O remapping.
* **Phase 4: Virtual File System (VFS)** — File descriptors, pipes, file-backed/anonymous `mmap`, FAT12 initrd, FAT32 ATA disk driver, MemFS (`/tmp`), and procfs/sysfs.
* **Phase 5: Process Control & Scheduling** — Process Control Blocks (`process_t`), multi-level priority preemptive scheduler, assembly context switching, POSIX signals, and Shared Memory (SHM).
* **Phase 6: Userspace SDK & C Runtime** — Freestanding standard library (`stdio`, `stdlib`, `string`, `unistd`), `libui`, and `libwidget` UI frameworks.
* **Phase 7: Shell & Pipeline Subsystem** — Graphical Terminal, Tsukasa shell (`shinit`), command-line utilities (`sysfetch`, `cat`, `grep`, `sort`, `date`, `man`), and UNIX-style piping/redirection.
* **Phase 8: Networking & System Stabilization** — Intel E1000 / VirtIO NIC drivers, lwIP TCP/IP stack, DHCP, DNS, Telnet, Network GUI, and automated stress verification suites.
