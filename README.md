# pixel-mv-maker

A platform-independent Agent Skill and deterministic Python rendering toolkit for producing beat-synchronized, lyric-aligned, **cinema-grade pixel-art music videos (MP4)** from any audio track — spanning lyrical MVs, instrumental visualizers, scenic landscapes, macro still-life stories, and vertical/square/widescreen formats.

## Key Capabilities & Workflow Standards

- **Mandatory Theme-First Invocation Gate (`SKILL.md` Step 0)**: Before executing production, the agent always asks the user to choose from **5–6 distinct, contrasting visual themes** (or provide a custom theme) and waits for confirmation before running the pipeline.
- **Diverse, Character-Optional Visual Storytelling (`references/visual-design-guide.md`)**: Covers 10+ contrasting pixel-art archetypes (Midnight Gothic Fairy-Tale, Eastern Poetic Landscape, Synthwave/Cyberpunk, 100% Character-Free Pure Nature, Urban Healing, Abstract Visual Music, Folk, Rock, Sci-Fi, Summer Pop) and emphasizes rich 3-layer environmental depth rather than repetitive center-character shots.
- **Audio Intelligence (`scripts/analyze_audio.py`)**: Extracts exact duration, BPM (with `--bpm` manual override & phase re-lock), 30 fps frequency-band & kick envelopes (`.npz`), energy sections, 100 ms center-vocal activity profiles, and listening chunks.
- **High-Density 16-Bit Pixel Engine (`scripts/pixel_engine.py`)**: Integer nearest-neighbor scaling (`16:9` / `9:16` / `1:1`), Bayer 4×4 ordered dithering gradients, layered environmental primitives (volumetric clouds, sunlit parallax mountains, rolling ocean waves, water reflections, starfields, organic branches, rotating gears, seamless skylines), full-resolution bloom / sunbeams / bokeh / letterbox layers, 4 transitions, and a clean star-free centered pixel RPG subtitle box with offline CJK bitmap fallback.
- **Fast Multiprocessing Renderer (`scripts/render_mv.py`)**: Generates multi-frame preview contact sheets for visual QA and renders full tracks in parallel into clean H.264 + AAC MP4 files.
- **Automated QA Gate (`scripts/verify_mv.py`)**: Verifies codec/pixel format, stream hygiene (strictly 1 video + 1 audio, 0 subtitle streams, no sidecar `.srt`), A/V duration sync (`<= 0.15s`), full FFmpeg decode integrity, and exports a 3×3 encoded verification sheet.

## Installation

### As an Agent Skill

Clone or copy this repository into your agent's skills directory (e.g. `.agents/skills/pixel-mv-maker`, `~/.claude/skills/pixel-mv-maker`, or `~/.gemini/config/skills/pixel-mv-maker`), or install with the Skills CLI:

```bash
npx skills add Nanping5/pixel-mv-maker
```

### Prerequisites

- Python >= 3.10
- `ffmpeg` and `ffprobe` on `PATH` (with `libx264` and `aac`)
- Python packages:

```bash
pip install numpy scipy opencv-python-headless Pillow
```

Check your environment anytime:

```bash
python3 scripts/check_env.py
```

## Quick Workflow

1. **Choose a theme (Mandatory Step 0)**: Pick from the agent's contrasting visual theme options or specify a custom theme before starting.
2. **Check environment**: `python3 scripts/check_env.py`
3. **Analyze audio**: `python3 scripts/analyze_audio.py song.mp3 -o ./work/audio --export-chunks`
4. **Design rich scenes & verify lyrics**: Create `./work/lyrics.json` (or `[]` for instrumental) and `./work/scenes.py` tailored to your chosen theme (see `SKILL.md`, `references/visual-design-guide.md`, and `references/engine-api.md`).
5. **Preview & visually inspect**: `python3 scripts/render_mv.py --scenes ./work/scenes.py --features ./work/audio/music_features.npz --lyrics ./work/lyrics.json --preview ./work/preview.jpg --preview-count 16`
6. **Render final MP4**: `python3 scripts/render_mv.py --scenes ./work/scenes.py --features ./work/audio/music_features.npz --lyrics ./work/lyrics.json --audio song.mp3 --output ./final_pixel_mv.mp4`
7. **Verify QA gate**: `python3 scripts/verify_mv.py ./final_pixel_mv.mp4 --audio song.mp3 --contact-sheet ./work/verify_3x3.jpg`

## License

MIT — see [LICENSE](LICENSE).
