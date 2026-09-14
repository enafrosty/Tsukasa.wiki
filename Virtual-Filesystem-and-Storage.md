# Virtual Filesystem and Storage

Tsukasa provides a unified **Virtual File System (VFS)** that abstracts diverse storage media, in-memory filesystems, hardware devices, and kernel introspection pseudo-filesystems behind a standard POSIX-compatible API.

---

## 1. VFS Architecture and Mount Table

The VFS router (`fs/vfs.c`, `fs/vfs.h`) normalizes file paths, resolves mount points, and manages file descriptors.

```text
                                  +-------------------+
                                  |     VFS Router    |
                                  +-------------------+
                                            |
         +-----------------+----------------+-----------------+-----------------+
         |                 |                |                 |                 |
         v                 v                v                 v                 v
   +-----------+     +-----------+    +-----------+     +-----------+     +-----------+
   |   FAT12   |     |   MemFS   |    |   FAT32   |     |   DevFS   |     |  Proc/Sys |
   | (initrd)  |     |  (/tmp)   |    |  (/disk)  |     |  (/dev)   |     | Introspect|
   +-----------+     +-----------+    +-----------+     +-----------+     +-----------+
         |                 |                |                 |                 |
     Root `/`       Volatile RAM       ATA IDE HDD       Device Nodes       Kernel Stats
```

### Mount Points
| Path | Filesystem | Backing Medium | Access Mode | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/` | **FAT12** / BootFS | Ramdisk (`initrd.img`) | Read-Only | System binaries, icons, fonts, wallpapers, config |
| `/tmp` | **MemFS** | Dynamic TLSF Heap | Read/Write | Volatile temporary files, Unix sockets (`vanilla.sock`), shell pipes |
| `/disk` | **FAT32** | ATA IDE Hard Disk | Read/Write | Persistent primary storage partition (when detected) |
| `/proc` | **Procfs** | Dynamic Synthetic | Read-Only | Real-time process and kernel statistics |
| `/sys` | **Sysfs** | Dynamic Synthetic | Read-Only | Hardware bus, CPU, and device driver introspection |
| `/dev` | **DevFS** | Device Nodes | Read/Write | Character and block devices (`/dev/fb0`, `/dev/input/event0`, `/dev/null`, etc.) |

---

## 2. Per-Process File Descriptors

Each process in Tsukasa contains an open file descriptor table (`fds`):
* Standard Streams: FD `0` (`stdin`), FD `1` (`stdout`), FD `2` (`stderr`).
* Inheritance: Child processes inherit parent file descriptors during `spawn` or `exec`.
* Redirection: `vfs_dup()` and `vfs_dup2()` enable pipeline and file redirections in the `tsh` shell.

### Open Flags (`vfs_open_flags`)
```c
#define VFS_O_RDONLY   0x0001 // Open for reading only
#define VFS_O_WRONLY   0x0002 // Open for writing only
#define VFS_O_RDWR     0x0003 // Open for reading and writing
#define VFS_O_APPEND   0x0004 // Set file offset to EOF before each write
#define VFS_O_CREAT    0x0008 // Create file if it does not exist
#define VFS_O_TRUNC    0x0010 // Truncate existing file length to 0
#define VFS_O_NONBLOCK 0x0020 // Non-blocking I/O mode
```

---

## 3. Core VFS Operations

```c
// Standard File I/O
int    vfs_open(const char *path);
int    vfs_open_flags(const char *path, int flags);
int    vfs_create(const char *path);
size_t vfs_read(int fd, void *buf, size_t count);
size_t vfs_write(int fd, const void *buf, size_t count);
size_t vfs_seek(int fd, size_t offset, int whence); // SEEK_SET, SEEK_CUR, SEEK_END
size_t vfs_tell(int fd);
size_t vfs_size(int fd);
void   vfs_close(int fd);

// File Descriptor & Pipeline Management
int    vfs_dup(int oldfd);
int    vfs_dup2(int oldfd, int newfd);
int    vfs_pipe(int pipefd[2]);
int    vfs_fcntl(int fd, int cmd, int arg);
int    vfs_ioctl(int fd, unsigned long request, void *arg);
int    vfs_poll(vfs_pollfd_t *fds, size_t nfds, int timeout_ms);

// Memory Mapping
void  *vfs_mmap(void *addr, size_t length, int prot, int flags, int fd, size_t offset);
int    vfs_munmap(void *addr, size_t length);

// Metadata & Navigation
int    vfs_stat(const char *path, vfs_stat_t *out);
int    vfs_fstat(int fd, vfs_stat_t *out);
int    vfs_getcwd(char *buf, size_t size);
int    vfs_chdir(const char *path);
int    vfs_list(const char *dir, char names[][VFS_NAME_MAX], int max);
```

---

## 4. Filesystem Drivers and Endpoints

### 1. FAT12 Ramdisk Driver (`fs/fat12.c`)
Parses standard DOS FAT12 boot sectors, BPB (BIOS Parameter Block), File Allocation Tables, and 32-byte root directory entries. Mounts the memory-loaded `initrd.img` containing core applications, wallpapers, and fonts.

### 2. FAT32 ATA Disk Driver (`fs/fat32.c`, `drv/ata.c`)
Communicates with IDE controllers via ATA PIO Mode and LBA28 sector operations. Parses MBR partitions and mounts detected FAT32 partitions at `/disk`.

### 3. MemFS In-Memory Filesystem (`fs/memfs.c`)
A dynamic RAM-backed filesystem mounted at `/tmp`. Files grow dynamically using blocks allocated from the TLSF heap. Serves as the rendezvous directory for the Vanilla display server socket (`/tmp/vanilla.sock`) and pipe buffers.

### 4. DevFS (`fs/devfs.c`, `/dev`)
Provides access to hardware devices and kernel facilities:
* `/dev/fb0`: Linear framebuffer device supporting `mmap`, `FBIOGET_VSCREENINFO`, and `FBIOGET_FSCREENINFO`.
* `/dev/input/event0`: Linux-compatible input event stream delivering keyboard and mouse events.
* `/dev/ata0`, `/dev/ata0p1`: Raw block devices for ATA drives and partitions.
* `/dev/null`: Discards all writes; returns EOF on reads.
* `/dev/zero`: Provides infinite stream of zero bytes.
* `/dev/urandom`: Hardware pseudo-random number generator stream.

### 5. TAR Archive Extractor (`fs/tar.c`)
Kernel archive extractor capable of parsing ustar headers to extract initial system environments and packages.

---

## 5. Storage and Disk Tooling (`tsukasa-disktools`)

* `fdisk`: Partition table editor capable of creating and modifying MBR and GPT partition tables on raw block devices (`/dev/ata0`).
* `mkfs.fat32`: Userland utility to format disk partitions with FAT32.
* `mkfs.ext2`: Userland utility to format disk partitions with ext2.
* `installer`: System installation utility that writes Limine boot stages and deploys Tsukasa to target hard disks.

