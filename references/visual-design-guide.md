# Visual Design & Multi-Scene Diversity Guide

Every song should receive its **own visual world, palette, and narrative grammar** while keeping crisp pixel art as the unifying medium. Never reuse the exact same scenes or color palette across different songs.

---

## 1. Genre-to-Pixel Theme Matrix

| Music Genre / Mood | Suggested Palette | Lighting & Atmosphere | Signature Visual Motifs |
|---|---|---|---|
| **Urban Melodic Hip-Hop / Warm Love** | Low-saturation Morandi warm tones (slate navy, dusty rose, honey gold, cream) | Soft warm bloom, golden sunbeams, gentle bokeh | Café window date, coastal cliff, sunset train, Ferris wheel, rooftop string lights, vinyl turntable, notebook & rocket |
| **Synthwave / Electronic / Cyber** | Deep indigo `#120e28`, neon cyan `#3ce6f0`, magenta `#e848a8`, amber `#ffb444` | High-contrast scanlines, pulsing grid glow synced to kick | Outrun highway, neon arcade interior, orbital space station, equalizer cityscape, laser prism chamber |
| **Acoustic Folk / Indie Healing** | Sage green, parchment cream, terracotta, sky blue | Dappled forest sunlight, floating pollen dust | Cabin fireplace, countryside bicycle path, misty mountain lake, lakeside dock, starry campfire |
| **Upbeat Pop / Summer Funk** | Bright turquoise, lemon yellow, coral pink, crisp white | Crisp daylight, sparkling water glints | Beach boardwalk, ice-cream stand, rooftop pool party, skatepark, roller-skating rink, fireworks pier |
| **Rock / Energetic / Dramatic** | Charcoal, crimson, electric gold, storm slate | Dynamic flashes on downbeats, rain streaks, lightning | Underground livehouse stage, neon rain alley, speeding night train, rooftop storm silhouette, guitar amp meters |
| **Classical / Ambient / Lo-fi Instrumental** | Muted parchment, twilight violet, misty teal, warm amber | Slow breathing glow, rain ripples, gentle snowfall | Rainy study desk, botanical greenhouse, drifting paper boat, library window, aurora mountain observatory |

---

## 2. Anti-Monotony Rule (Avoiding "Endless Street Walking")

A common failure in programmatic pixel MVs is repeating side-scrolling street walks across multiple sections. To keep viewers engaged from start to finish:

1. **Vary camera perspectives** across consecutive sections:
   - *Establishing wide* (skyline, ocean cliff, aurora mountain)
   - *Interior vignette* (café booth, train cabin, bedroom, livehouse, greenhouse)
   - *Top-down orthographic* (crosswalk crowd, boat on river, coffee table flat-lay)
   - *Close-up portrait / still life* (character face expressions, vinyl player, notebook, calendar, instrument)
   - *Abstract / cosmic* (spaceflight, meteor shower, audio spectrum visualizer, fireworks)
2. **Quota check**:
   - Songs `< 90s`: at least **4 distinct locations/perspectives**.
   - Songs `>= 90s`: at least **6 distinct locations/perspectives** (ideally 10–16 for full 3–5 min songs).
3. **Never place two consecutive sections in the same location** unless a dramatic weather/lighting shift occurs (e.g., cold blue dawn breaking into golden sunshine on the exact lyric cue).

---

## 3. Pixel Craftsmanship Checklist

- **Integer scaling only**: Draw on logical canvas (e.g., `240×136`) and upscale strictly with `cv2.INTER_NEAREST`.
- **Dithered gradients**: Use `pe.dither_vgrad()` (Bayer 4×4) for skies, water, and backdrops instead of smooth linear gradients, which clash with pixel art.
- **Hard pixel foreground + soft atmosphere**: Keep sprites, architecture, and props 100% crisp pixel blocks; add depth with subtle full-res radial glow (`add_radial_glow`), sunbeams (`add_sunbeams`), or bokeh (`add_bokeh_particles`).
- **Beat coupling**: Tie lamp glow intensity, equalizer bars, speaker bounce, fireworks bursts, and subtle character bobbing to `feat["beat_pulse"]` and `feat["kick"]`.
- **Clean subtitle safety zone**: Reserve the bottom ~64px (16 logical pixels) as a clear visual margin so characters' faces, speech bubbles, and key props are never obscured by the pixel subtitle box.
