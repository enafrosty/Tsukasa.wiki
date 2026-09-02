# Virtual Filesystem & Storage

Tsukasa provides a unified **Virtual File System (VFS)** that abstracts diverse storage media, in-memory filesystems, hardware devices, and kernel introspection pseudo-filesystems behind a standard POSIX-compatible API.

---

## 🏛️ 1. VFS Architecture & Mount Table

The VFS router (`fs/vfs.c`, `fs/vfs.h`) normalizes file paths, resolves mount points, and manages file descriptors.

```
                                  +-------------------+
                                  |     VFS Router    |
                                  +-------------------+
                                            |
         +-----------------+----------------+-----------------+-----------------+
         |                 |                |                 |                 |
         v                 v                v                 v                 v
   +-----------+     +-----------+    +-----------+     +-----------+     +-----------+
   |   FAT12   |     |   MemFS   |    |   FAT32   |     |  Procfs   |     |   Sysfs   |
   | (initrd)  |     |  (/tmp)   |    |  (/disk)  |     |  (/proc)  |     |  (/sys)   |
   +-----------+     +-----------+    +-----------+     +-----------+     +-----------+
         |                 |                |                 |                 |
     Root `/`       Volatile RAM       ATA IDE HDD       Kernel Stats       Device Tree
```

### Mount Points
| Path | Filesystem | Backing Medium | Access Mode | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/` | **FAT12** / BootFS | Ramdisk (`initrd.img`) | Read-Only | System binaries, icons, fonts, wallpapers, config |
| `/tmp` | **MemFS** | Dynamic TLSF Heap | Read/Write | Volatile temporary files, screenshots, shell pipes |
| `/disk` | **FAT32** | ATA IDE Hard Disk | Read/Write | Persistent primary storage partition (when detected) |
| `/proc` | **Procfs** | Dynamic Synthetic | Read-Only | Real-time process and kernel statistics |
| `/sys` | **Sysfs** | Dynamic Synthetic | Read-Only | Hardware bus, CPU, and device driver introspection |
| `/dev` | **DevFS** | Device Nodes | Read/Write | Character/block devices (`/dev/fb0`, `/dev/null`, etc.) |

---

## 📂 2. Per-Process File Descriptors

Each process in Tsukasa contains a table of up to **32 open file descriptors** (`fds[32]`):
- **Standard Streams:** FD `0` (`stdin`), FD `1` (`stdout`), FD `2` (`stderr`).
- **Inheritance:** Child processes inherit parent file descriptors during `spawn`/`exec`.
- **Duplication & Re-direction:** `vfs_dup()` and `vfs_dup2()` enable UNIX-style standard I/O redirection.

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

## ⚙️ 3. Core VFS Operations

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

## 💾 4. Filesystem Drivers

### 1. FAT12 Ramdisk Driver (`fs/fat12.c`)
- Parses standard DOS FAT12 boot sectors, BPB (BIOS Parameter Block), File Allocation Tables, and 32-byte root directory entries.
- Directly mounts the memory-loaded `initrd.img` containing core applications, wallpapers, system icons, and manual pages.

### 2. FAT32 ATA Disk Driver (`fs/fat32.c`, `drv/ata.c`)
- Communicates with IDE controllers via **ATA PIO Mode** (Ports `0x1F0–0x1F7` for Primary, `0x170–0x177` for Secondary).
- Implements the ATA `IDENTIFY` command and LBA28 sector read/write operations.
- Parses Master Boot Record (MBR) partition tables and mounts detected FAT32 partitions at `/disk`.

### 3. MemFS In-Memory Filesystem (`fs/memfs.c`)
- A fast, dynamic RAM-backed filesystem mounted at `/tmp`.
- Files grow dynamically using blocks allocated from the TLSF kernel heap.
- Enables writable scratch storage, shell output redirection, and instant screenshot capturing without touching disk sectors.

### 4. Procfs Introspection (`fs/procfs.c`)
Dynamic synthetic text files providing real-time system state:
- `/proc/version`: Tsukasa kernel version, build timestamp, and compiler info.
- `/proc/status`: Total process count, active scheduling queues, system ticks.
- `/proc/meminfo`: Physical frames (total/free/used), TLSF heap pool and allocation bytes.
- `/proc/mounts`: Active mount table, filesystem drivers, and mount options.
- `/proc/<pid>/status`: State, priority, CPU ticks, parent PID, TTY ID, and open file counts for a specific process.
- `/proc/<pid>/cmdline`: Command line arguments for process `<pid>`.

### 5. DevFS (`/dev`)
Provides standard device endpoints:
- `/dev/fb0`: Framebuffer device node (supporting `FBIOGET_VSCREENINFO`, `FBIOGET_FSCREENINFO`, and `mmap`).
- `/dev/tty`, `/dev/tty0`..`/dev/tty3`: Virtual terminal device nodes.
- `/dev/null`: Discards all writes; returns EOF on reads.
- `/dev/zero`: Provides infinite stream of zero bytes.
- `/dev/random`, `/dev/urandom`: Hardware entropy PRNG streams.
