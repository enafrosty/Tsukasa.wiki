# Userland Runtime, Utilities, and Software Ecosystem

Tsukasa provides a freestanding userspace environment that includes a standard C library implementation (`tsukasa-libc`), an application runtime linker script and CRT startup, a suite of standalone POSIX command-line utilities (`tsukasa-coreutils`), storage management tools (`tsukasa-disktools`), and an ecosystem of ported third-party software (`tsukasa-ports`).

---

## 1. Standalone C Standard Library (`tsukasa-libc`)

The standard C library in Tsukasa is located in `tsukasa-libc/` and compiles into static archives (`libc.a` and `libm.a`):

### Formatted I/O and Streams (`<stdio.h>`)
* `printf(const char *fmt, ...)`, `snprintf()`, `sprintf()`, `vsnprintf()`
* `sscanf(const char *str, const char *fmt, ...)`
* `puts(const char *s)`, `putchar(int c)`, `getchar(void)`
* `fopen(const char *path, const char *mode)`, `fread()`, `fwrite()`, `fclose()`, `fseek()`, `ftell()`

### Memory Allocation and Process Utilities (`<stdlib.h>`)
* Dynamic heap allocator: `malloc(size_t size)`, `free(void *ptr)`, `calloc()`, `realloc()`
* Number parsing: `strtol()`, `strtod()`, `atoi()`
* System control: `exit(int status)`, `abort()`, `abs()`, `rand()`

### String Operations (`<string.h>`)
* `strlen()`, `strcpy()`, `strncpy()`, `strcat()`, `strncat()`, `strcmp()`, `strncmp()`
* `strchr()`, `strrchr()`, `strstr()`, `strdup()`, `strtok()`
* `memcpy()`, `memset()`, `memmove()`, `memcmp()`

### Floating-Point Math (`<math.h>`, `libm.a`)
* Full freestanding IEEE 754 math implementations: `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`, `atan2()`
* `sqrt()`, `pow()`, `exp()`, `log()`, `floor()`, `ceil()`, `fabs()`

### System Calls and POSIX Bindings
* `<unistd.h>`: `read()`, `write()`, `close()`, `lseek()`, `dup()`, `dup2()`, `pipe()`, `sleep()`, `usleep()`, `getcwd()`, `chdir()`
* `<fcntl.h>`: `open()`, `creat()`, `fcntl()`
* `<sys/socket.h>`: `socket()`, `bind()`, `connect()`, `listen()`, `accept()`, `send()`, `recv()`, `poll()`
* `<sys/mman.h>`: `mmap()`, `munmap()`
* `<sys/wait.h>`: `wait()`, `waitpid()`

### Application Runtime Startup (`crt0.o`)
User applications link against `tsukasa-libc/crt/crt0.o`. The startup routine sets up the stack frame, extracts `argc`, `argv`, and `envp` passed by the kernel exec routine, calls `main()`, and invokes `exit()` with the returned status code.

---

## 2. Tsukasa Coreutils (`tsukasa-coreutils`)

Tsukasa provides a suite of standalone POSIX command-line utilities located in `tsukasa-coreutils/src/`:

### File Inspection and Manipulation
* `ls`: Lists directory contents with permissions, size, and type indicators.
* `cat`: Concatenates files and streams them to standard output.
* `head`: Displays the first N lines of a file.
* `tail`: Displays the last N lines of a file.
* `wc`: Counts lines, words, and byte counts.
* `cp`: Copies files and directories across filesystems.
* `mv`: Moves or renames files.
* `rm`: Unlinks files.
* `mkdir`: Creates new directories.
* `touch`: Updates file timestamps or creates empty files.

### Text Processing
* `grep`: Searches regular text patterns across files or piped streams.
* `cut`: Extracts selected fields or byte columns from text lines.
* `sort`: Sorts lines of text alphabetically or numerically.
* `uniq`: Filters out repeated adjacent lines.

### System and Process Management
* `ps`: Displays the current process table with PID, parent PID, state, and priority.
* `kill`: Sends signals (`SIGTERM`, `SIGKILL`, `SIGINT`) to target processes.
* `free`: Reports physical memory, used frames, and heap allocation metrics.
* `date`: Prints current UTC date and time from the RTC clock.
* `uname`: Prints kernel version, architecture, and system identity.
* `sysfetch`: Displays system hardware specifications, memory statistics, and an ASCII logo.
* `poweroff`: Shuts down the machine via ACPI.
* `reboot`: Restarts the system via the keyboard controller or ACPI reset.

### Tsukasa Interactive Shell (`tsh`)
The system shell provides:
* Interactive command line prompt with editable line history.
* Command execution with argument parsing.
* Pipe redirection (`cmd1 | cmd2`).
* File input and output redirection (`cmd > file`, `cmd < file`, `cmd >> file`).
* Built-in commands: `cd`, `pwd`, `help`, `history`, `exit`.

---

## 3. Storage and Disk Management (`tsukasa-disktools`)

Storage partition and filesystem management tools are located in `tsukasa-disktools/`:
* `fdisk`: Inspects, creates, and modifies MBR and GPT partition tables on raw block devices (`/dev/ata0`).
* `mkfs.fat32`: Formats target disk partitions with the FAT32 filesystem.
* `mkfs.ext2`: Formats target disk partitions with the Second Extended Filesystem (ext2).
* `installer`: Automated system installation tool that partitions a raw target disk, creates boot records, installs Limine stages, and copies kernel and root files.

---

## 4. Ported Software (`tsukasa-ports`)

Tsukasa includes ports of real-world software packages built against `tsukasa-libc`:

### Doom (`ports/doom/`)
Native port of Doom using `doomgeneric`. The port renders to Tsukasa's framebuffer via memory-mapped video devices and samples keyboard events through the POSIX input layer. Game assets are loaded from `doom1.wad`.

### Lua 5.4.7 (`ports/lua/`)
The standard Lua scripting language runtime and compiler (`lua` and `luac`) compiled for Tsukasa. Provides a standalone interactive Lua REPL and full scripting capabilities.

### Tiny C Compiler (`ports/tcc/`)
Infrastructure for compiling C programs directly on Tsukasa using TCC.

