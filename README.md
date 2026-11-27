# pixel-mv-maker

A platform-independent Agent Skill and deterministic Python rendering toolkit for producing beat-synchronized, lyric-aligned **pixel-art music videos (MP4)** from any audio track.

## Features

- **Audio Intelligence (`scripts/analyze_audio.py`)**: Extracts exact duration, BPM, beat phase, 30 fps frequency-band & kick envelopes (`.npz`), energy sections, 100 ms center-vocal activity profiles, and optional listening chunks.
- **Crisp Pixel Art Engine (`scripts/pixel_engine.py`)**: Integer nearest-neighbor scaling, Bayer 4×4 ordered dithering gradients, seamless skylines & nature primitives, full-resolution soft bloom / sunbeams / bokeh / letterbox layers, 4 signature transitions (wavy curtain wipe, dissolve, warm white flash, hard cut), and a clean star-free centered pixel subtitle box with cross-platform bitmap typography fallback.
- **Fast Multiprocessing Renderer (`scripts/render_mv.py`)**: Generates preview contact sheets for visual QA and renders full songs in parallel directly into clean H.264 + AAC MP4 files (no duplicate sidecar/embedded subtitle tracks).
- **Automated QA Gate (`scripts/verify_mv.py`)**: Verifies codec/pixel format, stream hygiene (strictly 1 video + 1 audio, 0 subtitle streams, no sidecar `.srt`), A/V duration sync (`<= 0.15s`), full FFmpeg decode integrity, and exports a 3×3 encoded verification sheet.

## Installation

### As an Agent Skill

Clone or copy this repository into your agent's skills directory (e.g. `.agents/skills/pixel-mv-maker`, `~/.claude/skills/pixel-mv-maker`, or `~/.gemini/config/skills/pixel-mv-maker`), or install with the Skills CLI:

```bash
npx skills add Nanping5/pixel-mv-maker
```

### Prerequisites

- Python >= 3.10
- `ffmpeg` and `ffprobe` on `PATH`
- Python packages:

```bash
pip install numpy scipy opencv-python-headless Pillow
```

Check your environment anytime:

```bash
python3 scripts/check_env.py
```

## Quick Workflow

1. **Check environment**: `python3 scripts/check_env.py`
2. **Analyze audio**: `python3 scripts/analyze_audio.py song.mp3 -o ./work/audio --export-chunks`
3. **Prepare lyrics & custom scenes**: Create `./work/lyrics.json` and `./work/scenes.py` tailored to your song's genre and story (see `SKILL.md` and `references/visual-design-guide.md`).
4. **Preview & visually inspect**: `python3 scripts/render_mv.py --scenes ./work/scenes.py --features ./work/audio/music_features.npz --lyrics ./work/lyrics.json --preview ./work/preview.jpg`
5. **Render final MP4**: `python3 scripts/render_mv.py --scenes ./work/scenes.py --features ./work/audio/music_features.npz --lyrics ./work/lyrics.json --audio song.mp3 --output ./final_pixel_mv.mp4`
6. **Verify QA gate**: `python3 scripts/verify_mv.py ./final_pixel_mv.mp4 --audio song.mp3 --contact-sheet ./work/verify_3x3.jpg`

## License

MIT — see [LICENSE](LICENSE).
