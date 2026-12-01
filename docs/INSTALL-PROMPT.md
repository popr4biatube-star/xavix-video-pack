# Install prompt

Open a terminal inside your video project folder, start Claude Code with `claude`, and paste everything in the box below.
Claude installs the whole kit inside that folder, checks it, and reports back. It does not edit any video yet.

```text
Set up this folder as a professional video-editing workspace for Claude Code.
Install everything PROJECT-LOCALLY (inside this folder only), verify it, report, then stop.
Do not edit any video yet. Reply in the language I write in.

RULES
- Work only inside the current folder. Never write to my home folder or system drive except through
  package managers (brew / winget / npm / uv), and ask me before running any of those.
- Before each step, say in one line what you are about to do.
- If a step fails: stop, show the exact error, explain it in one sentence, propose a fix, and wait.

STEP 0 - CHECK
1. Detect the OS and print the absolute path of this folder.
2. Check: node (22.19+), python3 (3.9+), git, uv, ffmpeg + ffprobe. List what is missing with install
   commands (macOS: brew install node uv ffmpeg-full; Windows: winget). Wait for me to install.
3. `ffmpeg -hide_banner -filters` must include drawtext and rubberband; if not, on macOS recommend
   `brew install ffmpeg-full` and putting it first in PATH.
4. Detect this folder's filesystem (macOS: `diskutil info` on its volume; Windows: `fsutil fsinfo volumeinfo`)
   and free space (`df -h .`). Under 3 GB free: stop and tell me.
5. If the filesystem is ExFAT or FAT32, do NOT install Python or Node packages directly here (thousands of
   small files waste huge space on ExFAT). On macOS create ONE fixed-size APFS image and use it as TOOLS_DIR:
   `hdiutil create -size 2g -type UDIF -fs APFS -volname ClaudeTools ./claude-tools.dmg`
   `hdiutil attach ./claude-tools.dmg -nobrowse`  -> TOOLS_DIR=/Volumes/ClaudeTools
   (do not use a sparsebundle; it fails on ExFAT). Otherwise TOOLS_DIR=./tools.
   On Windows with ExFAT: tell me to use a folder on an NTFS drive and stop.

STEP 1 - XAVIX VIDEO PACK (8 skills, MIT)
`git clone --depth 1 https://github.com/popr4biatube-star/xavix-video-pack ./.tmp-xvp`
Copy every folder in ./.tmp-xvp/skills/ into ./.claude/skills/, then delete ./.tmp-xvp.
Skills: pro-edit-standard, reel-script-breakdown, footage-vault, edl-timecode-planner,
ffmpeg-reel-automation, brand-reel-editor, brand-color-grade, reel-quality-director.

STEP 2 - HYPERFRAMES (captions + motion graphics, Apache-2.0)
`npx skills add heygen-com/hyperframes` and choose "Core Skills". Keep the skills in ./.claude/skills.

STEP 3 - REMOTION (advanced animation with React)
`npx skills add remotion-dev/skills`, make sure they end up in ./.claude/skills.
Tell me: Remotion is free for individuals and companies of up to 3 people; bigger companies need a
Company License (https://www.remotion.dev/docs/license).
On ExFAT, any Remotion project's node_modules must live inside TOOLS_DIR.

STEP 4 - REAL-SFX (real recorded SFX on exact frames)
`git clone --depth 1 https://github.com/Clipwing/skills ./.tmp-clipwing`
Copy the WHOLE ./.tmp-clipwing/skills/real-sfx folder to ./.claude/skills/real-sfx, delete ./.tmp-clipwing.
In ./.claude/skills/real-sfx run `python3 scripts/setup.py init --uisfx --index` then `python3 scripts/setup.py check`.
Tell me: it ships 78 CC0 UI sounds; point it at my own sound library with
`python3 scripts/setup.py scan <folder>`. The repo has no license file: check with its author before
commercial use of its code.

STEP 5 - EARSHOT (generates and listens to sound, MIT)
1. For this command only set: UV_CACHE_DIR=TOOLS_DIR/uv-cache UV_TOOL_DIR=TOOLS_DIR/uv-tools
   UV_TOOL_BIN_DIR=TOOLS_DIR/bin UV_PYTHON_INSTALL_DIR=TOOLS_DIR/python UV_LINK_MODE=copy
2. `uv tool install "earshot[mcp] @ git+https://github.com/Leonxlnx/earshot"` then `uv cache clean`.
3. Clone https://github.com/Leonxlnx/earshot (depth 1) to ./.tmp-earshot; copy skills/* into ./.claude/skills/
   and commands/*.md into ./.claude/commands/ as earshot-make.md and earshot-make-set.md; delete ./.tmp-earshot.
4. Merge into ./.mcp.json (never overwrite it) a server "earshot": command = absolute path of
   TOOLS_DIR/bin/earshot, args ["mcp"], env {"EARSHOT_THREADS": "3"}.
5. If TOOLS_DIR is a disk image, write ./mount-tools.sh that attaches it, and tell me to run it after each restart.

STEP 6 - THE STANDARD
Add this line to ./CLAUDE.md (create it if missing, never delete what is there):
"For any video task, load the pro-edit-standard skill first and follow its six stages and quality gate."

STEP 7 - OPTIONAL: ELEVENLABS
Do not install it. Tell me that for AI voice, music and SFX from text I can add the ElevenLabs connector
with my own API key, and that commercial use needs a paid ElevenLabs plan.

STEP 8 - VERIFY AND REPORT
1. Run `TOOLS_DIR/bin/earshot --version`, the ffmpeg filter check, and list ./.claude/skills.
2. Table: tool | installed (yes/no) | where | license | stage it serves (1 story, 2 edit, 3 motion, 4 sound,
   5 color, 6 quality).
3. Free disk space before and after.
4. Tell me to restart Claude Code in this folder, then suggest a first test:
   "Use pro-edit-standard to make a 30-second reel from the clips in ./footage with Arabic captions."
```
