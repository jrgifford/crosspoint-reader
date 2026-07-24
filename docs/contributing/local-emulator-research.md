# Local Emulator Research

Research notes on running CrossPoint without Xteink hardware, aimed at developer and AI-agent iteration loops.

**Date:** 2026-07-24  
**Verdict:** Prefer the existing org simulator over building a new emulator. This firmware tree does not yet wire `[env:simulator]`.

---

## Current state in this repo

| Capability | Status |
|------------|--------|
| Full device UI emulator | Not wired into `platformio.ini` |
| Host gtest suites (`pio run -t unit-tests`) | Present under `test/` — pure logic only |
| Incomplete `CROSSPOINT_EMULATED` gate | `lib/hal/HalGPIO.h` only; undefined → always device path |
| Docs assumption | Getting started / testing docs assume real hardware |

There is no QEMU/Wokwi/SDL target in-tree today.

---

## Recommended approach: official CrossPoint Simulator

**Repo:** https://github.com/crosspoint-reader/crosspoint-simulator  
**License:** MIT  
**Model:** PlatformIO library (`lib_deps` name `simulator`) + consuming firmware `[env:simulator]` with `platform = native` and `-DSIMULATOR`.

It compiles the same application sources as a host binary and replaces hardware behind the HAL:

| Concern | Host backend |
|---------|--------------|
| Display | SDL2 window; 1 bpp framebuffer (X4 800×480 / optional X3 792×528) |
| Input | Keyboard → `HalGPIO` button indices |
| Storage | `./fs_/` directory tree maps to SD root (`/books/` → `./fs_/books/`) |
| FreeRTOS | `std::thread` / mutex / notify shims |
| Network | Host `curl`, localhost web (`:8080`) / WebSocket (`:8081`) shims |
| OTA / flash | Non-destructive stubs |

### Integration sketch (Linux/WSL)

Copy flags from the simulator repo’s `sample-platformio-linux-wsl.ini` into this project’s `platformio.ini`, then:

```bash
sudo apt install libsdl2-dev libssl-dev
mkdir -p fs_/books   # place EPUBs here
pio run -e simulator -t run_simulator
```

Sample `lib_deps` entry (prefer the org URL):

```ini
simulator=https://github.com/crosspoint-reader/crosspoint-simulator
```

Note: older sample snippets may still point at `uxjulia/crosspoint-simulator`; prefer `crosspoint-reader/crosspoint-simulator`.

Local symlink form for simulator development:

```ini
simulator=symlink://../crosspoint-simulator
```

### Controls (simulator)

| Key | Action |
|-----|--------|
| ↑ / ↓ | Page back / forward |
| ← / → | Left / right front buttons |
| Return | Confirm |
| Escape | Back |
| P | Power |
| S | Simulate sleep |

---

## Alternative / related projects

| Project | Approach | Notes |
|---------|----------|-------|
| [jonmooreai/Crosspoint-Emulator](https://github.com/jonmooreai/Crosspoint-Emulator) | Sibling CMake + SDL2 + `./sdcard/` | Same HAL-shim idea; separate from PlatformIO; last heavy push ~Feb 2026 |
| [CidVonHighwind/microreader](https://github.com/CidVonHighwind/microreader) | Shared core + `platforms/desktop` SDL | Clean split, different firmware |
| Host gtests in this repo | CMake/CTest under `test/` | Keep expanding for bidi, hyphenation, parsers |
| Espressif QEMU ESP32-C3 | Real binary + virtual RGB panel | Weak for SSD1677 SPI e-ink + large SD/EPUB; optional for heap/panic only |
| Wokwi | Browser SPI SD (~8MB) | Demo-scale only; not a primary agent loop |

---

## Architecture fit (why HAL swap wins)

```text
Activities / GfxRenderer / Epub
        │
        ▼
   lib/hal (HalDisplay, HalGPIO, HalStorage, …)
        │
   ┌────┴────┐
   │ Device  │  freeink-sdk (SPI panel, ADC buttons, SdFat)
   │ Host    │  crosspoint-simulator (SDL, keys, POSIX ./fs_)
   └─────────┘
```

Softest insertion point is swapping HAL implementations, not porting ESP-IDF. The official simulator already does this via `lib_ignore = hal` and its own `Hal*.cpp` sources.

Hard couplings that block a naïve host build of the device HAL:

- `Arduino.h`, SPI/Wire, Preferences/NVS, `esp_sleep_*`
- FreeRTOS render task in `ActivityManager`
- WiFi / wolfSSL / SecureNet for network activities
- SdFat / `SDCardManager` SPI path

Framebuffer contract (X4): 800×480, 1 bpp, 48 000 bytes; SET bit = white, CLEAR bit = black ink (`GfxRenderer` / FreeInk display docs).

---

## Agent iteration recommendations

**Primary loop (UI / reader):**

1. Wire `[env:simulator]` into this repo from the Linux sample.
2. Run under a real display or headless `xvfb-run` for cloud agents.
3. Put fixture books under `./fs_/books/`; clear `./fs_/.crosspoint/` after layout/cache format changes.
4. Capture visuals via firmware `ScreenshotUtil` / BMP dumps into an artifacts directory.
5. Later: scripted SDL key injection for deterministic UI scenarios (events already pumped in simulator `HalGPIO::update`).

**Secondary loop (pure logic):** extend `test/` gtest suites; run `pio run -t unit-tests`.

**Do not rely on the simulator for:**

- True ~380 KB DRAM pressure / fragmentation
- E-ink ghosting, waveform timing, partial refresh fidelity
- Deep sleep resume, USB detect, real SPI contention

Those still need hardware (or QEMU only for coarse crash/heap smoke).

---

## Suggested implementation sequence

1. **Wire** `[env:simulator]` + document deps (`libsdl2-dev`, `libssl-dev`, optional `xvfb`).
2. **Smoke-build** home → library → open EPUB; dump a BMP.
3. **Headless agent recipe** (`xvfb-run` + artifact screenshots).
4. **Keep** expanding host unit tests for non-UI regressions.
5. **Treat** QEMU/Wokwi as optional secondary sandboxes, not the UI loop.

Compatibility note (from simulator README): when this firmware adds HAL methods, the simulator must gain matching stubs or the native link fails. That is expected and usually a one-line no-op.

---

## Key references in this tree

- HAL: `lib/hal/HalDisplay.*`, `HalGPIO.*`, `HalStorage.*`
- Render: `lib/GfxRenderer/GfxRenderer.*`
- Input mapping: `src/MappedInputManager.*`
- Lifecycle: `src/activities/ActivityManager.*`, `src/main.cpp`
- Screenshots: `src/util/ScreenshotUtil.*`
- Host tests: `test/README`, `scripts/register_unit_tests_target.py`
- Dead emulation hook: `lib/hal/HalGPIO.h` (`CROSSPOINT_EMULATED`)
