# Chip8-Emulator-in-Rust
This is a toy implementation of Aquova's Chip8 Emulator in Rust, with added features for registering beeps and hence, producing sounds. A WebAssembly translation of the project will be added later, alongside minor improvements. It is to be noted that this project requires slight SDL modifications to the folder structure, which shall be explained below. 

## Built for SDL2-2.32-10 (x86_64-pc-windows-gnu)

## Table of Contents
- [Architecture](#architecture)
- [Project Layout](#project-layout)
- [Controls & Key Mapping](#controls--key-mapping)
- [Timers, Audio & Frame Pacing](#timers-audio--frame-pacing)
- [Windows GNU Build & Linking Setup](#windows-gnu-build--linking-setup)
- [Running & Tested ROMs](#running--tested-roms)
- [Troubleshooting & Debugging Notes](#troubleshooting--debugging-notes)
- [Roadmap & Future Improvements](#roadmap--future-improvements)
  

## Architecture

Aquova's guide decided upon a modular architecture, wherein the `chip8_core` module, containing primarily the library files, is kept separate from the `desktop` module, thus keeping the emulator core portable and testable while letting the frontend own hardware/driver lifetimes.

```text
+--------------------------------------+        +---------------------------------------+
|               desktop                |        |              chip8_core               |
|                                      |        |                                       |
|  EventPump (KeyDown / KeyUp)         | -----> |  keypress(key, pressed)               |
|  'gameloop                           | -----> |  tick() x TICKS_PER_FRAME             |                                                                                                                |        |  tick_timers() -> bool (st == 1)      |
|  beep_until latch (BEEP_DURATION)    | <----- |                                       |
|  AudioDevice<SquareWave> (device)    |        |  framebuffer / display state          |
|  draw_screen(&chip8, &mut canvas)    | <----- |                                       |
+--------------------------------------+        +---------------------------------------+
```

- **Input boundary**: Here, the `desktop` module maps the `sdl2::keyboard::Keycode` values to CHIP-8 hex keys (`0x0..=0xF`) via the `key2btn` function, and calls `chip8.keypress(k, true)` on press and `chip8.keypress(k, false)` on release.
- **Execution boundary**: Each iteration of `'gameloop` runs `TICKS_PER_FRAME` CPU ticks, calls `chip8.tick_timers()` once, updates the audio latch, renders the display, and sleeps for the remainder of the frame budget.
- **Audio boundary**: `chip8_core` does not import `sdl2::audio`. Instead, `tick_timers()` returns a `bool` on the transition where `st == 1`, and `desktop` owns the `AudioDevice` instance (`device`) for the lifetime of the loop.
  

## Project Layout

Chip8/
├── Cargo.toml                  # Workspace / crate configuration (if workspace-based)
├── chip8_core/
│   └── src/
│       └── lib.rs              # Emu / Chip8 state, opcodes, keypress, tick_timers()
└── desktop/
    ├── .cargo/
    │   └── config.toml         # Cargo rustflags / MinGW SDL2 linker configuration
    ├── Cargo.toml              # Depends on chip8_core and sdl2
    ├── src/
    │   └── main.rs             # Window, canvas, SquareWave, device, key2btn, 'gameloop
    └── target/
        └── debug/
            └── SDL2.dll        # Runtime DLL for x86_64-pc-windows-gnu builds

## ---> The config.toml file must be updated as follows:

[target.x86_64-pc-windows-gnu]
rustflags = ["-L", "native=C:/Path/to/SDL2/x86-64/library"]


## Controls & Key Mapping

The emulator uses the standard QWERTY-to-CHIP-8 hex keypad mapping in `key2btn`:

| Physical Key | CHIP-8 Hex Key | Typical ROM Usage |
| :--- | :--- | :--- |
| `1` | `0x1` | Top-left hex key |
| `2` | `0x2` | Top hex key |
| `3` | `0x3` | Top-right hex key |
| `4` | `0xC` | Row 1 right |
| `Q` | `0x4` | *Space Invaders*: move left |
| `W` | `0x5` | *Space Invaders*: start / shoot |
| `E` | `0x6` | *Space Invaders*: move right |
| `R` | `0xD` | Row 2 right |
| `A` | `0x7` | Row 3 left |
| `S` | `0x8` | Row 3 |
| `D` | `0x9` | Row 3 |
| `F` | `0xE` | Row 3 right |
| `Z` | `0xA` | Row 4 left |
| `X` | `0x0` | Row 4 |
| `C` | `0xB` | Row 4 |
| `V` | `0xF` | Row 4 right |
| `Esc` | — | Exit `'gameloop` and quit |

Both `Event::KeyDown` and `Event::KeyUp` must be wired so keys do not remain stuck.

## Timers, Audio & Frame Pacing

### Timer Contract (`chip8_core`)

`tick_timers(&mut self) -> bool` decrements `dt` (delay timer) and `st` (sound timer) once per frame when greater than `0`, returning `true` on the tick where `self.st == 1` (before decrementing to `0`).

### Latching Square-Wave Audio (`desktop`)

- **Callback**: `SquareWave` implements `sdl2::audio::AudioCallback` (`type Channel = f32`), oscillating between `+volume` and `-volume` at a target frequency (e.g., `440 Hz` at `44_100 Hz` mono, amplitude `0.15`).
- **Device lifetime**: Open the stream once before `'gameloop` into a mutable binding (`let mut device = ...`) so SDL keeps the audio callback thread alive.
- **Audio latching (`beep_until`)**: Because an `sdl2::audio::AudioDevice` starts paused and a single ~16.67 ms frame can be too short for a clear tone (or cause clicks if toggled rapidly), latching `beep_until: Option<Instant>` with `BEEP_DURATION` (e.g., `100 ms`) keeps `device.resume()` active for a consistent audible burst before resetting to `None` and calling `device.pause()`.


## Windows GNU Build & Linking Setup

Target triple: `x86_64-pc-windows-gnu`.

1. Obtain the SDL2 MinGW development archive (for example, `SDL2-2.32.10-mingw.tar.gz`) and extract the `x86_64-w64-mingw32` files.
2. Configure Cargo's `rustflags` / native library search configuration to point at the MinGW `lib` directory so the import libraries link cleanly.
3. Copy `SDL2.dll` from `x86_64-w64-mingw32/bin/` next to the built binary (for example, `desktop/target/debug/`).
4. Build and run with a ROM path.
5. DO NOT MISS THE DEPENDENCY LINKING (will save a lot of headache).

```powershell
cargo run --manifest-path desktop/Cargo.toml -- path\to\ROM
```

## Running & Tested ROMs

- **`15PUZZLE`**: Validates display scaling, sprite drawing, and hex keypad input.
- **`INVADERS`**: Validates title screen rendering, `tick_timers()` refresh cadence, and `Q` / `W` / `E` controls.
- **`PONG`**: Validates ball/paddle physics and collision-triggered square-wave audio.

## Troubleshooting & Debugging Notes

- **Erratic ball movement in *Pong***: A 60Hz frame pacing mod may solve this, though I haven't tested it yet.
  
## Roadmap & Future Improvements

- Configurable `BEEP_DURATION`, tone frequency, and volume.
- 60 HZ Frame Pacing
- Optional CHIP-8 quirk toggles (shift, load/store, collision/clipping).
- Release-profile packaging steps (`target/release/SDL2.dll`) and unit tests for `chip8_core` timers and opcodes.
- XO and Super-Chip8 Extensions of the Instruction Set.
