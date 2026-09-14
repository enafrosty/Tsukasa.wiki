# System Call ABI Reference

Tsukasa supports two complementary system call interfaces on x86_64: a flat POSIX-numbered dispatch table (`syscall/syscall_table.c`) designed for standard C runtimes, and a domain-multiplexed interface (`syscall/syscall.c`) for kernel-level subsystem management.

---

## Invocation and Register Calling Convention

On x86_64, system calls are invoked via the CPU instruction:

```nasm
syscall
```

The kernel configures MSR registers (`STAR`, `LSTAR`, `SFMASK`) during CPU bringup to point directly to `arch/x86_64/cpu/syscall_entry.asm`.

### Register Assignment (x86_64 System V Calling Convention)
| Register | Purpose |
| :--- | :--- |
| `RAX` | System Call Number (or Top-Level Domain Number) |
| `RDI` | First Parameter (or Sub-Command ID) |
| `RSI` | Second Parameter |
| `RDX` | Third Parameter |
| `R10` | Fourth Parameter (replaces `RCX`, which is overwritten by `syscall`) |
| `R8` | Fifth Parameter |
| `R9` | Sixth Parameter |
| `RAX` (Output) | Return Value (non-negative on success, negative error code on failure) |

---

## 1. Flat POSIX System Call Table

The flat POSIX table (`syscall/syscall_table.c`) maps Linux-compatible x86_64 system call numbers directly to kernel handlers, allowing standard code structures in `tsukasa-libc`:

| Syscall Number | Syscall Name | Parameter Signature | Description |
| :--- | :--- | :--- | :--- |
| `0` | `sys_read` | `(int fd, void *buf, size_t count)` | Reads data from file descriptor |
| `1` | `sys_write` | `(int fd, const void *buf, size_t count)` | Writes data to file descriptor |
| `2` | `sys_open` | `(const char *path, int flags, int mode)` | Opens or creates a file |
| `3` | `sys_close` | `(int fd)` | Closes an open file descriptor |
| `4` | `sys_stat` | `(const char *path, struct stat *buf)` | Retrieves file metadata by path |
| `5` | `sys_fstat` | `(int fd, struct stat *buf)` | Retrieves file metadata by descriptor |
| `7` | `sys_poll` | `(struct pollfd *fds, nfds_t nfds, int timeout)` | Polls multiple descriptors for events |
| `8` | `sys_lseek` | `(int fd, off_t offset, int whence)` | Repositions file offset |
| `9` | `sys_mmap` | `(void *addr, size_t len, int prot, int flags, int fd, off_t off)` | Maps virtual memory |
| `11` | `sys_munmap` | `(void *addr, size_t len)` | Unmaps virtual memory |
| `16` | `sys_ioctl` | `(int fd, unsigned long req, void *arg)` | Device-specific I/O control |
| `22` | `sys_pipe` | `(int pipefd[2])` | Creates unidirectional pipe |
| `24` | `sys_yield` | `(void)` | Yields remaining timeslice |
| `32` | `sys_dup` | `(int oldfd)` | Duplicates file descriptor |
| `33` | `sys_dup2` | `(int oldfd, int newfd)` | Duplicates descriptor to target number |
| `41` | `sys_socket` | `(int domain, int type, int protocol)` | Allocates network or Unix socket |
| `42` | `sys_connect` | `(int fd, const struct sockaddr *addr, socklen_t len)` | Initiates connection |
| `43` | `sys_accept` | `(int fd, struct sockaddr *addr, socklen_t *len)` | Accepts incoming connection |
| `44` | `sys_sendto` | `(int fd, const void *buf, size_t len, int flags, ...)` | Sends socket datagram or stream |
| `45` | `sys_recvfrom`| `(int fd, void *buf, size_t len, int flags, ...)` | Receives socket data |
| `49` | `sys_bind` | `(int fd, const struct sockaddr *addr, socklen_t len)` | Binds socket to address |
| `50` | `sys_listen` | `(int fd, int backlog)` | Sets socket into listening state |
| `60` | `sys_exit` | `(int status)` | Terminates calling process |
| `61` | `sys_wait4` | `(pid_t pid, int *status, int options, void *rusage)` | Waits for child process |
| `62` | `sys_kill` | `(pid_t pid, int sig)` | Sends signal to process |
| `79` | `sys_getcwd` | `(char *buf, size_t size)` | Retrieves current working directory |
| `80` | `sys_chdir` | `(const char *path)` | Changes current working directory |
| `83` | `sys_mkdir` | `(const char *path, mode_t mode)` | Creates directory |
| `87` | `sys_unlink`| `(const char *path)` | Removes file link |
| `202` | `sys_futex` | `(uint32_t *uaddr, int op, uint32_t val, ...)` | Fast user-space synchronization primitive |

---

## 2. Multiplexed Domain Dispatcher

The kernel retains multiplexed gateways (`SYS_FS`, `SYS_SYSTEM`, `SYS_SHM_*`) used by internal subsystem drivers:

### Top-Level Domains
* `0`: `SYS_YIELD`
* `1`: `SYS_EXIT`
* `2`: `SYS_SHM_CREATE`
* `3`: `SYS_SHM_ATTACH`
* `4`: `SYS_SHM_DETACH`
* `5`: `SYS_SHM_DESTROY`
* `6`: `SYS_GUI` (Legacy in-kernel GUI operations)
* `7`: `SYS_FS` (Multiplexed VFS operations)
* `8`: `SYS_SYSTEM` (Process control, networking, time, themes)

---

## Error Handling

System call handlers return integers using negative error codes corresponding to standard POSIX errno values (`include/errno.h`):
* `-EPERM` (`-1`): Operation not permitted
* `-ENOENT` (`-2`): No such file or directory
* `-ESRCH` (`-3`): No such process
* `-EINTR` (`-4`): Interrupted system call
* `-EIO` (`-5`): Input/output error
* `-EBADF` (`-9`): Bad file descriptor
* `-EAGAIN` (`-11`): Resource temporarily unavailable
* `-ENOMEM` (`-12`): Out of memory
* `-EFAULT` (`-14`): Bad memory address pointer
* `-EINVAL` (`-22`): Invalid argument
* `-ENOSYS` (`-38`): Function not implemented

