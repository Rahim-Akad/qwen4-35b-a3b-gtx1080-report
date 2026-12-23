# Bioluminescent jellyfish in Three.js — work report

**Date:** 2026-12-23 · **Session:** `ses_d5cf75baaffdCLq6DowxHVK4rA` · engine v0.1.73 ·
qwen4-35b-a3b-omko-iq4-xs-sm61-turbo · NVIDIA GeForce GTX 1080
**Live demo:** [jellyfish.html on GitHub Pages](https://rahim-akad.github.io/qwen4-35b-a3b-gtx1080-report/jellyfish/jellyfish.html)

## 1. Task

One self-contained HTML file on Three.js: a translucent bioluminescent jellyfish,
gliding smoothly through the dark volume of deep water. Requirements:

1. Bell — custom animated geometry / vertex shader: rhythmic
   contraction–expansion, a wave travelling from apex to rim; translucent
   Fresnel glow (cyan, violet, magenta rim-lighting); visible internal radial canals.
2. At least 12 trailing oral arms and thin tentacles — smooth phase-lagged
   sinusoids, organically lagging behind the bell's thrust cycle.
3. Environment: hundreds of drifting glowing marine-snow particles; light
   volumetric shafts from above; soft camera drift + OrbitControls.

## 2. Artifact and how to run

- `jellyfish.html` — a single file (original: `C:\Users\PC\jellyfish.html`). Three.js 0.160.0
  is connected via `<script type="importmap">` (jsdelivr); no other assets, no build step.
- Run: double-click or `start jellyfish.html` from the folder; internet is needed
  for the first CDN load.
- Controls: drag — orbit, wheel — zoom; on top — a slow autoRotate drift with damping.
- `preview.png` — reference frame 1280×720; frames of other pulse phases:
  `%TEMP%\opencode\jellyfish-{1..5}.png`.
- Session token statistics: `TOKENS.md` (engine DB + monitor).

## 3. Architecture

### 3.1 Shared impulse

GLSL chunk `GLSL_PULSE`: `pulseField(u, t) = pow(max(sin(t·2.1 − u·2.7), 0), 1.5)`,
where `u ∈ [0,1]` is the meridianal surface parameter (0 — apex, 1 — rim); WAVE_K = 2.7,
so the contraction crest crosses the bell in roughly one cycle. The chunk is included
in every vertex shader of the deformable geometry — canals, arms and tentacles share
the thrust phase and lag behind it through their own `lag`.

### 3.2 Materials and shaders

| Material | Shaders | What they do |
|---|---|---|
| bell | BELL_VERT / BELL_FRAG | radial compression `1 − 0.16·p·u^1.35`, mantle pull-down `−0.55·p·u³`, apex lift `+0.22·p·(1−u)²`, running membrane ripple; Fresnel `pow(1−|dot(N,V)|, 2.1)`; cyan→violet→magenta gradient by `vU`; additive, DoubleSide |
| canals / stomach / gonads | BELL_VERT + CANAL_FRAG | 16 radial canals (TubeGeometry) + stomach + 4 gonad arcs; the same deformation; `aU` per vertex derived from the TubeGeometry ordering: `0.06 + 0.92·min(1, floor(k/6)/48)` |
| tentacles | TENT_VERT / TENT_FRAG | 64 × 2 crossed ribbons; two travelling sinusoids `sin(1.15t − s·7.5 − φ)` and `sin(0.72t − 1.63·s·7.5 + 1.7)`; amplitude `∝ s^1.35·(0.5 + 0.9·thrust)`; roots follow `pulseField(1.0)` (mantle contraction); magenta→cyan gradient along the length, fade to the tips |
| oral arms | ARM_VERT / ARM_FRAG | 14 frilled ribbons (57×5 grid); frill ripple `sin(s·22 − 2t + across·2.6 + φ)`; glowing serrated edges |
| snow | SNOW_VERT / SNOW_FRAG | 800 points: sinking `mod(y − t·v, 24) − 12`, lateral sway, twinkle, soft sprites, depth fade |
| shafts | SHAFT_VERT / SHAFT_FRAG | 5 open cones: edge falloff `|dot(N,V)|^1.7`, vertical gradient upward, shimmer |
| background | BG_VERT / BG_FRAG | gradient dome (BackSide, depthWrite off) |

### 3.3 Geometry and counts

- bell: parametric grid 128×72 (9 417 vertices), `bellProfile(u)` profile with mantle curl;
- canals: 16 × TubeGeometry(48 tubular × 5 radial);
- arms: 14 × 57×5 = 3 990 vertices; tentacles: 64 × 2 × 41×2 = 10 496 vertices — both
  types merged into a single BufferGeometry → one draw call per type;
- snow: 800 points; shafts: 5 cones; gonads/stomach — tori and a sphere with constant `aU`.
- Post-processing: RenderPass → UnrealBloomPass(strength 0.7, radius 0.75, threshold 0.25) → OutputPass.
- Swimming: the `jelly` group follows a slow loop + a bobbing motion in time with the
  pulse (`pulseAt(0.35, t)`); camera — autoRotate 0.4 + damping.

## 4. Verification (chrome-devtools MCP, `file://`, 1280×720)

| Check | Method | Result |
|---|---|---|
| Console | `list_console_messages` after each of 4 loads | clean: no errors or warnings |
| Canvas | `evaluate_script` | canvas 1280×720, scene running |
| Bell deformation | frames in different phases (`preview.png`, `jellyfish-3/4/5.png`) | silhouette, edge and contraction phase differ |
| Tentacles and arms | the same frames | different bends and frill-ripple positions |
| Camera | two frames a second apart | azimuth changed: autoRotate + drift working |
| Shafts / snow | frames | shafts readable from above, snow drifts and twinkles |

## 5. Problems found while tuning

1. **Washed-out background**: the top dome gradient in linear ≈ 0.19 after sRGB
   conversion gave grey-blue "tap water". → darkened to top 0.006/0.028/0.058.
2. **Additive overexposure**: 14 arms + 64 tentacles + bloom produced a white blob
   in the centre. → lowered alpha and brightness multipliers on tentacles/arms;
   bloom threshold 0.12 → 0.25, strength 0.9 → 0.7.
3. **"Cage" instead of a bell**: canals glowed brighter than the membrane and read
   as a frame. → canals: uGlow 0.8, alpha 0.38; membrane: base layer raised 0.05 → 0.10.
4. **Invisible shafts**: the cones stood above the frame (centres y ≈ 6.5–7.5), the
   gradient squeezed brightness into the lower half. → centres y ≈ 3–4, height 14,
   gradient `pow(v, 1.2)·mix(0.35, 1)`, opacity 0.3.
5. **"Picket fence" on the arm edges**: edge-glow ×1.5 in a narrow
   smoothstep(0.55, 1) drew even vertical pickets. → ×1.1 and smoothstep(0.70, 1).

## 6. Tokens and time

See `TOKENS.md`: per-message usage and phases from the engine DB
(`tokens.{input,output,reasoning,cache.*}`, `time.{created,firstToken,streamed,completed}`)
plus monitor data. Generators: `%TEMP%\opencode\jf-tokens-{agg,md}.py`.

## 7. Folder contents

`REPORT.md` · `TOKENS.md` · `jellyfish.html` · `preview.png`
