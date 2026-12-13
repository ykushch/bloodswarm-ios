# Bloodswarm iOS: native port plan

Status: draft 1, written against the web game at `ykushch/bloodswarm` commit `60446c6` (Bloodswarm 3.1).

This document plans a native rewrite of Bloodswarm for iPhone in Swift and Metal, aimed at maximum performance. The web game stays the reference: it defines how the game plays, looks and sounds. This repository holds the native version and the tools that check it against the reference.

## Contents

1. [Goals and non-goals](#1-goals-and-non-goals)
2. [Platform targets](#2-platform-targets)
3. [What we are porting](#3-what-we-are-porting)
4. [Architecture](#4-architecture)
5. [Simulation core](#5-simulation-core)
6. [Parity testing against the web game](#6-parity-testing-against-the-web-game)
7. [Content pipeline](#7-content-pipeline)
8. [Rendering with Metal](#8-rendering-with-metal)
9. [The 2D layers: Canvas 2D on Metal](#9-the-2d-layers-canvas-2d-on-metal)
10. [Audio](#10-audio)
11. [Input and haptics](#11-input-and-haptics)
12. [HUD, menus and screens](#12-hud-menus-and-screens)
13. [App platform concerns](#13-app-platform-concerns)
14. [Performance budgets and device tiers](#14-performance-budgets-and-device-tiers)
15. [Repository layout, toolchain and CI](#15-repository-layout-toolchain-and-ci)
16. [Milestones](#16-milestones)
17. [Risks](#17-risks)
18. [Open decisions](#18-open-decisions)

---

## 1. Goals and non-goals

**Goals**

- Run Bloodswarm natively on iPhone with steady frame pacing at the display's full refresh rate: 120 Hz on ProMotion phones such as the iPhone 14 Pro, 60 Hz elsewhere.
- Render at native resolution or close to it. On an iPhone the web build renders at CSS pixels, one third of the panel resolution in each axis, so this is the biggest visible improvement.
- Keep gameplay identical to the web reference: same numbers, same AI, same weapons, same waves. The simulation must pass replay tests against the JavaScript game.
- Keep the look and sound recognisably identical: same shaders, tone curve, grain, mixer graph and samples.
- Make each layer testable on its own. The simulation core and the audio DSP must build and test on Linux, so most of the porting can happen without a Mac.

**Non-goals for version 1**

- New gameplay. Gameplay changes land in the web game first, then get ported. See [the upstream sync policy](#56-tracking-upstream-changes).
- Android, macOS-native or a shared C++ engine. Swift plus Metal is the target. iPad comes after iPhone ([open decision](#18-open-decisions)).
- Online features beyond Game Center.
- The trailer and capture tools in `trailer/`. They stay web-only.

---

## 2. Platform targets

### 2.1 Minimum iOS version: iOS 17

| Minimum | Oldest iPhones | Why or why not |
| --- | --- | --- |
| iOS 16 | iPhone 8 / X (A11, 2017) | No `CAMetalDisplayLink`, and A11 is too weak for the Live pipeline. Not worth the workarounds. |
| **iOS 17 (chosen)** | **iPhone XS / XR (A12, 2018)** | Adds `CAMetalDisplayLink`, the right frame-pacing primitive for a 120 Hz game. Also brings modern Swift concurrency and the Observation framework for UI. Covers the large majority of active iPhones. |
| iOS 18 | iPhone XS / XR | Same devices as 17. No feature we need. |
| iOS 26 | iPhone 11 (A13, 2019) | Drops A12. Fall back to this only if A12 can't hold 60 fps on the lowest quality tier. |

Apple also requires App Store builds to use the current SDK and Xcode, whatever the deployment target. That's a build-machine requirement, not a device one.

### 2.2 Device tiers

The quality presets come from measured GPU frame time and thermal state, not from model names. The tiers below are starting assumptions to confirm on hardware.

| Tier | Chips | Example phones | Target |
| --- | --- | --- | --- |
| Low | A12, A13 | XS, XR, 11 | 60 fps, Live at reduced resolution, or Baked |
| Mid | A14, A15 | 12, 13, SE 3 | 60 fps Live, or 120 fps on 13 Pro at reduced resolution |
| High | A16 and newer | 14 Pro (your phone), 15, 16, 17 | 120 fps Live on ProMotion, high internal resolution |

The iPhone 14 Pro (A16, 6 GB RAM, 2556 × 1179 panel at 3× scale, 852 × 393 points, ProMotion up to 120 Hz) is the primary development device. We also need one A12 or A13 phone to test the floor.

### 2.3 Orientation

The web game supports portrait and landscape. `viewScale` in `src/arena.js` handles any aspect ratio, and `mobile.mjs` tests both. Plan: landscape-first, with portrait supported ([open decision](#18-open-decisions)).

---

## 3. What we are porting

The web game is about 5,800 lines of dense JavaScript (about 250 KB, lines up to 219 characters), plus 26 KB of CSS, about 10 KB of GLSL and 4 KB of C++. Measured by bytes, it's a bigger program than the line count suggests.

| Subsystem | Web files (size) | What it does | Native target |
| --- | --- | --- | --- |
| Simulation | `game.js` 31 K, `sites.js` 9.6 K, `tank.js` 6.3 K, `arsenal.js` 4.6 K, `city.js` 3.5 K, `ashborn.js` 2.9 K, `infected.js` 1.4 K, `arena.js` 0.7 K | Fixed-step game logic at 120 Hz. No DOM dependencies: `balance.mjs` already runs it in Node. | `BloodswarmCore` Swift package, no Apple frameworks, Linux-testable |
| 3D renderer | `engine.js` 8 K, `models.js` 10.7 K, `scenery.js` 6.8 K, `materials.js` 6 K, GLSL ×4 about 10 K | Three.js on WebGL 2: HDR scene, GGX lighting, fog at reduced resolution, bloom and filmic resolve, instanced creatures and props | Metal renderer, hand-ported shaders |
| Light solver | `gi.cpp` 4.1 K, `radiosity.js` 2.2 K | Three-bounce diffuse radiosity on a 208 × 136 grid, compiled to WebAssembly | Same C++, compiled natively and run on a worker thread |
| 2D presentation | `render.js` 22.7 K, `city-art.js` 18 K, `ordnance.js` 15.1 K, `gore.js` 8 K, `ruins.js` 7 K, `tank-view.js` 6.3 K, `suit.js` 5.4 K, `cinema.js` 4.9 K, `collapse.js` 4.5 K | Canvas 2D: floor decals, gore, particles, explosions, debris, rain, labels, telegraphs, cached procedural art | Metal 2D batcher for per-frame work. Core Graphics or offline baking for cached art. |
| Audio | `mixer.js` 20.4 K, audio parts of `interface.js` | Web Audio graph with buses, convolution reverb, two compressors and a soft limiter. Procedural music and UI sounds from oscillators. A 240-second sample bank. | Custom real-time DSP engine |
| UI | `main.js` 18.4 K, `interface.js` 7.6 K, `armory.js` 5.4 K, `map.js` 3.4 K, `guide.js` 2 K, `page.html` 3.5 K, `style.css` 26.4 K | DOM HUD updated every frame, modal screens, touch sticks, settings, persistence | Metal-drawn HUD; SwiftUI menus |
| Assets | 8 generated PNGs (20 MB), `yard.webp` 5824 × 3808 (3.9 MB), `combat.pcm` (21 MB) + `cues.json`, 3 font families | Creature, suit and cover art, the prelit terrain atlas, the sample bank | Converted by the bake tools (§7) |

### 3.1 How the web frame works today

Read from `main.js`, `render.js`, `models.js` and `engine.js`. Native parity depends on matching this order.

1. **Simulation.** `requestAnimationFrame` computes `dt`, clamped to 0.1 s, and scales it by `cinemaRate()` for slow motion. It then runs `game.step(1/120, input())` until the accumulator drains, which can mean up to 12 steps a frame. Input is sampled again for every step.
2. **Events.** During `step`, the simulation calls `event(id, data)` synchronously. That feeds `effect()` (particles, stains, shake, camera cues), `combatAudio()` and the HUD messages.
3. **Camera.** `render()` advances the cinematic camera, eases the zoom and position, clamps to the field and adds shake jitter.
4. **Floor layer.** A full-screen Canvas 2D (`#floor`) gets roads, the gore stain layer (a 4576 × 2992 canvas at 11 px/m, scaled and blitted every frame), city floor, yard floor, building wake, ground effects, enemy shadows and telegraph markers. In Live mode this canvas is hidden. Instead it is uploaded every frame as a texture (`decals.needsUpdate = true`) and sampled by the ground shader.
5. **3D scene.** Three.js draws the ground plane, instanced scenery, buildings, creature batches (20 rigs) and the hero into an HDR target (RGBA16F when `EXT_color_buffer_float` exists, otherwise packed RGBA8) with a depth texture.
6. **Fog.** A full-screen pass at 1/3 resolution (1/4 on touch devices) reconstructs surfaces from depth and integrates haze.
7. **Resolve.** A full-screen pass applies the shockwave lens, an 8-tap bloom from the fog buffer, the filmic curve, slight desaturation, `pow(c, 0.45455)` and film grain.
8. **FX layer.** A second full-screen Canvas 2D (`#fx`) gets city wake, building info, weather and embers, drops with labels, the boss arrow, stun glows, health bars, dash trails, gore chunks, the tank, combat effects, debris, impacts, arcs, acid, the reload arc, particles and the touch sticks or crosshair.
9. **HUD.** DOM elements are written only when their value changes.

The web build sizes its canvases in CSS pixels and never sets a device pixel ratio. On touch devices it also caps the scene at 0.99 MP, drops to 7 lights instead of 16 and 5 fog steps instead of 8. On an iPhone 14 Pro that means roughly 852 × 393 pixels upscaled 3×. Native rendering at or near 2556 × 1179 is about 9× the pixels, so the GPU budget has to be planned (§8.6).

---

## 4. Architecture

### 4.1 Layers

```
┌──────────────────────────────────────────────────────────────────┐
│ App (UIKit host + SwiftUI menus)                                 │
│  lifecycle · settings · Game Center · haptics · controllers      │
├───────────────┬───────────────────────┬──────────────────────────┤
│ Input         │ Presentation          │ Audio engine             │
│ touch sticks  │ camera (Cinema)       │ real-time DSP graph      │
│ controllers   │ particles, stains,    │ voices, buses, reverb,   │
│ snapshot per  │ shake, messages       │ compressors, music synth │
│ sim step      │ (own RNG stream)      │ (lock-free command queue)│
├───────────────┴───────────┬───────────┴──────────────────────────┤
│ Renderer (Metal)          │ BloodswarmCore (pure Swift)          │
│ 3D passes · 2D batcher    │ Run · Yard · AI · weapons · tank     │
│ HUD · upscaler            │ events out · DetMath · seeded RNG    │
├───────────────────────────┴──────────────────────────────────────┤
│ Native C/C++: radiosity solver (gi.cpp) · fdlibm (DetMath)       │
└──────────────────────────────────────────────────────────────────┘
```

**Rules**

- `BloodswarmCore` imports nothing from Apple: no Foundation in hot paths, no UIKit, no Metal. It builds and runs on Linux.
- The simulation never reads presentation state. In the web game, presentation writes back into simulation objects in a few places, and those move to the presentation layer (§5.5).
- Events are typed values in a per-step buffer, not synchronous callbacks. Presentation and audio drain the buffer after each step, in order. This keeps the order the web game produces while removing the re-entrancy.

### 4.2 Threads

| Thread | Work |
| --- | --- |
| Main | UIKit events, SwiftUI menus, lifecycle. Writes touch state into an atomic input snapshot. |
| Render | Driven by `CAMetalDisplayLink`. Runs the fixed-step simulation, drains events into presentation and audio, encodes the frame. Simulation and render share a thread, as in the web game, so neither has to lock against the other. |
| GI worker | Runs the radiosity solve at most every 120 ms of game time and hands over a double-buffered 208 × 136 result. |
| Audio real-time | The DSP render callback. No locks, no allocation, no Swift runtime calls that might take locks. Receives commands through a single-producer, single-consumer ring buffer. |

If profiling shows that simulation and encoding together don't fit one frame on the low tier, the fallback is to run the simulation one frame ahead on a separate thread with snapshot double-buffering. We don't start there, because it adds a frame of latency and complexity.

### 4.3 Language choices

- **Swift** for the simulation, presentation, renderer host, app and UI. Hot loops use `ContiguousArray` of structs, `withUnsafeMutableBufferPointer`, `final` classes, no existentials and no closure captures. Bounds checks stay on in debug builds and come off in a few profiled loops only.
- **C++** for the radiosity solver (already C++), the deterministic math library (fdlibm is C) and the audio DSP kernel. Real-time-safe DSP is easier to guarantee in C++ than in Swift, and C++ makes the DSP testable on Linux with no Swift runtime concerns.
- **Metal Shading Language** for all shaders.

---

## 5. Simulation core

### 5.1 Scope

Port `game.js`, `sites.js` (`Yard`, `sequence`, `clearance`, `makeSite`, `power`), `tank.js`, `arsenal.js`, `ashborn.js`, `infected.js`, `city.js` and `arena.js`. Also port the data tables: `stats`, `guns`, `profiles`, `loot`, `perks`, `weaponDrops`, `specialGuns`, `ashStats`, `infectionStats` and the site layouts.

### 5.2 Representing the JavaScript data model

The web game uses dynamic objects with ad-hoc fields. The Swift port needs explicit types and must not change behaviour while doing it.

- **Enemies** become structs in a reference-type store (`final class EnemyStore`) with stable indices. Optional fields that only some types use (`plate`, `zone`, `reach`, `detonated`, `windup`, `charge`, `stun`, `chill`, `pushUntil`, `sprint`, `rammed`) become real fields with the JavaScript default (`undefined` behaves as falsy or `NaN` depending on use, so each one needs checking).
- **Object identity.** The web code compares objects (`e === o`, `b.hit.has(e)`, `direct.some(hit => hit.e === e)`). Native uses entity IDs. `bullet.hit`, a `Set` of enemies and props, becomes a small inline array of tagged IDs.
- **Mixed hit lists.** `projectile()` and `discharge()` put enemies and props (`e.surface`) in one list. Native uses `enum Target { case enemy(Int), prop(Int) }`.
- **Events.** `this.event(id, data)` with 39 string IDs becomes `enum GameEvent` with typed payloads. Payload snapshots must copy the values the web passes by reference where consumers read them later.
- **`counts`, `mods`** (objects keyed by integer) become fixed arrays of 15. JavaScript iterates integer keys in ascending order, and the pause screen relies on that order.

### 5.3 JavaScript semantics that change behaviour if ported naively

These are the traps. Each gets a unit test.

1. **Filter-and-reassign loses late pushes.** `this.drops = this.drops.filter(d => … this.pickup(d) …)`: picking up Shockwave calls `blast()`, which can kill enemies, and a kill can push a new drop. That push lands in the old array, which `filter` doesn't visit, and the reassignment then discards it. The drop is silently lost. Native has to reproduce this for parity. It's probably an upstream bug, so report it, fix it in the web game, then port the fix. Audit every `x = x.filter(...)` (bullets, fields, ions, acid, drops, burrows, spills, streams) for the same pattern.
2. **Iteration and aliasing semantics.** JavaScript `for…of` and index loops that re-read `length` see elements appended during the loop. `filter` doesn't. `Yard.advance` walks `pending` backwards while splicing. Swift `for x in array` iterates a copy, and Swift arrays are values while JavaScript arrays are shared references (`hostiles()` captures `es = this.enemies`). Keep entity lists in reference-type stores, and port each loop with the semantics of the loop it replaces. Note them in comments.
3. **Stable sort.** `Array.prototype.sort` is stable. Swift's `sort` is stable in today's implementation but not guaranteed by its documentation. Use an explicit stable sort, or add an index tie-breaker, wherever ties are possible (hit lists sorted by `t`, light ranking).
4. **Rounding.** `Math.round(-2.5)` is `-2` in JavaScript. Swift's `rounded()` gives `-3`. Port as `floor(x + 0.5)`.
5. **Remainder.** JavaScript `%` on doubles truncates, the same as `truncatingRemainder`. Swift `%` on integers traps on division by zero where JavaScript gives `NaN`.
6. **Infinity and NaN.** `ttl: Infinity`, `pierce: Infinity` (Razorwind), `nextTank = Infinity` in practice mode. These must stay `Double`. Anything stored in an `Int` that could be infinite is a crash.
7. **Typed arrays.** `cells` and `next` are `Int16Array`. Stores wrap to 16 bits and out-of-range writes are silently dropped, where Swift would trap. `next` has `maxHorde + 2` slots. `swarm()` caps enemies plus burrows at `maxHorde`, and the boss spawns outside that cap, so the count peaks at 481. Assert the bound in debug builds.
8. **Short-circuit RNG use.** `this.kills === 10 || R() < .35` only draws a random number when the first test fails. Object literals evaluate fields left to right (`spawn()` draws `walk`, `speed`, `fire`, `seed` in a fixed order). Refactoring for readability must not reorder random draws.
9. **Integer versus double.** `| 0`, `>>> 0`, `Math.imul`, `Math.floor` on negatives, and `Math.max` propagating `NaN`. All of them are small, but each can split a replay.
10. **Default and falsy values.** `p.facing ?? p.a`, `(p.bloody || 0)`, `d.ttl` as a boolean when it's 0, `if (!p.cd)` where `cd` is a double that has been clamped with `Math.max(0, …)`.

### 5.4 Deterministic math (DetMath)

V8 implements `Math.sin`, `cos`, `tan`, `atan`, `atan2`, `exp`, `log`, `pow` and others with its own fdlibm-derived code, and `Math.hypot` with a scaled, compensated sum. Apple's libm can differ in the last bit for some inputs. A crowd of 480 enemies pushing each other is chaotic, so a one-bit difference becomes a different game within seconds.

Plan:

- Vendor fdlibm (Sun's permissive license, the same lineage V8 uses) as a C target. Build `DetMath.sin`, `cos`, `atan2`, `exp`, `pow`, `hypot` and the rest to match V8's code paths, including the exact `hypot` algorithm.
- The simulation uses only DetMath. `sqrt` stays native, because IEEE 754 requires it to be exact.
- Cost: a few nanoseconds per call against vectorised libm, which is negligible next to the rest of the step. The benefit is identical behaviour on Linux CI, the iOS simulator and the device, which also makes bug reports reproducible.
- Rendering, audio and presentation use the fast system math. They don't need to match bit for bit.

### 5.5 Random numbers and presentation coupling

- The web simulation draws from the global, unseeded `Math.random`, and so does presentation (`effect()` → `bits()`, gore, camera jitter, audio take selection). In the browser the streams interleave, so a web run can't be reproduced anyway.
- Native gets separate generators: `simRNG` (seeded per run), `fxRNG`, `audioRNG`. For parity tests, `simRNG` is the same 32-bit LCG `balance.mjs` already patches in (`seed = imul(1664525, seed) + 1013904223 >>> 0`, divided by 2³²).
- `sequence(seed)` from `sites.js` stays as is for layouts, procedural art and noise.
- Writes from presentation into the simulation move out:
  - `p.bloody` (set by the kill effect, decremented in `player()`) → presentation state.
  - `runner.lastPrint` and `runner.stride` (footprints) → presentation state.
  - `game.thunder` (`main.js`) → app or audio state.
  - `view.targetBuilding` (read by `input()` for manual demolition) → input snapshot field.

### 5.6 Tracking upstream changes

The web game keeps moving: 2.4 to 3.1 was one commit. Plan:

- Pin the reference as a git submodule at `reference/bloodswarm`, at a tag (ask for `v3.1.0` to be tagged).
- Keep `docs/PORT_LOG.md`: for each upstream release, the diff that needs porting and the PR that ported it.
- Parity fixtures are regenerated from the pinned commit, so a submodule bump that changes gameplay fails the tests until the port catches up. That's intended.

### 5.7 Performance notes

- Hot spots: `hostiles()` (480 enemies with a 2 m spatial grid for separation), `projectile()` (each bullet tests every enemy, O(bullets × enemies)), `Yard.sweep` and `Yard.collide` (10 m bins in a `Map`), `blast()` and `chain()` linear scans.
- Native first ports these literally. The target is under 1 ms per step at 480 enemies on A12. If a spatial query replaces a linear scan, it has to produce candidates in the original index order before the stable sort by `t`. Otherwise ties resolve differently and parity breaks.
- `Yard.cells` (a JavaScript `Map` keyed by `100 * n + m`) becomes a flat array over the known field bounds.
- No allocation in `step()`. Bullets, fields, ions, acid, drops and burrows live in pooled arrays. JavaScript's `filter`-and-reassign becomes in-place compaction, preserving order.

---

## 6. Parity testing against the web game

The whole port rests on this. Without it, a rewrite drifts from the reference and nobody notices for weeks.

### 6.1 Simulation replays (bit-exact)

1. `tools/trace/record.mjs` (Node, no browser) imports `reference/bloodswarm/src/game.js`. It replaces `Math.random` with the LCG, replaces the transcendental `Math` functions with the same fdlibm build compiled to WebAssembly (so both sides run identical math code), drives a scripted or bot input stream and records each step:
   - a 64-bit hash over the bit patterns of every numeric field of `p`, every enemy, bullet, field, ion, acid, drop and burrow, the tank and changed props;
   - the event stream (`id` plus key payload fields);
   - a full state dump every 120 steps, to locate a divergence.
2. Swift tests replay the same inputs and compare. On mismatch they report the first divergent step, the entity, the field and both values.
3. Scenarios: bot runs of Outpost 07 and Ashfall City to the win or the death; every starting weapon; perk-heavy builds (Split shot, Tungsten core, Chain reaction); tank boarding, ramming, ejection and the 32-second replacement; the Ion Gun's two-pulse timing; vault collapse and core pickup; Gravwell pull; Razorwind return; Cinder sac early detonation; the boss fights.
4. Fixtures are compressed JSON Lines. Regenerating them is one command.

Replacing `Math` functions in the reference only for the harness doesn't change the game's behaviour. It only removes the ±1 ulp noise between engines. If a bit-exact match proves impossible for some function, the fallback is tolerance-based comparison over short windows with resynchronisation from full dumps. That's weaker, and it is a documented risk (§17).

### 6.2 Ported unit tests

The existing Node tests that don't need a browser get ported one to one to Swift Testing: `dynamics.mjs`, `weapons.mjs`, `balance.mjs` and the simulation parts of `yard-test.mjs`, `city-test.mjs`, `arsenal-test.mjs`, `tank-test.mjs` and `suits-test.mjs`. Browser-driven tests (`test.mjs`, `mobile.mjs`, `city-ui.mjs`, `vehicle-ui.mjs`, `armory-test.mjs`) become XCUITest flows later.

### 6.3 Rendering comparisons (perceptual)

- `tools/trace/snapshot.mjs` saves a full game state at chosen moments of a replay. Playwright then renders that state in Chromium with WebGL 2 at a fixed size, with grain and shake off.
- The native app has a debug launch argument that loads the same state, renders one frame at the same size and writes a PNG.
- Compare with SSIM and a per-pass threshold. The resolve pass can be compared tightly, and particles loosely because their random streams differ.
- Run per pass where possible (scene only, fog only, FX only) so a regression points at one shader.

### 6.4 Audio comparisons (perceptual)

Replay the same event script into the web `Mixer` in an `OfflineAudioContext` (Chromium) and into the native engine offline. Compare integrated loudness, true peak, and loudness per octave band over time, within tolerance. Then listen on device. The compressors won't match sample for sample unless we port Chromium's algorithm exactly (§10.3).

---

## 7. Content pipeline

### 7.1 Sources

| Source | Size | Use |
| --- | --- | --- |
| `generated_images/exec-*.png` ×8 | 1254² to 1672 × 941, 20 MB | Creature atlases (pack, queen, invasion, ashborn), suits, cover art, salvage, ground concrete |
| `src/yard.webp` | 5824 × 3808 (14 px/m), 3.9 MB | Baked mode's prelit terrain atlas |
| `src/combat.pcm` + `src/cues.json` | 21 MB, 16-bit mono at 44.1 kHz, about 240 s | 100 cues, 277 takes, addressed by sample offset and length |
| `audio/*.wav` + `design_audio.py` | 4.2 MB | Sources the bank is built from |
| Fontsource Anton, Barlow Condensed, IBM Plex Mono | | Head, Cond and Mono fonts |

### 7.2 Procedural art to bake offline

Much of the web game's art is drawn at runtime with Canvas 2D. Anything deterministic (seeded with `sequence(...)`) or drawn once and cached gets baked by a headless-Chromium exporter (`tools/bake/`, Node + Playwright against the pinned reference). It runs on Linux, the same way the web repo's own `bake.mjs` does.

| Art | Web source | Notes |
| --- | --- | --- |
| Noise texture 256² | `engine.js` `noiseTexture()` (seed 711) | Or port: it's 20 lines |
| Matted creature atlases | `models.js` `atlasFor()` (alpha-matte pass) | Bake the processed RGBA once |
| Creature tiles 192² and blurred shadow silhouettes | `tileFor()`, `render.js` `shadow()` (`blur(2.6px) brightness(0)`) | One per type, plus suit variants (§7.4) |
| Building materials atlas | `materials.js` `prepareMaterials()` | Check seeding; fix variants where it isn't seeded |
| City facades, roofs, streets, rubble | `city-art.js` (seeded per building: `sequence(61713 + o.id)` and others) | 157 buildings plus damage states. Bake at 2× to 3× the web's 20–26 px/m for Retina. |
| Clouds and puffs | `ordnance.js` `prepareClouds()` (seed 38201) | 3 × 9 frames at 128² |
| Gore spatter stamps | `gore.js` `spatter()` (uses `Math.random`) | Bake N fixed variants into a stamp atlas |
| Ground occlusion | `scenery.js` (3328 × 2176 canvas, 16 px/m) | Store as R8, not RGBA (7 MB instead of 29 MB) |
| Logo, icons, guide illustrations | `interface.js` `title()`, `icon()` SVGs, `guide.js` | Icons to vector PDFs or SF Symbol-style templates |

Baking at higher density is free, so native art can be sharper than the web's without redrawing anything.

### 7.3 Texture formats and memory

- Compress with ASTC (ARM's open-source `astcenc` runs on Linux). Use 4 × 4 for UI and creatures, 6 × 6 or 8 × 8 for large terrain.
- `yard.webp` decoded is 88.7 MB as RGBA8; ASTC 6 × 6 is about 9.9 MB. Its dimensions are within Metal's 16384 limit.
- Load with a small KTX2 loader or `MTKTextureLoader`. Don't use asset-catalog texture sets: those need Xcode to build, which would take baking off Linux.
- Mark textures shared on Apple silicon (unified memory) and avoid staging copies.

### 7.4 Assets generated at runtime with Core Graphics

Some art depends on run state and can't be baked exhaustively:

- **Suit textures** (`suit.js` `suitTexture(p)`), keyed by gun × rank × 15 module ranks. Too many combinations to bake. They're drawn rarely (on pickup, perk or swap) and cached, so port the drawing to Core Graphics: base mark art plus module lamps with glow.
- **Perk-card previews, pause portrait, HUD portrait** use the same code.
- **Field map** (`map.js` `paintMap`): drawn when the map opens.

Core Graphics supports everything these use: paths, radial and linear gradients, shadow blur, and the blend modes `source-atop`, `destination-out`, `source-out`, `overlay` and plus-lighter. Wrap it in a thin `CGCanvas` that mirrors the Canvas 2D calls, so the ports stay close to line by line.

### 7.5 Audio assets

- Ship `combat.pcm` as is (raw little-endian Int16), memory-mapped. It's 21 MB on disk and close to zero resident until touched.
- iPhone hardware runs at 48 kHz, and the bank is 44.1 kHz. Either resample at bake time with a high-quality resampler (soxr) to keep runtime interpolation simple, or interpolate at runtime, which already happens because voices use `playbackRate`. Plan: bake to 48 kHz Int16, and keep 4-point Hermite interpolation for rate changes.
- `cues.json` becomes a compact binary table in the bundle.

### 7.6 Fonts

The fonts are OFL-licensed: bundle TTF builds from the upstream Google Fonts sources, since Fontsource ships WOFF2. Use them in two places:

- in SwiftUI menus through `UIAppFonts`;
- as multi-channel signed distance field (MSDF) atlases (`msdf-atlas-gen`) for text drawn in Metal: the HUD, drop labels, crit numbers, the announce banner.

Include the OFL texts in the app's acknowledgements.

---

## 8. Rendering with Metal

### 8.1 Frame graph

| Pass | Target | Notes |
| --- | --- | --- |
| 0. GI upload | 208 × 136 RGBA8 | Only when the worker publishes a new result |
| 1. Floor decals (GPU canvas, §9) | Screen-space RGBA8, scene resolution | Replaces the per-frame upload of the `#floor` canvas. The ground shader samples it. |
| 2. Stain brushes (GPU canvas) | Persistent 4576 × 2992 RGBA8 | Only brushes added this frame, plus aging every 1.25 s of game time (§9.4) |
| 3. Scene | RGBA16F colour + Depth32F | Ground plane, scenery instances, buildings, creature batches, hero |
| 4. Fog | RGBA16F at 1/3 or 1/4 resolution | Reads the depth texture, so depth can't be memoryless |
| 5. Resolve | Drawable (or upscaler input) | Lens, bloom taps, filmic curve, desaturation, gamma, grain |
| 6. Upscale | Drawable | MetalFX spatial where `supportsDevice` is true, otherwise a custom sharpening upscale |
| 7. FX overlay (GPU canvas) | Drawable | Blended in gamma space, like Canvas 2D (§9.3) |
| 8. HUD | Drawable | MSDF text and quads, at native resolution |

One command buffer per frame, triple-buffered per-frame uniforms and instance buffers, guarded by a semaphore. Load and store actions are chosen so no attachment is stored unless it's read later. The tile-based GPU makes that matter.

### 8.2 Shader port

| Web shader | Contents | Notes |
| --- | --- | --- |
| `lighting.glsl` (shared) | Cook–Torrance: GGX distribution, Smith visibility, Schlick Fresnel; light loop over `LIGHTS`; `encodeHDR`/`decodeHDR` with `PACKED` RGBA8 fallback | `LIGHTS`, `STEPS` and `PACKED` become Metal function constants. Drop `PACKED`: every Metal GPU we target renders RGBA16F. |
| `ground.glsl` | Ground plane: concrete, noise, decals, GI irradiance and occlusion, city mode | |
| `fog.glsl` | Ray-marches the lowest 6.8 m of moving haze from depth | Same `STEPS` (5 on mobile) |
| `finish.glsl` | Resolve | Keep `pow(c, 0.45455)` exactly rather than an sRGB-format target. The look depends on it. |
| Creature vertex and fragment (`models.js`) | Displaced 18 × 20 plane per instance, gait by rig type (biped, quadruped pairs, helmet), `dFdx` relief normals, frost and marine terms | `pose` and the instance colour go into one per-instance struct |
| Scenery vertex and fragment (`scenery.js`) | Instanced boxes with emissive `radiance`; city-mode discard | |
| Buildings (`scenery.js` `structures`) | Instanced facade meshes using the materials atlas | |

The port is done by hand: the shaders are small, and hand-written Metal reads better than machine translation. Use SPIRV-Cross output only as a cross-check. Use `half` precision for colour math in fragment shaders, which runs faster on Apple GPUs, and keep `float` for positions, depth and the fog march.

Three.js supplies some things implicitly, and the port has to reproduce them: `projectionMatrix`, `viewMatrix`, `instanceMatrix`, `instanceColor`, `uv`, `position`, `normal`, premultiplied-alpha uploads, and colour spaces.

- Textures marked `SRGBColorSpace` (creature atlases, suit, building atlas) get `*_srgb` pixel formats, so sampling decodes to linear like WebGL.
- `CanvasTexture`s left at the default colour space (decals) are sampled raw. Use `unorm`, not `srgb`.
- Getting this wrong shifts every colour slightly. Check it in the first render comparison.

### 8.3 Camera and projection

An orthographic camera at a tilt of 0.29 rad: position `(x, 60·cos 0.29, z + 60·sin 0.29)`, looking at `(x, 0, z)`, with extents `w / (2·scale)`. The 2D layers use `view.ratio = cos 0.29` and `view.elev = sin 0.29` for their projection (`x()`, `y()` in `render.js`), and 3D and 2D must match to the pixel. Both use one shared `ViewTransform` type.

### 8.4 Instancing

Instance data is written straight into shared `MTLBuffer`s each frame: transform, colour, pose. The 20 creature rigs need one draw each, or fewer with an atlas array and a rig index in the instance data. The hero is one instance. 480 creatures at 720 triangles each is about 345 k triangles, which is trivial.

### 8.5 Radiosity solver

- Compile `gi.cpp` natively. The `API(...)` export macro becomes a plain `extern "C"`.
- Move its static globals (about 6 MB including the 300 k-link table) into a context struct, so a worker thread can own one safely.
- The web game solves synchronously, at most every 120 ms of game time, and rebuilds geometry when `yard.broken` changes. Native solves on the GI worker from a light and geometry snapshot and publishes double-buffered results, so lighting can lag one frame, which isn't visible. For render comparisons, a debug flag makes it synchronous.
- Light selection (`engine.js`): rank lamps near the view, add transient lights (tank headlight, boost, muzzle, Gravwell and Sunfall fields, projectiles, streams, ion rays, blasts), cap at `LIGHTS`. Port as is.

### 8.6 Resolution and frame pacing

- `CAMetalDisplayLink` with `preferredFrameRateRange` of 60–120 Hz on ProMotion. Info.plist needs `CADisableMinimumFrameDurationOnPhone = YES`, or iPhone caps at 60 Hz.
- Dynamic resolution: a controller adjusts the 3D scene's internal resolution from measured GPU time (`gpuStartTime` and `gpuEndTime` of the command buffer). Starting targets: about 1.5 MP on A16, about 0.8 MP on A12. FX and HUD render at drawable resolution or at 2× for crispness.
- Thermal: watch `ProcessInfo.thermalState`. At `.serious`, drop to 60 Hz and lower the resolution ceiling. At `.critical`, take the lowest tier. Low Power Mode caps the display at 60 Hz by itself.
- The web touch-device caps (7 lights, 5 fog steps, fog at 1/4) become the low-tier preset. The high tier uses the desktop values (16 lights, 8 steps, 1/3).

### 8.7 Baked mode

Keep it as the low-power preset. It needs the prelit `yard.webp` atlas plus creature sprites (the web's `fallback()` draws `tileFor` images with a `brightness(1.7) sepia(.7)` hit flash, which becomes a shader tint). On Metal it costs a fraction of Live, so it probably runs at 120 Hz on A12. The setting's three values stay Auto, Live and Baked, but Auto picks from the tier and thermal state instead of a software-renderer check.

---

## 9. The 2D layers: Canvas 2D on Metal

This is the most underestimated part of the port. Half of what you see each frame is Canvas 2D: particles, blood, explosions, debris, dust, rain, embers, labels, telegraphs, shadows, the tank, the floor. Canvas 2D has no direct native equivalent that's fast enough, and Core Graphics at 120 Hz full-screen is not viable.

### 9.1 Approach

Build `GPUCanvas`, an immediate-mode 2D batcher with the subset of the Canvas 2D API the game uses, so `render.js`, `ordnance.js`, `gore.js`, `collapse.js`, `ruins.js`, `tank-view.js`, `city-art.js` (floor parts) and `cinema.js` port close to line by line:

- state: `save` and `restore`, the transform stack (`translate`, `rotate`, `scale`, `setTransform`, `resetTransform`), `globalAlpha`, the composite mode;
- shapes: `ellipse`, `arc`, `rect` and `fillRect`, `moveTo`/`lineTo` paths, `quadraticCurveTo` and `bezierCurveTo` (3 uses each, flattened on the CPU), fill and stroke with `lineWidth`, dashed lines (`setLineDash`, 5 uses);
- paint: solid colours, `createRadialGradient` (9 uses, mostly the `glow()` helper), `createLinearGradient` (4 uses);
- images: `drawImage` with a source rectangle from atlases;
- text: `fillText` and `strokeText` with MSDF fonts (labels, crit numbers);
- clip: `clip()` (7 uses; the flashlight cone in particular). Use the stencil buffer, or replace specific clips with shader masks.

Analytic primitives (ellipse, ring, glow, capsule line) render as single instanced quads with signed-distance antialiasing. General paths get tessellated into a per-frame vertex ring buffer. Batches are sorted only where the web's paint order allows, because draw order is visual.

Colour strings like `'#ffdf9c67'` get parsed once at port time into constants, not at runtime.

### 9.2 Composite modes used

| Mode | Uses | Native |
| --- | --- | --- |
| `source-over` | default | premultiplied alpha blend |
| `lighter` | 22 | additive blend |
| `source-atop` | 7 | in-frame: programmable blending (Apple GPUs read the framebuffer); cached art: Core Graphics |
| `destination-out` | 4 | blend factors (zero, 1 − source alpha) |
| `source-out`, `overlay` | 1 each | cached art only → Core Graphics or bake |
| `filter` (`blur`, `brightness`, `sepia`, `grayscale`) | 5 | cached art → bake; hit flash → shader tint |
| `shadowBlur` | 6 | cached art → Core Graphics; any per-frame use → pre-blurred sprite |

### 9.3 Gamma-space blending

Canvas 2D blends in non-linear sRGB values, without linearising. To look the same, the GPU canvas renders into non-sRGB 8-bit views (`bgra8Unorm`, not `bgra8Unorm_srgb`) and blends raw values. Getting this wrong makes every glow and alpha fade visibly different. Antialiasing also differs slightly from Skia's, which is acceptable.

### 9.4 The stain layer

The web keeps a 4576 × 2992 canvas at 11 px/m (54.8 MB RGBA8). Blood hits, ruptures, footprints, scorch marks, shell casings and landed particles all paint into it. Every 1.25 s of game time, `ageStains()` applies `source-atop` with `#21080512`, then `destination-out` with `#0000000c` over the whole canvas.

Native:

- a persistent RGBA8 texture, so the 8-bit quantisation of the repeated fade matches (with a float target, old stains would fade on a different curve);
- brushes render into it as GPU-canvas draws;
- aging is one full-screen pass;
- sampled into the floor layer each frame with a view-rectangle blit, not by redrawing the whole layer;
- reset (cleared) on a new run.

Memory is acceptable on 4 GB+ phones. On 3 GB phones (XR) it can drop to 7 px/m, about 22 MB, in the low tier.

### 9.5 Particles

Particles (`bits()`, chunks, text) are CPU-simulated in the web game with gravity and ground contact, and land into the stain layer. Port as a structure-of-arrays particle system on the CPU first; counts are modest. Move to a compute shader only if profiling asks for it. The landing stamp into the stain layer must keep working.

---

## 10. Audio

### 10.1 What the web graph does

Per voice: `BufferSource` (playback rate) → optional lowpass when distance > 6 → gain → `StereoPanner` → bus.

Buses: `weapons`, `creatures`, `explosions`, `score` (music, through `duck`), `pickups`, `bass`, `punch`.

Routing:

- `weapons` and `explosions` → `action` → `master`;
- `creatures` → `master`;
- each non-music bus also sends to `room`: highpass 185 Hz → convolver (procedural 1.34 s stereo impulse with early reflections, seed 286) → `master`;
- `master` → highpass 25 Hz → compressor (−10.5 dB threshold, ratio 5, knee 9, attack 3 ms, release 164 ms) → `sum` (×0.4);
- `bass` and `punch` → `low` → subsonic highpass 24 Hz → `lowComp` (−6.8 dB, ratio 4, knee 6, 12 ms, 125 ms) → `sum`;
- `sum` → tanh waveshaper (4097 points, drive 3.05) → output (×0.66 when sound is on).

Voice limits per pool: weapons 19, creatures 12, explosions 12, deaths 7, blasts 6, bass 3, punch 4, returns 6, collisions 5, pickups 1. Also: take shuffling without repeats, gates, chorus detection, ducking with `setTargetAtTime`, and motion loops (tank engine).

UI sounds and the music are synthesized: oscillators (sine, triangle, sawtooth) and filtered noise with exponential ramps. The music is a 16-step pattern at 8 steps per second of game time, with extra percussion lines in later waves.

### 10.2 Native engine

- One render callback (`AVAudioSourceNode` in a minimal `AVAudioEngine`, or a RemoteIO audio unit) runs the whole graph in C++. We don't build it from `AVAudioEngine` nodes: attaching nodes per voice at runtime isn't real-time safe and is slow.
- Commands arrive with a timestamp in samples, through a lock-free ring buffer. The web schedules at `currentTime + delay`; native keeps sample-accurate scheduling.
- Fixed pools, no allocation on the audio thread.

### 10.3 DSP parts and their Web Audio nuances

| Part | Nuance |
| --- | --- |
| Biquad | Use the Web Audio specification's formulas. For `lowpass` and `highpass`, `Q` is in **dB**, not linear Q: `Q = 0.7` means 0.7 dB of resonance. Porting it as linear Q changes every filter. |
| Dynamics compressor | The specification leaves the algorithm to the implementation. Chromium's includes a 6 ms look-ahead pre-delay, a knee curve and adaptive release. Port Chromium's `DynamicsCompressorKernel` (check its licence) for a close match; otherwise tune by ear against offline renders. |
| Convolver | Uniformly partitioned FFT convolution with vDSP. At 48 kHz the impulse is about 64 k samples per channel, which is cheap with 256- or 512-sample partitions. `normalize = false` must be honoured. |
| Stereo panner | The specification's equal-power formula for mono input. |
| Wave shaper | Curve lookup with linear interpolation, no oversampling (the web's default). |
| Oscillators | Web Audio's non-sine oscillators are band-limited (wavetables). Naive sawtooth or triangle would alias audibly at 7.8 kHz noise and high root multiples. Use wavetables or PolyBLEP. |
| Parameter automation | `setValueAtTime`, `exponentialRampToValueAtTime`, `setTargetAtTime`, with the specification's curves |
| Sample rate | The web context usually runs at 48 kHz on iPhone too. Constants are in seconds and Hz, so they carry over. The impulse is generated at the device rate. |

### 10.4 Session and lifecycle

- `AVAudioSession` category: `.ambient` respects the silent switch and mixes with other apps' audio. Many games use it. The alternative is `.soloAmbient`. [Open decision](#18-open-decisions).
- Preferred IO buffer about 5 ms (`setPreferredIOBufferDuration(0.005)`) for low latency. Fall back gracefully if the hardware refuses.
- Handle interruptions (calls, Siri), route changes (headphones, AirPlay) and media-services resets. Pause the engine in the background.
- The web unlocks audio on the first tap (`initAudio()`). iOS native has no such restriction, but the session should only activate once gameplay or a menu sound needs it.

---

## 11. Input and haptics

### 11.1 Touch (twin-stick, as on the web)

- The left half of the screen is the move stick, the right half the fire stick. A stick anchors where the finger lands, and its deflection is clamped to 46 points.
- Fire stick: tapping fires once; deflection under 10 points aims at the nearest enemy; manual aim otherwise. In Ashfall City, manual aim over 10 points keeps demolition possible with auto aim on.
- Buttons: dash/ram, board/exit (must work with a second finger while the first steers, which the web had to handle specially), swap (tap the reserve weapon), perk ready, pause.
- Raw `touchesBegan/Moved/Ended/Cancelled` on the Metal view, multi-touch enabled, no gesture recognisers (they add latency and steal touches). Use `coalescedTouches` for precise motion. Web CSS pixels map one to one to iOS points, so the thresholds carry over unchanged.
- Defer system edge gestures (`preferredScreenEdgesDeferringSystemGestures = .all`), auto-hide the home indicator and hide the status bar. Lay out buttons inside `safeAreaInsets` (Dynamic Island, home indicator, rounded corners).
- Input reaches the render thread as an atomic snapshot. The simulation samples it once per step, as `input()` does.

### 11.2 Game controllers (new)

Use the GameController framework: left stick moves, right stick aims, right trigger fires, buttons for dash, board, swap, perk, pause and map. Aiming with a stick is new design work; the web has no gamepad support. Small dead-zone, and the auto-aim rule applies when the right stick is centred. On iPad, `GCKeyboard` and `GCMouse` can mirror the desktop controls later.

### 11.3 Haptics

Core Haptics patterns: per-weapon fire (scaled from the existing per-gun shake table in `render.js`), hits taken, nearby explosions (scaled by distance like screen shake), ram impacts, building collapses, boss entrance. Add a setting next to Screen shake, and stay quiet when the device's haptics are off.

---

## 12. HUD, menus and screens

### 12.1 HUD: drawn in Metal

The web writes DOM nodes each frame, only when values change. Native UIKit or SwiftUI updates at 120 Hz cost too much and stutter. The HUD is a Metal pass with MSDF text, bars and icon quads:

- vitals with suit portrait, health, level, XP bar;
- phase and timer, or the boss bar;
- kills, pause button;
- tank panel (hull, crushed count) and Board button;
- Perk ready button, hint, announce banner (with weapon accent colour), weapon name and ammo bar, reserve weapon swap, buffs, zone readout;
- dash/ram charge, touch dash button, damage vignette.

The web also fades panels when the player is under them (`nearLeft`, `nearRight`, `nearTop`, `nearBottom`, `nearCenter`). Port that logic.

Tappable HUD buttons (pause, board, swap, perk, dash) are hit-tested in the same input layer as the sticks, so touches never pass through UIKit views at 120 Hz.

### 12.2 Menus: SwiftUI

Home (logo, embers animation, Ashfall City, Outpost 07, Armory, Controls, Settings, best kills), Armory, Controls and field guide, Settings, Sound levels (sliders with Test buttons), Pause (suit portrait, loadout), Perk selection (three cards with suit previews), Field map, End-of-run.

- SwiftUI over a paused Metal view. Style from `style.css`: Anton, Barlow Condensed and Plex Mono, the slash motifs, colours.
- The **Armory** has a live weapon demo (`armory.js` runs a practice `Run` drawn on a 2D canvas). Native renders it in a small `MTKView` inside SwiftUI with the same simulation and GPU canvas.
- The **Field map** and **guide** illustrations use Core Graphics ports (`map.js`, `guide.js`).
- Keyboard shortcuts on iPad later (the web's E, Tab, 1–3, M, Esc, Q, F and so on).
- Accessibility: VoiceOver labels for every menu control (the web already has `aria-label`s), Reduce Motion disables the cinematic camera by default (the web does this via `prefers-reduced-motion`), Dynamic Type in menus where layouts allow.

### 12.3 Persistence

`localStorage` keys `swarm_settings`, `swarm_best` and `swarm_starter` map to `UserDefaults` with the same names and the same defaults. Settings: cinema, the six mix levels, zoom, detail, weather, music, sound, gore, shake, assist. Native adds haptics and frame-rate cap. iCloud key-value sync is optional.

---

## 13. App platform concerns

- **Lifecycle.** Pause the run on `willResignActive` (the web pauses on blur and on visibility change), stop the display link in the background, suspend audio, release large transient buffers if memory warnings arrive.
- **Game Center.** Leaderboards for best kills per level, perhaps fastest wins. Achievements later.
- **Privacy manifest** (`PrivacyInfo.xcprivacy`) is required. `UserDefaults` is a required-reason API (reason `CA92.1`). No tracking, no data collection.
- **Export compliance.** No custom encryption, so `ITSAppUsesNonExemptEncryption = NO`.
- **Age rating.** Gore and frequent violence (with a gore toggle) probably rate 17+ (or 12+ with fantasy framing). Answer the questionnaire carefully; App Review reads gore settings.
- **Content rights.** The creature, suit and cover art in `generated_images/` look AI-generated. Confirm the generator's terms allow commercial distribution. Audio sources are CC0 (`audio/README.md`). Fonts are OFL. Three.js isn't shipped, so its MIT notice isn't needed unless shader code derived from its chunks is (check).
- **Name.** Check "Bloodswarm" for App Store and trademark conflicts early.
- **Testing on Mac.** iPhone apps can run on Apple-silicon Macs ("Designed for iPad"). Handy for quick iteration with keyboard and mouse, never a substitute for device profiling.

---

## 14. Performance budgets and device tiers

| Budget | High (A16, 120 Hz) | Low (A12, 60 Hz) |
| --- | --- | --- |
| Frame | 8.33 ms | 16.7 ms |
| Simulation step (480 enemies) | ≤ 0.6 ms, 1 step per frame | ≤ 1.0 ms, 2 steps per frame |
| CPU encode + 2D tessellation | ≤ 2 ms | ≤ 4 ms |
| GPU | ≤ 6.5 ms | ≤ 13 ms |
| Resident memory | ≤ 900 MB | ≤ 600 MB (3 GB phones kill apps around 1.2–1.4 GB) |
| Launch to menu | ≤ 1.5 s | ≤ 3 s |

Tools: Instruments (Time Profiler, Metal System Trace, Game Performance, Allocations, Leaks), Xcode's GPU frame capture and shader profiler, and `MTLCounterSampleBuffer` for per-pass timings in a debug overlay. In-game debug HUD: fps, frame-time graph, sim ms, GPU ms per pass, internal resolution, thermal state, entity counts.

A worst case to test: late Ashfall City wave, 480 enemies, Mastodon boosting through a collapsing building, Cataclysm and Gravwell explosions chaining, storm on, gore on, Panorama zoom.

---

## 15. Repository layout, toolchain and CI

```
bloodswarm-ios/
├─ project.yml                 XcodeGen spec (no committed .xcodeproj)
├─ App/                        UIKit host, SwiftUI menus, Info.plist, privacy manifest
├─ Packages/
│  ├─ BloodswarmCore/          simulation (Swift), DetMath (C), tests: Linux + macOS
│  ├─ BloodswarmGI/            gi.cpp as a C++ target
│  ├─ BloodswarmAudioDSP/      C++ DSP kernel, tests on Linux
│  ├─ BloodswarmRender/        Metal renderer, GPUCanvas, HUD, shaders (iOS only)
│  └─ BloodswarmAudio/         session and IO host around the DSP kernel (iOS only)
├─ Assets/                     baked outputs (Git LFS)
├─ tools/
│  ├─ bake/                    headless-Chromium exporters (Node + Playwright)
│  ├─ trace/                   replay recorders and state snapshots (Node)
│  └─ astc/                    texture compression scripts
├─ reference/bloodswarm        git submodule, pinned tag
└─ docs/                       this plan, port log, parity status
```

- **Project generation.** XcodeGen keeps `.pbxproj` merge conflicts out of git. Swift Package Manager handles modules.
- **Swift.** Swift 6 toolchain. The app and UI use Swift 6 language mode. Real-time and render modules may opt into Swift 5 mode where strict concurrency checking fights lock-free code. Each such module gets a documented safety argument.
- **Git LFS** for the 20 MB of PNGs, the 21 MB bank and baked textures, to keep clones small.
- **CI** with GitHub Actions:
  - Linux job on every push: `swift test` for the core and DSP, regenerate parity fixtures from the pinned reference, run replays, run the bake and check outputs are unchanged.
  - macOS job on pull requests: `xcodebuild` for device and simulator, unit tests on the simulator, Metal shader compilation (`xcrun metal`) with warnings as errors.
  - Private repositories pay 10× for macOS runner minutes, so keep the macOS job lean and avoid running it on every push.
- **Release:** TestFlight from Xcode Cloud or fastlane once the app is playable.

### What can be done without a Mac

Within this cloud setup (Linux), with a Swift toolchain installed, we can do the simulation core, DetMath, parity harness, replays, bake tools, texture compression, audio DSP kernel and its offline tests, and the shader port's text (compiling Metal needs `xcrun metal` on macOS). Everything that touches UIKit, Metal or AVFoundation needs Xcode on a Mac and the iPhone for profiling.

---

## 16. Milestones

Durations assume one experienced developer working with Claude, and they are estimates to revisit after M1. Several can overlap once M1 is done (audio and content baking are independent of rendering).

| # | Milestone | Contents | Exit criteria | Estimate |
| --- | --- | --- | --- | --- |
| M0 | Foundation | Repo layout, XcodeGen, CI (Linux), reference submodule, LCG + DetMath, trace recorder skeleton | `swift test` green on Linux; one 10-second replay of an empty arena matches | 1 week |
| M1 | Simulation parity | Port arena, sites and Yard, Run, AI (infected, ashborn), weapons (arsenal), tank, city sites; port the Node tests | All replay scenarios in §6.1 bit-exact; step ≤ 1 ms at 480 enemies on Linux x86 as a proxy | 4–6 weeks |
| M2 | First playable | Metal bootstrap, display link at 120 Hz, camera, creature instancing, Baked terrain, touch sticks, minimal HUD | Outpost 07 playable start to finish on the iPhone 14 Pro at 120 fps | 2–3 weeks |
| M3 | Live renderer | All shaders, HDR and fog, resolve, GI worker, scenery and lights, decal floor layer, dynamic resolution | Render comparisons pass at 4 checkpoints; 120 fps on 14 Pro in a busy wave | 3–4 weeks |
| M4 | 2D layers | GPUCanvas, stain layer, particles, ordnance, debris and dust, weather, signals and labels, tank view, cinema trail | FX comparisons pass loosely; no frame over budget in the worst case on 14 Pro | 3–4 weeks |
| M5 | Audio | DSP kernel, mixer port, music and UI synths, session handling | Offline comparisons within tolerance; side-by-side listening approved by you | 2–3 weeks |
| M6 | Ashfall City | City art bake, buildings, collapse, vaults, wake and building info, map | City replay and visual checkpoints pass | 3–4 weeks |
| M7 | Menus | SwiftUI screens, Armory demo, guide, suit portraits in Core Graphics, settings and mix, persistence | Every web screen has a native equivalent; XCUITest flows mirror `mobile.mjs` and `city-ui.mjs` | 2–3 weeks |
| M8 | Device tiers | Low-tier phone testing, thermal policy, memory budget, MetalFX, Baked as low tier | 60 fps sustained for 10 minutes on A12/A13; no thermal throttling to `.critical` on 14 Pro in 20 minutes | 2 weeks, then ongoing |
| M9 | Ship | Game Center, haptics, controllers, privacy manifest, icons, screenshots, App Review notes, TestFlight | Accepted on TestFlight; external testers | 2–3 weeks |

Total: about 6–8 months of focused work for one developer, less with parallel work after M1.

---

## 17. Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Bit-exact simulation parity isn't reachable for some code path | Medium | Replays lose their value as an oracle | DetMath on both sides; the §5.3 checklist; fall back to tolerance windows with full-state resync; keep scripted-scenario assertions as a second line |
| The web game changes during the port | High | Port chases a moving target | Pinned submodule, port log, ports per release, fixtures regenerate from the pin |
| The 2D layer is bigger than expected | High | Schedule slip in M4 and M6 | GPUCanvas API mirrors Canvas 2D for line-by-line ports; bake whatever is cacheable; measure the 2D share early in M2 |
| Look differs subtly (colour spaces, gamma blending, antialiasing) | Medium | "It feels different" | Per-pass render comparisons from M3 on; §8.2 and §9.3 rules |
| Compressor and oscillator sound differ | Medium | Mix feels different | Port Chromium's kernel; band-limited oscillators; offline comparisons plus your ears |
| A12 can't hold 60 fps | Medium | Raise minimum to iOS 26 / A13, or ship Baked only for A12 | Measure in M2 with Baked and in M3 with Live; decide before M8 |
| Thermal throttling at 120 Hz | Medium | Frame drops after 10+ minutes | Thermal policy, dynamic resolution, 60 Hz option in settings |
| Memory on 3 GB phones | Low–medium | Jetsam kills | ASTC everywhere, R8 occlusion, smaller stain layer on low tier, memory-warning handler |
| Swift performance pitfalls (ARC, copies, existentials) | Medium | Sim or encode over budget | Profile from M1; structs and unsafe buffers in hot loops; C++ for anything that won't behave |
| App Review: violence and gore | Low–medium | Rating or rejection | Gore toggle, honest questionnaire, review notes |
| macOS CI costs | Medium | Budget | Linux-first CI; macOS only on pull requests |

---

## 18. Open decisions

Decisions for you. Recommendations in **bold**.

1. **Minimum iOS:** **iOS 17**, revisit after A12 measurements.
2. **Orientation:** **landscape-first with portrait supported**, or landscape only.
3. **iPad:** **after the iPhone release**, or at the same time (viewScale handles it; mostly HUD layout and testing).
4. **Game controllers:** **in version 1** (cheap, good for a twin-stick shooter), or later.
5. **Game Center:** **leaderboards in version 1**, achievements later.
6. **Audio session:** **`.ambient` (silent switch mutes the game)**, or `.soloAmbient`.
7. **Baked mode:** **keep as the low-power preset**, or drop it to save work.
8. **Business model:** paid up front, free, or free with one unlock. It affects StoreKit work and App Review.
9. **Upstream sync:** **freeze gameplay at 3.1 for the port, then port releases in batches**, or port continuously.
10. **Hardware for the floor:** borrow or buy an iPhone XS, XR or 11 for low-tier testing.
11. **Mac:** we need a Mac with Xcode for every milestone from M2 on. Connecting it to the session would let Claude run builds there too.
