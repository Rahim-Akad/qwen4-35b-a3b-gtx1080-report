# Report: raymarched black hole — WebGL2, single self-contained HTML file

**Date:** 2026-12-23
**Live demo:** [black-hole.html on GitHub Pages](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/black-hole/black-hole.html)
**Session tokens:** [TOKENS.md](TOKENS.md)

| File | Purpose |
|---|---|
| `black-hole.html` | The finished app: single file, WebGL2 + GLSL ES 3.0, no external libraries |
| `preview.png` | Reference frame 1280×720 (default view, ~t=25 s of the animation) |
| `REPORT.md` | This report |
| `TOKENS.md` | Token statistics of the session |

Run: double-click `black-hole.html` or `start "…\black-hole.html"` (any WebGL2 browser).

---

## 1. Task

Single self-contained HTML file on pure WebGL2 + a custom fragment shader (no Three.js, no external dependencies of any kind), drawing in real time a raymarched black hole in the spirit of *Interstellar*:

1. True gravitational lensing — light rays bent around the horizon sphere, upper/lower "warped" disk halos and a razor-sharp photon ring.
2. Animated turbulent plasma (fBM / domain warping), rotation around the disk; blackbody temperature ramp: blinding white-gold inner ring → fiery amber → deep crimson at the rim; subtle Doppler beaming (one side brighter/hotter).
3. Deep procedural star field warped by the lensing field; smooth orbital camera on mouse-drag + gentle auto-orbit.

## 2. What was done

### 2.1 Physics core

Rays are integrated as **exact Schwarzschild null geodesics** in Cartesian form, not as "attraction to the center":

```
p″ = −3·M·L²·p / r⁵,     L² = |p × p′| = const along the ray
```

with `M = 0.5` and `rs = 2M = 1` (disk at `y = 0`, horizon `r = 1`, photon sphere `r = 1.5`).
Derivation of the form: from the orbit equation `u″ + u = 3M·u²` (u = 1/r) and the kinematics `r̈ = −L²u²(u″+u)` follows the radial force `F_r = −3M·L²/r⁴`, which in vector form is exactly the force written above. Integration — RK4, step `h = clamp(0.022·r²/L, 0.006, 1.6)`, i.e. roughly constant azimuth advance per step; budget `MAX_STEPS = 232` per pixel, early exits: capture (`r < 1.22`, radial velocity < 0), escape (`r > 60`, outward), opaque disk (`transmittance < 0.035`).

Key scene constants: `R_IN = 1.9` (disk inner edge, slightly above the photon sphere), `R_OUT = 12.5`; the frame is a single fullscreen triangle via `gl_VertexID` (no buffers needed).

### 2.2 Disk

- Crossings of the plane `y = 0` are caught by the sign change of `p.y` between RK4 steps; the crossing point is refined by linear interpolation; front-to-back compositing: `acc += trans·α·E`, `trans *= (1−α)`.
- Turbulence: value-noise fBM (5 octaves) with domain warping from three 3-octave fields + a second frequency layer of fine grain; coordinates scroll at angular rate ω ∝ r^−3/2 (differential rotation winds the spirals) plus a static logarithmic-spiral seed.
- Temperature: `T = 1550 + 8700·(1−x)^1.75`, x — normalized radius; blackbody ramp from 7 control points (crimson-carmine → amber → white-gold → blue-white).
- Relativity: factor `g = √(1−rs/r) / (γ·(1−β·cosθ))`, where β — local orbital speed, cosθ — angle between it and the photon direction "disk→camera"; `T_obs = T·g`, brightness ∝ g^2.6. One side of the disk is visibly brighter and hotter.
- Density-to-opacity: `α = clamp(dens·0.85, 0, 0.93)` — the disk becomes opaque after 2–3 crossings, which doubles as an early-out for the ray march.

### 2.3 Photon ring

Separate thin emissive term: Gaussian in the ray perihelion `exp(−((r_min−1.5)/0.014)²)` (intensity 3.4, white-gold) + a wide soft halo (σ=0.055, 0.30). Multiplied by the residual `transmittance` — the ring physically sits behind the near disk edge and is occluded by it. Sharpness also comes from the geodesic statistics themselves: rays near the critical curve wind arcs and produce a thin bright thread.

### 2.4 Star field and camera

- Three star layers: 27-neighbor Voronoi on direction grids at scales 14/30/64, different "magnitudes" (pow(h,5)), hues (blue↔amber), twinkle; plus fBM nebulae and a Milky Way band. Sampled along the final warped direction → Einstein arcs near the shadow arise on their own.
- Camera: orbit around the center (yaw/pitch/dist), smoothing `1−exp(−dt·6.5)`, auto-yaw 0.045 rad/s in the background; drag with mouse/finger, wheel/pinch zoom (6.5–34), double-click — reset, H — HUD. WebGL context-loss handling.
- Post: exposure 1.15 → ACES approximation → gamma 2.2 → vignette → dithering.

### 2.5 Performance

- Adaptive resolution: frame EMA, above 30 ms scale down to 0.55, below 15 ms up to 1.0, checked every 750 ms wall-clock.
- FPS measured by wall-clock (the first version used the clamped `dt` and reported "20 fps" at a real 1.6 — fixed).
- `requestAnimationFrame` is rescheduled at the start of `tick`, so a throw mid-frame cannot kill the loop.

## 3. Verification

### 3.1 Offline (node, scripts in `%TEMP%\opencode\`)

`bh-physics-test.js`, `bh-crosscheck.js`, `bh-gap-probe.js`:

| Check | Expected | Obtained |
|---|---|---|
| Weak-field deflection, b=50, M=0.5 | 4M/b = 0.0400 (+2nd-order ≈ +3 %) | 0.041223 (two independent integrators: Cartesian RK4 and u(φ)) |
| Deflection, b=200 / b=20 | 0.0100 / 0.1000 (+corrections) | 0.010074 / 0.108104 |
| Capture boundary | b_c = 3√3·M = 2.5981 | captured at 0.999·b_c, escaped at 1.0005·b_c |
| Perihelion of escaping rays | ↑ toward the photon sphere | 1.528 / 1.557 / 1.637 / 1.848 at b/b_c = 1.0005…1.05 |
| Circular orbit at r=1.5 | holds | r = 1.50000, ~2 revolutions, then exponential escape (photon-sphere property, not a bug) |

### 3.2 In the browser (chrome-devtools MCP, headless Chromium)

- Shader compilation clean, console without errors/warnings, the error overlay never activated.
- View screenshots: default, high orbit (vortex spiral around the shadow), near edge-on (layered lensed bands), from below, "exactly in plane" (symmetric rings + straight plane — physical).
- Final frame — `preview.png` in this folder.

### 3.3 Log of found and fixed issues

1. **"Half" deflection** in the first test — an artifact of the step budget truncating the trajectory near perihelion (only half of the symmetric bend was accumulated). Eliminated by a budget provably exceeding the path length.
2. **Ring drawn over the near disk** — `transmittance` was not returned from `traceRay`; added an out-parameter and multiplied ring/stars by it.
3. **Dark gap between ring and halo** — a diagnostic probe showed it was the image of the disk's inner hole (rays with r_min≈1.9 cross the plane inside `R_IN`) + crossings truncated by the step budget (crossings at steps ~250–280 with a budget of 176). Fix: `R_IN = 1.9`, `MAX_STEPS = 232`, h-coefficient 0.016 → 0.022.
4. **"Laminar" plasma** (smooth bands instead of turbulence) — added a second frequency layer and softened the warp shift.
5. **Over-bright approaching side** (g³·19 at g=2.7) — clamped g to 2.4, beam g^2.6, lowered the brightness constant.
6. **Fake FPS and non-working adaptive resolution** — see §2.5.

## 4. Controls

| Input | Action |
|---|---|
| Drag / finger | camera orbit |
| Wheel / pinch | zoom (6.5–34 rs) |
| Double-click | reset view |
| H | hide/show HUD |

## 5. Run notes

- Requires WebGL2 (Chrome/Edge/Firefox/Safari 15+). On a discrete GPU ~60 fps at full resolution is expected; on a software renderer (SwiftShader) — single-digit fps, the resolution scale drops to 0.55 on its own.
- Debug hooks in the console: `__stats()`, `__debugScale(s)`, `__cam` (live camera targets).
- Test sources live in `%TEMP%\opencode\` (`bh-physics-test.js`, `bh-crosscheck.js`, `bh-gap-probe.js`, `bh-check.py`) — not copied into this folder as drafts, but reproducible.
