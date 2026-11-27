# `pixel_engine.py` API Reference & Minimal Template

When `render_mv.py` loads your song-specific `scenes.py`, `<SKILL_DIR>/scripts` is automatically added to `sys.path`, so you can simply write:

```python
import pixel_engine as pe
```

---

## 1. Canvas Globals & Primitives (Logical Pixel Space: `pe.PW × pe.PH`)

Default logical canvas is `240 × 136` upscaled `4×` to `960 × 544` (or `136 × 240 × 4 = 544 × 960` for vertical 9:16 via `--pw 136 --ph 240 --scale 4`).

| Function | Signature / Purpose |
|---|---|
| `pe.new_canvas(color=(25, 26, 45))` | Create a fresh `(pe.PH, pe.PW, 3)` `uint8` RGB canvas. |
| `pe.lerp_color(c1, c2, t)` | Linear RGB color interpolation (`t` in `[0, 1]`). |
| `pe.dither_vgrad(canvas, y0, y1, stops, x0=0, x1=None)` | Bayer 4×4 ordered dithering vertical gradient. `stops = [(0.0, rgb0), (0.6, rgb1), (1.0, rgb2)]`. |
| `pe.fill_rect(canvas, x, y, w, h, color, border=None)` | Crisp pixel rectangle with optional 1px outline. |
| `pe.blend_rect(canvas, x, y, w, h, color, alpha)` | Semi-transparent pixel rectangle (glass reflections, shadows). |
| `pe.put_px(canvas, x, y, color)` | Set single logical pixel safely (auto-clipped). |
| `pe.draw_circle_px(canvas, cx, cy, r, color, border=None)` | Crisp pixel circle with optional 1px border. |
| `pe.draw_line_px(canvas, x0, y0, x1, y1, color)` | Bresenham crisp pixel line. |
| `pe.draw_star_px(canvas, cx, cy, size, color, core=(255,250,220))` | Retro cross/diamond pixel star. |
| `pe.draw_cloud_px(canvas, cx, cy, scale=1, color=..., shade=...)` | Layered pixel cloud. |
| `pe.draw_tree_px(canvas, cx, base_y, season="summer", size=1, sway=0.0)` | Multi-tone pixel tree (`summer / autumn / spring / winter`). |
| `pe.draw_skyline_px(canvas, y_base, offset_x=0.0, night=True, seed=42, base_col=None, hi_col=None, win_col=None)` | Seamless full-width scrolling pixel cityscape. |

---

## 2. Upscaling & Full-Resolution Atmospheric Post Layers (`pe.W × pe.H`)

Always upscale the logical canvas before applying post-processing and returning from your scene function:

```python
frame = pe.upscale_pixel_canvas(canvas)
```

| Function | Signature / Purpose |
|---|---|
| `pe.upscale_pixel_canvas(canvas)` | Strict integer `INTER_NEAREST` upscale to `(pe.H, pe.W, 3)`. **Required before returning.** |
| `pe.add_radial_glow(frame, px_x, px_y, radius_px, color, intensity=0.5)` | Additive soft bloom in logical coordinates `(px_x, px_y)`. |
| `pe.add_sunbeams(frame, t, intensity=0.22, color=(255,232,168), origin_x=0.15)` | Aspect-ratio-adaptive diagonal light shafts. |
| `pe.add_bokeh_particles(frame, t, count=14, seed=1, colors=None, alpha=0.32, speed=1.0)` | Floating soft bokeh lights. |
| `pe.add_letterbox(frame, bar_h=26, color=(25,26,45))` | Cinematic top/bottom bars. |
| `pe.add_vignette(frame, strength=0.16)` | Subtle edge darkening. |
| `pe.draw_pixel_text_hd(frame, text, cx, cy, size=48, color=..., shadow=..., alpha=1.0, align="center")` | Crisp pixel title/card text in full-res pixel coords `(cx, cy)`. |

---

## 3. Declarative Timeline & Transitions

`pe.TimelineRouter(timeline, wipe_edge_color=None, flash_color=(252, 248, 238))`

Each entry in `timeline` is `(start_sec, scene_fn, transition_type, transition_dur)`:
- `scene_fn(t: float, local_t: float, feat: dict) -> np.ndarray`
- `transition_type`: `"cut"` | `"dissolve"` | `"flash"` | `"wipe_lr"` | `"wipe_rl"`
- `feat` keys: `t`, `frame_idx`, `duration`, `bpm`, `beat_pulse` (0..1), `low`, `mid`, `high`, `kick` (0..1).

---

## 4. Minimal Runnable `scenes.py` Template

```python
import math
import pixel_engine as pe


def scene_intro(t, local_t, feat):
    c = pe.new_canvas((18, 20, 38))
    pe.dither_vgrad(c, 0, pe.PH, [(0.0, (16, 18, 36)), (1.0, (44, 42, 74))])
    pe.draw_skyline_px(c, pe.PH - 16, offset_x=t * 4.0, night=True)
    frame = pe.upscale_pixel_canvas(c)
    pe.add_radial_glow(frame, pe.PW // 2, 40, 22, (255, 220, 128), 0.4 + 0.2 * feat["beat_pulse"])
    pe.draw_pixel_text_hd(frame, "MY SONG", pe.W // 2, pe.H // 2, size=56)
    return frame


def scene_chorus(t, local_t, feat):
    c = pe.new_canvas((24, 34, 58))
    pe.dither_vgrad(c, 0, pe.PH, [(0.0, (68, 126, 178)), (1.0, (242, 214, 166))])
    pe.draw_circle_px(c, 50, 34, 10, (255, 244, 196))
    frame = pe.upscale_pixel_canvas(c)
    pe.add_sunbeams(frame, t, intensity=0.25)
    pe.add_letterbox(frame, 24)
    return frame


def build_router():
    return pe.TimelineRouter([
        (0.0,  scene_intro,  "cut",      0.0),
        (10.0, scene_chorus, "wipe_lr",  0.65),
    ])
```
