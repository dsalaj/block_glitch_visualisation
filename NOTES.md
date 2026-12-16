# Storm — block glitch visualisation

Standalone storm visualisation driven by oscillators and smoothed noise.

Open `storm.html` in a browser. No dependencies, works offline.

## Files
- `storm.html` — the whole thing (HTML/CSS/JS, Canvas 2D).
- `chapter_title.html` — animated chapter title generator.

## Controls
- `Space` / click — trigger lightning
- `H` — hide HUD
- `A` — toggle auto (oscillators) vs manual sliders
- Hex icon top-right — panel with sliders, glow / scanline toggles, STRIKE button

## How it works (map of `storm.html`)
- **Layout** (`resize`): 3 tall bands at fractions of height `[0–.215] [.352–.552] [.705–.830]`,
  2 dash bands (5 rows each) centred at `.284` and `.628`.
  Fine sizes are CSS px × DPR: stripe pitch 3, line 62% of pitch; tick 1.9×4, tick pitch 3, row gap 12.5.
- **Parameters** (`updateParams`): `P.I` intensity, `P.D` density, `P.C` chaos, each = sum of slow sines + noise.
  - I → block brightness, glow gain, strike frequency
  - D → band coverage target (`0.10 + 0.30*D`), dense-run probability in dash rows
  - C → spawn rate, block lifetime, jumps/resizes, texture re-rolls, band tears, row rewrites/shifts
- **Blocks** (`spawn`, `updateTall`, `drawTall`): stripes with per-stripe hash brightness, occasional dark
  stripe, odd long/short stripe. 28% of spawns abut an existing block (gives the half-dim/half-bright look).
- **Lightning** (`strike`, `flashVis`): 1–2 blocks per tall band, strobe-in → hold ~2 s → fade 0.6–0.9 s.
  Clears normal blocks under it. Rest of the field keeps going (restraint = reads as lightning, not noise).
- **Dash rows** (`fillSpan`, `updateDash`): Uint8Array of tick columns filled with dense / sparse / gap runs,
  rewritten in random spans; rows also rotate and jitter.
- **Rendering**: colour LUT (black → teal → ice → white-hot), rects bucketed by colour (one fill per colour).
  Scene canvas fades instead of clearing (phosphor persistence, τ = 45 ms). Bloom = downsample chain
  1/2…1/32, multiply-tinted blue, added back with weights `[0, .07, .2, .32, .42]`. CSS scanlines + vignette.

## Tuning history
1. First pass too dense, too cyan, glow too strong.
2. Lowered coverage, glow weights, dash density.
3. Bars looked too blue (glow adding on top) → cut the 1/4 glow level, raised min block level.

## Ideas / open points
- Lower glow tint saturation for a more grey-teal look.
- Possible: add Wind, Clouds, Rain, Heat and Thunder modes.
- Possible: record a video/GIF export, or publish as a shareable page.

---

# Chapter title generator — `chapter_title.html`

Added 2026-12-08. A standalone tool for making animated chapter title cards in the same storm style, designed for live recording.

## Usage
- TITLES textarea, one per line: `Chapter 1: Laser Modules | optional subtitle`.
  The parser splits it into a kicker ("CHAPTER 01", numbers zero-padded), a title and a subtitle. Roman numerals and Part/Episode/Step etc. work.
- `Enter` play · `Esc` stop · `←/→` switch title · `H` panel · `F` fullscreen. Panel + cursor hide while playing; screen stays black after the outro.
- Settings persist in localStorage (`diycyberpunk.chapterTitle.v1`).
- Render resolution is fixed (default 1920×1080 canvas, CSS-scaled to fit the window), so layout is identical however the window is sized.

## Timeline (speed 1×)
pre-roll black → intro 1.8 s (storm-bar noise in the title band, letters revealed by stripe blocks, kicker typed with cursor,
lightning lock at 0.72·Tin = white-hot strobe + bloom boost + ambient band flashes) → hold N s (idle glitches: slice+RGB split,
char re-scramble, bar flicker, frame tear; scanner sweep on the rule) → outro: CRT OFF (scramble then collapse to line → dot) /
GLITCH OUT (blocks dissolve in bar flashes) / FADE / HOLD.

## Implementation notes
- Reuses storm.html's LUT, rect buckets, phosphor fade, blue-tinted bloom chain, block/dash-row generators.
- Title is drawn per-glyph into its own canvas (so each char can scramble), stripes are cut with a `destination-out` 1-px strip
  aligned to the global stripe grid; segments are masked the same way; slices/RGB split happen when blitting to the scene.
- Palettes: teal (storm), ice, amber, magenta, acid, alert red.
- `window.__title` exposes play/stop/select + current time for automated screenshots.
