# Automated Testing & Continuous Integration

Tsukasa pairs host-native unit suites with a Python/QMP headless QEMU automation framework (`scripts/test/` and `docs/AUTOMATED_TESTING.md`) so kernel, storage, VFS, installer, and GUI regressions can be caught automatically without manual clicking.

---

## 1. Quick Commands

```bash
# 1. Host unit tests (8 Vanilla suites) + Headless QEMU guest test suite (169 assertions)
make check

# 2. Boot smoke test + kernel selftests
bash scripts/ci/boot-test.sh tsukasa.iso boot.log

# 3. Headless QMP visual compositor & GUI desktop test suite
make visual-test

# 4. Storage controller probe matrix (pc/q35 x ahci/virtio/nvme)
python3 scripts/test/test-storage-matrix.py --iso tsukasa.iso --machine both --mode probe --require-driver

# 5. Live ISO -> GPT/ext4 install -> SeaBIOS & UEFI OVMF double-reboot persistence E2E
python3 scripts/test/test-installer-e2e.py --iso tsukasa.iso --storage ahci
```

---

## 2. Headless QMP Harness (`scripts/test/qemu_harness.py`)

Both a reusable Python library (standard library only) and standalone CLI:
* **Ephemeral QMP Ports:** Defaults to `qmp_port=0` (`find_free_port()`) to avoid collisions across parallel runs.
* **Machine / Firmware / Storage Matrix:** Supports `--machine pc|q35`, `--firmware bios|uefi` (with automatic `OVMF_CODE.fd` / per-run `OVMF_VARS.fd`), `--storage ide|ahci|virtio|nvme`, `--iso`, `--boot-disk`, `--extra-disk`, `--fw-cfg`, and `--cmdline`.
* **Continuous Serial & Crash Assertions:** Streams COM1 output to `<out-dir>/serial.log` and fails immediately on kernel panic, unhandled CPU exception, `UBSAN`, or stack-smashing signatures.
* **QMP/HMP Input & Pixel Checks:** Drives relative PS/2 cursor sweeps (`move_to`, `click`, `right_click`, `drag`), full ASCII `send_text`, PPM-to-PNG `screendump()`, pixel diff ratios, and automatic failure `failure.png` + serial tail dumps.

---

## 3. Suite Breakdown

### Host & Guest Unit Suite (`make check`)
* **Host Suites (`scripts/test/run-host-tests.sh`):** Compiles and runs 8 Project Vanilla host tests (`typography`, `devtools`, `layout`, `ui`, `service_registry`, `clipboard`, `terminal_vt`, `notify`) plus host LZ4 tests.
* **Guest Suites (`scripts/test/run-guest-tests.sh`):** Boots QEMU headlessly with `-fw_cfg name=opt/org.tsukasa.test,string=1`, executing `TESTDRV.ELF` (kernel regression, syscalls, VFS, flock, symlinks, ext4/FAT32, FD scaling), `tsukasa-libc` tests (`TCRT0`, `TSYSC`, `TLIBC`, `TMATH`, `TSTDIO`), and `vanilla` guest tests (`TESTIPC`, `TESTCOMP`, `TESTTYPO`, `TSHELL`).

### Boot Smoke Test (`scripts/ci/boot-test.sh`)
Boots QEMU headlessly with `-fw_cfg name=opt/org.tsukasa.selftest,string=1` and verifies all required milestones from `scripts/ci/boot-milestones.txt`, kernel selftests (`[selftest] ALL DONE`), and zero panic/fault/UBSan lines.

### Visual Desktop Verification (`scripts/test/visual-test.py`)
Captures screenshots via QMP and checks:
* Clean `1280x800` framebuffer output and dock alpha blending.
* Startup windows (`Terminal`, `Task Manager`, `File Manager`).
* Window dragging without black trails, System Menu, Quick Launcher (`Alt+Space`), Task Manager Processes tab, File Manager maximize/restore SHM reflow, Notepad typing pixel delta, Calculator (`7*6`), and Settings rendering.

### Storage Matrix & Installer E2E
* **`test-storage-matrix.py`:** Sweeps `pc` and `q35` across `ahci`, `virtio`, and `nvme`, verifying driver attach, GPT/MBR partition discovery, optional R/W guest verification, and host `e2fsck -fn` / `fsck.fat -n` integrity.
* **`test-installer-e2e.py`:** Boots the live ISO against a blank 256 MiB disk, runs `/bin/install` via QMP input, boots directly from the installed disk (no `-cdrom`) under SeaBIOS, writes a marker file, reboots and verifies persistence under both SeaBIOS and UEFI OVMF, then validates the on-disk ESP (`fsck.fat -n`) and `ext4` root (`e2fsck -fn`) from the host.

---

## 4. GitHub Actions CI (`.github/workflows/build.yml`)

Runs on every push and pull request:
* `kernel-x86_64` (LLVM build) + `boot-test` (QEMU boot smoke test)
* `toolchain-gcc` (`TOOLCHAIN=gcc` build parity)
* `userland`, `vanilla`, `vanilla-host` (SDL2 host build)
* `check` (`make check` host + guest test suite)
* `ubsan-nightly` (scheduled `make UBSAN=1 iso-x86_64` + QEMU boot scan)
