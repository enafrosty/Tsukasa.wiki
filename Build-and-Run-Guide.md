# Build and Run Guide

This guide provides instructions for installing prerequisites, building Tsukasa from source, creating bootable ISO images, and running the operating system inside the QEMU emulator or via the desktop host emulator.

---

## 1. Prerequisites and Toolchain Setup

Tsukasa builds in freestanding C and assembly using standard LLVM and GNU tools.

### Supported Build Environments
* Linux: Ubuntu 22.04+, Debian 12+, Fedora 38+, Arch Linux
* Windows: Windows 10 or 11 via WSL2 (Windows Subsystem for Linux) or native MSYS2 UCRT64

### Required Packages (Debian / Ubuntu / WSL)
```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    clang \
    lld \
    llvm \
    nasm \
    xorriso \
    dosfstools \
    mtools \
    git \
    qemu-system-x86 \
    libsdl2-dev
```

### Automated WSL Setup Helper
Tsukasa includes an automated environment setup script:
```bash
chmod +x setup_wsl.sh
./setup_wsl.sh
```

---

## 2. Building Tsukasa

Always run `make clean` before switching target architectures to avoid mixing 32-bit and 64-bit object files.

### 64-Bit Target (`ARCH=x86_64` : Primary)
```bash
# 1. Clean previous build artifacts
make clean

# 2. Build the standard library, user utilities, desktop server, and initrd
make initrd

# 3. Compile kernel and generate Limine bootable ISO
make ARCH=x86_64 iso
```
Output Artifact: `tsukasa.iso` (containing `tsukasa_x64.elf`, `limine.conf`, and `initrd.img`).

---

### Building Subsystems Independently
During iterative development, you can rebuild specific userland components without recompiling the entire kernel:

```bash
# Rebuild the standard C library
make -C tsukasa-libc all

# Rebuild the coreutils suite and tsh shell
make -C tsukasa-coreutils all

# Rebuild Project Vanilla display server and applications
make -C vanilla all

# Rebuild disk partitioning and filesystem tools
make -C tsukasa-disktools all

# Rebuild ported software (Doom, Lua, TCC)
make -C tsukasa-ports all
```

---

## 3. Running in QEMU

### Running via Make
```bash
make run
```
This builds the ISO if out of date and launches QEMU with serial diagnostics and networking enabled.

### Manual Command Line
```bash
qemu-system-x86_64 \
    -cdrom tsukasa.iso \
    -hda disk.img \
    -boot d \
    -m 256 \
    -smp 2 \
    -vga std \
    -serial stdio \
    -netdev user,id=u1 \
    -device e1000,netdev=u1
```

### Script Execution
* On Linux or WSL: `./run_qemu.sh`
* On Windows PowerShell: `.\run_qemu.ps1`

### Recommended QEMU Flags Explained
* `-cdrom tsukasa.iso`: Attaches the bootable Tsukasa ISO image.
* `-hda disk.img`: Attaches an emulated ATA IDE hard disk (used to test `/disk` mounting, partitioning with `fdisk`, and formatting with `mkfs.fat32` or `mkfs.ext2`).
* `-m 256`: Allocates 256 MiB of physical RAM.
* `-smp 2`: Configures 2 virtual CPU cores to verify multi-processor discovery.
* `-vga std`: Enables standard Bochs/VESA compatible linear framebuffer graphics.
* `-serial stdio`: Redirects COM1 serial port (`0x3F8`) to your terminal for real-time kernel diagnostic logs.
* `-netdev user,id=u1 -device e1000,netdev=u1`: Attaches an Intel 82540EM Gigabit NIC with user-mode NAT networking.

---

## 4. Project Vanilla Desktop Host Emulator

Project Vanilla provides a host-side emulator that compiles natively with SDL2. This allows rapid UI iteration and debugging of the window manager, compositor, fonts, and applications directly on Linux or Windows without booting QEMU.

```bash
cd vanilla
make host-run
```

---

## 5. Debugging and Diagnostics

### Real-Time Serial Diagnostics
Tsukasa writes all initialization events, memory stats, process transitions, and errors to COM1. Monitor your terminal output for:
```text
[boot:x64] Tsukasa x86_64 kernel starting
[boot:x64] hhdm=0xffff800000000000
[boot:x64] PMM free pages: 61440 / 65536
[heap] TLSF pool ready
[boot:x64] GDT/IDT ready
[boot:x64] framebuffer 1024x768 bpp=32
[vfs] mount / as fat12 (initrd) ok
[boot:x64] userspace app registry ready
[boot:x64] interrupts enabled, preemptive scheduler active
```

### Remote GDB Kernel Debugging
To inspect kernel structures or step through assembly instructions with GDB:
```bash
# 1. Launch QEMU frozen at startup waiting for GDB on port 1234
qemu-system-x86_64 -cdrom tsukasa.iso -s -S -serial stdio

# 2. In another terminal, connect GDB
gdb tsukasa_x64.elf
(gdb) target remote localhost:1234
(gdb) break kernel_main_x64
(gdb) continue
```

