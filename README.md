# The Big River All Stars — Live at The Dangar Island Bowlo (13 Dec 2026)

Managed with **[GitStud.io](https://gitstudio.web.app)** — Sovereign Media Vault & Git LFS Workspace for Film and Audio Creators.

- **Band:** **The Big River All Stars** (Western Swing / Honky Tonk)
- **Lineup:** **Steve** (Drums & Guitars), **Pete** (Keys), **Alex** (Bass), **James** (Guitar & Lead Vocal) — *all 4 members sing*
- **Venue & Date:** **The Dangar Island Bowlo** · Sunday 13 December 2026
- **Production Plan:** See [`PRODUCTION_PLAN.md`](PRODUCTION_PLAN.md) and [`gig.yaml`](gig.yaml)

## Planned Deliverables
- **Individual 4K (`3840×2160`) Track Videos** (`concert_edit/deliverables/tracks/`) — calm *Last Waltz* filmic aesthetic, song-start lower-thirds, mastered `-14 LUFS` audio
- **4 Distinct Widescreen 4K Highlight Reels** (`30s`, `60s`, `90s`, `120s`) — 70s cinematography multi-panel splits, dynamic colour grades, and Western Swing / Honky Tonk graphics
- **20 Vertical 9:16 (`1080×1920`) Shorts** (`concert_edit/deliverables/shorts/`) — dynamic beat-synced cuts, vertical split-screens, and banter captions
- **Lower-Resolution Fast-Upload Proxies** (`concert_edit/deliverables/web_1080p/`) — VideoToolbox `1080p` (`+faststart`) web streams for rapid upload and instant browser playback
- **YouTube Thumbnails (`1920×1080`) & Upload Kit** (`concert_edit/deliverables/thumbnails/`)

## Local Git + LFS Setup (Push & Pull)
This repository is pre-configured with `.gitattributes`, `.gitignore`, and `.lfsconfig`. Authenticate your local Git LFS client using your personal GitStudio key (stored strictly in local `.git/config`, never committed to GitHub):

```bash
git lfs install
git clone https://github.com/gitstudiorepos/bigriverallstars-13dec2026.git
cd bigriverallstars-13dec2026
git config --local lfs.url "https://gitstudio.web.app/api/lfs/batch?key=<YOUR_GITSTUDIO_KEY>"
git config --local lfs.locksverify false
git lfs pull
```

## Safe Large-File Sync & Google Antigravity
- Uploading multi-gigabyte media? Read [`LARGE_FILES_GUIDE.md`](LARGE_FILES_GUIDE.md) and run `./sync-large-files.sh --dry-run` followed by `./sync-large-files.sh --yes` (plus `./check-sync-progress.sh` in Window 2 for live ETAs) so `.git/lfs/objects/` is verified & pruned after every file.
- Ready for **[Google Antigravity](https://antigravity.google)** via [`AGENTS.md`](AGENTS.md) and `.agents/skills/gitstudio-sync/SKILL.md`.
