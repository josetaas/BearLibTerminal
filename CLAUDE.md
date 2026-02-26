# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Building (macOS arm64)

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build
```

Output: `Output/Darwin64/libBearLibTerminal.dylib`

For a debug build, replace `Release` with `Debug`.

## Apple Silicon Patches Applied

This repo has two patches over upstream to allow building on macOS arm64:

1. **`Terminal/CMakeLists.txt`** — excludes `MacOSWindow.mm` from the source glob (it's the old broken macOS implementation, superseded by `CocoaWindow.mm`), and updates the C++ standard from `-std=c++0x` to `-std=c++14`.

2. **`Terminal/Source/Utility.hpp`** — guards the `make_unique` polyfill with `#if __cplusplus < 201402L` so it doesn't conflict with the C++14 standard library version.

The `MacOSWindow.mm` and `MacOSWindow.h` files are renamed to `.bak` to prevent the glob from picking them up.

## Architecture

The library is a single shared library (`libBearLibTerminal.dylib` / `.so` / `.dll`) with a pure C API defined in `Terminal/Include/C/BearLibTerminal.h`. The C++ internals are hidden (`-fvisibility=hidden`).

**Key source files:**

| File | Purpose |
|------|---------|
| `BearLibTerminal.cpp` | C API entry points — thin wrappers that delegate to `Terminal` |
| `Terminal.cpp` / `Terminal.hpp` | Core terminal state: layers, cells, rendering pipeline |
| `Stage.cpp` | Rendering stage; composites layers and drives the draw loop |
| `Window.cpp` | Platform factory: `Window::Create()` returns the right platform impl |
| `CocoaWindow.mm` | macOS window (Cocoa/OpenGL) |
| `X11Window.cpp` | Linux window (X11/GLX) |
| `WinApiWindow.cpp` | Windows window (WinAPI/WGL) |
| `Options.cpp` | Configuration string parsing (`terminal_set`) |
| `BitmapTileset.cpp` | Bitmap font/tileset loading and atlas management |
| `TrueTypeTileset.cpp` | TrueType font rasterisation (via FreeType) |
| `Atlas.cpp` | OpenGL texture atlas packing |
| `Luaopen.cpp` | Built-in Lua bindings |

**Rendering flow:** `terminal_refresh()` → `Terminal::Refresh()` → `Stage::Render()` → platform `SwapBuffers()`

**Dependencies** (vendored under `Terminal/Dependencies/`): FreeType, PicoPNG, NanoJPEG.

## Python Wrapper Notes

The PyPI package `bearlibterminal` 0.15.8 (`terminal.py`) references `terminal_put_array`, which is not present in this version of the C library. If using this source-built dylib with that Python wrapper, patch `terminal.py` to guard the binding:

```python
try:
    _library.terminal_put_array.restype = c_int
    _library.terminal_put_array.argtypes = [...]
except AttributeError:
    pass
```

The game (`TheRedPrison`) does not use `put_array`, so this is safe to skip.
