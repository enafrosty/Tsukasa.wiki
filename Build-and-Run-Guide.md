# Build & Run Guide

This guide provides complete instructions for installing prerequisites, building Tsukasa from source, creating bootable ISO images, and running the operating system inside the QEMU emulator.

---

## 🛠️ 1. Prerequisites & Toolchain Setup

Tsukasa builds in freestanding C and Assembly using standard GNU tools.

### Supported Build Environments
- **Linux:** Ubuntu 22.04+, Debian 12+, Fedora 38+, Arch Linux
- **Windows:** Windows 10 / 11 via **WSL2 (Windows Subsystem for Linux)**

### Required Packages (Debian / Ubuntu / WSL)
```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    gcc \
    make \
    binutils \
    nasm \
    xorriso \
    dosfstools \
    mtools \
    git \
    qemu-system-x86 \
    grub-pc-bin \
    grub-common
```

### Automated WSL Setup Helper
Tsukasa includes an automated environment setup script:
```bash
chmod +x setup_wsl.sh
./setup_wsl.sh
```

---

## 🏗️ 2. Building Tsukasa

> [!IMPORTANT]
> Always run `make clean` before switching target architectures to avoid mixing 32-bit and 64-bit object files.

### 64-Bit Target (`ARCH=x86_64` — Recommended)
```bash
# 1. Clean previous build artifacts
make clean

# 2. Build the initial RAM disk (initrd.img)
make initrd

# 3. Compile kernel and generate Limine bootable ISO
make ARCH=x86_64 iso
```
**Output Artifact:** `tsukasa.iso` (containing `tsukasa_x64.elf`, `limine.conf`, and `initrd.img`).

---

### 32-Bit Target (`ARCH=i386` — Legacy GRUB)
```bash
# 1. Clean previous build artifacts
make clean

# 2. Build the initial RAM disk (initrd.img)
make initrd

# 3. Compile kernel and generate GRUB Multiboot ISO
make ARCH=i386 iso
```
**Output Artifact:** `tsukasa.iso` (containing `tsukasa.bin` and GRUB boot catalog).

---

## 🚀 3. Running in QEMU

### Running `x86_64` with Networking & Serial Logging
```bash
qemu-system-x86_64 \
    -cdrom tsukasa.iso \
    -hda disk.img \
    -boot d \
    -m 256 \
    -smp 1 \
    -vga std \
    -serial stdio \
    -netdev user,id=u1 \
    -device e1000,netdev=u1
```

### Running `i386` (Legacy Mode)
```bash
qemu-system-i386 \
    -cdrom tsukasa.iso \
    -hda disk.img \
    -boot d \
    -m 64 \
    -vga std \
    -serial stdio
```

### Recommended QEMU Flags Explained
- `-cdrom tsukasa.iso`: Attaches the bootable Tsukasa ISO image.
- `-hda disk.img`: Attaches an emulated ATA IDE hard disk (formatted with FAT32 to test `/disk` mounting).
- `-m 256`: Allocates $256\text{ MiB}$ of physical RAM to the virtual machine.
- `-vga std`: Enables standard Bochs/VESA compatible linear framebuffer graphics.
- `-serial stdio`: Redirects the COM1 serial port (`0x3F8`) to your terminal for real-time kernel diagnostic logs.
- `-netdev user,id=u1 -device e1000,netdev=u1`: Attaches an Intel 82540EM Gigabit NIC with user-mode NAT networking (supports DHCP, DNS, and outward internet access).

---

## 🪟 4. Running from Windows PowerShell via WSL

If developing on Windows, execute commands directly through WSL from PowerShell:

```powershell
# Navigate to Tsukasa directory
cd C:\Users\<YourUser>\Projects\Tsukasa

# Build x64 ISO
wsl bash -lc "make clean && make initrd && make ARCH=x86_64 iso"

# Launch QEMU
wsl bash -lc "qemu-system-x86_64 -cdrom tsukasa.iso -hda disk.img -boot d -m 256 -smp 1 -vga std -serial stdio -netdev user,id=u1 -device e1000,netdev=u1"
```

---

## 🐞 5. Debugging & Diagnostics

### Real-Time Serial Diagnostics
Tsukasa writes all initialization events, memory stats, process transitions, and errors to COM1. Monitor your terminal output for:
```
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
