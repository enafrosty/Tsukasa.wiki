# System Call ABI Reference

Tsukasa provides an `x86_64` flat POSIX-numbered system call table (`syscall/syscall_table.c`, mirrored in `tsukasa-libc/include/sys/syscall.h`) alongside legacy domain multiplexers (`syscall/syscall.c`).

---

## Invocation and Register Convention

Userland invokes syscalls via the `SYSCALL` instruction (with MSRs `STAR`, `LSTAR`, `SFMASK` targeting `arch/x86_64/cpu/syscall_entry.asm`):

| Register | Purpose |
| :--- | :--- |
| `RAX` | Syscall number (input) / Return value (output: `>= 0` success, `-errno` error) |
| `RDI` | Argument 1 |
| `RSI` | Argument 2 |
| `RDX` | Argument 3 |
| `R10` | Argument 4 (replaces `RCX`, clobbered by `SYSCALL`) |
| `R8` | Argument 5 |
| `R9` | Argument 6 |

### Kernel Boundary Discipline
* **Pointer Validation:** Every Ring-3 buffer or string pointer is validated with `vmm_validate_user_ptr()` (including safe handling of `len == 0` checks) before dereference; invalid pointers immediately return `-EFAULT`.
* **Interruptible Syscalls:** After `swapgs` and per-CPU `%gs` scratch preservation, syscall dispatch runs with `IF=1` (`sti`) so blocking I/O, sleep, and wait paths remain preemptible without losing PIT or storage interrupts.

---

## 1. Flat POSIX Syscall Table (`syscall/syscall_table.c`)

### File & I/O Operations
| Number | Name | Description |
| :--- | :--- | :--- |
| `0` | `sys_read` | Read from file descriptor |
| `1` | `sys_write` | Write to file descriptor |
| `2` | `sys_open` | Open or create file (`O_CREAT`, `O_TRUNC`, `O_APPEND`, `O_NOFOLLOW`, `O_DIRECTORY`, ...) |
| `3` | `sys_close` | Close file descriptor |
| `4` / `5` / `6` | `sys_stat` / `sys_fstat` / `sys_lstat` | Retrieve metadata (by path, FD, or without following final symlink) |
| `7` | `sys_poll` | Poll file descriptors for readiness |
| `8` | `sys_lseek` | Reposition file offset |
| `16` | `sys_ioctl` | Device I/O control (`FBIOGET_*`, `BLKGETSIZE64`, `BLKSSZGET`, `BLKRRPART`, ...) |
| `21` | `sys_access` | Check file accessibility (`F_OK`/`R_OK`/`W_OK`/`X_OK`) |
| `22` | `sys_pipe` | Create unidirectional pipe |
| `23` | `sys_select` | Synchronous I/O multiplexing |
| `32` / `33` | `sys_dup` / `sys_dup2` | Duplicate file descriptors |
| `72` | `sys_fcntl` | File descriptor flags & duplication controls |
| `73` | `sys_flock` | Per-inode advisory file locking (`LOCK_SH`, `LOCK_EX`, `LOCK_UN`, `LOCK_NB`) |
| `74` / `162` | `sys_fsync` / `sys_sync` | Flush dirty page cache & filesystem metadata to block storage |
| `76` / `77` | `sys_truncate` / `sys_ftruncate` | Truncate or extend file length |
| `79` / `80` | `sys_getcwd` / `sys_chdir` | Get or change working directory |
| `82` | `sys_rename` | Rename or move file/directory |
| `83` / `84` | `sys_mkdir` / `sys_rmdir` | Create or remove directory |
| `87` | `sys_unlink` | Remove file or symlink |
| `88` / `89` | `sys_symlink` / `sys_readlink` | Create or read symbolic link target |
| `90` / `91` | `sys_chmod` / `sys_fchmod` | Update file mode bits |
| `92` / `93` | `sys_chown` / `sys_fchown` | Update owner UID/GID |
| `95` | `sys_umask` | Set/query process creation mask |
| `165` / `166` | `sys_mount` / `sys_umount2` | Mount or unmount filesystems |
| `217` | `sys_getdents64` | Read structured directory entries |
| `232` / `233` / `291` | `sys_epoll_wait` / `sys_epoll_ctl` / `sys_epoll_create1` | Epoll readiness endpoints |

### Memory, Process, Time & Sync
| Number | Name | Description |
| :--- | :--- | :--- |
| `9` / `11` | `sys_mmap` / `sys_munmap` | Map (anonymous or `/dev/fb0` WC) / unmap pages |
| `13` / `14` / `127` | `sys_rt_sigaction` / `sys_rt_sigprocmask` / `sys_rt_sigpending` | Signal handlers, masks, pending set |
| `24` | `sys_sched_yield` | Voluntary yield (`int 0x40` vector) |
| `29` / `30` / `31` / `67` | `sys_shm_create` / `attach` / `destroy` / `detach` | Shared memory regions (also aliased at `310..313`) |
| `35` | `sys_nanosleep` | High-resolution blocking sleep |
| `39` / `110` | `sys_getpid` / `sys_getppid` | Current and parent process IDs |
| `60` / `61` / `62` | `sys_exit` / `sys_wait4` / `sys_kill` | Process exit, child wait/reap, signal delivery |
| `169` | `sys_reboot` | ACPI poweroff or system reboot (syncs VFS first) |
| `201` / `320` | `sys_time` / `sys_ticks` | Wall-clock time and monotonic system ticks |
| `202` | `sys_futex` | Fast userspace mutex (`FUTEX_WAIT`, `FUTEX_WAKE`) |

### Sockets, Networking & Tsukasa Helpers
| Number | Name | Description |
| :--- | :--- | :--- |
| `41`..`45`, `49`, `50` | `sys_socket`, `connect`, `accept`, `sendto`, `recvfrom`, `bind`, `listen` | Unix domain socket (`TSK_AF_UNIX`) endpoints |
| `300`..`303` | `sys_list`, `fsize`, `ftell`, `exists` | Direct filesystem query helpers |
| `317` / `318` | `sys_spawn` / `sys_spawn_ex` | ELF64 process spawn with FD/TTY inheritance & argv string |
| `330` | `sys_netcall` | lwIP TCP/UDP/DNS/ICMP/DHCP userspace bridge |

*Note:* Slots `57` (`SYS_fork`) and `59` (`SYS_execve`) are reserved in `tsukasa-libc/include/sys/syscall.h` for the upcoming COW `fork`/`execve` implementation.

---

## 2. Domain Dispatchers & Errno

`syscall/syscall.c` retains compatibility multiplexers (`SYS_YIELD`, `SYS_EXIT`, `SYS_SHM_*`, `SYS_FS`, `SYS_SYSTEM`). Legacy kernel-side `SYS_GUI` rendering has been retired in favor of **Project Vanilla**. Errors return negative constants from `include/errno.h` (`-EPERM`, `-ENOENT`, `-ESRCH`, `-EINTR`, `-EIO`, `-EBADF`, `-EAGAIN`, `-ENOMEM`, `-EFAULT`, `-ELOOP`, `-EINVAL`, `-ENOSYS`).
