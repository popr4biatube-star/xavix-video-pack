---
name: "reel-quality-director"
description: "Quality bar for every reel (use alongside brand-reel-editor): footage-first ratio, text economy, beat-synced cutting, voiceover + music mix, reference-reel analysis, and a scored check before delivery."
---

# Reel Quality Director

brand-reel-editor says HOW to build a reel. This skill says what makes it GOOD. Apply it on every reel. A reel that fails the scorecard is not delivered — it is revised first.

## 0. Start from a reference when possible
If the user shares a reel they like (link or file), analyze it before building:
- Shot lengths: `ffmpeg -i ref.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null -` → list cut times, compute average/min/max shot length.
- Text density: extract a frame per second, count on-screen words and lines per screen.
- Color: mean luma / saturation / warm-cool balance of sampled frames.
- Structure: hook length, when the first real footage appears, where the CTA starts.
Write a short spec (pacing, text style, color, structure) and build to it. Never copy their brand, logo or text.

## 1. Footage first
- Real footage on screen ≥70% of the running time. Text sits OVER footage; plain-background text scenes max 2 in a row and max ~30% total.
- Every scene gets a background: if no footage fits, use a slow push on a still from the archive, not a flat color.
- Best shots first: pick hero=3 shots from footage_tags.csv; if transfer limits block a 4K hero shot, trim it on the Mac rather than settling for a weaker clip.
- Faces of clients / visible names only with consent.

## 2. Text economy
- Max 7 words per screen, max 2 lines. If the voiceover says it, the screen shows only the key words.
- With voiceover: captions appear word by word synced to the transcript; key words in the brand accent color.
- Each text screen stays up at least (words × 0.3s + 0.6s). Hook text must be readable with voiceover running.

## 3. Cutting and rhythm
- Montage shots 0.8–2.0s; talking or emotional beats up to 3–4s. Never the same shot length 4 times in a row.
- Cut on music beats (`npx hyperframes beats` writes beats/<audio>.json) or on voiceover word boundaries — never on arbitrary round numbers.
- Use at least: 2 match cuts (motion direction or shape continues across the cut), 1 speed ramp (`setpts` slow→fast on a drone move), 1 scale jump (wide → close).
- Energy curve: hook peak → problem tension → release/calm → solution build → emotional peak → clean CTA.
- Every clip moves: gentle push-in or drift if the camera is static.

## 4. Sound (a silent reel is never final)
- Voiceover cleanup: `highpass=f=80,afftdn=nf=-25,acompressor=threshold=-18dB:ratio=3,loudnorm=I=-16:TP=-1.5:LRA=11`.
- Music: royalty-free / licensed only; under voice, duck to about -18 dB relative (sidechaincompress, or volume automation at VO timestamps); music alone at about -14 LUFS.
- Light sound design only where it adds: soft whoosh on fast transitions, water/ambience under drone shots. No cheesy risers.
- End: music resolves or fades with the CTA, no hard cut mid-note.

## 5. Brand and polish
- Colors only from the logo; one grade across all clips (brand-color-grade; look B for travel / luxury).
- Safe zones respected; no orphan words; RTL punctuation correct.
- Logo appears max twice: small at start or corner, full at the CTA.

## 6. Scorecard (run before sending, score each 0–2)
1. First frame already has motion and makes you stop.
2. Hook text readable at normal speed with voiceover.
3. Footage ≥70% of screen time.
4. No screen over 7 words / 2 lines.
5. Cuts land on beats or words.
6. At least 2 match cuts + 1 speed ramp.
7. Grade consistent — clips look like one film.
8. Audio: clear voice, ducked music, clean ending.
9. Brand colors / logo / safe zones correct.
10. CTA is one clear action (link in bio / message / comment).
Minimum to deliver: 16/20 with no item at 0. Report the score and what was fixed to the user in one short line; list honestly anything that could not be met (e.g. missing voiceover) as a pending item instead of calling the reel final.