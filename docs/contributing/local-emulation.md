# Local Emulation (Host Build) — Feasibility and Design

**Status:** Research / proposal. Nothing described here is implemented yet.

## Context

Development currently requires physical Xteink X3/X4 hardware. Every change to
layout, pagination, font rendering, bidi, or UI composition has to be flashed to
a device and inspected by eye on a 1–2 s-refresh e-ink panel. That is slow, it
does not scale to contributors who have no device, and it makes visual
regressions effectively untestable in CI.

This document assesses whether the firmware can be compiled and run on a
desktop host (Linux/macOS) instead, and proposes a design that requires **no
changes to firmware sources**.

**Verdict: feasible, and materially easier than in a typical embedded
codebase.** The reasons are structural and are documented below.

## Why this is tractable

### A host build already exists and runs in CI

`test/` is a CMake + GoogleTest harness that compiles **real firmware sources**
with host GCC/Clang. It is a required CI check (`.github/workflows/ci.yml`, the
`unit-tests` job, gated by `test-status`).

Measured on a clean checkout: **129 tests, 100% passing, ~30 s clean build.**

It already builds, natively, these firmware sources:

- `lib/Epub/Epub/hyphenation/{Hyphenator,LanguageRegistry,LiangHyphenation,HyphenationCommon}.cpp`
- `lib/EpdFont/EpdFont.cpp`
- `lib/Utf8/Utf8.cpp`, `lib/MiniBidi/{minibidi.c,BidiUtils.cpp}`
- `lib/JsonParser/{StreamingJsonParser,ReleaseJsonParser}.cpp`
- `src/util/{OpdsFilename,StringUtils}.cpp`

### The substitution pattern is already invented

`test/minibidi_arabic/stubs/Logging.h` is a no-op header placed earlier on the
include path than the real one, wired up in that suite's `CMakeLists.txt` with
the comment *"no-op Logging.h (real one needs Arduino)"*. The emulator widens
this existing seam; it does not introduce a new mechanism.

### Someone already started this

`CROSSPOINT_EMULATED` appears exactly once in the repository —
`lib/hal/HalGPIO.h:42`, guarding the `InputManager inputMgr;` member. It is
defined by no build flag, so it is currently dead, but the intent is on record.

### The HAL boundary is genuinely respected

SDK headers appear outside `lib/hal/` in exactly **four** places, and all four
are `BoardConfig.h` (`src/main.cpp:2`, `src/SettingsList.h:3`,
`src/activities/settings/SettingsActivity.cpp:3`, `lib/Logging/Logging.cpp:3`).

There is **zero** direct use of `EInkDisplay`, `InputManager`, `SDCardManager`,
`BatteryMonitor`, `Rtc`, or `Imu` anywhere in `src/`. This is enforced by
convention in `.claude/skills/hal-and-abstractions/SKILL.md`.

Consequence: the emulator only has to satisfy ~7 HAL headers plus `BoardConfig`,
not chase SDK calls through 400+ files.

### The framebuffer is a plain byte array

`GfxRenderer::begin()` (`lib/GfxRenderer/GfxRenderer.cpp:119-130`) takes the
framebuffer pointer once and never consults the panel to draw:

```cpp
frameBuffer     = display.getFrameBuffer();
panelWidth      = display.getDisplayWidth();
panelHeight     = display.getDisplayHeight();
panelWidthBytes = display.getDisplayWidthBytes();
frameBufferSize = display.getBufferSize();
```

All drawing routes through `getWriteTarget()` (`GfxRenderer.h:195`). The buffer
is packed 1bpp, `DISPLAY_WIDTH_BYTES * DISPLAY_HEIGHT` ≈ 48 KB. The remaining
`display.*` calls (~20 sites) are all lifecycle/refresh/grayscale-plane
operations, with no per-pixel dependency. Orientation is handled in the
renderer's own coordinate math, so a host viewer gets all four rotations free.

**GfxRenderer is essentially host-ready today.** Given a `HalDisplay` whose
`getFrameBuffer()` returns a heap buffer and whose `displayBuffer()` writes a
PNG, the entire UI renders on desktop.

### Platform contamination is low and concentrated

Of 424 C/C++ files under `src/` + `lib/`, 48 (~12%) directly include an
Arduino/ESP/FreeRTOS/SDK header.

| Library | Contaminated files |
|---|---|
| `lib/Epub` | **1 / 66** (`Epub/css/CssParser.cpp:3` — a *dead* `Arduino.h` include; no `String`/`millis` use) |
| `lib/EpdFont` | **1 / 51** (`FontDecompressor.cpp:3`) |
| `lib/GfxRenderer` | 1 / 8 (`millis()` telemetry only) |
| `lib/expat`, `miniz`, `uzlib`, `MiniBidi`, `Utf8`, `Memory`, `I18n`, `ZipFile`, `FsHelpers`, `JsonParser`, `OpdsParser`, `Txt`, `InflateReader`, `XmlParserUtils` | **0** |

Also notable: `PROGMEM` = 0, `SPIFFS` = 0, `nvs` = 1 (a hardware-detect cache in
`HalGPIO.cpp` only). Fonts are plain `static const uint8_t` arrays.
`EpdFontData.h` is already host-aware — it has an explicit MSVC branch commented
*"MSVC (host unit tests) has no equivalent attribute"*.

Persistence is JSON-on-SD through the CRTP `PersistableStore<T>`
(`lib/Serialization/PersistableStore.h:86`), not NVS or a flash filesystem — so
settings/state work on a host with ordinary file I/O.

### Multi-board precedent exists

The `sticky` environment in `platformio.ini` already targets a different MCU
family (ESP32-S3) and a different panel (SSD1677 + GT911 touch) behind the same
HAL, using runtime geometry rather than compile-time constants in hot paths.
`ROADMAP.md:31` explicitly targets ESP32 hardware beyond Xteink. A `host`
"board" is architecturally the same class of change.

## Proposed design: zero firmware changes

The key structural insight is that **almost nothing needs shadowing**. Every
SDK/Arduino header the firmware includes (`Arduino.h`, `Print.h`,
`EInkDisplay.h`, `InputManager.h`, `SDCardManager.h`, `BoardConfig.h`,
`common/FsApiConstants.h`, `freertos/semphr.h`) is supplied by the toolchain or
the SDK submodule — **none of which exist on a host**. Providing them in a `sim/`
tree is therefore purely additive, filling a void rather than overriding
anything.

The one true override is `Logging.h`, and even that is clean: files include it
as `#include <Logging.h>`, which resolves only if `lib/Logging` is on the
include path. Simply putting `sim/stubs` on the path and omitting `lib/Logging`
selects the stub unambiguously — exactly what `test/minibidi_arabic` does today.

### Architecture

```
real HAL headers  +  substituted HAL .cpp files  +  shim SDK headers
```

- **Keep the real `lib/hal/*.h`.** These declare the exact API the app layer
  compiles against, so the host build cannot silently drift from firmware.
- **Do not compile `lib/hal/*.cpp`.** Provide `sim/hal/` implementations of the
  same declared classes.
- **Provide `sim/shims/` SDK headers** so the real HAL headers parse.

This works because of specific existing design choices:

| Obstacle | Why it is surmountable without editing firmware |
|---|---|
| `HalDisplay` holds `EInkDisplay einkDisplay;` **by value**, and derives `DISPLAY_WIDTH` from `EInkDisplay::DISPLAY_WIDTH` | The shim `EInkDisplay.h` supplies those constants and a heap framebuffer. No virtual dispatch needed. |
| `HalStorage` leaks Arduino `String`, `Print`, `oflag_t`, `SemaphoreHandle_t`; `HalFile : public Print` | All of these come from shim headers. Critically, `HalFile::Impl` is **pimpl'd into the .cpp** (`HalStorage.cpp:60-120`), so the substituted `sim/hal/HalStorage.cpp` can define `Impl` as a POSIX `FILE*` freely. |
| `Logging.h` has 83 includers and hard-depends on `Arduino.h`/`HWCDC` | Header-only stub on the include path; `lib/Logging/Logging.cpp` is simply not compiled. |
| Generated i18n tables are not checked in | `scripts/gen_i18n.py` is plain Python with no PlatformIO dependency — run it as a CMake `add_custom_command`. |

### Staged plan

**Stage 1 — headless render harness.** Host CMake build (reusing
`test/CMakeLists.txt` conventions), `sim/` shims, `HalStorage` on POSIX I/O
rooted at a local `sdcard/` directory, and `displayBuffer()` writing PNG/PGM.
Drive `lib/Epub` → `GfxRenderer` directly from a small CLI.

This deliberately **bypasses `ActivityManager`**, which avoids the thread port
entirely (see Risks). It is where most of the value is: the whole
parse → layout → paginate → render pipeline becomes scriptable and diffable.

It also gives a home to fixtures that are currently orphaned — `test/epubs/`
contains ten purpose-built EPUBs (tables, PNG/JPEG images, supsub, ligatures,
text decorations, section breaks) and `test/language/RTL/` holds
device-screenshot golden BMPs. **Neither is referenced by any CMakeLists or
script today.** Golden-image regression testing is the natural payoff.

**Stage 2 — interactive simulator.** SDL window, keyboard → button mapping via
`InputManager` shim, and porting `ActivityManager`'s render task. Sequenced
second because it needs a new system dependency and carries the one real
rewrite.

## Risks and open questions

1. **`freeink-sdk/` is an uninitialized submodule — the directory is empty.**
   The firmware cannot currently be built from a fresh clone without
   `git submodule update --init --recursive`. Consequently, the SDK API surface
   assumed by the shims in this document was **reconstructed from HAL call
   sites, not read from source.** The shim headers must be validated against the
   real SDK before Stage 1 is considered done. (Conversely: a shimmed host build
   does not need the submodule at all, which is a minor side benefit.)

2. **`ActivityManager` is the one genuinely threaded component.** It runs
   rendering on a pinned FreeRTOS task (`ActivityManager.cpp:24-65`) with a
   `SemaphoreHandle_t`-backed `RenderLock` (`ActivityManager.cpp:324-355`) and
   uses `taskENTER_CRITICAL` + task notifications in `requestUpdateAndWait()`.
   This maps onto `std::thread`/`std::mutex`/`std::condition_variable`, but it is
   a real ~120-line rewrite and is the largest single app-layer item. Stage 1
   avoids it; Stage 2 cannot.

3. **Arduino `String` appears in 57 files**, including `HalStorage`'s public
   signature. The shim must be faithful enough for those call sites; a
   `std::string`-backed subset is likely sufficient but needs auditing.

4. **Fidelity is not guaranteed.** A host build has different word size,
   alignment behaviour, heap characteristics, and no 380 KB ceiling. It will
   **not** catch OOM, fragmentation, stack overflow, or RISC-V alignment faults.
   It is a tool for logic and visual correctness, not a substitute for on-device
   testing. Mirroring `-fno-exceptions` and `-std=gnu++2a` in the host build
   keeps behaviour closer to honest.

5. **Maintenance burden.** The shims are a second surface that can drift from
   the SDK. Keeping the *real* HAL headers (rather than reimplementing them) is
   the main mitigation, since API drift then shows up as a host compile error.

6. **`ObfuscationUtils.cpp:5`** includes `<esp_mac.h>` and derives its key from
   the device MAC, so stored credentials are not portable between host and
   device. Needs a key-source shim.

## Verification

Once Stage 1 exists, it should be verifiable by:

```bash
cmake -S sim -B build/sim -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/sim
./build/sim/crosspoint-sim --epub test/epubs/test_tables.epub --page 1 --out /tmp/p1.png
```

and, as a regression gate, by rendering the `test/epubs/` corpus and diffing
against committed golden images — runnable in the existing CI `unit-tests` job
with no new infrastructure.
