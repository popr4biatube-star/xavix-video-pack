---
name: "edl-timecode-planner"
description: "Plan a cut as an EDL with exact timecodes — pick takes from transcripts, snap cuts to word boundaries, hit target runtime, export JSON EDL and CMX3600 for Premiere/Resolve."
---

# EDL & Timecode Planning

Turns a script (from `reel-script-breakdown`) plus raw footage/transcripts into an **Edit Decision List**: which source, which in/out, in what order, why. The EDL is rendered by `ffmpeg-reel-automation` (`vidkit.py render`) or imported into Premiere / DaVinci Resolve as CMX3600.

Adapted from MIT-licensed open skills: browser-use/video-use (hard cut rules, editor brief, EDL design) and silvabyte/skills edit-video (EDL schema, preview → adjust loop, narrative labels).

## Hard rules (correctness — never break)

1. **Never cut inside a word.** Snap every in/out to a word boundary from a word-level transcript (not phrase/SRT level).
2. **Pad every cut edge 30–200ms** (transcript timestamps drift 50–100ms). Default 50ms before first kept word, 80ms after last. Tighter for montage energy, looser for cinematic.
3. **Best cut points = silences ≥ 400ms.** 150–400ms usable after a visual check. < 150ms = mid-phrase, unsafe.
4. **Every cut must work on audio AND video.** Never reason the two tracks separately.
5. **Keep peaks:** laughs, reactions, emphasis beats — extend past the punchline to include the reaction.
6. **Subtitle times use output-timeline offsets:** `out_time = word.start − segment.start + segment_out_offset`.
7. **Confirm the plan in plain words before writing the EDL.** 4–8 sentences: shape, take choices, cut direction, length estimate. Wait for OK.
8. **Validate before render** (`vidkit.py validate`) — total runtime vs target, sources exist, end > start.

## Timecode formats (all accepted by vidkit)

| Format | Example | Use |
|---|---|---|
| `HH:MM:SS.mmm` | `00:01:02.500` | default, ffmpeg-native, ms precision |
| `HH:MM:SS:FF` | `00:01:02:15` | SMPTE frames (needs EDL `fps`) — for NLE handoff |
| seconds | `62.5` | quick math |

Convert: `python3 vidkit.py tc 00:01:02:15 --fps 30`. Frame math at 30fps: 1 frame = 33.3ms; at 25fps = 40ms; 24fps = 41.7ms. Match EDL `fps` to the delivery frame rate.

## Process

1. **Inventory.** `vidkit.py probe` every source (duration, fps, resolution, audio). Transcribe talking clips word-level (Whisper with `word_timestamps=True`, or ElevenLabs Scribe). Run `vidkit.py silences <clip>` to list gap candidates. For B-roll, use `footage-vault` tags.
2. **Pack the reading view.** One line per phrase, break on silence ≥ 0.5s: `[012.40-015.10] clip03  الفيلا دي سعرها أقل مما تتخيل`. Read this, not raw JSON.
3. **Pre-scan for slips:** stumbles, false starts, repeated takes, wrong facts. List them.
4. **Map script beats → takes.** For each beat pick the cleanest take; assemble by beat order, not source order. Unavoidable slip → keep and note it in `reason`.
5. **Fit runtime.** Sum durations. Over budget → drop a beat or trim tails, never speed up speech > 1.1×. B-roll can take `speed` 1.25–2× for energy.
6. **Write the EDL** (schema below), `validate`, show the table to the user.
7. **Adjust loop.** Small fixes by editing the one segment (start −0.2s, etc.) and re-validating — don't rewrite the whole list.
8. **Hand off:** render with `vidkit.py render edl.json --preview` first, or export `vidkit.py cmx edl.json` for Premiere/Resolve.

## Editor brief (for multi-take selection — use as a sub-task prompt)

```
You are editing a <type> reel. Pick the best take of each beat and assemble by beat.
INPUTS: packed transcript, context (2 sentences), speaker + delivery note,
structure (e.g. HOOK → ARRIVAL → HIGHLIGHTS → PAYOFF → CTA), slips to avoid, target runtime (s).
RULES: in/out on word boundaries; pad 30–200ms; prefer silences ≥400ms; over budget → drop a beat.
OUTPUT JSON only: [{"source","start","end","label","quote","reason"}] + one-line runtime check.
```

## EDL schema (vidkit-compatible)

```json
{
  "title": "MALDIVES_HONEYMOON_R1",
  "output": "./exports/maldives/final.mp4",
  "fps": 30,
  "resolution": [1080, 1920],
  "target_duration": 30,
  "grade": "eq=contrast=1.05:saturation=1.08",
  "narrative_notes": "Hook-first: villa reveal, then backed into the journey.",
  "segments": [
    {"source": "/abs/DJI_0412.MP4", "start": "00:00:03.200", "end": "00:00:05.700", "label": "HOOK: villa reveal", "mute": true},
    {"source": "/abs/A001_C003.MP4", "start": "00:00:12.350", "end": "00:00:15.180", "label": "VO: price line", "quote": "سعرها أقل مما تتخيل", "reason": "cleanest take, no stumble"},
    {"source": "/abs/GX0101.MP4", "start": 4.0, "end": 7.0, "label": "B-ROLL: boat", "speed": 1.5}
  ],
  "music": {"file": "/abs/bed.mp3", "volume_db": -16},
  "subtitles": "/abs/captions.ass"
}
```

Field notes: `label` = narrative role (HOOK / SETUP / PAYOFF / CTA / B-ROLL); `mute` drops source audio (B-roll under VO); `speed` changes output duration (validate accounts for it); `.ass` subtitles keep Arabic fonts/RTL styling; write outputs inside the project folder (or wherever the user keeps media), never to a location they did not choose.

## CMX3600 export (open the cut in Premiere / Resolve)

`python3 vidkit.py cmx edl.json -o cut.edl` → standard CMX3600, non-drop, record timeline starting 01:00:00:00, clip names + labels as comments. Import: Premiere → File › Import (.edl), Resolve → File › Import › Timeline › EDL, then relink media. Speed changes are not carried in CMX — reapply in the NLE.

## Deliver to the user

Segment table (out-in, src-in, src-out, dur, label), total vs target, list of known compromises (kept slips, pickups needed), then the EDL file(s).