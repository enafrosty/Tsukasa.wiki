# Architecture Overview

Tsukasa is a monolithic `x86_64` kernel paired with a modular userspace runtime, UNIX coreutils, disk management utilities, and the client-server **Project Vanilla** display environment.

---

## System Architecture Diagram

```text
+-----------------------------------------------------------------------------+
|                            Userspace Applications                           |
|  Vanilla Desktop: [shell] [terminal] [filemgr] [notepad] [calc] [taskmgr]   |
|                   [settings] [devtools] [supervisord] [registryd/clip/notif]|
|  Coreutils/Tools: [ls] [cat] [grep] [ps] [tsh] [fdisk] [mkfs.*] [installer] |
|  Ports:           [doom] [lua/luac 5.4.7] [tcc]                             |
+-----------------------------------------------------------------------------+
                                      |
                                      | tsukasa-libc (x86_64 SYSCALL/SYSRET)
                                      v
+-----------------------------------------------------------------------------+
|                           Tsukasa Syscall Gateway                           |
|  Flat POSIX Syscall Table (syscall/syscall_table.c) + Domain Dispatch       |
|  Mandatory vmm_validate_user_ptr(), interruptible sti dispatch              |
+-----------------------------------------------------------------------------+
           |                          |                          |
           v                          v                          v
+--------------------+    +------------------------+    +---------------------+
| Process & Sched    |    | VFS & Page Cache       |    | IPC & Networking    |
| - 256-band Sched   |    | - Locked VFS + dcache  |    | - AF_UNIX Sockets   |
| - int 0x40 Yield   |    | - Bounded LRU Cache    |    | - Shared Mem (SHM)  |
| - Wait/Work Queues |    | - tmpfs, ext4, FAT32   |    | - VFS Pipes & TTY   |
| - Signals & Futex  |    | - DevFS, ProcFS, SysFS |    | - lwIP 2.x Stack    |
+--------------------+    +------------------------+    +---------------------+
           |                          |                          |
           +--------------------------+--------------------------+
                                      v
+-----------------------------------------------------------------------------+
|                      Memory & Hardware Drivers (x86_64)                     |
|  PMM Bitmap | 4-Level VMM + HHDM + PAT WC | TLSF Heap + SLAB | GPT + MBR    |
|  ACPI (MADT/FADT/MCFG) | Multi-IOAPIC/LAPIC/PIC | PCIe ECAM + MSI/MSI-X     |
|  AHCI SATA | VirtIO-blk | NVMe | ATA PIO | E1000 | VirtIO-net | PS/2 | COM  |
+-----------------------------------------------------------------------------+
                                      |
                                      v
+-----------------------------------------------------------------------------+
|                    Bootloader: Limine v8 (BIOS & UEFI)                      |
|               Loads tsukasa_x64.elf + initrd.tar.lz4 in Long Mode           |
+-----------------------------------------------------------------------------+
```

---

## Single `x86_64` Target

Tsukasa targets **`x86_64` Long Mode** exclusively (`tsukasa_x64.elf` booted via Limine v8 on Legacy BIOS or UEFI). The legacy 32-bit i386/GRUB Multiboot target was retired so paging, ABI boundaries, SMP bringup, and compiler hardening remain unified.

---

## Kernel Initialization Sequence (`arch/x86_64/kernel_main.c`)

```text
   1. serial_init() + k_log_init()
      Early COM1 diagnostic UART (0x3F8, 115200 8N1) and cmdline log filter.
          |
   2. vmm_x64_init(hhdm_offset)
      Registers the Limine Higher-Half Direct Map (HHDM) base address.
          |
   3. pmm_init(boot_info)
      Parses Limine memory map, creates 4 KiB frame bitmap, protects kernel/modules.
          |
   4. heap_init()
      Initializes TLSF dynamic heap and SLAB object caches.
          |
   5. gdt_init_x64(), idt_init_x64(), [gdbstub_init()], lapic_init(), smp_init()
      Installs 64-bit GDT, per-CPU TSS (RSP0 + IST1), 256-vector IDT, LAPIC, and APs.
          |
   6. acpi_init(boot_info)
      Parses RSDP, RSDT/XSDT, MADT, FADT (PM1a _S5_ shutdown), and MCFG.
          |
   7. fb_init(boot_info) + vmm_map_wc_region()
      Maps the 32bpp linear framebuffer with PAT Write-Combining (MMU_FLAG_WC).
          |
   8. rtc_init(), pic_init(), ioapic_init(), pit_init(100), pci_init(), network_init()
      Configures RTC, multi-IOAPIC routing + PIC mask, 100 Hz timer, PCIe ECAM, NICs.
          |
   9. vfs_init(boot_info)
      Initializes LRU page cache, dcache, flock, synthetic filesystems, probes
      AHCI/VirtIO-blk/NVMe (+ ATA fallback) + GPT/MBR, and mounts either:
        - Persistent ext4 root (root=/dev/* or PARTUUID=*) + FAT32 ESP at /boot
        - Or live tmpfs unpacked from initrd.tar.lz4 + BootFS at /boot
      Plus /tmp, /var/run, /dev, /proc, /sys, /mnt/*, and /disk (if detected).
          |
  10. ps2mouse_init(), process_init(), tty_init(), user_apps_register_all()
      Starts /dev/input/events producer, scheduler state, TTYs, and built-in fallbacks.
          |
  11. Spawn /bin/init (PID 1) [or /bin/TESTDRV.ELF] + net-bootstrap
      Runs optional opt/org.tsukasa.selftest=1 checks, enables IF, starts scheduler.
```

---

## Virtual Address Space Layout (`x86_64`)

| Virtual Address Range | Description | Permissions |
| :--- | :--- | :--- |
| `0x0000_0000_0040_0000`+ | Default Userspace ELF load base, data, heap, `mmap`/SHM | User (R/W/X per section) |
| `0x0000_7FFF_F000_0000` | Default Userspace Stack Top (`8 MiB`) | User (RW-) |
| `0xFFFF_8000_0000_0000`+ | Higher-Half Direct Map (HHDM) of Physical RAM | Supervisor (RW-) |
| `0xFFFF_FFFF_8000_0000`+ | Kernel `.text`, `.rodata`, `.data`, `.bss` | Supervisor (R-X / RW-) |
| `0xFFFF_FFFF_9000_0000`+ | Kernel Heap & Dynamic Memory Pools (TLSF) | Supervisor (RW-) |
| `0xFFFF_FFFF_F000_0000`+ | MMIO & PAT Write-Combining Framebuffer Mappings | Supervisor (Device / WC) |

---

## Core Subsystem Summary

1. **Kernel Core & CPU:** GDT/IDT/TSS (`IST1` stacks), Ring-3 fault isolation, ACPI/MADT/FADT/MCFG, multi-I/O APIC + dynamic IRQ allocator (`0x50..0xEF`), PCIe ECAM + MSI/MSI-X, LAPIC/PIT/RTC timers, and SMP bringup.
2. **Memory & Cache:** Bitmap PMM, 4-level `x86_64` paging with PAT Write-Combining, `vmm_validate_user_ptr()`, TLSF heap, SLAB object cache, and unified bounded LRU page cache (`mm/pagecache.c`).
3. **Process & Scheduler:** PCB with 256 FDs, 256-band preemptive scheduler, `int 0x40` yield, assembly context swap, futexes, wait/work queues, and POSIX signals.
4. **VFS & Storage:** Thread-safe VFS, dentry cache, symlinks, `flock`, AHCI/VirtIO-blk/NVMe + ATA fallback, CRC32 GPT + MBR, `initrd.tar.lz4` + multi-instance `tmpfs`, journaled `ext4` (`lwext4`), `FAT32`, and `DevFS`/`ProcFS`/`SysFS`/`BootFS`.
5. **Project Vanilla:** Userspace `vanilla_srv` compositor (`/tmp/vanilla.sock` + SHM + PAT WC `/dev/fb0`), SSE2 blitter, `supervisord`, desktop daemons, `shell` client, `libvanilla`/`libvanilla-ui`, and desktop apps.
6. **Networking:** Intel E1000 and VirtIO-net drivers integrated with lwIP 2.x (DHCP, DNS, ICMP, TCP, UDP).
7. **Userspace Runtime:** `tsukasa-libc` (`libc.a`, `libm.a`, `crt0.o`), 27 `tsukasa-coreutils` + `tsh`, `tsukasa-disktools`, and `tsukasa-ports`.
