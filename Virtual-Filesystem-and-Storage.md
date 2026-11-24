# Virtual Filesystem and Storage

Tsukasa implements a thread-safe **Virtual File System (VFS)** (`fs/vfs.c`, `fs/vfs.h`) connecting IRQ/DMA PCI block controllers, a unified bounded LRU page cache, journaled `ext4`, page-cached `FAT32`, multi-instance `tmpfs` (populated from `initrd.tar.lz4` on live boot), and synthetic kernel filesystems.

---

## 1. VFS Architecture and Mount Layout

```text
                               +------------------------+
                               |   Locked VFS + DCache  |
                               +------------------------+
                                           |
     +----------------+--------------------+--------------------+----------------+
     |                |                    |                    |                |
     v                v                    v                    v                v
+---------+    +-------------+      +-------------+      +------------+   +-----------+
|  tmpfs  |    | ext4 / FAT32|      |    DevFS    |      | Proc / Sys |   |  BootFS   |
| (live / |    |  (LRU Page  |      |   (/dev)    |      |  (/proc,   |   | (Limine   |
| /tmp,   |    |   Cache)    |      | fb0, input, |      |   /sys)    |   |  modules) |
| /var/run|    +-------------+      | sd/vd/nvme  |      +------------+   +-----------+
+---------+           |             +-------------+
                      v
        +-------------------------------------------+
        | Block Layer + GPT CRC32 / MBR (blockdev)  |
        |   AHCI SATA | VirtIO-blk | NVMe | ATA     |
        +-------------------------------------------+
```

### Runtime Mount Points
| Path | Filesystem | Backing Medium | Notes |
| :--- | :--- | :--- | :--- |
| `/` | **`tmpfs`** (live) or **`ext4`** (installed) | `initrd.tar.lz4` or `root=/dev/*` / `root=PARTUUID=*` | Full UNIX hierarchy (`/bin`, `/sbin`, `/usr`, `/etc`, `/home`, `/root`, `/var`, `/tmp`, `/dev`, `/proc`, `/sys`, `/boot`, `/mnt`) |
| `/tmp` | **`tmpfs`** | Kernel memory | Volatile runtime files and `/tmp/vanilla.sock` |
| `/var/run` | **`tmpfs`** | Kernel memory | Runtime service sockets/state |
| `/boot` | **`FAT32`** (ESP) or **`BootFS`** | GPT EFI System Partition (installed) or Limine boot modules (live) | Kernel ELF, `limine.conf`, EFI/BIOS stages |
| `/mnt/<part>` | **`FAT32`** | Detected FAT32 GPT/MBR partitions | Auto-mounted read/write per partition |
| `/disk` | **`FAT32`** | Primary raw FAT32 volume (if present) | Legacy compatibility mount |
| `/dev` | **`DevFS`** | Kernel drivers | Character and block device nodes |
| `/proc` | **`ProcFS`** | Synthetic | Process tables, `/proc/stat`, memory stats |
| `/sys` | **`SysFS`** | Synthetic | Hardware buses and driver introspection |

---

## 2. VFS Features & Concurrency

* **Locking & Reference Counting:** Mount tables (`g_mounts_lock`) and VFS operations guard concurrent accesses across processes and background daemons.
* **256 Open File Descriptors:** Raised to `PROCESS_MAX_OPEN_FILES = 256` per process, inheriting across `sys_spawn` / `sys_spawn_ex` and supporting `dup`, `dup2`, `fcntl`, `poll`, and `getdents64`.
* **Dentry Cache (`dcache`):** Accelerates repeated path lookups and cleanly invalidates on unlink/rmdir/rename/unmount.
* **Symbolic Links:** Full symlink resolution (`symlink`, `readlink`, `lstat`, `O_NOFOLLOW`) with loop depth limits returning `-ELOOP`.
* **Per-Inode `flock`:** Shared (`LOCK_SH`) and exclusive (`LOCK_EX`) advisory file locks with `LOCK_NB` support (syscall `73`).
* **POSIX Metadata & Sync:** `stat`, `fstat`, `lstat`, `chmod`, `fchmod`, `chown`, `fchown`, `truncate`, `ftruncate`, `umask`, `access`, `mount`, `umount2`, `fsync`, and `sync`. `vfs_shutdown()` flushes dirty page-cache buffers on `poweroff`/`reboot`.
* **Decoupled Unix Sockets:** `ipc/unix_socket.c` manages its own socket buffers independently of VFS pipes (`g_pipes`).

---

## 3. Block Drivers & GPT/MBR Partitioning (`drv/blockdev.c`, `drv/diskmgr.c`)

At boot, `vfs_init()` probes PCI DMA storage drivers first and keeps ATA PIO solely as a fallback:
* **AHCI SATA (`drv/ahci.c`):** `/dev/sda`, `/dev/sda1`, ... (IRQ + DMA FIS/PRDT).
* **VirtIO-blk (`drv/virtio_blk.c`):** `/dev/vda`, `/dev/vda1`, ... (IRQ + split VirtQueue DMA).
* **NVMe (`drv/nvme.c`):** `/dev/nvme0n1`, `/dev/nvme0n1p1`, ... (Admin/IO Queue DMA with MSI/MSI-X or IOAPIC IRQ).
* **Legacy ATA PIO (`drv/ata.c`):** `/dev/hda`, `/dev/hda1`, ... (probed if no PCI storage devices exist).
* **GPT & MBR Parsing:** Validates both primary and backup GPT headers and partition arrays via IEEE CRC32, falling back to MBR when GPT is absent, and exposes `BLKGETSIZE64`, `BLKSSZGET`, and `BLKRRPART` ioctls so `fdisk` / `installer` partition changes take effect without rebooting.

---

## 4. Filesystem Drivers

* **`tmpfs` (`fs/tmpfs.c`):** Multi-instance RAM filesystem supporting directories, files, permissions, timestamps, and symlinks; hosts `/` (live ISO unpacked from `initrd.tar.lz4` via kernel `lib/lz4.c` + USTAR `fs/tar.c`), `/tmp`, and `/var/run`.
* **`ext4` (`fs/ext4fs.c` + `fs/third_party/lwext4/`):** Journaled read/write `ext4` driver wired into `mm/pagecache.c`, supporting nested directories, symlinks, permissions/ownership, truncation, clean sync/unmount, and persistent `root=/dev/sda2` / `root=PARTUUID=...` root mounting.
* **`FAT32` (`fs/fat32.c`):** Routed through the LRU page cache with Long File Name (LFN) support, nested subdirectories, `unlink`/`mkdir`/`rmdir`/`rename`, and file truncation.
* **`DevFS` (`fs/devfs.c`):** Exposes `/dev/fb0`, `/dev/input/events` (`/dev/events`), `/dev/keyboard`, `/dev/mouse`, `/dev/null`, `/dev/zero`, `/dev/urandom`, `/dev/tty`, `/dev/tty0..N`, and detected disk/partition block nodes.

---

## 5. Storage Tools (`tsukasa-disktools`)

* **`fdisk`:** Interactive/scriptable MBR and GPT partition table editor with `BLKRRPART` reload.
* **`mkfs.ext4`:** Formats GPT/MBR partitions with `ext4` journals and clean `e2fsck -fn` geometry.
* **`mkfs.ext2`:** Formats ext2 filesystems cleanly.
* **`mkfs.fat32`:** Formats FAT32 partitions (including UEFI EFI System Partitions).
* **`installer`:** Unified BIOS + UEFI GPT/`ext4` OS installer. Creates a 1 MiB BIOS Boot Partition + 64 MiB FAT32 ESP (`/boot`) + `ext4` rootfs (`/`), populates the OS tree, installs `BOOTX64.EFI`, `limine-bios.sys`, and Limine BIOS MBR/post-MBR stages (`bootblob.bin`), and configures `limine.conf` with `root=PARTUUID=<uuid>`.
