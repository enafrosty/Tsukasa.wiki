# Userland Runtime, Utilities, and Software Ecosystem

Tsukasa builds a self-contained userspace on top of `tsukasa-libc`, packaged inside `initrd.tar.lz4` (and installed onto persistent `ext4` disks by `/bin/installer`). Binaries live in `/bin/` with both lowercase POSIX names and uppercase 8.3 aliases where helpful.

---

## 1. Standalone C Standard Library (`tsukasa-libc`)

Located in `tsukasa-libc/`, compiling to `crt/crt0.o`, `lib/libc.a`, `lib/libm.a`, and linker script `tsukasa_app.ld`:
* **Headers Implemented:** `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<math.h>`, `<ctype.h>`, `<errno.h>`, `<stdint.h>`, `<stdbool.h>`, `<unistd.h>`, `<fcntl.h>`, `<dirent.h>`, `<time.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/socket.h>`, `<sys/mman.h>`, `<sys/wait.h>`, `<sys/mount.h>`, `<sys/file.h>`, `<sys/syscall.h>`.
* **Recent Hardening:**
  * Accurate IEEE 754 `libm.a` implementations (`frexp`, `ldexp`, trig, `pow`, `sqrt`, `log`, `exp`) with non-recursive bit manipulation.
  * Full floating-point `%f`, `%e`, and `%g` formatting in `printf`/`snprintf`.
  * Standard `exit()` sequence flushing open `FILE *` stdio buffers and invoking registered `atexit()` handlers.
  * O(N log N) `qsort()`.
* **Startup (`crt0.o`):** Validates stack alignment, sets up `argc`, `argv`, `envp`, calls `main()`, and exits cleanly via `exit()`.
* **Guest Verification Binaries:** `test_crt0.elf`, `test_syscalls.elf`, `test_libc.elf`, `test_math.elf`, `test_stdio.elf` run headlessly inside QEMU under `make check`.

---

## 2. Tsukasa Coreutils (`tsukasa-coreutils`)

27 standalone POSIX utilities in `tsukasa-coreutils/src/` compiled against `tsukasa-libc`:
* **Files & Directories:** `ls`, `cat`, `head`, `tail`, `wc`, `cp`, `mv`, `rm`, `mkdir`, `touch`.
* **Text Processing:** `grep`, `cut`, `sort`, `uniq`.
* **System & Process Control:** `ps`, `kill`, `free`, `date`, `uname`, `sysfetch`, `poweroff` (syncs VFS + ACPI `_S5_`), `reboot` (syncs VFS + hardware reset).
* **Networking:** `net`, `ping`, `fetch`, `telnet`.
* **Interactive Shell (`tsh`):** Command history, `cd`/`pwd`/`help`/`history`/`exit`, pipelines (`|`), and I/O redirection (`>`, `>>`, `<`).

---

## 3. Storage & Installer Utilities (`tsukasa-disktools`)

Located in `tsukasa-disktools/`:
* **`fdisk`:** Inspects, creates, and edits GPT and MBR partition tables on `/dev/sda`, `/dev/vda`, `/dev/nvme0n1`, or `/dev/hda`, issuing `BLKRRPART` kernel rescans.
* **`mkfs.ext4`:** Formats partitions as journaled `ext4`.
* **`mkfs.ext2`:** Formats `ext2` partitions with standard superblock/block-group layout.
* **`mkfs.fat32`:** Formats FAT32 partitions (including UEFI ESP partitions).
* **`installer` (`/bin/installer`, `/bin/install`):** Unified BIOS+UEFI GPT/`ext4` installer that partitions a target disk (`1 MiB` BIOS Boot + `64 MiB` FAT32 ESP + `ext4` root), writes Limine BIOS MBR/`limine-bios.sys` + UEFI `BOOTX64.EFI`, copies OS files and assets, and generates `limine.conf` pointing to `root=PARTUUID=<uuid>`.

---

## 4. Third-Party Software Ports (`tsukasa-ports`)

* **Doom (`ports/doom/`, `/bin/doom`):** `doomgeneric` port using `/dev/fb0` and `/dev/input/events`, loading `/usr/share/doom/doom1.wad`.
* **Lua 5.4.7 (`ports/lua/`, `/bin/lua`, `/bin/luac`):** Interactive Lua interpreter and bytecode compiler.
* **Tiny C Compiler (`ports/tcc/`, `/bin/tcc`):** Self-hosting x86_64 C compiler infrastructure with `/usr/include` and `/usr/lib` staged in the root image.

---

## 5. Planned Runtime & Ecosystem Evolution
See the [Development Roadmap](Roadmap): a hosted `x86_64-tsukasa` C/C++ cross-toolchain, dynamic linker (`/usr/lib/ld.so`) + shared `libc.so`, expanded POSIX `tsh` scripting, iterative/regex `tsukasa-coreutils`, and a signed `tpkg` package manager.
