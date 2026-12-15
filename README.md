# drivetrain

A 2D driving game built from scratch in vanilla HTML/CSS/JS.
Each stage isolates one core concept. Zero dependencies, no build step.

## Run

Open `index.html` in any modern browser.

## Roadmap

| Tag | Stage | Concept | Status |
|-----|-------|---------|--------|
| v0.1 | 1/5 | Static car, bounds clamp | ✅ |
| v0.2 | 2/5 | Scrolling road: MUTCD markings, IRL proportions, houses, fences, delta-time | ✅ |
| v0.3 | 3/5 | Held-key continuous movement | ⬜ |
| v0.4 | 4/5 | Enemy car spawning (Poisson-distributed) | ⬜ |
| v0.5 | 5/5 | AABB collision, score, game over state machine | ⬜ |
| v1.0 | 6/7 | Multi-file refactor: `input.js`, `state.js`, `render.js` | ⬜ |
| v2.0 | 7/7 | Production build: fixed timestep, ECS, spatial hash, Web Audio | ⬜ |

## Design parameters

All dimensions use a scale of **1px ≈ 3in** (1px ≈ 0.25ft).

| Parameter | Value | IRL equivalent |
|-----------|-------|----------------|
| `ROAD_SPEED` | 150 px/s | 25 mph |
| `CAR_W × CAR_H` | 24 × 60 px | 6ft × 15ft |
| `HOUSE_W × HOUSE_H` | 100 × 80 px | 25ft × 20ft (500 sq ft) |
| `SIDEWALK_W` | 16 px | 4ft (residential standard) |
| `JOINT_SPACING` | 40 px | 10ft concrete slab |
| `DASH_H / GAP_H` | 40 / 120 px | 10ft / 30ft (MUTCD) |
| `HOUSE_GAP` | 80 px | 20ft between lots |
| `BLOCK_LENGTH` | 800 px | 200ft (5 houses per loop) |

## CS concepts

- Canvas bitmap vs CSS layout (1:1 pixel mapping)
- Delta-time integration (`position += speed × dt`)
- Modulo arithmetic for infinite scroll
- Independent offset wraps (no desync between periods)
- Held-key input via `Set` (O(1) add/delete/has)
- Per-frame clamping (invariant: `roadLeft ≤ carX ≤ roadRight − CAR_W`)
- AABB overlap (v0.5)
- Poisson process for spawn intervals (v0.4)
- Fixed timestep accumulator (v2.0)
- ECS architecture (v2.0)

## Tracks

| Track | Scope | Description |
|-------|-------|-------------|
| 1 (stages 1–5) | Single file | Tutorial sequence, one concept per stage |
| 2 (v1.0) | Multi-file | Refactor into `input.js`, `state.js`, `render.js` |
| 3 (v2.0) | Production | Fixed timestep, ECS, spatial hash, Web Audio, gamepad |
