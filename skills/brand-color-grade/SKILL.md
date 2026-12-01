---
name: "brand-color-grade"
description: "Color-grade and exposure-match footage from different shoots into one consistent look (Warm Premium, Natural, Cinematic, or your own LUT) with FFmpeg, including per-shot fixes and a comparison sheet."
---

# Brand Color Grade

Makes clips from different shoots (overcast mornings, harsh midday sun, dusk, candle-lit dinners) look like one film.

## Built-in looks (replace with your brand's look once you lock one)
- **B — Warm Premium (default for travel, hospitality and luxury reels)**
  `colorbalance=rs=0.04:bs=-0.05:rm=0.05:bm=-0.04:rh=0.08:gh=0.02:bh=-0.09,eq=saturation=1.08:contrast=1.04,curves=all='0/0.02 0.5/0.53 1/0.98'`
- **A — Natural** (business, tutorials, talking heads): `eq=contrast=1.02`
- **C — Cinematic** (long road-trip films; avoid when turquoise water sells the destination):
  `colorbalance=rs=-0.08:gs=0.01:bs=0.09:rh=0.08:bh=-0.07,eq=saturation=0.75:contrast=1.1,curves=all='0/0.07 0.3/0.27 0.7/0.73 1/0.94'`

## Workflow
1. Measure each source frame first (Pillow ImageStat): mean RGB, luma mean, luma stddev. Diagnose: luma <60 = underexposed; >150 with high sd = glare; blue mean ≫ red = cool cast; one channel ≫ others on water = oversaturated cyan.
2. Apply a **per-shot base correction BEFORE the look**:
   - Night / candlelight (luma ~35): `curves=all='0/0 0.12/0.16 0.4/0.52 1/1',eq=contrast=1.06` — lift mids, KEEP blacks. Do NOT use big gamma lifts (eq=gamma=1.75 washed it to grey and killed the candles).
   - Sun glare: `curves=all='0/0 0.5/0.47 0.85/0.8 1/0.94',eq=contrast=1.05`
   - Cool cast: `colorbalance=rm=0.04:bm=-0.04,eq=contrast=1.06`
   - Oversaturated turquoise: `eq=saturation=0.88:contrast=1.04,colorbalance=gm=-0.03`
   - Flat daylight: `eq=contrast=1.06:saturation=1.04`
3. For a new project or new look: extract 6 full-res frames spanning the extremes (day, night, glare, water, greenery, skin), render Original / A / B / C, build a 4-column comparison sheet, and review it yourself before sending. Fix any shot that looks washed, crushed or orange-skinned, then send and let the user choose.
4. Apply to clips: `-vf "<scale/crop>,<base>,<look>,format=yuv420p"` with `ffmpeg -nostdin`.
5. Verify: extract frames from the graded clips side by side — they should read as one film.

## Limits (tell the user honestly)
- No local masks / power windows (can't brighten only a face) and can't add light that isn't in the shot.
- Clips with recognizable faces: check skin tone before approving.
- A user-supplied LUT (.cube) can be applied with `lut3d=file.cube` in place of the look.