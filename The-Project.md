# About Project Tsukasa

### Name Origin
**Tsukasa** is named after **Tsukasa Yuzaki** from the anime and manga series *Tonikaku Kawaii* (*TONIKAWA: Over the Moon for You*).

![Tsukasa Yuzaki](https://animehunch.com/wp-content/uploads/2023/02/Tonikaku-Kawaii-1.jpg)

### History & Motivation
Started in **mid-April 2025** by [@enafrosty](https://github.com/enafrosty), Project Tsukasa is a clean-slate systems engineering project exploring how to build a complete graphical operating system from scratch in C11 and `x86_64` assembly without external standard runtimes.

---

## Project Links & Contacts

- **GitHub Repository:** [github.com/enafrosty/Tsukasa](https://github.com/enafrosty/Tsukasa)
- **Tsukasa Project Website:** [tsukasa.heyfrosty.space](https://tsukasa.heyfrosty.space)
- **Creator's Main Website:** [heyfrosty.space](https://heyfrosty.space)
- **Creator's GitHub Profile:** [github.com/enafrosty](https://github.com/enafrosty)
- **Contact & Security Reports:** [iyad@heyfrosty.space](mailto:iyad@heyfrosty.space)

---

## Current Technical Specifications

* **Target Architecture:** `x86_64` Long Mode booted via Limine v8 (BIOS + UEFI). Legacy 32-bit i386 Multiboot support was retired to streamline paging, SMP, and toolchain maintenance.
* **Kernel Core:** Preemptive 256-level priority scheduler, Ring-3 fault isolation with `IST1` double-fault stacks, interruptible `sti` syscalls, PAT Write-Combining framebuffer mapping, bounded LRU page cache, futexes, signals, shared memory (`shm`), and Unix domain sockets (`AF_UNIX`).
* **Storage & Filesystems:** Interrupt/DMA AHCI SATA, VirtIO-blk, and NVMe drivers (plus ATA PIO fallback), primary+backup CRC32 GPT partitioning, LZ4-compressed USTAR `initrd.tar.lz4` unpacked into `tmpfs`, journaled `ext4` (`lwext4`), page-cached `FAT32`, persistent `ext4` disk root booting, and a unified BIOS+UEFI GPT/`ext4` OS installer.
* **Display Server:** **Project Vanilla** pure-userspace compositor (`vanilla_srv`), SSE2 blitter over `/dev/fb0` (PAT WC), `/bin/supervisord`, desktop services (`registryd`, `clipboardd`, `notifyd`, `shell`), `libvanilla-ui`, `stb_truetype` typography, and native GUI applications.
* **Networking:** Intel E1000 and VirtIO-net drivers integrated with lwIP 2.x for DHCP, DNS, ICMP, TCP, and UDP.
* **Runtime & Ports:** Standalone `tsukasa-libc` (`libc.a`, `libm.a`, `crt0.o`), 27 `tsukasa-coreutils` + `tsh` shell, `tsukasa-disktools`, and ports of Doom (`doomgeneric`), Lua 5.4.7, and TinyCC.

---

## Architectural Principles

1. **Freestanding by Design:** Kernel and userspace build with `-nostdlib -ffreestanding`, owning memory management, runtime startup, math, formatted I/O, and system interfaces end to end.
2. **Policy vs. Mechanism Separation:** Hardware access (`/dev/fb0`, `/dev/input/events`, block devices) stays in the kernel; display compositing, window chrome, shell menus, and service orchestration live in userspace (`vanilla/`).
3. **Strict Syscall Boundary Safety:** Every userspace pointer entering the kernel must pass `vmm_validate_user_ptr()` before dereferencing, returning `-EFAULT` on invalid ranges, while Ring-3 faults remain isolated from panicking the kernel.
4. **Uniform I/O Through VFS & Page Cache:** Block storage (`ext4`, `FAT32`) routes through a unified bounded LRU page cache, explicit mount/VFS locking, and clean flush-on-shutdown semantics.
5. **Reproducible Automated Verification:** Every kernel, storage, and desktop change is tested headlessly under QEMU via serial selftests, QMP screenshot assertions, a multi-controller storage matrix, and a full BIOS+UEFI install-and-reboot persistence pipeline.

---

## Evolution & Future Direction

Project Tsukasa evolved from an early kernel prototype into a multi-package `x86_64` OS:
1. **Early Kernel Bringup:** Long Mode Limine boot, GDT/IDT/TSS, bitmap PMM, 4-level paging, TLSF/SLAB heap, COM1 logging, and initial task switching.
2. **VFS, Scheduler & Networking:** Preemptive 256-band priority scheduler, POSIX file descriptors, pipes, SHM, `AF_UNIX`, `DevFS`/`ProcFS`/`SysFS`, E1000/VirtIO-net + lwIP.
3. **Standalone Userland & Project Vanilla:** Extraction of `tsukasa-libc`, 27 `tsukasa-coreutils` + `tsh`, transition from legacy in-kernel graphics to client-server Project Vanilla, SDL2 host emulator, and ports of Doom, Lua, and TinyCC.
4. **Stabilization & Modernization:** Retirement of i386 and legacy kernel WM; Ring-3 fault isolation + `IST1`; interruptible syscalls + `int 0x40` yield; PAT WC framebuffer; supervisor/services refactor; dual LLVM+GCC CI.
5. **Real Storage, `ext4` & Automated E2E Testing:** `initrd.tar.lz4` + UNIX `tmpfs` rootfs, ACPI/IOAPIC/PCIe ECAM/MSI-X, IRQ/DMA AHCI/VirtIO-blk/NVMe + GPT, LRU page cache, journaled `ext4`, persistent disk root + unified BIOS+UEFI installer, and headless QMP automation.

For the detailed upcoming plan (demand-paged `mmap`, COW `fork`/`execve`, PTYs, hosted toolchain + dynamic linker, full BSD `AF_INET`/`AF_INET6` + TLS, USB xHCI + audio + VirtIO-GPU, Vanilla evolution, and `tpkg`), see the **[Development Roadmap](Roadmap)**.
