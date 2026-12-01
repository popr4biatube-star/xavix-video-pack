---
name: "reel-script-breakdown"
description: "Write a reel/video script with a timed scene breakdown, voiceover copy with delivery cues, on-screen text and shot list — Egyptian Arabic, 9:16 first. Use before any edit."
---

# Reel Script & Scene Breakdown (+ Voiceover Copy)

Turns an idea, a trip, a campaign brief or a pile of footage into a production-ready script: timed scenes, voiceover written for the ear, on-screen text, and the shots each scene needs. The output feeds `edl-timecode-planner` (cut list) and `brand-reel-editor` (the edit itself).

Adapted from MIT/Apache-licensed open skills: omer-metin/skills-for-antigravity (video-scriptwriting, voiceover), guia-matthieu/clawfu-skills (voiceover-direction), browser-use/video-use (structure archetypes).

## Principles (non-negotiable)

1. **Eye first, ear second.** Every scene says what we SEE before what we HEAR. If it can't be filmed or isn't in the footage, don't write it.
2. **First 3 seconds decide everything.** Scene 1 is a hook: a transformation, a number, a contradiction, or a striking visual. Never a logo, never "أهلاً بيكم".
3. **Script works three ways:** sound-off (on-screen text + visuals carry it), audio-only (VO carries it), and both together.
4. **Every second earns its place.** If a line doesn't move the viewer toward the payoff or the CTA, cut it.
5. **Footage-first when footage exists.** Inventory what was actually shot (use `footage-vault` if available) and write to the footage — don't write scenes that need shots you don't have. Flag gaps as "PICKUP NEEDED".
6. **Story, then sell.** Monetization/brand integration rides inside the narrative (a hotel, a car, a sponsor) — never a separate ad block unless the brief asks.

## Step 1 — Brief (ask only what's missing, max 4 questions)

Collect: goal (awareness / leads / sponsor deliverable), audience, platform + length (default IG Reel 30–60s, 9:16), brand (yours, a client's, or a sponsor's), CTA, must-include moments, VO yes/no (creator's voice, AI voice, or text-only).

## Step 2 — Pick a structure (adapt or invent)

| Use case | Arc |
|---|---|
| Travel highlight | HOOK → ARRIVAL → 3 HIGHLIGHTS (escalating) → QUIET MOMENT → PAYOFF → CTA |
| Honeymoon offer | HOOK (the dream shot) → WHO IT'S FOR → WHAT'S INCLUDED (3 beats) → TRUST PROOF → PRICE FRAME → CTA |
| Business / B2B | HOOK (pain or number) → PROBLEM → HOW WE SOLVE → PROOF → CTA |
| Sponsor road-trip | HOOK → CHALLENGE (distance/terrain) → PRODUCT IN USE (natural) → RESULT → CTA (brand + you) |
| Tip / myth-buster | HOOK (myth) → TRUTH → 3 TIPS → SAVE-THIS CTA |

## Step 3 — Scene breakdown table (the core deliverable)

Timecodes are output-timeline, `MM:SS.s`. Running total must equal target length ±1s.

| # | In–Out | Dur | Beat | VISUAL (what we see / shot type) | VO (Egyptian Arabic) | On-screen text (≤6 words) | SFX / Music | Footage |
|---|---|---|---|---|---|---|---|---|
| 1 | 00:00.0–00:02.5 | 2.5 | HOOK | Drone push-in over water villa, golden hour | "الفيلا دي سعرها أقل مما تتخيل" | أقل مما تتخيل | whoosh on cut | ✅ DJI_0412 |
| … |

Rules for the table:
- Scene length: hooks 1.5–3s; information beats 2–4s; hero/emotional shots up to 5s. Fast travel montage cuts 0.6–1.2s on the beat.
- One idea per scene. Change something visually at least every 2–3s (cut, move, text, zoom).
- On-screen text ≤ 6 words, readable at phone size, inside 9:16 safe zone (keep away from top 14% and bottom 20%).
- Mark the **payoff word** in the VO of each beat — the cut/animation lands on it.

## Step 4 — Voiceover copy (write for the ear)

- Egyptian colloquial, warm, confident, grounded. No corporate phrasing, no influencer hype, no clichés ("تجربة لا تنسى", "جنة على الأرض").
- Short sentences (≤ 12 words), one idea each. Numbers as spoken words ("تلات آلاف وخمسمية دولار").
- Pace: ~2–2.5 Arabic words per second conversational (≈130–150 wpm). Word count per scene ≤ duration × 2.3. Add 10–15% breathing buffer.
- Delivery cues inline: `[دافي، فضولي]`, `[وقفة]`, `(beat)`, **bold** = emphasis word.
- Read it aloud mentally: kill tongue-twisters and stacked consonants.
- If AI/ElevenLabs VO: expand abbreviations, write numbers out, add pronunciation in parentheses for place names.

Example:
```
[HOOK — هادي، واثق]
الفيلا دي... **سعرها** أقل مما تتخيل.
[وقفة]
[SHIFT — دافي]
تسع ليالي في المالديف، لاتنين، وكل حاجة متظبطة.
```

## Step 5 — VO brief (when a voice artist records it)

Project/format/duration/usage rights · brand personality (3–5 adjectives) · listener & their emotional state · voice spec (age, accent = Egyptian, tone, pace, energy 1–10) · references & anti-references · deliverables: WAV 48kHz/24-bit, dry, 3s room tone. Direct with **intention, not inflection** ("you're telling a friend you found a secret deal", not "say it higher").

## Step 6 — Copy pack

Caption (hook line first, 2–4 short lines, CTA, 3–6 targeted hashtags), cover text (≤4 words), pinned comment, and 2 alternative hooks for A/B.

## Output format

1. One-line concept + chosen arc
2. Scene breakdown table
3. Full VO script with cues (+ word count and estimated read time)
4. Shot list / pickups needed
5. Copy pack
6. Handoff note: "Ready for edl-timecode-planner" with target duration and music BPM if known

## Quality check before delivering

- [ ] Hook works with sound OFF
- [ ] Total duration = target ±1s; VO word count fits each scene
- [ ] Every scene has a visual that exists (or is flagged PICKUP)
- [ ] No cliché phrases; tone = Egyptian, warm, premium-not-flashy
- [ ] CTA is one action only
- [ ] Brand/sponsor integration feels native, not bolted on