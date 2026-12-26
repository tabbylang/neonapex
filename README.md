# Neon Apex GPU Career

Neon Apex is a Tabby/WGSL GPU arcade racer. The CPU owns career state, driving, AI traffic, collisions and HUD; a Metal/WGPU compute shader traces the 640×360 frame on the selected hardware GPU. The game also uses Tabby's `audio` standard library for procedural engine, throttle, brake, collision, overtake, pause and finish sounds.

The renderer is a bounded real-time geometric ray tracer, not an offline multi-sample path tracer. It supports configurable primary-ray samples, reflection bounces and shadow samples. The scene uses world-space road geometry with continuous track curvature, lane markings, shoulders, guard rails, overhead gantries, lamps, buildings, trees, distant terrain, and modeled player/AI cars with coachwork, glass, wheels and lights. Neon Coast, Storm Circuit and Canyon Overdrive use different sky, lighting, wet-road and atmospheric treatments. Audio is synthesized procedurally through Tabby's `audio` standard library; no external sound samples are required.

## Run

```bash
cd /Users/mima1234/tabby-racer
export TABBY_BIN="$HOME/.tabby/bin"
export TABBY_LIB="$HOME/.tabby/lib"
export PATH="$TABBY_BIN:$PATH"
tabby run main.manifest
```

The packaged program is produced by:

```bash
tabby build main.manifest
```

## Controls

- `Enter` / **START CAREER** — start the currently unlocked stage
- `W` / `↑` — throttle
- `S` / `↓` — brake
- `A` / `←`, `D` / `→` — move between lanes; the car remains forward-facing and follows the road automatically
- `Space` — pause/resume
- `R` — restart the current stage
- `Esc` — return to the menu; press it again on the menu to quit

## Career stages

1. **Neon Coast** — two laps, balanced traffic and warm coastal colors
2. **Storm Circuit** — two laps, faster traffic, rain streaks and darker scenery
3. **Canyon Overdrive** — three laps, fastest traffic, dust effects and sunset colors

Finish a stage to unlock the next one. The results view reports time, position, score and overtakes. Career progress lasts for the session; **RESET CAREER** starts again from stage one.

## Render diagnostics and quality controls

The in-frame HUD uses a GPU bitmap font atlas. CPU code builds fixed-format ASCII glyph instances for status and control strings; WGSL reads the glyph rectangles and colors from a storage-buffer atlas while compositing the text over the ray-traced frame. This keeps the text inside the GPU image without requiring a high-level GPU text API. The current atlas intentionally covers the short ASCII HUD vocabulary rather than arbitrary Unicode fonts.

The current in-frame display also includes a compact live route map in the upper-right corner, showing the curved course and relative player/AI positions. The status line now sits inside the game image's lower overlay, above a separate in-frame `SPEED <value> KMH` readout and the control legend; the old GUI status/hint labels remain hidden. The speed readout is rendered inside the GPU frame as `SPEED <value> KMH` and is updated from the simulation speed every frame. The renderer adds start/countdown, impact/damage and finish pulses; the finish state is presented as a blue/orange completion flash while the vehicle damage state uses red edge/crack effects.

Neon Coast uses a clear blue daytime sky, while Canyon Overdrive uses a stronger orange-red sunset gradient and sun disk. Atmospheric fog is kept light in the first and third stages, with Storm Circuit retaining denser weather haze.

The simulation speed is limited to `-20 KMH` reverse through `160 KMH` forward (`speed × 120` in the HUD). `W` / `↑` adds throttle in discrete steps; when the throttle key is released, the car coasts and gradually decelerates to `0 KMH` instead of receiving automatic forward acceleration. Collision deceleration remains stronger for immediate feedback.
- **REFLECTIONS** — 0–2 bounded reflection bounces. `0` disables secondary reflection rays.
- **SHADOWS** — 0–4 shadow samples. `0` disables shadow queries; higher values average a small set of hard-shadow directions.

Changes take effect immediately and are useful for comparing image quality and GPU cost. These are diagnostic controls rather than quality presets: increasing all three can reduce throughput substantially. The tested high setting (`4 / 2 / 4`) displayed approximately 30 FPS and 28 ms frame time during a short live run on Apple M4 / Metal; this is an observation, not a long-run benchmark.

## Project structure

The project now uses small local Tabby modules while preserving the existing GPU renderer and career flow:

- `main.tb` — application entry point, GUI callbacks, career loop and frame orchestration.
- `track.tb` — road-center calculation and the shared player/track coordinate contract.
- `renderer.tb` — WGSL shader source and GPU scene rendering implementation.
- `sound.tb` — procedural audio adapter built on Tabby's `audio` standard library.

The player uses the shared lane-only arcade coordinate contract: each tick derives world X as `road_center + lane_offset × lane_width` and clamps the lane to the drivable corridor. AI vehicles follow the authored road curve and the player's heading remains forward-facing. `main.manifest` packages each local module into the `.t` artifact.


The game requires a hardware adapter exposed by Tabby's `gpu` standard library. The tested machine is Apple M4 / Metal. The live HUD reports `Apple M4 / metal`. The shader receives live player and AI positions, steering state, damage state, quality settings, glyph instances and a bitmap font atlas through GPU storage/uniform buffers and renders the complete frame on the GPU. Output remains fixed at 640×360 for predictable compatibility.

If startup reports `GPU_UNAVAILABLE`, confirm that the Tabby GPU plugin and `stdlib/gpu` are installed and that `TABBY_BIN` points to the toolchain directory.

## Sound

The soundtrack uses a small layered synth arrangement rather than a single sustained tone. The global menu theme has a repeating four-bar progression with bass, harmony and a soft pulse; each race stage adds a theme-specific lead, bass movement and accent rhythm. Neon Coast is bright, Storm Circuit is darker and lower, and Canyon Overdrive is warmer and higher. All voices are persistent reusable nodes updated by the game clock, so the music remains continuous without creating nodes during play.

## Verification

Version 0.4 was built and driven through the real GUI automation endpoint on Apple M4 / Metal. Verified states include the menu, countdown, live Neon Coast race, steering/throttle/brake input, collision feedback, pause/resume, restart, return to menu, quality slider updates, procedural audio initialization and clean Escape exit. The process printed `Program finished.` and left no automation token.

The FPS label is calculated from completed GPU frames over a rolling half-second window. `FRAME` is the measured synchronous GPU write/dispatch/readback/update duration for the latest frame.
