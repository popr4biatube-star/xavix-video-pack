---
name: "pro-edit-standard"
description: "The professional editing standard and pipeline for every video task: runs the six stages in order (story, edit, motion, sound, color, quality), says which XAVIX Video Pack skill does each one, and blocks delivery until the result meets the standard. Use first on any reel, short, ad or edit request."
---

# Pro Edit Standard

Claude can already cut video. What separates an ordinary edit from a professional one is **order, taste and checking**. This skill is the director: it decides what happens in which order, holds the bar, and refuses to call a video finished before it passes.

## The six stages (always in this order)

| # | Stage | Skill / tool | Output of the stage |
|---|---|---|---|
| 1 | Story and prep | `reel-script-breakdown`, `footage-vault`, `edl-timecode-planner` | script + scene table, shot picks, EDL with exact timecodes |
| 2 | Edit | FFmpeg + `ffmpeg-reel-automation` | clean cut: word-boundary cuts, 30 ms fades, normalized segments |
| 3 | Motion | HyperFrames, Remotion, `brand-reel-editor` | captions, titles, graphics, transitions on brand |
| 4 | Sound | earshot, real-sfx (optional: ElevenLabs) | voice cleaned, music ducked, SFX on the frame |
| 5 | Color | `brand-color-grade` | exposure matched, one grade across all clips |
| 6 | Quality | `reel-quality-director` + this standard | scorecard ≥ 16/20, QA report |

Skip a stage only when it truly does not apply (e.g. no footage → no color stage) and say so. Never jump to motion before the story and the cut are approved.

## The standard

**Story**
- The first 1.5 s stop the scroll: motion in frame one, a number, a contradiction or a striking visual. Never a logo or a greeting.
- One idea per scene. Every scene has a job; if it has none, cut it.
- One CTA, one action.

**Cutting**
- Reels: shots 0.8–3 s; never the same length four times in a row.
- Cut on the music beat or at the end of a spoken phrase, never inside a word.
- Vary shot size across cuts (wide → close). Every static shot gets a slow push or drift.

**Motion**
- Everything eases in and out; no linear moves, no pop-ins.
- One motion language per video. Motion carries meaning (reveal, emphasis, transition), never decoration.
- Brand colors come from the logo only.

**Sound**
- Voice: high-pass 80 Hz → de-noise if needed → compressor → loudness normalize.
- Music sits under the voice (ducked), resolves or fades with the CTA.
- SFX land on the exact frame of the action; light touch, no cheesy risers.
- Final mix: −14 LUFS integrated, true peak ≤ −1 dBTP. A silent reel is never final.

**Color**
- Fix each shot first (exposure, white balance, glare), then apply ONE look to all clips.
- Natural skin tones, no clipped highlights, no crushed candles at night.

**Text**
- Max ~6–7 words on screen, max 2 lines, word-synced to the voice.
- Inside the 9:16 safe zone: clear of the top ~12%, the bottom ~20% and the right ~150 px.
- Arabic: RTL, « » quotes, no orphan words; Latin terms isolated (`<bdi>`). Captions burned in last.

**Delivery**
- Reels: 1080×1920, H.264 High, constant frame rate (match the source, usually 30), AAC 48 kHz, `+faststart`.

## Quality gate (mandatory before anything is called final)
1. Render, then extract a frame at every cut ±1 s and at the first and last 2 s — look at them.
2. Measure loudness (`ffmpeg -i out.mp4 -af ebur128=peak=true -f null -`).
3. Check: black frames, typos, text outside the safe zone, logo boxes, faces without consent.
4. Run the `reel-quality-director` scorecard. Below 16/20 or any item at 0 → fix and re-check.
5. Report in one short block: score, what was checked, what was fixed, anything still pending (e.g. "voiceover missing"). Never hide a gap.

## Working rules
- Ask only what is missing (goal, audience, length, brand, CTA). Default: Instagram Reel, 9:16, 30–45 s.
- Work inside the project folder; never write to a location the user did not choose.
- Real footage and licensed audio only. Check every third-party asset's license before commercial use.
- Show style frames before a full render when the look is new.
