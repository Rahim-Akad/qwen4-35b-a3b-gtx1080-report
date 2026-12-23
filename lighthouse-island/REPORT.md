# Clockwork lighthouse — completion report

**Task:** single-file HTML on Three.js (CDN) — a floating clockwork lighthouse island above a stylized storm sea: procedural water, sunset sky, multi-tier architecture, gears, beams, gulls, pines, rain, spray.
**Date:** 2026-12-23
**Live demo:** [lighthouse-island.html on GitHub Pages](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/lighthouse-island/lighthouse-island.html)
**File:** `lighthouse-island.html` (42 406 bytes), no build step — opens with a double-click.
**Stack:** three@0.188.0 from jsDelivr via `<script type="importmap">`; addons `OrbitControls`, `BufferGeometryUtils.mergeGeometries`.

---

## 1. Architecture

| Block | Implementation |
|---|---|
| Ocean | `PlaneGeometry(700×700, 180×180)`, vertex displacement by a sum of 5 directed sines (GLSL), analytic normals by finite differences; foam by crest height and slope steepness × noise; sunset Fresnel specular + broad sheen + "sparkle" glints; sky reflection by Fresnel; manual `FogExp2` in the fragment shader |
| Sky | dome r=500, `BackSide`: three-step gradient (horizon → purple → zenith), sun disc and halo, cloud bands (3 octaves of value-noise over direction projection), twinkling stars at the zenith, lightning flashes (uniform `uFlash`) |
| Cliff | 4 layers of `CylinderGeometry/ConeGeometry` with deterministic noise-displacement and flat shading; grassy plateau; scattered rocks |
| Staircase | 26 steps on a helical spiral, radius following the cliff narrowing; a lantern on a stone pedestal at the lower end |
| Tower | base, 6 red/white bands with conical taper, door, 4 twinkling windows (emissive + PointLight), gallery with railing, glass lantern room (`MeshPhysicalMaterial`, transparency), rail, pulsing lens, dome with weathervane |
| Clock | dial with 12 markers and a brass rim; hands in time-lapse (minute hand — one revolution / 24 s) |
| Gears | procedural geometry (rim torus, box teeth, spokes, hub) via `mergeGeometries`; 4 meshed gears in a dark cliff niche; angular speeds ∝ 1/tooth-count, alternating signs; brass axles and caps |
| Beams | two counter-phase rigs of additive cones (outer 1.6 / inner 2.6 intensity), axial falloff `pow(v,1.6)` + edge term `abs(dot(N,V))`; `SpotLight` (1600 cd) in the same rig — light on the water; rotation `t*0.55` |
| Atmosphere | 6 gulls (orbits, banking, flapping/gliding), 6 pines in the wind, rain streaks `LineSegments` (GPU, `mod` by height, wind slant, group follows the camera), glowing spray `Points` (turquoise/warm, pulse, size clamp), drifting fog (soft sprite points), 4 orbital debris, bioluminescent PointLight under the hull |
| Light/tone | hemi + DirectionalLight sunset (PCF shadows, ortho ±26) + cold rim; ACESFilmic, exposure 1.15; `THREE.Timer` (Clock deprecated in r188) |
| Controls | OrbitControls: damping, autoRotate 0.6, distance 14–110, polar 0.18–1.52; debug hook `window.__lh` (`beamYaw` pins the beam rotation) |

## 2. Verification

| Check | Method | Result |
|---|---|---|
| Console | chrome-devtools MCP, reload ignore-cache | 0 errors/warnings (after the deprecation fixes) |
| Render load | `renderer.info` | 240 draw calls · 110 376 tris · 780 points · 1 300 lines · 13 programs · 146 geometries |
| Performance | rAF count over 2 s | ~1 fps in headless SwiftShader (software GL); on a real GPU (GTX 1080) 60+ expected |
| Visual, 4 angles | screenshots `lh-2…lh-7`, `lh-final` | sunset silhouette, beams in both directions, gears, foam/spray/rain — confirmed |
| Speed cross-check | Σ stream time from DB vs engine monitor | 48.8 t/s computed vs 48.4 t/s monitor — consistent |

## 3. Log of fixed issues

1. CSS typo `overflow: background:` → `overflow: hidden; background:`.
2. `THREE.Clock` deprecated in r188 → `THREE.Timer` (`update(timestamp)` / `getDelta()` / `getElapsed()`, `connect(document)`).
3. `PCFSoftShadowMap` removed in r188 → `PCFShadowMap`.
4. Camera started point-blank and looked top-down → default `(40,17,52)`, target `(0,15,0)`, horizon in frame.
5. Fog sprites turned into "milky soup" → alpha `0.05+0.05·seed`, distance fade 10–35 / 170–70.
6. Spray near the camera turned into bokeh pancakes → `gl_PointSize` clamp 24 px + near-fade 3–12.
7. Beams invisible against the sunset (intensity 0.3–0.55) → 1.6/2.6 and `axial pow 2.3→1.6`; visible in both directions.
8. Foam read as "ice floes" → additive noise component replaced by a multiplier `(0.5+0.5·nse)`, thresholds tightened.
9. Gear niche (r 5.3) stuck out of the rock → r 4.2, cluster moved from R 7.45 to 7.15.
10. Staircase lantern hung in mid-air → stone pedestal, 0.35 inward offset.
11. Debris against the backlight — black billiard balls → rim 0.55→1.2, material `rock2`.

## 4. Folder contents

| File | Purpose |
|---|---|
| `lighthouse-island.html` | the task artifact |
| `preview.png` | reference frame (sunset, two beams, gears) |
| `REPORT.md` | this report |
| `TOKENS.md` | tokens/cache/prefill-decode statistics of the task |

Token generators: `%TEMP%\opencode\lh-tokens-{probe,agg,agg2}.py`.
