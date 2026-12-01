# XAVIX Video Pack

**Claude already edits video. This pack makes it edit like a professional.**
13 tools across 6 stages: 8 open-source skills by [XAVIX AI](https://xavixai.com) plus 5 open tools they work with.

[العربية](#بالعربي) · [Install](#install) · [Full guide](https://xavixai.com/ar/guide/claude-video-editing)

## The 6 stages

| # | Stage | In this pack | Installed alongside |
|---|---|---|---|
| 1 | Story and prep | `reel-script-breakdown` · `footage-vault` · `edl-timecode-planner` | |
| 2 | Edit | `ffmpeg-reel-automation` | FFmpeg |
| 3 | Motion | `brand-reel-editor` | HyperFrames · Remotion |
| 4 | Sound | | earshot · real-sfx (optional: ElevenLabs) |
| 5 | Color | `brand-color-grade` | |
| 6 | **Quality (the most important)** | `reel-quality-director` · `pro-edit-standard` | |

`pro-edit-standard` is the director: it runs the stages in order, holds the bar (cuts on the beat, word-synced captions inside the safe zone, one grade, −14 LUFS mix) and blocks delivery until the reel scores at least 16/20.

## What each skill does

| Skill | Does |
|---|---|
| `pro-edit-standard` | The pipeline and the standard. Load it first on any video task. |
| `reel-script-breakdown` | Script with a timed scene table, voiceover written for the ear, on-screen text, shot list. |
| `footage-vault` | Read-only inventory of your archive: tags, duplicates, hero shots, picks per reel. |
| `edl-timecode-planner` | Edit decision list with exact timecodes, cuts snapped to word boundaries, CMX3600 export for Premiere / Resolve. |
| `ffmpeg-reel-automation` | `vidkit.py`: renders the EDL to 9:16 with 30 ms fades, music ducking, subtitles last, two-pass −14 LUFS. |
| `brand-reel-editor` | Branded motion with HyperFrames: colors from your logo, Arabic/RTL captions, safe zones, frame QA. |
| `brand-color-grade` | Per-shot fixes, then one look (Warm Premium, Natural, Cinematic or your LUT) with a comparison sheet. |
| `reel-quality-director` | Reference-reel analysis and a 10-point scorecard before delivery. |

## Install

**Recommended (installs everything, project-local):** open a terminal in your video project folder, run `claude`, and paste the prompt in [docs/INSTALL-PROMPT.md](docs/INSTALL-PROMPT.md). It installs the pack, HyperFrames, Remotion, real-sfx and earshot, handles ExFAT drives, and reports what it did.

**This pack only:**

```bash
# project-local
git clone --depth 1 https://github.com/popr4biatube-star/xavix-video-pack .tmp-xvp
mkdir -p .claude/skills && cp -R .tmp-xvp/skills/* .claude/skills/ && rm -rf .tmp-xvp

# or as a Claude Code plugin (user-wide)
claude plugin marketplace add popr4biatube-star/xavix-video-pack
claude plugin install xavix-video-pack@xavix-video-pack
```

Requirements: Claude Code, FFmpeg (macOS: `brew install ffmpeg-full` for drawtext and rubberband), Python 3.9+, Node.js 22+ for HyperFrames and Remotion.

> **External drive formatted ExFAT?** Don't install Python or Node packages on it directly: every small file takes a large fixed block, and 300 MB of libraries can eat 7–8 GB. The install prompt creates one fixed-size APFS image on the drive and installs inside it.

## Licenses

The pack is MIT. Some skills adapt parts of MIT / Apache-2.0 projects, see [CREDITS.md](CREDITS.md). The tools installed alongside keep their own licenses (Remotion needs a company license above 3 people; real-sfx publishes no license file). Use only footage and music you have the rights to, and get consent before publishing recognizable people.

---

## بالعربي

**Claude بيعمل مونتاج فعلاً. المجموعة دي بتخلّيه يعمله باحتراف.**
١٣ أداة على ٦ مراحل: ٨ مهارات مفتوحة المصدر من XAVIX AI، و٥ أدوات مفتوحة بتشتغل معاها.

| المرحلة | الأدوات |
|---|---|
| ١. القصة والتحضير | reel-script-breakdown · footage-vault · edl-timecode-planner |
| ٢. المونتاج | FFmpeg · ffmpeg-reel-automation |
| ٣. الموشن | HyperFrames · Remotion · brand-reel-editor |
| ٤. الصوت | earshot · real-sfx (واختياري ElevenLabs) |
| ٥. اللون | brand-color-grade |
| ٦. **الجودة (الأهم)** | reel-quality-director · pro-edit-standard |

**التثبيت:** افتح Terminal جوه فولدر مشروع الفيديو، اكتب `claude`، والصق البرومبت اللي في [docs/INSTALL-PROMPT.md](docs/INSTALL-PROMPT.md). الشرح كامل خطوة بخطوة في [الدليل على موقع XAVIX](https://xavixai.com/ar/guide/claude-video-editing).
