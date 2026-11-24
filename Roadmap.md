# Development Roadmap

This page summarizes what Project Tsukasa currently delivers and the planned engineering roadmap ahead. (The in-repository copy lives at `ROADMAP.md`.)

---

## Completed Foundations

* **Single `x86_64` Limine Boot & Platform Bringup:** Retired legacy 32-bit i386/GRUB support; activated Limine RSDP ACPI parsing (`RSDT`/`XSDT`/`MADT`/`FADT`/`MCFG`), multi-I/O APIC + 8259 PIC masking, dynamic IRQ vector allocation (`0x50..0xEF`), and PCIe ECAM + 64-bit BAR + MSI/MSI-X.
* **Kernel Safety & Fault Isolation:** Ring-3 CPU exception isolation, per-CPU TSS `IST1` stacks (`#DF`/`#NMI`), interruptible `sti` syscalls, dedicated `int 0x40` yield vector, blocking `sys_nanosleep`, frame-pointer symbolicated backtraces, global stack protector, optional `UBSAN=1`, and optional COM2 `GDBSTUB=1`.
* **Accelerated Graphics & Memory Validation:** PAT Write-Combining (`MMU_FLAG_WC`) on kernel and user `/dev/fb0` mappings; fixed `tsukasa-libc` math/float-`printf`/`atexit`/`qsort` and `vmm_validate_user_ptr()` boundary validation.
* **Modern Initramfs & Storage Stack:** LZ4-compressed USTAR `initrd.tar.lz4` unpacked into multi-instance `tmpfs` with full UNIX hierarchy; IRQ/DMA **AHCI SATA**, **VirtIO-blk**, and **NVMe** drivers (+ ATA fallback); primary+backup CRC32 GPT + MBR partitioning; block ioctls (`BLKGETSIZE64`, `BLKSSZGET`, `BLKRRPART`).
* **Locked VFS, LRU Page Cache & Filesystems:** Bounded LRU page cache (`mm/pagecache.c`), thread-safe VFS, dentry cache, symlinks (`lstat`/`readlink`/`-ELOOP`), 256 FDs/process, per-inode `flock`, decoupled Unix sockets, journaled R/W `ext4` (`lwext4`), and repaired LFN/page-cached `FAT32`.
* **Persistent Disk Root & BIOS+UEFI Installer:** Kernel `root=/dev/*` and `root=PARTUUID=*` mounting, clean VFS sync on shutdown/reboot, GPT `fdisk`, `mkfs.ext4`, repaired `mkfs.ext2`, and unified GPT/`ext4` BIOS+UEFI `installer`.
* **Project Vanilla & Automated Verification:** Retired legacy kernel WM; stabilized compositor, shell client, `/bin/supervisord`, daemons (`registryd`, `clipboardd`, `notifyd`), UI toolkits, and apps; enabled dual LLVM+GCC CI and headless QMP visual/storage/installer E2E automation.

---

## Upcoming Development Workstreams

### 1. Core POSIX Memory, Process Model & True SMP
* **Zoned Buddy PMM & Demand-Paged File `mmap`:** Replace bitmap physical allocation with zoned buddy + `struct page` refcounts + slab reclaim; add augmented RB-tree VMAs (`mprotect`, `brk`, stack guard growth), synchronous multi-core TLB shootdowns, and demand-paged `MAP_PRIVATE` (COW) / `MAP_SHARED` file `mmap` over the LRU page cache.
* **COW `fork()`, Standard `execve()` & Signals:** Copy-on-write `fork()`, POSIX `execve(path, argv, envp)` (`FD_CLOEXEC`, SUID, PIE `ET_DYN`, `PT_INTERP`, ELF auxiliary vectors), signal trampolines + `rt_sigreturn`, `SIGCHLD`, orphan reparenting, blocking pipes, and race-free `poll()`/`epoll`.
* **PTYs, `termios` & Multi-VT:** `/dev/ptmx`, `/dev/pts/N`, kernel `termios` line discipline, POSIX session/process-group job control (`setsid`, `setpgid`, `tcsetpgrp`), and multi-console switcher (`/bin/vterm`).
* **Kernel Threads, High-Res Timers & True SMP:** Separate `mm_struct`/`files_struct` for kernel threads + `clone()`/`exit_group()`/`arch_prctl`, phys-keyed futexes, HPET + calibrated TSC + per-CPU LAPIC timers + `timerfd`, `XSAVE`/`XRSTOR`, and per-CPU SMP scheduler runqueues.

### 2. Hosted Toolchain, Dynamic Linking & Full POSIX Shell
* **Cross-Toolchain (`x86_64-tsukasa`):** Hosted C & C++ cross-compiler supporting PIE and shared libraries.
* **Dynamic Linker & Standard Runtime:** Linux-aligned syscall ABI, full POSIX C library with `/usr/lib/ld.so` + `libc.so`, and dynamically linked Vanilla libraries.
* **POSIX `tsh` & Expanded Coreutils:** Variable/command expansion (`$VAR`, `$(...)`), `;`/`&&`/`||`, `2>&1`/heredocs, globs, control flow (`if`/`for`/`while`/`case`/functions), job control, persistent history, Tab completion, iterative coreutils, regex `grep`, and LZ4/Zstd `tar`.

### 3. Full BSD Networking, TLS, Multi-User Init & Security Hardening
* **BSD VFS Sockets & IRQ NICs:** Standard VFS `AF_INET`, `AF_INET6`, `AF_UNIX` (`SCM_RIGHTS` + `SO_PEERCRED`), `AF_PACKET`, `/dev/net/tun`, and loopback over IRQ-driven NICs, retiring `sys_netcall`.
* **TLS & Network Tools:** BearSSL/mbedTLS + root CA store, HTTPS `curl`, `dhclient`, `dig`, `ping`/`ping6`, `ifconfig`, `route`, `sntp`, `httpd`, and SSH.
* **Ring-3 PID 1 & Auth:** Unified Ring-3 `/sbin/init`, `/etc/passwd` + `$6$` `/etc/shadow`, `getty`, `login`, `passwd`, `su`, `doas`, and `useradd`.
* **Hardware Security Features:** `EFER.NXE`, SMEP, SMAP, UMIP, fault-safe exception-table `copy_from_user`/`copy_to_user`, PIE ASLR, and ChaCha20 CSPRNG backing `/dev/urandom` and randomized stack canaries.

### 4. Modern Hardware Drivers (USB, Audio & GPU)
* **USB xHCI & HID:** IRQ/MSI-X xHCI host controller, hub enumeration, HID keyboard, HID mouse & **absolute USB tablet** (fixing host cursor capture cleanly), and USB mass storage.
* **Audio:** Intel AC97, Intel HDA, and VirtIO-snd drivers with `/dev/dsp` mixer and `audioplay`.
* **VirtIO-GPU 2D & Multi-Monitor:** Dirty-rect `FBIO_FLUSH_RECT` / mode ioctls and multi-display compositor support.

### 5. Project Vanilla Desktop Evolution
* `SCM_RIGHTS` SHM surfaces, cursor fast-path, live window resize previews, and unified context menus.
* Dynamic `libvanilla-ui.so` with partial dirty repaints, full DPI scaling, `TreeView`/`TableView`/`ComboBox`/File Picker widgets, `.desktop` discovery, clickable statusbar applets, graphical login/lock screen, and PTY-backed `terminal` + upgraded suite apps.

### 6. Packaging, 3D Graphics & Ecosystem
* Signed dependency-solving `tpkg` package manager + CI repository, SDL2 + TinyGL / VirtIO-GPU VirGL 3D, expanded native ports (self-hosting TCC/`make`, `vim`, DOOM with audio, Quake I/II, NetSurf), fuzzing, and nightly release ISOs.
