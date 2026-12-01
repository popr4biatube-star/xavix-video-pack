---
name: "brand-reel-editor"
description: "Edit a vertical 9:16 branded reel from a script, a logo and real footage with HyperFrames — brand colors from the logo, Arabic/RTL captions, safe zones, render and frame QA."
---

# Brand Reel Editor

Produces a finished 1080x1920 MP4 reel from: a script (Arabic or English), a brand logo, and real footage clips. Built with HyperFrames (HTML + GSAP compositions rendered to MP4).

## Non-negotiable rules
1. **Brand identity comes only from the logo.** Sample colors from the logo's opaque pixels (Pillow, count dominant colors). Nothing introduced from outside it. Save the sampled values in the project (e.g. `brand.json`) and reuse them on every reel.
2. Make a transparent logo: if the file has alpha, crop to the alpha bbox; if not, key out the background color with soft alpha and un-premultiply. Never place a logo with a visible box around it.
3. Real footage over stock. Never show recognizable client faces or names (e.g. petal messages with names) without written consent — flag them to the user.
4. Show the user style frames before a full render when the look is new.

## Environment setup
- `npx -y hyperframes` (Node.js 22+ and FFmpeg required). If HyperFrames cannot download its browser (sandboxed or offline machine), point `HYPERFRAMES_BROWSER_PATH` at an installed Chromium/headless shell.
- Load fonts and GSAP locally so renders are deterministic: `npm i gsap @fontsource/cairo @fontsource/raleway`, copy `gsap.min.js` and the woff2 files into `assets/`, load them with @font-face (Cairo arabic + latin subsets, weights 700/900). Swap Cairo/Raleway for the brand's fonts.
- Always use `ffmpeg -nostdin` inside loops/heredocs.

## Composition rules (HyperFrames)
- Root: `<div id="root" data-composition-id="main" data-start="0" data-duration="N" data-width="1080" data-height="1920">`; one paused GSAP timeline registered at `window.__timelines["main"]`.
- Every timed element: `class="clip"` + `data-start` + `data-duration`.
- `<video>` elements must be DIRECT children of the root with their own data-start (never nested inside a timed div). Use `muted playsinline`, `class="clip vid"`, `object-fit: cover`, `z-index:0`; scene layers `z-index:1`.
- Only one root HTML file in the project folder — move backups into `_backup/`.
- Deterministic only: no Math.random / Date.now / network.

## Layout + readability
- Safe zone: text between y≈230 and y≈1500; keep right 150px clear of app buttons; bottom 20% empty for caption UI.
- Font sizes: headline 96–104px, main 74–84px, body 60px, secondary 44px. RTL (`direction: rtl`).
- Over footage: navy scrim gradient `rgba(navy,0.10) 0% → 0.45 38% → 0.88 100%` + text-shadow. Check text on bright shots (white beds, turquoise water, sun glare).
- Quote marks in RTL: use « » not “ ”.
- Avoid single-word orphan lines — force breaks with <br />.

## Pacing
- Hook must be readable WITH voiceover: ≥5s. Visual chaos first (0–1.8s), then text line by line ~1s apart, background elements dim to ~0.55 while text holds.
- Hook visual that works: a stack of objects from the niche (e.g. boarding passes for travel, receipts for finance) thrown in alternately from left/right every ~0.3s, spaced so each one stays readable.
- Color narrative: brand accent #1 (orange) = the problem, secondary/blue = the solution; dark scenes for chaos, light scenes for calm.
- Gentle push-in (scale 1.08→1) on every footage clip; footage montage slots ~1.4s each.

## Footage prep (per clip)
`ffmpeg -nostdin -ss S -t D -i SRC -an -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30,<per-shot base>,<brand grade>,format=yuv420p" -c:v libx264 -crf 20 -movflags +faststart clips/NAME.mp4` — see the brand-color-grade skill for filters.

## QA loop (mandatory)
1. `npx hyperframes lint` → 0 errors.
2. `npx hyperframes snapshot --at <one time per scene> --no-end --describe false`, build a contact sheet with Pillow, LOOK at it: overlaps, legibility, cut-off text, stray placeholders.
3. Fix, re-snapshot, then `npx hyperframes render -o NAME-vN.mp4` (~4s render per 1s of video on 2 CPUs).
4. Extract 3–6 frames from the rendered MP4 with ffmpeg and look again before sending.

## Delivery
- Save the full-quality MP4 to the project's exports folder. If a smaller share copy is needed (≤20MB), encode with `-crf 24 -maxrate 3.2M -bufsize 6M`.
- Voiceover: ask for an audio file (one file per scene works best), transcribe it word-level (faster-whisper or another word-timestamp tool) and retime every scene to the voice.
- Offer caption (Instagram: link in bio; Facebook: link at the end so the hook stays above 'See more').