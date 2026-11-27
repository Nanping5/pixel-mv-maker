# Troubleshooting & Failure Recovery Guide

## 1. Duplicate Subtitles in Video Players
- **Symptom**: Both the burned-in pixel subtitle box and an extra white sans-serif subtitle appear at the bottom during playback.
- **Cause**: Video players (VLC, IINA, MPV, PotPlayer, QuickTime) automatically load any `.srt / .ass / .vtt` file sharing the same folder and prefix as the MP4, or an extra subtitle stream was muxed into the MP4.
- **Fix**:
  1. Remove any `.srt / .ass / .vtt` files from the MP4 output directory.
  2. Never pass subtitle streams into FFmpeg muxing; `render_mv.py` explicitly maps only `0:v:0` and `1:a:0`.
  3. Confirm with `verify_mv.py` (`streams.subtitle == 0` and no sidecar warnings).

## 2. Missing CJK / Pixel Font (Squares / Tofu Characters)
- **Symptom**: Chinese/Japanese/Korean characters render as empty boxes `□□□`.
- **Cause**: No CJK-capable font was found on the machine.
- **Fix**:
  1. Run `python3 scripts/check_env.py` to inspect detected fonts.
  2. Install an open-source pixel CJK font (such as `zpix.ttf` or `fusion-pixel-12px`) or any system CJK font (`Noto Sans CJK`, `WenQuanYi Zen Hei`, `PingFang`, `Microsoft YaHei`), and pass `--font /path/to/font.ttf` or export `PIXEL_MV_FONT=/path/to/font.ttf`.
  3. Note: When given a regular CJK font, `pixel_engine.py` automatically rasterizes it at half-size with hard alpha binarization and `2×` nearest-neighbor scaling to preserve authentic crisp pixel typography.

## 3. Half-Time / Double-Time BPM Detection
- **Symptom**: Detected BPM is half (e.g., 60 instead of 120) or double (e.g., 180 instead of 90) of the perceived beat.
- **Cause**: Syncopated percussion, sparse ballads, or ambient intros can make autocorrelation peak on a harmonic.
- **Fix**: Inspect `bpm_candidates` in `audio_analysis.json`, tap/verify the true musical tempo, and re-run `analyze_audio.py --bpm <true_bpm>`.

## 4. Unintelligible Lyrics or Uncertain Timing
- **Symptom**: Heavy reverb, overlapping vocals, or loud instrumentation makes a phrase unclear.
- **Fix**:
  - Export shorter listening slices around that timestamp using `ffmpeg -ss <start> -to <end> -i <audio> slice.mp3` and inspect `vocal_activity_100ms.txt`.
  - **Never fabricate lyrics**. If still uncertain, omit fabricated text or mark the segment clearly as needing human verification in the delivery notes.

## 5. Odd Dimensions / FFmpeg Encoding Error
- **Symptom**: `libx264` fails with `height not divisible by 2` or `width not divisible by 2`.
- **Fix**: Ensure `pw * scale` and `ph * scale` are both even integers (e.g. `240*4 = 960`, `136*4 = 544`, or vertical `136*4 = 544`, `240*4 = 960`).

## 6. Scrolling Background Cuts Off Halfway Across Screen
- **Symptom**: A city skyline or row of buildings disappears on the left or right half of the frame.
- **Cause**: Incorrect negative modulo math (`-int(offset) % width` yields a positive offset near `width` in Python).
- **Fix**: Always use `shift = int(offset) % loop_w` and draw two tiled repetitions (`bx0 - shift` and `bx0 + loop_w - shift`), or call `pe.draw_skyline_px()`.

## 7. Audio/Video Drift Exceeds 0.15s
- **Symptom**: `verify_mv.py` fails on `sync_delta_sec`.
- **Cause**: Source audio has VBR header duration inaccuracy or non-standard padding, or `total_frames` was floored instead of ceiled.
- **Fix**: Ensure `render_mv.py` uses `math.ceil(dur * fps)` and `-shortest`, or re-encode the source audio to clean PCM WAV before analysis and muxing.

## 8. SSL Certificate Errors When Downloading Optional Models/Fonts on macOS
- **Symptom**: Python `urllib` fails with `SSL: CERTIFICATE_VERIFY_FAILED`.
- **Fix**: This skill's core pipeline (`check_env.py`, `analyze_audio.py`, `pixel_engine.py`, `render_mv.py`, `verify_mv.py`) works **100% offline** with zero network calls required. If manually fetching optional fonts, use system `curl` or install macOS Python certificates.
