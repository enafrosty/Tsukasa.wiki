# Graphics & Window Manager

Tsukasa features a custom-built, hardware-accelerated **compositing window manager** and **desktop environment** designed to provide a modern, fluid user experience directly on standard linear framebuffers.

---

## 🖥️ 1. Linear Framebuffer Architecture

The graphics subsystem (`drv/fb.c`, `gfx/blit.c`) operates on 32-bit True Color linear framebuffers provided by the Limine/GRUB bootloaders:
- **Pixel Encoding:** 32 bits per pixel (`ARGB8888` / `RGBX8888`).
- **Pitch Alignment:** Accounts for hardware scanline byte padding (`fb_info.pitch`).
- **Memory Remapping:** The VMM maps the physical framebuffer range into kernel virtual space using uncacheable write-combining page attributes (`vmm_map_io_region`).

---

## 🎨 2. Drawing Engine & Primitives

The core blitter (`gfx/blit.c`, `gfx/ui.c`) implements high-performance software rasterization primitives:

```c
// Color Construction & Blending
color_t rgb(uint8_t r, uint8_t g, uint8_t b);
color_t rgba(uint8_t r, uint8_t g, uint8_t b, uint8_t a);
color_t alpha_blend_color(color_t fg, color_t bg, uint8_t alpha);

// Geometry & Shapes
void fb_fill_rect(int x, int y, int w, int h, color_t color);
void fb_fill_rect_alpha(int x, int y, int w, int h, color_t color);
void fb_fill_gradient_v(int x, int y, int w, int h, color_t top, color_t bot);
void fb_fill_rounded_rect(int x, int y, int w, int h, int radius, color_t color);
void fb_draw_rounded_rect(int x, int y, int w, int h, int radius, color_t border_color);

// Typography
void fb_draw_char(int x, int y, char c, color_t fg, color_t bg);
void fb_draw_string(int x, int y, const char *str, color_t fg, color_t bg);
void fb_draw_string_scaled(int x, int y, const char *str, int scale, color_t fg, color_t bg);
```

---

## ⚡ 3. Dirty-Region Compositing Engine

To maintain high frame rates without excessive memory bandwidth consumption, Tsukasa avoids full-screen redraws:
1. **Damage Tracking:** When a window moves, resizes, or updates its contents, it registers bounding boxes via `wm_mark_dirty_rect(x, y, w, h)`.
2. **Region Clipping & Merging:** Overlapping dirty rectangles are coalesced (up to `DESKTOP_DIRTY_MAX = 128` regions).
3. **Selective Blitting:** The compositor redraws only the damaged sub-regions:
   - Re-renders background wallpaper / gradients within the dirty bounding box.
   - Blits desktop icons intersecting the region.
   - Traverses the Z-order window stack (bottom-to-top), clipping and rendering visible window segments.
   - Redraws the hardware-composited mouse cursor (`gfx/cursor.c`).

---

## 🪟 4. Window Manager (`gfx/wm.c`)

The Window Manager maintains a top-to-bottom doubly linked list of all active windows (`wm_window_t`):

```
[Window Stack - Z Order]
 Top (Active Focus) ---> [Notepad] ---> [Terminal] ---> [File Manager] ---> Bottom
```

### Window Capabilities
- **Z-Order Management:** Clicking any window immediately raises it to the top of the stack and updates titlebar focus highlights.
- **Window Decorations:** Sleek titlebars with title text, anti-aliased rounded borders, and window controls (Close, Minimize, Maximize).
- **Interactive Drag & Move:** Smooth, latency-free window dragging by clicking and dragging titlebars.
- **Dynamic Resizing:** Dragging window borders dynamically recalculates geometry and triggers window resize events.
- **Dirty Region Invalidation:** Moving a window automatically marks both its old bounding box and new bounding box as dirty, preventing visual tearing or trailing artifacts.

---

## 🌸 5. Tsukasa Desktop Shell (`gfx/desktop.c`)

```
+-------------------------------------------------------------------------+
| [Files]     [Calc]                                                      |
|                                                                         |
| [Notepad]   [Terminal]              +-----------------------------+     |
|                                     | > Search apps... (Alt+Space)|     |
| [Settings]  [About]                 +-----------------------------+     |
|                                                                         |
|                                                                         |
|                                                                         |
+-------------------------------------------------------------------------+
| [Tsukasa]  [Notepad - Notes.txt]  [Terminal]               [ Alt+Space ]|
+-------------------------------------------------------------------------+
  StartBtn        Running Window Pills                         Clock/Key
```

### 1. The Taskbar
Positioned at the bottom of the screen with a semi-transparent dark glass aesthetic:
- **Tsukasa Start Button:** Toggles the application launcher menu.
- **Running App Pills:** Displays active windows with real-time focus indicators. Clicking a pill raises or restores the window.
- **Quick Status Zone:** Displays keyboard shortcuts and system clock.

### 2. The Start Menu
An application launcher menu featuring:
- Categorized list of built-in applications.
- Rounded hover states with accent color highlights.
- Instant process spawning upon click.

### 3. Alt+Space Quick Launcher (Spotlight Search)
Pressing `Alt + Space` activates an instant global search overlay:
- **Fuzzy Search Algorithm (`fuzzy_score`):** Matches partial queries (e.g. typing `"term"` finds `"Terminal"`, `"diag"` finds `"Diagnostics"`).
- **Keyboard Navigation:** `Up` / `Down` arrows to navigate matched results, `Enter` to launch, `Escape` to dismiss.

### 4. Wallpaper & Theme Engine
- **BMP Image Decoder (`gfx/bmp.c`):** Loads 24-bit and 32-bit uncompressed Windows BMP files.
- **Scaling Modes:**
  - `DESKTOP_WALLPAPER_SCALE_FILL`: Bilinear aspect-ratio scaling to fill the entire resolution.
  - `DESKTOP_WALLPAPER_CENTER`: Centered image with outer gradient fallback.
- **Wallpaper Caching:** Pre-renders and caches scaled pixels in a dedicated heap buffer for instant compositor clipping.
- **Dynamic Accent Themes:** Allows runtime customization of system accent colors via the Settings application.

### 5. Instant Screenshot Capture
Pressing the screenshot shortcut writes the full 32-bit framebuffer image directly to `/tmp/screenshot.bmp` via standard VFS calls.
