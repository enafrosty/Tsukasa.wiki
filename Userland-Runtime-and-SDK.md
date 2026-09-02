# Userland Runtime & SDK

Tsukasa provides a freestanding userspace environment that includes a custom standard C library replacement (`libc`), a native UI toolkit (`libui` / `libwidget`), and a comprehensive suite of built-in GUI and CLI applications.

---

## 📚 1. Freestanding C Standard Library

Because Tsukasa compiles with `-nostdlib` and `-ffreestanding`, all standard POSIX and C runtime headers are custom-implemented in `user/lib/` and `user/include/`:

### Formatted I/O & Streams (`<stdio.h>`)
- `printf(const char *fmt, ...)`, `snprintf()`, `sprintf()`
- `puts(const char *s)`, `putchar(int c)`, `getchar(void)`
- `fopen(const char *path, const char *mode)`, `fread()`, `fwrite()`, `fclose()`, `fseek()`, `ftell()`

### Memory Allocation & Utilities (`<stdlib.h>`)
- `malloc(size_t size)`, `free(void *ptr)`, `calloc()`, `realloc()`
- `atoi(const char *str)`, `strtol()`, `abs()`, `rand()`
- `exit(int status)`, `abort()`

### String & Memory Manipulation (`<string.h>`)
- `strlen()`, `strcpy()`, `strncpy()`, `strcat()`, `strncat()`, `strcmp()`, `strncmp()`
- `strchr()`, `strrchr()`, `strstr()`, `strdup()`
- `memcpy()`, `memset()`, `memmove()`, `memcmp()`

### POSIX System Calls (`<unistd.h>`, `<fcntl.h>`, `<signal.h>`, `<time.h>`)
- `read()`, `write()`, `close()`, `lseek()`, `dup()`, `dup2()`, `pipe()`, `sleep()`, `usleep()`
- `getcwd()`, `chdir()`, `open()`, `fcntl()`, `stat()`, `fstat()`
- `mmap()`, `munmap()`, `poll()`, `ioctl()`, `signal()`, `kill()`, `sigaction()`

---

## 🖼️ 2. GUI Toolkit (`libui` & `libwidget`)

The Tsukasa GUI SDK (`user/include/libui.h`, `libwidget.h`) simplifies building interactive desktop applications.

### Application Lifecycle & Event Loop
```c
#include <libui.h>
#include <libwidget.h>

int main(void) {
    // 1. Create a window
    ui_window_t *win = ui_window_create("My App", 100, 100, 320, 240, UI_WINDOW_DEFAULT);
    if (!win) return -1;

    // 2. Add widgets
    ui_button_t *btn = ui_button_create(win, 20, 40, 120, 30, "Click Me");

    // 3. Event Loop
    ui_event_t event;
    while (ui_window_get_event(win, &event)) {
        if (event.type == UI_EVENT_CLOSE)
            break;
        if (event.type == UI_EVENT_CLICK && event.widget_id == btn->id)
            ui_show_message(win, "Button clicked!");
    }

    ui_window_destroy(win);
    return 0;
}
```

### UI Widgets Supported
- **`ui_button`:** Rounded interactive buttons with hover, active press states, and click callbacks.
- **`ui_label`:** Multi-line text labels with customizable foreground/background colors.
- **`ui_textbox`:** Single-line and multi-line editable text inputs with caret positioning.
- **`ui_canvas`:** Custom drawing area for games, charts, or image rendering.
- **`ui_scrollbar`:** Vertical and horizontal scrollbars for large document views.

---

## 📱 3. Built-in GUI Applications

Tsukasa includes a full desktop application suite located in `user/apps/`:

| Application | Entry File | Description |
| :--- | :--- | :--- |
| **Notepad** | `notepad_gui.c` | Multi-line text editor supporting file opening, editing, and saving to `/tmp` or `/disk`. |
| **File Manager** | `filemgr_gui.c` | Graphical directory browser supporting navigation through `/`, `/tmp`, `/proc`, `/sys`, and `/disk`. |
| **Calculator** | `calc_gui.c` | Arithmetic calculator with numeric keypad and expression evaluation. |
| **Terminal** | `terminal_gui.c` | Graphical terminal emulator running an interactive Tsukasa shell session. |
| **Settings** | `settings_gui.c` | Theme customization panel: accent color picker, solid/gradient mode, and wallpaper selector. |
| **Diagnostics** | `diagnostics_gui.c` | Task manager displaying live CPU usage, physical memory stats, heap metrics, and process table. |
| **Network Manager** | `network_gui.c` | Interface inspector showing MAC address, IP, gateway, DNS, and built-in ping tool. |
| **About Tsukasa** | `about_gui.c` | Identity window displaying anime banner, OS version, kernel build date, and creator credits. |

---

## 💻 4. Command-Line Suite & Tsukasa Shell

The Tsukasa shell (`shinit`, `user/lib/shell.c`) provides an interactive command environment supporting pipes (`|`) and file redirections (`>`, `<`):

### Built-in CLI Utilities
- `sysfetch`: Displays an ASCII art banner, OS architecture, uptime, memory usage, and kernel version.
- `cat [file]`: Concatenates and prints file contents to standard output.
- `grep [pattern] [file]`: Searches for matching lines within text streams or files.
- `sort [file]`: Sorts lines of text alphabetically.
- `date`: Prints current UTC date and time from the RTC clock.
- `man [command]`: Displays manual pages for system commands and APIs.
- `pwd` / `echo`: Prints current working directory / outputs string arguments.
- `ping [ip/host]`: Sends ICMP echo requests to verify network connectivity.
- `net [info|dhcp]`: Displays network interface configuration or triggers DHCP lease acquisition.
- `telnet [host] [port]`: Interactive TCP stream client.
- `abi-test`: Runs the system call ABI validation and self-test suite.
