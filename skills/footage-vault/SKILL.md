---
name: "footage-vault"
description: "Inventory, visually tag, dedupe and pick shots from your video archive (any folder or external drive) — read-only on originals, builds _vault/footage_tags.csv and per-reel pick lists."
---

# Footage Vault

Turns a raw video archive into a searchable shot library. **Read-only on originals** — never move, rename or edit source files; write only inside `_vault/` at the archive root.

## Setup
- Ask the user for the archive root (`ARCHIVE_ROOT`), e.g. `/Volumes/<Drive>/footage` or `D:\Footage`. Never guess it.
- Process on the machine that holds the files whenever possible (copying 4K footage elsewhere is slow).
- Long jobs: write resumable scripts (skip rows already done) and run them in chunks, so a dropped session does not restart the whole archive.

## Phase 1 — Inventory
`find` video files (mp4/mov/m4v/insv/lrv/mts) under `ARCHIVE_ROOT`, pruning *.sparsebundle, node_modules, .git, .Spotlight-V100, .fseventsd, .Trashes and `._*` files. For each: ffprobe → path, folder, size_mb, duration, width/height (swap on 90/270 rotation), orientation, fps, codec, creation time, GPS (com.apple.quicktime.location.iso6709), device. Save `_vault/footage_catalog.csv`. Report clips, hours, per-folder counts, vertical/4K share, years, GPS clusters.
- INSV/LRV (Insta360) are raw 360 — they need export from Insta360 Studio before use.
- Files that look downloaded (very long, odd names) may not be the user's own footage — exclude until the user confirms the rights.

## Phase 2 — Visual tagging
1. One frame per clip at 40% duration → `_vault/thumbs/<ID>.jpg` (360px), IDs like D0001 in `clip_ids.csv`.
2. Contact sheets of 24 (6x4) with the ID drawn on each → `_vault/sheets/`.
3. LOOK at every sheet and tag each ID: `id|shot|hero(0-3)|faces(0/1)|note`. Starter shot vocabulary (extend it for the user's niche): beach, sea, boat, island, cliff, waterfall, jungle, resort, room, dinner, sunset, couple, people, landmark, village, city, street, garden, lake, product, interior, talking-head, reject.
4. Location: folder name → GPS box → visible landmarks. Write the destination/location column only when one of these supports it.
5. Duplicates: same size_mb + duration → `duplicate_of`; propagate location across duplicates.
6. Write `_vault/footage_tags.csv` (id, location, shot, hero, faces, note, orientation, res, duration_s, duplicate_of, subfolder, path).

## Phase 3 — Picks for a reel
For each scene slot in the script, filter: not duplicate, not reject, vertical preferred, hero ≥2, faces=0 unless consent is confirmed. Write `_vault/<reel>_picks.csv` with slot + reason, build a picks contact sheet, verify each thumbnail matches its tag, and flag consent issues (clients, visible names, minors).

## Privacy
- Never publish or upload a clip with recognizable people without their consent.
- Keep `_vault/` on the user's own drive; it contains GPS and device data.
