# The Big River All Stars — Live at The Dangar Island Bowlo (Production Plan)

> **Security Note:** Never commit your secret GitStudio API key into tracked files or `.lfsconfig`. Store `lfs.url` strictly inside local `.git/config` (`https://gitstudio.web.app/api/lfs/batch?key=<GS_KEY>`), and browse the project via `https://gitstud.io/browse?key=<GS_KEY>`.

---

## 1. Confirmed Project & Deliverable Specs

- **Band:** **The Big River All Stars** (Western Swing / Honky Tonk)
- **Venue & Date:** **The Dangar Island Bowlo** — **13 December 2026**
- **Gig Folder:** `/Users/peter/silenus/autoTube/BigRiverAllStars13Dec26`
- **Lineup (all 4 members sing):**
  - **Steve** — Drums & Guitars *(vocals)*
  - **Pete** — Keys *(vocals)*
  - **Alex** — Bass *(vocals)*
  - **James** — Guitar & Lead Vocal *(vocals)*
- **Sources:** 2 × ~1 hr 8K 360° equirectangular `.mp4` sets (camera mostly stationary, possibly shifted a few inches to a foot during the gig).
- **Target Deliverables:**
  1. **Individual 4K (`3840×2160`) Track Videos:** Every song across both sets, rendered **directly from the 8K 360° sources** (single-generation 4K quality — no full continuous 2-hour concert movie).
  2. **4 Distinct Widescreen 4K (`3840×2160`) Highlight Reels:** `30s`, `60s`, `90s`, and `120s`, each using a different creative style, 70s cinematography split-screens, dynamic colour filters, and Western Swing / Honky Tonk graphics.
  3. **20 Vertical 9:16 (`1080×1920`) YouTube Shorts:** Very dynamic, beat-synced fast cuts with energetic camera motion, vertical split-screens, dynamic colour/B&W shifts, and word-synced banter captions.
  4. **Lower-Resolution Fast-Upload Renders (`web_1080p/`):** Built via `/Users/peter/silenus/autoTube/engine/build_web_proxies.py` (`1080p` H.264 VideoToolbox + `+faststart` for all tracks, all 4 highlight reels, and web-optimized Shorts — ~5×–6× smaller than 4K masters for fast GitStudio upload and instant browser playback).
  5. **YouTube Thumbnails (`1920×1080`):** Custom thumbnails for every track and all 4 highlight reels (*The Big River All Stars · Live at The Dangar Island Bowlo*), plus `YOUTUBE_UPLOAD_KIT.md` and `shorts_manifest.csv`.

---

## 2. Phase 0 — GitStudio Setup & Pre-Render Non-LFS Sync

*(Can be initialized before or right as the second MP4 export finishes.)*

1. **GitStudio Connection:**
   - GitStudio project is already created.
   - Store the project key strictly in local `.git/config`:
     - `git config --local lfs.url "https://gitstudio.web.app/api/lfs/batch?key=<GS_KEY>"`
     - `git config --local lfs.locksverify false`
     - `git config --local lfs.activitytimeout 120`
     - `git config --local lfs.transfer.maxretries 5`
   - Never put `key=<GS_KEY>` into `.lfsconfig` or any committed file.
   - Browser link: `https://gitstud.io/browse?key=<GS_KEY>`
2. **Initialize Repo Structure (`ConHighYear7Soloist11Nov2026` layout):**
   - Set up `.gitattributes` (Git LFS tracking for `.mp4`, `.mov`, `.insv`, `.lrv`, `.wav`, etc.), `.gitignore`, `.lfsconfig` (URL base only, no key), `README.md`, `PRODUCTION_PLAN.md`, `gig.yaml`, wave upload scripts (`run-wave.sh`, `sync-large-files.sh`, `check-sync-progress.sh`), and `concert_edit/` directory structure.
3. **Pre-Render Sync (Non-LFS Only):**
   - Commit and push the repository structure and **non-LFS files only** (`README.md`, `PRODUCTION_PLAN.md`, `gig.yaml`, `.gitattributes`, `.gitignore`, `.lfsconfig`, upload helper scripts, and subsequently EDLs, `setlist_and_captions.yaml`, `REVIEW_CHECKLIST.md`) prior to rendering.
   - Keep raw `.insv` / `.lrv` / 8K `.mp4` files unstaged during Phase 0 so large binary uploads do not delay rendering.

---

## 3. Phase 1 — Export Verification, Ingest & Concert-Grade Audio Mastering

*(Runs under `/Users/peter/silenus/autoTube/.venv/bin/python` + `caffeinate -dimsu` once both MP4 exports finish writing.)*

1. **Verify Exports & Headroom:**
   - Confirm both 1-hour 8K 360° `.mp4` exports are completely written (`ffprobe` duration, resolution, frame rate, audio streams) and verify disk headroom.
2. **Ingest & Lossless Audio Extraction:**
   - Run `autotube.py ingest` to register set durations/offsets and extract 24-bit / 48 kHz raw WAVs (`set1_raw.wav`, `set2_raw.wav`).
3. **Concert-Movie Audio Mastering Upgrade (`engine/step02_audio.py`):**
   - Port/adapt the spectral inspection and stereo cleanup/mastering chain from `autotube-worker`:
     - Profile raw camera audio for sub-bass rumble, 200–400 Hz room boxiness, harshness peaks, and stereo image width.
     - Build a tailored Western Swing concert mastering chain: subsonic HPF (~35–40 Hz), surgical room-mud dip, warm low-mid body & crisp acoustic/fiddle/guitar/vocal presence & air EQ, subtle stereo enhancement if narrow, gentle bus glue compression + true-peak limiting, and two-pass **`-14 LUFS` / `-1.5 dBTP`** loudness normalization.
   - Export a **20-second raw vs. mastered A/B audition clip** for the review checkpoint.

---

## 4. Phase 2 — Multi-Timestamp Spatial Scouting & Camera-Shift Calibration

Because the camera stayed mostly in one place but may have moved a few inches to a foot during the gig (and Steve alternates between drums and guitars):

1. **Multi-Point 360° Contact Sheets:**
   - Sample equirectangular frames and 12-angle contact sheets at **start, middle, and end of both Set 1 and Set 2** (6 timestamps total) and inspect visually via `read_file`.
2. **Per-Set Camera Rig (`work/edl/camera_rig.json`):**
   - Calibrate `WIDE_STAGE`, `MEDIUM_STAGE`, section/two-shot presets (`FRONT_LINE`, `RHYTHM_SECTION`, `STAGE_LEFT`, `STAGE_RIGHT`), individual performer close-ups (`JAMES_GUITAR_VOCAL`, `PETE_KEYS`, `ALEX_BASS`, `STEVE_DRUMS`, plus `STEVE_GUITAR` if Steve switches positions), and `AUDIENCE_WIDE` / `AUDIENCE_ALT`.
3. **Camera-Shift Tracking:**
   - Detect any camera bump/reposition between sets or mid-set, pinpoint the shift timestamp, and apply updated yaw/pitch/FOV presets for all post-shift shots so framing stays centered.
   - Visually verify every preset on `<set>_rig_verified.jpg`.

---

## 5. Phase 3 — Demucs Stems, Song Segmentation, Transcription & Soloist Mapping

1. **Demucs Stem Separation & Acoustic Segmentation:**
   - Run `htdemucs` on Apple Silicon MPS and segment songs across both sets; visually inspect `work/audio/segmentation_plot.png`.
2. **Two-Pass Song Announcement & Banter Transcription:**
   - Run `faster-whisper` (`medium`, 16 kHz numpy via `soundfile` + `resample_poly`) + high-sensitivity between-song gap pass (`vad_filter=False`), primed with:
     - `The Big River All Stars`, `The Dangar Island Bowlo`, `Dangar Island` (including `text_replacements` such as `"Danga Island": "Dangar Island"`), `Steve`, `Pete`, `Alex`, `James`, and classic Western Swing / Honky Tonk repertoire names.
   - Extract exact song titles from spoken stage announcements and capture punchy banter lines for Shorts/reels.
3. **Soloist & Energy Mapping:**
   - Run 2 fps GPU ROI motion + Demucs stem fusion (`vocals`, `drums`, `bass`, `other`) to map instrumental solos, multi-part vocal harmonies, and audience applause peaks.
4. **Pre-Render Review Pack & GitStudio Sync:**
   - Generate `work/review/setlist_and_captions.yaml` and `work/review/REVIEW_CHECKLIST.md`, and sync non-LFS review/config files to GitStudio.

---

## 6. Phase 4 — Engine Upgrades & Directing (Tracks, 4 Reels & 20 Dynamic Shorts)

### A. Direct 4K Track Rendering (`engine/step06_render.py`)
- Render each 4K track **directly** from the 8K 360° master via `render_edl(..., start_sec=clip_start, end_sec=clip_end)` followed by per-track `-14 LUFS` loudnorm — avoiding full-set intermediate renders, preserving single-generation quality, and saving ~30–40 GB of disk space.

### B. *The Last Waltz* (Scorsese) Track Look & Anti-Similar-Fade Guard (`gpu_renderer.py`, `step05_direct.py`, `overlays.py`)
- **`last_waltz_tungsten` Visual Grade:** Warm 35mm tungsten/Kodachrome highlights, rich velvety slightly cool shadows, subtle stage-light halation/bloom, gentle organic 35mm film grain, tasteful edge vignette, and subtle shallow-DoF edge falloff on tight performer shots.
- **Occasional B&W & Warm Touches:** Tasteful `bw_silver` silver-gelatin and `warm_vintage` moments woven into slower ballads / intimate breaks.
- **Strict Anti-Same-Shot / Anti-Similar-Fade Guard:**
  - Never cut or dissolve to the same `cam_id` consecutively.
  - Never dissolve between visually similar angles (rejects dissolves when yaw delta < 25° and FOV delta < 15°, or overlapping wide/medium pairings) — every dissolve bridges genuinely distinct perspectives (e.g., wide → tight soloist, stage-left → stage-right, stage → audience).
  - Calm, musical pacing (~9–15s holds, beat-snapped transitions, slow subtle push/drift camera movement).
- **Subtle Song-Start Lower-Third:** Crisp vintage concert-film Pillow lower-third (`Song Title` + quiet `THE BIG RIVER ALL STARS · THE DANGAR ISLAND BOWLO` or `THE BIG RIVER ALL STARS` eyebrow) fading in ~2.5s after each song starts for ~6s.

### C. 70s Cinematography Multi-Panels, Dynamic Colour Filters & Western Swing Graphics
- **Multi-Panel 70s Split-Screens (`gpu_renderer.py`):** Extend split-screen rendering to support 2-way side-by-side, **3-panel triptych**, **4-panel quad**, and **asymmetrical 65/35** layouts with crisp 70s film gutters and **independent per-panel colour grades** (e.g., B&W rhythm section alongside warm Kodachrome lead).
- **Dynamic Colour Grades (`gpu_renderer.py`):** Add `kodachrome_70s`, `honkytonk_neon`, `sepia_rodeo`, `technicolor_swing`, ramped colour-evolution curves, and selective color-pop.
- **Western Swing / Honky Tonk Graphics (`overlays.py`):** Add `western_swing` / `honky_tonk` Pillow styles — neon marquee slates, vintage rodeo/saloon poster cards (*Live at The Dangar Island Bowlo · 13 Dec 2026*), western star/rule dividers, and musician/instrument callout badges (`JAMES · GUITAR & LEAD VOCAL`, `PETE · KEYS`, `ALEX · BASS`, `STEVE · DRUMS / GUITAR`).

### D. 4 Distinct Widescreen 4K Highlight Reels
*(Disjoint hero moments across both sets where possible)*
1. **30s — *"Honky Tonk Neon Blitz"*:** Fast beat-synced social teaser; rapid 2-way & 3-way 70s split-screens; punchy `honkytonk_neon` amber/teal/crimson colour grades & color-pop; bold neon-marquee title & instrument stamps.
2. **60s — *"70s Roadhouse Split-Screen"*:** Classic 1970s split-screen cinema (*Woodstock* / *Thomas Crown Affair* style); choreographed 2-way & 3-panel triptychs with cream film borders, simultaneous B&W + warm `kodachrome_70s` panels, and vintage 70s concert-poster / vinyl-label overlays.
3. **90s — *"Big River Dancehall Showcase"*:** Musical story arc with dynamic colour evolution (`sepia_rodeo` intro → saturated `technicolor_swing` dancefloor → silver-gelatin ballad bridge → blazing tungsten finale), asymmetrical 65/35 musician callout panels, and rodeo-woodblock Western Swing banners (+ punchy banter pull-quote if captured).
4. **120s — *"The Big River All Stars — Live at The Dangar Island Bowlo"*:** Theatrical *Last Waltz*-meets-Honky-Tonk mini-doc trailer; moody 35mm tungsten/halation banter & crowd intro → building multi-song montage with triptych/quad split-screen climaxes, dynamic colour & B&W shifts, marquee song/lineup titles, and concert-film end card.

### E. 20 Vertical 9:16 YouTube Shorts (`1080×1920`) — Very Dynamic Cuts
- Curated across both sets spotlighting all 4 members (solos, 4-part harmonies, guitar/keys interplay, drum grooves, stage banter, crowd reaction).
- **Very dynamic pacing:** ~2.0–4.5s beat-synced cuts, energetic 360° whip/push/pan reframes, vertical 2-way split-screens, dynamic colour/B&W/color-pop flashes, word-synced banter captions (`split_caption_segment(max_chars=78)`), and Western Swing title badges.

---

## 7. ★ Review Checkpoint (Pause Before Full Renders)

Before starting the long 4K & Shorts renders, pause and present:
1. **`setlist_and_captions.yaml` & `REVIEW_CHECKLIST.md`:** Every detected song with timestamps, transcribed song titles, and Shorts banter captions for one-pass spelling/title confirmation.
2. **Mastered Audio A/B Clip:** 20s raw vs. mastered comparison for sign-off.
3. **4s Style QC Contact Sheets (`work/previews/qc_*.jpg`):**
   - Rig framing across both sets (confirming any camera shift is compensated).
   - *The Last Waltz* track look (warm 35mm colour + B&W/warm touch + song-start lower-third).
   - Signature frame/clip from **each of the 4 highlight reel concepts** (`30s`, `60s`, `90s`, `120s`).
   - Sample **dynamic-cut 9:16 Short** with Western Swing badge & captions.

---

## 8. Phase 5 — Final Renders, Lower-Res Fast-Upload Proxies, Thumbnails, Verification & GitStudio Wave Upload

*(All long runs wrapped in `caffeinate -dimsu`.)*

1. **Render 4K Masters & 9:16 Shorts:**
   - All individual **4K tracks** (`deliverables/tracks/`).
   - All **4 widescreen 4K highlight reels** (`deliverables/`).
   - All **20 dynamic 9:16 Shorts** (`deliverables/shorts/` + `shorts_manifest.csv`).
2. **Generate Lower-Res Fast-Upload Renders (`web_1080p/`):**
   - Run `/Users/peter/silenus/autoTube/.venv/bin/python /Users/peter/silenus/autoTube/engine/build_web_proxies.py` to generate Apple Silicon VideoToolbox `1080p` web/fast-upload proxies (`+faststart`):
     - `deliverables/web_1080p/tracks/*_1080p_web.mp4`
     - `deliverables/web_1080p/*_1080p_web.mp4` (for all 4 highlight reels)
     - `deliverables/web_1080p/shorts/*_web.mp4`
   - ~5×–6× smaller than 4K masters for rapid upload and instant browser playback in GitStudio.
3. **Thumbnails & Upload Kit:**
   - Generate `1920×1080` YouTube thumbnails for every track and all 4 highlight reels, plus `YOUTUBE_UPLOAD_KIT.md` and `00_PRODUCTION_SUMMARY.md`.
4. **Automated & Visual Verification:**
   - Run `autotube.py verify --decode all` (`ffprobe`, `-14 LUFS` audio check, zero VideoToolbox decode errors).
   - Visually inspect all final QC contact sheets (`final_tracks_qc.jpg`, `final_highlights_qc.jpg`, `final_shorts_4x5_qc.jpg`, `final_thumbnails_qc.jpg`) via `read_file`.
5. **GitStudio Wave Uploads:**
   - **Wave 1 (Fast Preview / Playable Repo):** Docs, thumbnails, manifests, EDLs + all `web_1080p/` lower-res renders — uploads quickly so the full gig is immediately playable & shareable at `https://gitstud.io/browse?key=<GS_KEY>`.
   - **Wave 2 (4K Masters & Original Shorts):** Full 4K track exports, 4K highlight reels, and original `1080×1920` Shorts.
   - **Wave 3 (Optional Archive):** Raw `.insv`/`.lrv`, 8K stitched `.mp4` sources, and `concert_edit/work/`.
