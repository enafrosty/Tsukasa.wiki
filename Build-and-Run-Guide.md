# Build and Run Guide

This guide explains how to install dependencies, build `tsukasa.iso`, run Tsukasa in QEMU (including AHCI/VirtIO/NVMe and UEFI), iterate quickly with the Project Vanilla host emulator, and run the automated test suites.

---

## 1. Prerequisites and Toolchain Setup

### Supported Hosts
* **Linux:** Fedora 38+, Ubuntu 22.04+, Debian 12+, Arch Linux
* **Windows:** Windows 10/11 via WSL2 (Ubuntu/Debian) for building and QEMU, or native Windows QEMU via `run_qemu.ps1`

### Fedora
```bash
chmod +x setup_fedora.sh
./setup_fedora.sh
```
Installs `clang`, `lld`, `llvm`, `nasm`, `lz4`, `xorriso`, `mtools`, `dosfstools`, `e2fsprogs`, `qemu-system-x86`, `qemu-img`, `SDL2-devel`, `gcc`, `make`, `git`, `binutils`, `gdb`, `patch`, and `python3`.

### Debian / Ubuntu / WSL2
```bash
chmod +x setup_wsl.sh
./setup_wsl.sh
```

*(For optional UEFI testing via `--firmware uefi` or `test-installer-e2e.py`, also install `edk2-ovmf` on Fedora or `ovmf` on Debian/Ubuntu.)*

---

## 2. Building Tsukasa

### Primary `x86_64` Limine ISO
```bash
make -j$(nproc) iso-x86_64
```
This single command compiles `tsukasa-libc`, all userland suites (`tsukasa-coreutils`, `tsukasa-disktools`, `tsukasa-ports`, `vanilla`, guest tests), builds host `build/tools/lz4pack`, packs `build/initrd.tar.lz4`, fetches/caches Limine `v8.x-binary` into `.limine/` on first run, compiles `tsukasa_x64.elf`, and packages hybrid BIOS+UEFI `tsukasa.iso`.

### Alternative Toolchains & Sanitizers
```bash
# Build with GCC instead of LLVM/Clang (default is TOOLCHAIN=llvm)
make -j$(nproc) TOOLCHAIN=gcc iso-x86_64

# Kernel with UndefinedBehaviorSanitizer (UBSan)
make -j$(nproc) UBSAN=1 iso-x86_64

# Kernel with COM2 remote GDB stub
make -j$(nproc) GDBSTUB=1 iso-x86_64

# Kernel ELF only (faster iteration when userland has not changed)
make -j$(nproc)
```

*Note:* The top-level `Makefile` tracks header dependencies (`-MMD -MP`) and compiler-flag stamps (`build/.kernel_flags`, `build/.sdk_flags`), rebuilding affected objects automatically if you switch `TOOLCHAIN`, `UBSAN=1`, or `GDBSTUB=1`.

### Building Userland Subsystems Independently
```bash
make libc         # tsukasa-libc (crt0.o, libc.a, libm.a)
make vanilla      # Project Vanilla display server, services, libs, apps
make coreutils    # 27 coreutils + tsh shell
make disktools    # fdisk, mkfs.fat32, mkfs.ext2, mkfs.ext4, installer
make ports        # doomgeneric, Lua 5.4.7, TinyCC
```

---

## 3. Running in QEMU

### Standard Run via Make / Helper Scripts
```bash
make run          # Builds tsukasa.iso if needed, creates 64M disk.img, boots QEMU
./run_qemu.sh     # Linux / macOS / WSL2
.\run_qemu.ps1    # Windows PowerShell
```

### Modern Storage Controllers (Q35 + AHCI / VirtIO-blk / NVMe)
For testing disk installation (`tsukasa-disktools` requires at least `96 MiB`):
```bash
qemu-img create -f raw disk.img 256M

# Q35 + AHCI SATA (/dev/sda)
qemu-system-x86_64 -machine q35 -cdrom tsukasa.iso -boot d \
    -drive if=none,id=d0,file=disk.img,format=raw \
    -device ahci,id=ahci -device ide-hd,drive=d0,bus=ahci.0 \
    -m 256 -smp 2 -vga std -serial stdio \
    -netdev user,id=u1 -device e1000,netdev=u1
```
See `BOOT_QEMU.md` in the repo root for VirtIO-blk, NVMe, and direct disk boot (BIOS SeaBIOS + UEFI OVMF) invocations.

### Wayland / Hyprland & Small-Screen Laptop Tip
Tsukasa boots at `1280x800x32` with a relative PS/2 mouse. On Wayland compositors like Hyprland with fractional scaling or tiled windows, QEMU's GTK backend can clip the window or interfere with relative mouse grab. Use SDL instead:
```bash
SDL_VIDEODRIVER=wayland qemu-system-x86_64 ... -display sdl
```
Use `Ctrl+Alt+G` to capture/release the cursor and `Ctrl+Alt+F` to toggle fullscreen.

---

## 4. Project Vanilla Host Emulator

Iterate rapidly on Vanilla UI widgets, layouts, compositor logic, and apps without booting QEMU:
```bash
cd vanilla
make host-run
```

---

## 5. Automated Testing & Diagnostics

```bash
# Full host + guest unit/regression suite (169 assertions)
make check

# Headless QEMU boot smoke test + kernel selftests
bash scripts/ci/boot-test.sh tsukasa.iso boot.log

# Automated QMP compositor & GUI app screenshot suite
make visual-test

# Cross-controller storage matrix (pc/q35 x ahci/virtio/nvme)
python3 scripts/test/test-storage-matrix.py --iso tsukasa.iso --machine both --mode probe --require-driver

# Full BIOS + UEFI GPT/ext4 installer and reboot persistence E2E
python3 scripts/test/test-installer-e2e.py --iso tsukasa.iso --storage ahci
```

### Expected Serial Milestones
A healthy live ISO boot logs lines similar to:
```text
[boot:x64] Tsukasa x86_64 kernel starting
[boot:x64] hhdm=0xffff800000000000
[boot:x64] PMM free pages: ...
[boot:x64] GDT/IDT ready
[boot:x64] SMP online CPUs=2
[boot:x64] framebuffer 1280x800 bpp=32 ...
[vfs] initrd.tar.lz4: ok (...)
[boot:x64] handoff to /bin/init (PID 1)...
[init] PID 1 active (Tsukasa OS System Init)
[vanilla] Listening for client connections.
```

### Remote GDB Kernel Debugging
```bash
qemu-system-x86_64 -cdrom tsukasa.iso -s -S -no-reboot -serial stdio
# In another terminal:
gdb tsukasa_x64.elf
(gdb) target remote localhost:1234
(gdb) break kernel_main_x64
(gdb) continue
```
