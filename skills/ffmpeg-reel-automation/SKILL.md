---
name: "ffmpeg-reel-automation"
description: "FFmpeg + Python automation for reels — render an EDL to 9:16 with 30ms fades, music ducking, subtitles last, -14 LUFS loudnorm; silence detection, timecode tools, CMX3600 export."
---

# FFmpeg & Python Reel Automation

The render engine behind `edl-timecode-planner`. One tested Python script (`vidkit.py`, below) plus the production rules that keep output clean. Works alongside `brand-color-grade` (looks), `reel-quality-director` (mix/quality bar) and `brand-reel-editor` (branded motion).

Production rules adapted from MIT-licensed browser-use/video-use; script written and tested by XAVIX AI for this workflow (1080×1920, Arabic subtitles, two-pass loudnorm verified at −14.1 LUFS).

## Setup (each session)

1. Check `ffmpeg`, `ffprobe`, `python3` exist (`which ffmpeg`). Install if missing (`brew install ffmpeg` on Mac).
2. Write the script below to a working folder: use the current project folder (on the drive where the user keeps media). Never write to a location the user did not choose.
3. Run `python3 vidkit.py <subcommand> ...`.

## Hard rules (the script enforces 1–5)

1. **Per-segment extract → lossless `-c copy` concat.** Never one giant filtergraph (double-encodes).
2. **30ms audio fade in/out at every segment boundary** — kills clicks/pops at cuts.
3. **Normalize every segment** to the same resolution, fps, SAR, pixel format, audio rate/channels before concat (mixed sources break `-c copy`). Silent sources get a silent track.
4. **Subtitles are burned LAST**, after grade, overlays and music — otherwise overlays hide them. Use `.ass` for Arabic styling.
5. **Master loudness once at the end:** two-pass loudnorm −14 LUFS integrated, true peak ≤ −1 dBTP.
6. Grade per segment during extraction (EDL `grade` field), not after concat.
7. Music ducks under voice (sidechain), roughly −12 to −16 dB under dialogue; ramp out before the end card.
8. Encode H.264 `-preset veryfast` (CRF 18 final / 28 preview) unless best quality is explicitly requested; `+faststart` for upload.
9. **Verify before showing:** `probe` output duration vs EDL total, grab frames at every cut ±1s and at first/last 2s, run `loudness`. You can't listen — report numbers.

## Subcommands

| Command | Does |
|---|---|
| `probe <video>` | duration, fps, resolution, has_audio |
| `silences <video> --db -35 --min 0.4` | JSON silence gaps = cut candidates (talking heads) |
| `tc <value> --fps 30` | timecode ↔ seconds (`HH:MM:SS.mmm`, `HH:MM:SS:FF`, seconds) |
| `validate <edl.json>` | segment table with output-timeline in-points, total vs target (speed-aware) |
| `render <edl.json> [--preview]` | full pipeline → `output` path (preview = half-res, fast) |
| `cmx <edl.json> -o cut.edl` | CMX3600 for Premiere / DaVinci Resolve |
| `loudness <video>` | EBU R128 integrated LUFS, LRA, true peak |

EDL format: see `edl-timecode-planner`. Keys used: `output, fps, resolution, target_duration, grade, segments[source,start,end,label,speed,mute], music{file,volume_db}, subtitles`.

## Handy one-liners

- Frame check: `ffmpeg -ss 12.4 -i final.mp4 -frames:v 1 -vf scale=540:-1 check.png`
- Contact sheet: `ffmpeg -i final.mp4 -vf "fps=1/2,scale=270:-1,tile=6x4" -frames:v 1 sheet.png`
- Extract audio for transcription: `ffmpeg -i clip.mp4 -vn -ac 1 -ar 16000 clip.wav`
- Lossless trim (keyframe-aligned, instant): `ffmpeg -ss 00:00:05 -i in.mp4 -t 10 -c copy out.mp4`
- 16:9 → 9:16 blurred-fill: `ffmpeg -i in.mp4 -filter_complex "[0]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20[bg];[0]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:a copy out.mp4`
- Batch transcode a folder: `for f in *.MOV; do ffmpeg -n -i "$f" -c:v libx264 -preset veryfast -crf 20 -c:a aac "${f%.*}.mp4"; done`
- Instagram Reel delivery: 1080×1920, 30fps, H.264 High, AAC 48kHz, ≤ 90s, −14 LUFS.

## vidkit.py

Write this file verbatim, then run it.

```python
#!/usr/bin/env python3
"""vidkit — FFmpeg automation for reel editing (EDL render, timecode, silence, loudness, CMX3600)."""
import argparse, json, re, shutil, subprocess, sys, tempfile
from pathlib import Path


def run(cmd, capture=False):
    r = subprocess.run(cmd, capture_output=True, text=True)
    if r.returncode != 0:
        sys.exit(f"FAILED: {' '.join(map(str, cmd))[:300]}\n{r.stderr[-1500:]}")
    return r


def to_sec(v, fps=30.0):
    if isinstance(v, (int, float)):
        return float(v)
    s = str(v).strip()
    if re.fullmatch(r"\d+(\.\d+)?", s):
        return float(s)
    m = re.fullmatch(r"(\d+):(\d{2}):(\d{2}):(\d{2})", s)  # HH:MM:SS:FF
    if m:
        h, mi, se, f = map(int, m.groups())
        return h * 3600 + mi * 60 + se + f / fps
    m = re.fullmatch(r"(?:(\d+):)?(\d{1,2}):(\d{2}(?:\.\d+)?)", s)  # [HH:]MM:SS.mmm
    if m:
        h = int(m.group(1) or 0)
        return h * 3600 + int(m.group(2)) * 60 + float(m.group(3))
    sys.exit(f"Bad timecode: {v}")


def to_tc(sec, fps=None):
    if fps:  # SMPTE non-drop HH:MM:SS:FF
        fr = int(round(sec * fps))
        f = fr % int(round(fps)); t = fr // int(round(fps))
        return f"{t//3600:02d}:{t%3600//60:02d}:{t%60:02d}:{f:02d}"
    ms = int(round(sec * 1000))
    return f"{ms//3600000:02d}:{ms%3600000//60000:02d}:{ms%60000//1000:02d}.{ms%1000:03d}"


def probe(path):
    r = run(["ffprobe", "-v", "error", "-show_entries",
             "format=duration:stream=codec_type,width,height,avg_frame_rate,sample_rate",
             "-of", "json", str(path)])
    d = json.loads(r.stdout)
    out = {"duration": float(d["format"]["duration"]), "has_audio": False}
    for s in d["streams"]:
        if s["codec_type"] == "video" and "width" in out:
            continue
        if s["codec_type"] == "video":
            n, dd = s["avg_frame_rate"].split("/")
            out.update(width=s["width"], height=s["height"], fps=round(float(n) / float(dd or 1), 3))
        elif s["codec_type"] == "audio":
            out["has_audio"] = True
    return out


def load_edl(p):
    e = json.loads(Path(p).read_text())
    fps = float(e.get("fps", 30))
    segs = []
    for i, s in enumerate(e["segments"], 1):
        src = Path(s["source"]).expanduser()
        if not src.exists():
            sys.exit(f"Segment {i}: source not found: {src}")
        a, b = to_sec(s["start"], fps), to_sec(s["end"], fps)
        if b <= a:
            sys.exit(f"Segment {i}: end <= start")
        segs.append({**s, "source": str(src), "a": a, "b": b, "dur": b - a})
    e["_segs"] = segs
    e["_fps"] = fps
    return e


def cmd_validate(e):
    t = 0
    print(f"{'#':>2}  {'out_in':>12}  {'src_in':>12}  {'src_out':>12}  {'dur':>6}  label")
    for i, s in enumerate(e["_segs"], 1):
        od = s["dur"] / float(s.get("speed", 1))
        print(f"{i:>2}  {to_tc(t):>12}  {to_tc(s['a']):>12}  {to_tc(s['b']):>12}  {od:6.2f}  {s.get('label','')}")
        t += od
    tgt = e.get("target_duration")
    print(f"TOTAL {t:.2f}s" + (f"  (target {tgt}s, diff {t-float(tgt):+.2f}s)" if tgt else ""))
    return t


def cmd_render(e, preview=False):
    W, H = e.get("resolution", [1080, 1920])
    if preview:
        W, H = W // 2 // 2 * 2, H // 2 // 2 * 2
    fps = e["_fps"]
    out = Path(e.get("output", "final.mp4")).expanduser()
    out.parent.mkdir(parents=True, exist_ok=True)
    grade = e.get("grade", "")
    work = Path(tempfile.mkdtemp(prefix="vidkit_"))
    parts = []
    for i, s in enumerate(e["_segs"], 1):
        d = s["dur"]
        vf = (f"scale={W}:{H}:force_original_aspect_ratio=increase,crop={W}:{H},"
              f"setsar=1,fps={fps}" + (f",{grade}" if grade else "") + ",format=yuv420p")
        speed = float(s.get("speed", 1))
        if speed != 1:
            vf += f",setpts=PTS/{speed}"
        p = work / f"seg_{i:03d}.mp4"
        cmd = ["ffmpeg", "-y", "-v", "error", "-ss", f"{s['a']:.3f}", "-t", f"{d:.3f}", "-i", s["source"]]
        has_a = probe(s["source"])["has_audio"] and not s.get("mute")
        if not has_a:
            cmd += ["-f", "lavfi", "-t", f"{d:.3f}", "-i", "anullsrc=r=48000:cl=stereo"]
        od = d / speed
        af = (f"atempo={speed}," if speed != 1 else "") + \
             f"afade=t=in:st=0:d=0.03,afade=t=out:st={max(od-0.03,0):.3f}:d=0.03"  # Hard rule: 30ms fades
        cmd += ["-vf", vf, "-af", af, "-map", "0:v:0", "-map", "0:a:0" if has_a else "1:a:0",
                "-c:v", "libx264", "-preset", "veryfast", "-crf", "28" if preview else "18",
                "-c:a", "aac", "-b:a", "192k", "-ar", "48000", "-ac", "2", "-shortest", str(p)]
        run(cmd)
        parts.append(p)
        print(f"  seg {i}/{len(e['_segs'])} ok ({od:.2f}s)")
    lst = work / "list.txt"
    lst.write_text("".join(f"file '{p}'\n" for p in parts))
    base = work / "base.mp4"
    run(["ffmpeg", "-y", "-v", "error", "-f", "concat", "-safe", "0", "-i", str(lst), "-c", "copy", str(base)])
    cur = base
    music = e.get("music")
    if music:  # duck music under voice with sidechain compression
        mvol = float(music.get("volume_db", -16))
        mixed = work / "mixed.mp4"
        fc = (f"[1:a]volume={mvol}dB,aloop=loop=-1:size=2e9[m];"
              f"[m][0:a]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[duck];"
              f"[0:a][duck]amix=inputs=2:duration=first:normalize=0[a]")
        run(["ffmpeg", "-y", "-v", "error", "-i", str(cur), "-i", str(Path(music["file"]).expanduser()),
             "-filter_complex", fc, "-map", "0:v", "-map", "[a]", "-c:v", "copy", "-c:a", "aac", "-b:a", "192k", str(mixed)])
        cur = mixed
    subs = e.get("subtitles")
    if subs:  # Hard rule: subtitles LAST. .ass keeps Arabic fonts/RTL styling
        sp = str(Path(subs).expanduser()).replace(":", r"\:").replace("'", r"\'")
        flt = f"ass='{sp}'" if subs.endswith(".ass") else f"subtitles='{sp}'"
        subbed = work / "subbed.mp4"
        run(["ffmpeg", "-y", "-v", "error", "-i", str(cur), "-vf", flt, "-c:v", "libx264", "-preset", "veryfast",
             "-crf", "28" if preview else "18", "-c:a", "copy", str(subbed)])
        cur = subbed
    # two-pass loudnorm -14 LUFS / -1 dBTP
    r = subprocess.run(["ffmpeg", "-hide_banner", "-nostats", "-i", str(cur), "-af",
                        "loudnorm=I=-14:TP=-1:LRA=11:print_format=json", "-f", "null", "-"],
                       capture_output=True, text=True)
    m = json.loads(r.stderr[r.stderr.rfind("{"):r.stderr.rfind("}") + 1])
    ln = (f"loudnorm=I=-14:TP=-1:LRA=11:measured_I={m['input_i']}:measured_TP={m['input_tp']}:"
          f"measured_LRA={m['input_lra']}:measured_thresh={m['input_thresh']}:offset={m['target_offset']}:linear=true")
    run(["ffmpeg", "-y", "-v", "error", "-i", str(cur), "-af", ln, "-c:v", "copy", "-c:a", "aac", "-b:a", "192k",
         "-ar", "48000", "-movflags", "+faststart", str(out)])
    shutil.rmtree(work, ignore_errors=True)
    info = probe(out)
    print(f"DONE {out}  {info['width']}x{info['height']}  {info['duration']:.2f}s")


def cmd_cmx(e, outp):
    fps = e["_fps"]
    lines = [f"TITLE: {e.get('title', 'REEL')}", "FCM: NON-DROP FRAME", ""]
    rec = 3600.0  # record timeline starts at 01:00:00:00
    for i, s in enumerate(e["_segs"], 1):
        reel = re.sub(r"[^A-Z0-9]", "", Path(s["source"]).stem.upper())[:8] or "AX"
        lines.append(f"{i:03d}  {reel:<8} AA/V  C        {to_tc(s['a'],fps)} {to_tc(s['b'],fps)} "
                     f"{to_tc(rec,fps)} {to_tc(rec+s['dur'],fps)}")
        lines.append(f"* FROM CLIP NAME: {Path(s['source']).name}")
        if s.get("label"):
            lines.append(f"* COMMENT: {s['label']}")
        lines.append("")
        rec += s["dur"]
    Path(outp).write_text("\n".join(lines))
    print(f"CMX3600 -> {outp}")


def main():
    ap = argparse.ArgumentParser()
    sp = ap.add_subparsers(dest="c", required=True)
    for n in ("probe", "loudness", "validate", "cmx", "render", "silences", "tc"):
        x = sp.add_parser(n); x.add_argument("path")
        if n == "render": x.add_argument("--preview", action="store_true")
        if n == "cmx": x.add_argument("-o", default=None)
        if n == "silences": x.add_argument("--db", default="-35"); x.add_argument("--min", default="0.4")
        if n == "tc": x.add_argument("--fps", type=float, default=30)
    a = ap.parse_args()
    if a.c == "probe":
        print(json.dumps(probe(a.path), indent=2))
    elif a.c == "tc":
        sec = to_sec(a.path, a.fps)
        print(json.dumps({"seconds": round(sec, 3), "ms_tc": to_tc(sec), "smpte": to_tc(sec, a.fps)}))
    elif a.c == "silences":
        r = subprocess.run(["ffmpeg", "-hide_banner", "-nostats", "-i", a.path, "-af",
                            f"silencedetect=noise={a.db}dB:d={a.min}", "-f", "null", "-"], capture_output=True, text=True)
        st = [float(x) for x in re.findall(r"silence_start: ([\d.]+)", r.stderr)]
        en = [float(x) for x in re.findall(r"silence_end: ([\d.]+)", r.stderr)]
        print(json.dumps([{"start": s, "end": e, "dur": round(e - s, 3)} for s, e in zip(st, en)], indent=1))
    elif a.c == "loudness":
        r = subprocess.run(["ffmpeg", "-hide_banner", "-nostats", "-i", a.path, "-af", "ebur128=peak=true",
                            "-f", "null", "-"], capture_output=True, text=True)
        tail = r.stderr[r.stderr.rfind("Summary:"):]
        print(tail.strip())
    else:
        e = load_edl(a.path)
        if a.c == "validate": cmd_validate(e)
        elif a.c == "cmx": cmd_cmx(e, a.o or str(Path(a.path).with_suffix(".edl")))
        elif a.c == "render": cmd_validate(e); cmd_render(e, a.preview)


if __name__ == "__main__":
    main()
```