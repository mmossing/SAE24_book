# SAE24_book — Jupyter Book

A Jupyter Book documenting Mike Mossing's 2024 TDA Global Cycling "South America Epic" —
Colombia, Ecuador, Peru, Bolivia, Chile, Argentina, and Patagonia. Earlier and simpler predecessor
of [nae25](https://github.com/mmossing/nae25)'s pipeline structure — no automated Strava-sync/
stage-CSV pipeline here; chapters and block breakdowns are hand-written, and photos/videos are
manually curated and renamed rather than auto-sorted.

## Current state

One markdown file per country (`argentina.md`, `bolivia.md`, `chile.md`, `colombia.md`,
`ecuador.md`, `patagonia.md`, `peru.md`), plus `intro.md` and `sae24-strava-rides.md`. Each country
file is broken into `## Block N: <label>` sections with a stats blurb (stages covered, total
km/climbing) and, where written, full narrative + embedded photos/videos/maps.

**Colombia is the only chapter with real narrative and media** (~1,700 words, 5 blocks, photos +
embedded YouTube clips from the tour's videographer). Every other country currently has only the
stats-blurb skeleton per block — no photos, no narrative prose. This is the same bottleneck
nae25 and tda19 are running into, just further along in one chapter and stalled everywhere else.

### Media conventions already in use (informal, not scripted)

- `_static/photos/`, `_static/videos/` — final, renamed media actually embedded in the book.
- `_static/photos_orig/`, `_static/videos_orig/` — pre-renamed originals, kept alongside.
- Naming: `b<block>_<MMDD><letter>.ext`, e.g. `b01_0701a.jpg` (block 1, July 1st, first item that
  day). This was done by hand — there is no renaming script in this repo (`notebooks/` only has
  `kml_visualization.ipynb` and `strava_gpx_utils.py`, both Strava/GPX-related, not media).
- One WhatsApp-sourced file survives with its original export naming:
  `processed_20240704_093538_85be0d78.mp4` — pattern is `processed_<YYYYMMDD>_<HHMMSS>_<hash>`,
  which is upload/processing time, not necessarily true capture time.
- At least one file (`col1.mov`) has no structured naming at all — fully manual placement.

### Raw archive location

Not on this machine — lives on the shared drive at
`/srv/storage/media/photos/travel/sae2024/unzipped_takeout/`, as ~17 unzipped Google Takeout
folders (`takeout-<timestamp>-NNN/Takeout/Google Photos/Photos from 2024/...`).

Format confirmed by inspection: filenames like `PXL_20241123_130522319.jpg` (Pixel phone camera;
date/time in the name itself), each with a `.json` sidecar carrying an authoritative
`photoTakenTime.timestamp` (Unix epoch) and `geoData` (lat/lon/altitude) — more reliable than raw
EXIF, and enough on its own to automatically match a photo to a stage by date, with GPS as a
tie-breaker. There's also a more systematically organized copy of this same media on Mike's
laptop, not yet migrated to this shared location.

## Media Handling Plan

This repo is the first place the plan gets prototyped, since it's the only one of the three
(nae25, tda19, SAE24_book) with an archive already reachable on this machine.

1. **Auto-sort by capture time/GPS.** For Takeout-sourced media: read each `.json` sidecar's
   `photoTakenTime` + `geoData`, match to a stage/block. There is currently **no `stages.csv`
   equivalent in this repo** — block-to-date mapping only exists as prose inside each country's
   markdown (e.g. colombia.md's block blurbs list which stages/dates fall in each block). Building
   a simple stage/date lookup table (from those existing blurbs, or a fresh itinerary source if
   one exists) is a prerequisite before auto-sorting can work here.
2. **Photo-elicitation narrative**, same as nae25/tda19 — walk photos chronologically per block in
   conversation, draft `## Block N` narrative prose from that discussion, rather than writing cold.
   Especially relevant for the 6 chapters that never got past the stats-blurb stage.
3. **At least three media sources, different trust levels:**
   - Own Google Takeout photos/videos — real timestamp + GPS, fully automatable.
   - Tour-staff-produced media (e.g. the videographer's YouTube clips already embedded in
     colombia.md) — presumably real timestamps if sourced the same way; not yet confirmed.
   - WhatsApp-shared media from other tour members — upload/processing timestamp only, unreliable
     for precise day-matching; needs a lower-confidence fallback (visual review or manual
     placement).

## What's Planned / Not Yet Done

- **Media/narrative for 6 of 7 countries** — only Colombia has real content; argentina, bolivia,
  chile, ecuador, patagonia, peru are stats-blurb skeletons only.
- **A stage/block date lookup** — needed before auto-sorting Takeout media can work (see above).
- **Migrating media from Mike's laptop** to the shared drive / this machine, where it's more
  systematically organized than the raw Takeout dump.
