# Qwen4-35B-A3B on NVIDIA GTX 1080 8 GB — real-time animation test report

**Date:** 2026-12-23
**Model:** `qwen4-35b-a3b-omko-iq4-xs-sm61-turbo` — local engine v0.1.73, 256K context, MoE on a single **NVIDIA GeForce GTX 1080 8 GB**
**Harness:** OpenCode · every scene below was written by the model in one session, then verified offline (physics tests in node) and in a headless browser (chrome-devtools MCP).

This repository is the report of that work: each project is a numbered section with its animation, full report, token statistics and a reference frame.

---

## Live demos — click to run

The pages are served with GitHub Pages straight from this repository, so the "verification animations" run in the browser with no local setup.

| # | Scene | Stack | Live demo | Notes |
|---|---|---|---|---|
| 1 | [Black hole](black-hole/) | WebGL2 + GLSL ES 3.0, zero dependencies | **[▶ run](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/black-hole/black-hole.html)** | fully self-contained, works offline |
| 2 | [Lighthouse island](lighthouse-island/) | Three.js r188 (jsDelivr CDN) | **[▶ run](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/lighthouse-island/lighthouse-island.html)** | needs internet on first load (CDN) |
| 3 | [Bioluminescent jellyfish](jellyfish/) | Three.js r160 (jsDelivr CDN) | **[▶ run](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/jellyfish/jellyfish.html)** | needs internet on first load (CDN) |

Requirements: a WebGL2 browser (Chrome / Edge / Firefox / Safari 15+). On a real GPU the scenes target ~60 fps; in headless SwiftShader (software GL) they run at ~1–2 fps, which is expected and not a scene bug.

## Repository layout

```
├── README.md                        ← this report
├── black-hole/
│   ├── black-hole.html              ← live demo (WebGL2, self-contained)
│   ├── preview.png                  ← reference frame 1280×720
│   ├── REPORT.md                    ← full report (physics, verification, fix log)
│   └── TOKENS.md                    ← token / latency statistics of the session
├── lighthouse-island/
│   ├── lighthouse-island.html       ← live demo (Three.js)
│   ├── preview.png
│   ├── REPORT.md
│   └── TOKENS.md
└── jellyfish/
    ├── jellyfish.html               ← live demo (Three.js)
    ├── preview.png
    ├── REPORT.md
    └── TOKENS.md
```

---

## 1. Black hole — raymarched Schwarzschild lensing

Single self-contained HTML file on pure WebGL2 with a custom fragment shader (no Three.js, no external dependencies), drawing a real-time raymarched black hole in the spirit of *Interstellar*: true gravitational lensing, turbulent animated accretion disk with Doppler beaming, photon ring, procedural star field, orbital camera.

**Highlights**

- Rays are integrated as **exact Schwarzschild null geodesics** in Cartesian form (`p″ = −3·M·L²·p / r⁵`, RK4), not as fake "gravity toward the center".
- Offline physics checks pass: weak-field deflection matches `4M/b` to second order (0.041223 vs 0.0400 expected at b=50), capture boundary verified at `b_c = 3√3·M`, photon-sphere circular orbit holds at r = 1.5.
- Accretion disk: value-noise fBM + domain warping, differential rotation (ω ∝ r^−3/2), blackbody temperature ramp, relativistic Doppler factor `g`, beam ∝ g^2.6; photon ring via perihelion Gaussian × residual transmittance.
- Adaptive resolution (EMA frame time, 0.55–1.0), wall-clock FPS, WebGL context-loss handling.
- 6 issues found and fixed during verification (step-budget artifacts, ring occlusion, fake FPS, broken adaptive resolution, …) — full log in the report.

**Run:** drag — orbit · wheel/pinch — zoom · double-click — reset · H — HUD.

Files: [live demo](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/black-hole/black-hole.html) · [REPORT.md](black-hole/REPORT.md) · [TOKENS.md](black-hole/TOKENS.md) · [preview.png](black-hole/preview.png)

## 2. Lighthouse island — clockwork lighthouse over a storm sea

Single-file Three.js scene (three@0.188.0 via CDN importmap): a floating clockwork lighthouse island above a stylized stormy sea at sunset.

**Highlights**

- Procedural ocean: `PlaneGeometry(700×700, 180×180)` displaced by a sum of 5 directed sines in GLSL, analytic normals by finite differences, foam by crest height and slope × noise, Fresnel sunset specular, sky reflection, manual `FogExp2` in the fragment shader.
- Sunset sky dome: three-step gradient, sun disc and halo, cloud bands (3-octave value noise), twinkling stars, lightning flashes.
- Multi-tier architecture: layered noise-displaced cliff, 26-step helical staircase, red/white banded tower with a glass lantern room, time-lapse clock hands, 4 meshed procedural gear trains in a cliff niche (angular speeds ∝ 1/teeth), two counter-phase volumetric beam rigs + SpotLight, gulls, pines, GPU rain, glowing spray, drifting fog, orbital debris.
- Verified in headless Chromium: clean console, **240 draw calls / 110 376 triangles / 13 shader programs**; four-angle screenshots confirm beams, gears, foam, rain.
- 11 fixes logged, including three.js r188 API migrations (`THREE.Clock` → `THREE.Timer`, `PCFSoftShadowMap` → `PCFShadowMap`).

Files: [live demo](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/lighthouse-island/lighthouse-island.html) · [REPORT.md](lighthouse-island/REPORT.md) · [TOKENS.md](lighthouse-island/TOKENS.md) · [preview.png](lighthouse-island/preview.png)

## 3. Bioluminescent jellyfish — deep-water Three.js scene

Single-file Three.js scene (three@0.160.0 via CDN importmap): a translucent bioluminescent jellyfish gliding through dark deep water.

**Highlights**

- Custom vertex-shader bell: rhythmic contraction with a wave travelling apex → rim (`pulseField`, WAVE_K = 2.7), Fresnel cyan/violet/magenta glow, 16 radial canals + stomach + gonads sharing the same deformation.
- 14 frilled oral arms and 64 thin tentacles as phase-lagged travelling sinusoids, roots anchored to the contracting mantle; both merged into one BufferGeometry per type (one draw call each).
- Environment: 800 marine-snow particles, 5 volumetric light shafts, gradient dome; UnrealBloomPass post-processing; camera auto-rotate drift with damping.
- Verified over 4 headless loads: clean console, bell deformation / tentacle drift / camera azimuth changes confirmed across pulse-phase frames.
- 5 tuning fixes logged (washed-out background, additive overexposure, "cage" canals, invisible shafts, picket-fence arm edges).

Files: [live demo](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/jellyfish/jellyfish.html) · [REPORT.md](jellyfish/REPORT.md) · [TOKENS.md](jellyfish/TOKENS.md) · [preview.png](jellyfish/preview.png)

---

## Token & latency summary (three sessions)

Source: engine SQLite DB (`session_v2` / `session_message`, per-message usage and phase timestamps) cross-checked against the engine monitor panel.

| Metric | Black hole | Lighthouse island | Jellyfish |
|---|---:|---:|---:|
| LLM calls | 110 | 51 | 32 |
| Input (uncached prompt) | 110 307 | 235 952 | 214 849 |
| Output (text) | 44 228 | 30 575 | 18 060 |
| Reasoning | 111 374 | 49 331 | 49 320 |
| Cache read (prompt reuse) | 14 548 316 | 3 778 274 | 2 107 573 |
| Prompt covered by cache | 99.25 % | 94.1 % | 90.7 % |
| Decode computed from DB | ≈ 40.6 t/s¹ | 48.8 t/s² | 47.8 t/s² |
| Decode from engine monitor | 48.8 t/s | 48.4 t/s | 48.6 t/s |
| Prefill from engine monitor | 344 t/s | 453 t/s | 499 t/s |

¹ Whole-call basis: (output + reasoning) / Σ LLM time — that session's DB has no TTFT/prefill split.
² Stream-window basis: (output + reasoning) / Σ streaming time, cross-checked against the monitor within ~1–2 %.

**Takeaway:** one GTX 1080 8 GB runs a 35B-class MoE local model at a stable ~48 t/s decode with 91–99 % prompt-cache reuse, with enough headroom for the model to drive three real-time graphics scenes end-to-end — write, self-verify in a headless browser, fix what the verification finds.

## Run locally

```powershell
git clone https://github.com/Rahim-Akad/qwen4-35b-a3b-gtx1080-report
cd qwen4-35b-a3b-gtx1080-report
start black-hole\black-hole.html        # fully offline
start lighthouse-island\lighthouse-island.html   # needs internet for the CDN
start jellyfish\jellyfish.html                 # needs internet for the CDN
```

Or just open the HTML files in a browser — no build step anywhere.
