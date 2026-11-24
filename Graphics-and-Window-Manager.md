# Graphics and Project Vanilla Display Server

**Project Vanilla** (`vanilla/`) is Tsukasa's pure-userspace client-server display server, window manager, service supervisor, UI toolkit suite, and desktop environment. Legacy kernel-side window rendering has been completely retired.

---

## 1. Architecture Overview

```text
+-----------------------------------------------------------------------+
| Vanilla Client Applications & Shell                                   |
|  [shell (statusbar/dock/launcher)]  [terminal] [filemgr] [notepad]    |
|  [calc] [taskmgr] [settings] [devtools (microui)]                     |
+-----------------------------------------------------------------------+
                          |
                          | libvanilla / libvanilla-ui / libvanillalayout
                          | (generated protocol over /tmp/vanilla.sock + SHM)
                          v
+-----------------------------------------------------------------------+
| /bin/vsrv (vanilla_srv Display Server)        | /bin/supervisord      |
|  - Window Manager & Z-Order (wm.c)            |  /etc/services.conf:  |
|  - Dirty-Rect Compositor (compositor.c)       |   - registryd         |
|  - SSE2 Software Blitter (blitter.c)          |   - clipboardd        |
|  - Rounded Chrome, Shadows & Themes           |   - notifyd           |
|  - Cursor Engine & Drag-and-Drop              |   - shell             |
|  - stb_truetype Fonts & stb_image/BMP Assets  |                       |
+-----------------------------------------------------------------------+
                          |
                          | /dev/fb0 (PAT WC mmap) & /dev/input/events
                          v
+-----------------------------------------------------------------------+
| Kernel Device Nodes (mechanism only)                                  |
+-----------------------------------------------------------------------+
```

---

## 2. Display Server, Compositor & Protocol

* **UNIX Sockets + SHM Surfaces (`/tmp/vanilla.sock`):** Clients allocate shared-memory ARGB surface buffers (`SYS_SHM_*`), render into them using `libvanilla` / `libvanilla-ui`, and submit dirty rectangles (`VANILLA_MSG_DIRTY`) to `vanilla_srv`. Code-generated IPC definitions live in `vanilla/tools/gen_protocol.py`.
* **PAT Write-Combined Output & SSE2 Blitter (`server/blitter.c`):** `vanilla_srv` maps `/dev/fb0` (`1280x800x32` default) with PAT Write-Combining (`MMU_FLAG_WC`) and uses SIMD/SSE2 blitting routines for copy and alpha composition.
* **Window Management & Configure Lifecycle (`server/wm.c`, `server/compositor.c`):**
  * Tracks dirty damage regions across Z-ordered windows, rounded corners, drop shadows, cursor shapes (`assets/cursors/*.argb`), and drag-and-drop sessions (`server/dnd.c`).
  * Supports interactive drag, maximize/restore reflow (`ack_configure` + pending surface swap), focus tracking, hover forwarding, and DPI scaling.
* **Typography, Icons & Themes:**
  * `stb_truetype` (`v1.26`) rasterizes scalable UI fonts with baked glyph caching (`server/font.c`) and embedded fallback (`default_font.c`).
  * `stb_image` (`v2.30`) + BMP loaders handle wallpapers (`/usr/share/vanilla/wallpaper.*`) and `.VCO` icon packs (`/usr/share/vanilla/icons/`).
  * INI design-token themes live under `/etc/vanilla/themes/*.ini`, propagated dynamically via `MSG_THEME_CHANGED`.

---

## 3. Desktop Supervisor, Daemons & Shell

Managed cleanly by `/bin/supervisord` reading `/etc/services.conf` (`vanilla/supervisor/`):
* **`registryd`:** System/desktop key-value configuration and state store.
* **`clipboardd`:** Cross-application copy/paste clipboard daemon.
* **`notifyd`:** Desktop notification queue and presentation daemon.
* **`shell` (`vanilla/shell-client/`):** Decoupled desktop shell running as a normal Vanilla client:
  * **Statusbar:** Live CPU %, RAM footprint, uptime/clock, and active workspace/app state.
  * **Dock & System Menu:** Application dock with active window indicators, minimize/restore/close controls, and system menu (including ACPI `poweroff`/`reboot`).
  * **Quick Launcher (`Alt+Space`):** Instant keyboard-driven application launcher.
  * **Context Menus:** Right-click action menus.

---

## 4. Client Toolkits & Desktop Applications

* **Client Libraries:**
  * `libvanilla.a`: Connection lifecycle, SHM surfaces, input events, clipboard, DnD, notifications, icons, and unified evdev->ASCII keymaps.
  * `libvanilla-ui.a`: Retained-mode UI widget tree, event routing, text fields, buttons, lists, layout integration (`libvanillalayout.a`).
* **Bundled Applications (`vanilla/apps/` & `vanilla/devtools/`):**
  * `terminal`: Graphical VT terminal emulator hosting interactive `tsh` sessions.
  * `filemgr`: Directory browser across `/`, `/tmp`, `/disk`, `/mnt`, `/proc`, and `/sys`.
  * `notepad`: Text editor with file loading, editing, and saving.
  * `calc`: Expression calculator.
  * `taskmgr`: Live process, thread state, CPU %, and memory monitor.
  * `settings`: Theme, accent color, motion, and wallpaper configurator.
  * `devtools`: Immediate-mode UI (`microui`) developer inspector and debug tool.

---

## 5. SDL2 Host Emulator & Verification

* **Host Emulator (`vanilla/host_emulator/`):** Run `cd vanilla && make host-run` to execute `vanilla_srv`, `shell`, and client apps natively on Linux/WSL2/Windows via SDL2 without booting QEMU.
* **Automated Testing:** 8 host-native unit test suites run under `make check`, and `make visual-test` (`scripts/test/visual-test.py`) boots QEMU headlessly and validates window dragging, launcher, maximize/restore SHM reflow, calculator math, notepad input, and zero black-trail/crash regressions via QMP.
