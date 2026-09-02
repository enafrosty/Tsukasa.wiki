# Syscall ABI Reference

Tsukasa provides a multiplexed system call Application Binary Interface (ABI) designed for high extensibility, minimal syscall vector pollution, and clean domain segregation.

---

## 🚪 Invocation & Register Calling Convention

On x86_64, system calls are invoked via the high-speed CPU instruction:

```nasm
syscall
```

The kernel configures MSR registers (`STAR`, `LSTAR`, `SFMASK`) during CPU bringup to point directly to `syscall_entry.s`.

### Register Assignment (`x86_64`)
| Register | Purpose |
| :--- | :--- |
| `RAX` | **Top-Level Syscall Number** (`SYS_GUI`, `SYS_FS`, `SYS_SYSTEM`, etc.) |
| `RDI` | **Sub-Command ID** (Command Code within the domain) |
| `RSI` | **Argument 1** (Pointer, integer, or structure reference) |
| `RDX` | **Argument 2** |
| `R10` | **Argument 3** (Replaces `RCX`, which is clobbered by `syscall`) |
| `R8`  | **Argument 4** |
| `R9`  | **Argument 5** |
| `RAX` (Output) | **Return Value** ($\ge 0$ on success, negative error code on failure) |

---

## 🏛️ Top-Level Syscall Domains

| Syscall ID | Macro Name | Description |
| :--- | :--- | :--- |
| `0` | `SYS_YIELD` | Voluntarily relinquish CPU timeslice |
| `1` | `SYS_EXIT` | Terminate calling process with exit code |
| `2` | `SYS_SHM_CREATE` | Allocate new Shared Memory segment |
| `3` | `SYS_SHM_ATTACH` | Map Shared Memory segment into address space |
| `4` | `SYS_SHM_DETACH` | Unmap Shared Memory segment from address space |
| `5` | `SYS_SHM_DESTROY` | Release Shared Memory segment |
| `6` | `SYS_GUI` | Multiplexed Graphical User Interface operations |
| `7` | `SYS_FS` | Multiplexed Virtual File System operations |
| `8` | `SYS_SYSTEM` | Multiplexed Process, TTY, Network, and System operations |

---

## 🎨 1. GUI Subsystem Commands (`SYS_GUI = 6`)

| Sub-Command ID | Macro Name | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `0` | `GUI_CMD_NOP` | — | Null operation |
| `1` | `GUI_CMD_WINDOW_CREATE` | `(title, x, y, w, h, flags)` | Creates a new managed window and returns window handle |
| `2` | `GUI_CMD_DRAW_RECT` | `(handle, x, y, w, h, color)` | Draws filled rectangle within window coordinates |
| `3` | `GUI_CMD_DRAW_STRING` | `(handle, x, y, str, fg, bg)` | Draws text using system 8x8 font |
| `4` | `GUI_CMD_MARK_DIRTY` | `(handle, x, y, w, h)` | Schedules a window region for compositor refresh |
| `5` | `GUI_CMD_GET_EVENT` | `(handle, &event_out)` | Retrieves next pending user input event |
| `6` | `GUI_CMD_DRAW_ROUNDED_RECT_FILLED` | `(handle, x, y, w, h, radius, color)` | Draws filled rounded rectangle with anti-aliasing |
| `7` | `GUI_CMD_DRAW_IMAGE` | `(handle, x, y, &img_desc)` | Blits raw image buffer |
| `8` | `GUI_CMD_GET_STRING_WIDTH` | `(str)` | Returns rendered pixel width of string |
| `9` | `GUI_CMD_GET_FONT_HEIGHT` | — | Returns default font height in pixels |
| `10` | `GUI_CMD_DRAW_STRING_BITMAP` | `(handle, x, y, str, fg, bg)` | Draws bitmap text |
| `11` | `GUI_CMD_DRAW_STRING_SCALED` | `(handle, x, y, str, scale, fg, bg)` | Draws scaled typography |
| `14` | `GUI_CMD_WINDOW_SET_RESIZABLE` | `(handle, resizable_flag)` | Enables or disables window resize border |
| `15` | `GUI_CMD_WINDOW_SET_TITLE` | `(handle, title)` | Updates window title text |
| `17` | `GUI_CMD_WINDOW_DESTROY` | `(handle)` | Closes and destroys window |
| `50` | `GUI_CMD_GET_SCREEN_SIZE` | `(&width_out, &height_out)` | Returns physical framebuffer dimensions |

---

## 📂 2. Virtual Filesystem Commands (`SYS_FS = 7`)

| Sub-Command ID | Macro Name | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `1` | `FS_CMD_OPEN` | `(path, flags)` | Opens file with specified access flags |
| `2` | `FS_CMD_READ` | `(fd, buf, count)` | Reads data from file descriptor |
| `3` | `FS_CMD_WRITE` | `(fd, buf, count)` | Writes data to file descriptor |
| `4` | `FS_CMD_CLOSE` | `(fd)` | Closes file descriptor |
| `5` | `FS_CMD_SEEK` | `(fd, offset, whence)` | Repositions read/write file offset |
| `6` | `FS_CMD_SIZE` | `(fd)` | Returns total file length in bytes |
| `7` | `FS_CMD_CREATE` | `(path)` | Creates a new empty file |
| `8` | `FS_CMD_LIST` | `(dir_path, names_out, max)` | Lists directory contents |
| `9` | `FS_CMD_TELL` | `(fd)` | Returns current file read/write position |
| `10` | `FS_CMD_STAT` | `(path, &stat_out)` | Retrieves metadata for path |
| `11` | `FS_CMD_FSTAT` | `(fd, &stat_out)` | Retrieves metadata for open descriptor |
| `12` | `FS_CMD_DUP` | `(oldfd)` | Duplicates file descriptor |
| `13` | `FS_CMD_DUP2` | `(oldfd, newfd)` | Duplicates file descriptor to specific target |
| `14` | `FS_CMD_PIPE` | `(pipefds[2])` | Creates unidirectional data pipe |
| `15` | `FS_CMD_FCNTL` | `(fd, cmd, arg)` | Manipulates file descriptor flags |
| `16` | `FS_CMD_GETCWD` | `(buf, size)` | Retrieves current working directory |
| `17` | `FS_CMD_CHDIR` | `(path)` | Changes process current working directory |
| `18` | `FS_CMD_IOCTL` | `(fd, request, arg)` | Device-specific control operations |
| `19` | `FS_CMD_MMAP` | `(&mmap_req)` | Maps file or anonymous memory |
| `20` | `FS_CMD_MUNMAP` | `(addr, length)` | Unmaps memory range |
| `21` | `FS_CMD_POLL` | `(fds, nfds, timeout_ms)` | Polls multiple descriptors for I/O readiness |

---

## ⚙️ 3. System & Process Commands (`SYS_SYSTEM = 8`)

| Sub-Command ID | Macro Name | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `1` | `SYSTEM_CMD_YIELD` | — | Yields CPU timeslice |
| `2` | `SYSTEM_CMD_SPAWN` | `(path, args)` | Spawns a process |
| `3` | `SYSTEM_CMD_EXEC` | `(path, args)` | Replaces current process with executable |
| `4` | `SYSTEM_CMD_WAITPID` | `(pid, &status_out, options)` | Waits for child process state change |
| `5` | `SYSTEM_CMD_KILL` | `(pid, sig)` | Sends signal to process |
| `6` | `SYSTEM_CMD_SIGACTION` | `(sig, &act, &oldact)` | Registers signal disposition |
| `7` | `SYSTEM_CMD_SIGPROCMASK`| `(how, set, &old_set)` | Modifies blocked signal mask |
| `8` | `SYSTEM_CMD_SIGPENDING` | `(&pending_out)` | Inspects pending signals |
| `9` | `SYSTEM_CMD_TTY_CREATE` | `()` | Creates a new virtual terminal |
| `10`| `SYSTEM_CMD_TTY_SET_FG` | `(tty_id, pid)` | Sets foreground process group for TTY |
| `17`| `SYSTEM_CMD_MEM_STATS` | `(&mem_stats_out)` | Retrieves system PMM and heap statistics |
| `19`| `SYSTEM_CMD_NET_INIT` | — | Triggers network stack initialization |
| `24`| `SYSTEM_CMD_NET_DHCP` | — | Initiates DHCP IP lease discovery |
| `25`| `SYSTEM_CMD_NET_DNS_LOOKUP` | `(hostname, &ip_out)` | Resolves DNS hostname |
| `26`| `SYSTEM_CMD_NET_PING` | `(ip, timeout, &rtt_out)` | Sends ICMP Echo Request |
| `27`| `SYSTEM_CMD_NET_TCP_CONNECT`| `(ip, port, &sock_out)` | Establishes TCP connection |
| `38`| `SYSTEM_CMD_SPAWN_EX` | `(&spawn_req)` | Spawns process with full I/O configuration |
| `39`| `SYSTEM_CMD_TIME_GET` | `(&time_out)` | Retrieves current RTC UTC timestamp |
| `100`| `SYSTEM_CMD_THEME_SET_ACCENT` | `(color)` | Updates desktop theme accent color |
| `102`| `SYSTEM_CMD_THEME_SET_WALLPAPER` | `(path)` | Sets desktop wallpaper BMP |
