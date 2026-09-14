# Graphics and Project Vanilla Display Server

Tsukasa features a decoupled client-server graphical display server named **Project Vanilla** (`vanilla/`), which supersedes monolithic in-kernel window rendering. The subsystem comprises a compositor daemon, a client protocol library (`libvanilla`), TrueType typography engines, and native GUI applications.

---

## 1. Project Vanilla Architecture

Project Vanilla separates graphical client applications from hardware framebuffer ownership.

```text
+-------------------------------------------------------------+
|                Vanilla Client Applications                  |
|   [terminal] [calc] [filemgr] [notepad] [settings] [taskmgr]|
+-------------------------------------------------------------+
                              |
                              | libvanilla API (Unix Domain Sockets + SHM)
                              v
+-------------------------------------------------------------+
|               vanilla_srv (Display Server Daemon)           |
|                                                             |
|  - Unix Socket Server (/tmp/vanilla.sock)                   |
|  - Client Event Routing (Key, Mouse Move, Button, Resize)   |
|  - Window Manager & Z-Stack (wm.c)                          |
|  - Dirty Rectangle Tracking & Region Coalescing             |
|  - Hardware Blitter & Compositor (blitter.c, compositor.c)  |
|  - TrueType Typography (stb_truetype)                       |
|  - Image / Wallpaper Decoder (stb_image & BMP)              |
|  - Desktop Shell (Taskbar, Start Menu, Window Chrome)       |
+-------------------------------------------------------------+
                              |
                              | /dev/fb0 & /dev/input/event0
                              v
+-------------------------------------------------------------+
|              Kernel Framebuffer and Input Drivers           |
+-------------------------------------------------------------+
```

---

## 2. IPC Protocol and Shared Surfaces

Communication between clients and the `vanilla_srv` daemon occurs over Unix domain stream sockets at `/tmp/vanilla.sock` (`protocol.h`):

### Surface Allocation via Shared Memory
1. The client sends a window creation request containing title, dimensions, and window flags.
2. The server allocates a shared memory surface buffer or creates a backing SHM key.
3. The client renders directly into its dedicated surface buffer using software drawing routines or `libvanilla` primitives.
4. When drawing completes, the client sends a `VANILLA_MSG_DIRTY` packet specifying the updated bounding rectangle `(x, y, w, h)`.

### Event Dispatch
The server polls hardware mouse and keyboard events from `/dev/input/event0` (or host input in emulation mode), resolves the target window from the current focus and Z-order stack, and forwards input packets (`MOUSE_DOWN`, `MOUSE_UP`, `MOUSE_MOVE`, `KEY_DOWN`, `KEY_UP`, `FOCUS_IN`, `FOCUS_OUT`) to the appropriate client socket.

---

## 3. Compositing Engine and Blitter

The display server compositor (`server/compositor.c`, `server/blitter.c`) uses dirty-rectangle damage tracking to minimize video bus overhead:

* Damage Tracking: When windows move, close, resize, or notify the server of surface edits, bounding boxes are merged into a pending damage list.
* Bottom-to-Top Traversal: The compositor renders the background wallpaper, desktop icons, and active windows in Z-order.
* Clipping Rectangles: Windows are clipped to their visible viewports so occluded window regions are skipped.
* Alpha Blending: Supports 32-bit ARGB surfaces with hardware-efficient alpha blending for window shadows, taskbars, and translucent UI elements.
* Cursor Rendering: The mouse cursor is rendered on top of the composited back buffer immediately before blitting to the physical framebuffer.

---

## 4. Typography and Assets

Project Vanilla replaces fixed 8x8 bitmap fonts with vector typography and image decoding:
* Vector Fonts: Embedded `stb_truetype` rasterizer with baked Roboto font glyphs (`Roboto-Medium.ttf`) for clean typography at multiple font sizes.
* Embedded Fallback: A pre-compiled bitmap font (`default_font.c`) ensures typography remains available even without an initial font file loaded.
* Asset Loading: Built-in `stb_image` and custom BMP decoders load window control icons (minimize, maximize, close) and wallpapers from `/assets/`.

---

## 5. Built-in Vanilla Desktop Applications

All primary graphical applications are standalone executables in `vanilla/apps/` built against `tsukasa-libc` and `libvanilla`:

* `calc.elf`: Full-featured graphical calculator with numeric keypad and expression evaluation.
* `filemgr.elf`: Visual directory browser with file list navigation across root, tmp, disk, proc, and sys.
* `notepad.elf`: Multi-line text editor supporting file reading, text entry, and writing to disk.
* `settings.elf`: Desktop configuration utility allowing runtime customization of themes, accent colors, and wallpaper paths.
* `taskmgr.elf`: Interactive process and memory monitor showing CPU usage, task states, and allocation metrics.
* `terminal.elf`: Graphical terminal emulator connecting to an interactive `tsh` shell session.

---

## 6. Host Emulator Harness

To facilitate UI iteration, `vanilla/host_emulator/` provides a native compilation harness using SDL2 (`Makefile.host`). Running `make -C vanilla host-run` executes the complete Vanilla display server and desktop shell directly on Linux or Windows with full mouse and keyboard interaction.

