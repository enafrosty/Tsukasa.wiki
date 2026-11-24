# Welcome to the Project Tsukasa Wiki

![Tsukasa Wallpaper Banner](https://w0.peakpx.com/wallpaper/235/811/HD-wallpaper-anime-tonikawa-over-the-moon-for-you-tsukasa-yuzaki.jpg)

Welcome to the technical documentation and wiki for Project Tsukasa, a freestanding `x86_64` operating system built from scratch in C11 and NASM assembly.

---

## What is Tsukasa?

Tsukasa combines a modular monolithic `x86_64` kernel with a decoupled client-server graphical desktop (**Project Vanilla**), standalone C runtime (`tsukasa-libc`), UNIX userland utility suite (`tsukasa-coreutils`), disk partitioning/installation tools (`tsukasa-disktools`), and ported software (`tsukasa-ports`). Built without external standard runtime dependencies (`-nostdlib -ffreestanding`), it owns the full stack from Limine v8 Long Mode handoff through journaled `ext4` storage, composited GUI windows, and headless QMP CI verification.

### Key Highlights
* **Single `x86_64` Architecture**: 64-bit Long Mode booted via Limine v8 (BIOS and UEFI) with Higher-Half Direct Map (HHDM); the legacy 32-bit i386/GRUB path has been retired.
* **Platform, Fault Isolation & Diagnostics**: ACPI (`RSDT`/`XSDT`, `MADT`, `FADT` `_S5_` shutdown, `MCFG`), multi-I/O APIC + 8259 PIC fallback, dynamic IRQ vectors (`0x50..0xEF`), PCIe ECAM + MSI/MSI-X, Ring-3 exception isolation, per-CPU TSS `IST1` stacks (`#DF`/`#NMI`), interruptible `sti` syscalls, frame-pointer symbolicated backtraces, global stack protector, optional `UBSAN=1`, and optional COM2 `GDBSTUB=1`.
* **Memory & Page Cache**: Physical frame bitmap allocator, 4-level `x86_64` VMM with PAT Write-Combining (`MMU_FLAG_WC`) for kernel and user `/dev/fb0`, TLSF heap, SLAB caches, per-process `vm_space_t`, strict `vmm_validate_user_ptr()` checks, and a unified bounded LRU page cache (`mm/pagecache.c`).
* **Storage, VFS & Persistence**: IRQ/DMA **AHCI SATA** (`/dev/sda*`), **VirtIO-blk** (`/dev/vda*`), and **NVMe** (`/dev/nvme0n1*`) + ATA fallback; primary+backup GPT CRC32 + MBR; LZ4-compressed USTAR `initrd.tar.lz4` unpacked into multi-instance `tmpfs` with a full UNIX root hierarchy; journaled R/W **ext4** (`lwext4`) and repaired LFN/page-cached **FAT32**; `DevFS`, `ProcFS`, `SysFS`, `BootFS`; persistent disk root (`root=/dev/*`, `root=PARTUUID=*`); and a unified BIOS+UEFI GPT/`ext4` `installer`.
* **Project Vanilla Desktop**: Userspace compositor (`vanilla_srv` / `/bin/vsrv`) with SSE2 blitter, dirty-rectangle tracking, `stb_truetype` fonts, rounded corners/shadows, DPI scaling, drag-and-drop, decoupled `shell` client, `/bin/supervisord`, desktop daemons (`registryd`, `clipboardd`, `notifyd`), UI libraries (`libvanilla`, `libvanilla-ui`, `libvanillalayout`), native apps (`terminal`, `filemgr`, `notepad`, `calc`, `taskmgr`, `settings`, `devtools`), and an SDL2 host emulator.
* **Userland & Ports**: Freestanding `tsukasa-libc` (`crt0.o`, `libc.a`, `libm.a`), 27 `tsukasa-coreutils` utilities including interactive `tsh`, `tsukasa-disktools` (`fdisk`, `mkfs.fat32`, `mkfs.ext2`, `mkfs.ext4`, `installer`), and ports of Doom (`doomgeneric`), Lua 5.4.7, and TinyCC.
* **Networking**: Intel E1000 and VirtIO-net drivers integrated with lwIP 2.x (DHCP, DNS, ICMP, TCP, UDP).
* **Automated QA & CI**: Dual LLVM/GCC builds, `make check` host + guest assertions, `boot-test.sh` kernel selftests, QMP visual verification (`visual-test.py`), storage matrix (`test-storage-matrix.py`), and BIOS+UEFI disk installer persistence E2E (`test-installer-e2e.py`).

---

## Wiki Navigation

### System, Strategy & Getting Started
* [The Project](The-Project): Name origin, design principles, project links, and evolution.
* [Architecture Overview](Architecture-Overview): High-level system diagram, `x86_64` boot sequence, virtual address layout, and subsystem boundaries.
* [Build and Run Guide](Build-and-Run-Guide): Fedora/Debian/Ubuntu/WSL2 toolchains, ISO builds, QEMU storage/UEFI runs, Wayland/Hyprland tips, host emulator, and GDB.
* [Development Roadmap](Roadmap): Completed foundations and upcoming engineering workstreams.

### Kernel & Storage Subsystems
* [Boot and Hardware Bringup](Boot-and-Hardware-Bringup): Limine v8 BIOS/UEFI handoff, GDT/IDT/TSS (`IST1`), ACPI, IOAPIC/LAPIC/PIC, PIT/RTC, PCIe ECAM + MSI/MSI-X, and IRQ/DMA storage controllers.
* [Memory Management](Memory-Management): Bitmap PMM, 4-level VMM + HHDM + PAT Write-Combining, `vmm_validate_user_ptr`, TLSF heap, SLAB cache, `vm_space_t`, and the bounded LRU page cache.
* [Processes and Scheduler](Process-and-Scheduler): Process control blocks (256 FDs), Ring-3 isolation, 256-band priority scheduler, `int 0x40` yield vector, context switching, wait/work queues, futexes, and signals.
* [Virtual Filesystem and Storage](Virtual-Filesystem-and-Storage): Locked VFS, dentry cache, symlinks, `flock`, `initrd.tar.lz4` + `tmpfs`, journaled `ext4`, `FAT32`, `DevFS`/`ProcFS`/`SysFS`/`BootFS`, GPT/MBR, and `tsukasa-disktools`.
* [Syscall ABI Reference](Syscall-ABI): `SYSCALL`/`SYSRET` register conventions, interruptible dispatch, flat POSIX syscall table, and domain multiplexers.

### Graphics, Userland, Networking & QA
* [Graphics and Window Manager](Graphics-and-Window-Manager): Project Vanilla compositor, SSE2 blitter, `libvanilla-ui`, `supervisord`, desktop daemons, applications, and SDL2 host emulator.
* [Userland Runtime and SDK](Userland-Runtime-and-SDK): `tsukasa-libc`, `crt0.o`, 27 `tsukasa-coreutils`, `tsh` shell, disk tools, and third-party ports.
* [Networking Stack](Networking-Stack): Intel E1000 and VirtIO-net drivers, lwIP 2.x, DHCP/DNS/TCP/UDP, CLI tools, and planned BSD socket transition.
* [Automated Testing](Automated-Testing): Headless QEMU QMP harness, `make check`, visual compositor checks, storage matrix, and installer E2E verification.

---

## Tsukasa at a Glance

| Feature | Implementation | Details |
| :--- | :--- | :--- |
| Target Architecture | `x86_64` (Long Mode only) | Limine Boot Protocol v8 (BIOS + UEFI), HHDM |
| Interrupts & PCI | ACPI + IOAPIC/LAPIC + PCIe ECAM | Dynamic IRQ vectors `0x50..0xEF`, MSI/MSI-X, 8259 PIC fallback |
| Physical Memory | Bitmap Frame Allocator | 4 KiB frame tracking with boot/kernel/module reservations |
| Virtual Memory | 4-Level Paging + PAT WC | PML4 -> PDPT -> PD -> PT, `MMU_FLAG_WC` for `/dev/fb0` |
| Kernel Heap & Cache | TLSF + SLAB + LRU Page Cache | Constant-time heap, object caches, unified `mm/pagecache.c` |
| Scheduling Model | Preemptive 256-Band Priority | `40 ms` slices, dedicated `int 0x40` yield, assembly swap |
| Fault Safety | Ring-3 Isolation + `IST1` | `#DF`/`#NMI` `IST1` stacks, symbolicated backtraces, stack protector |
| Storage Controllers | AHCI, VirtIO-blk, NVMe, ATA | IRQ/DMA block drivers, CRC32 GPT + MBR, block ioctls |
| Filesystems | Locked VFS + Page Cache | `tmpfs` (`initrd.tar.lz4`), journaled `ext4`, `FAT32`, `DevFS`, `ProcFS`, `SysFS`, `BootFS` |
| Display Server | Project Vanilla (`/bin/vsrv`) | `/tmp/vanilla.sock` + SHM, SSE2 blitter, `supervisord` + `shell` |
| Userland | `tsukasa-libc` + Coreutils + Ports | `libc.a`/`libm.a`, 27 tools + `tsh`, disktools, Doom/Lua/TinyCC |
| Network Stack | lwIP 2.x + E1000 / VirtIO-net | DHCP, DNS, ICMP, TCP, UDP via `sys_netcall` |

---

Authored by @enafrosty | Repository: https://github.com/enafrosty/Tsukasa
