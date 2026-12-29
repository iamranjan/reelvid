# Style Sheet — Animated Vertical Explainer Reels

> **Originality rule:** This guide captures *structural, pacing, typography, color, motion, and audio design patterns* observed across the 4 videos in `reference/` (kept read-only and unmodified). **Never reuse any footage, character designs, dialogue, captions, music, or SFX** from those files. Every video you produce must use original scripts, original visuals, original voiceover, and licensed/generated audio.

---

## Reference Corpus Summary (Measured via `ffprobe` / `ffmpeg` / NumPy)

| Label | Format | Duration | Hard Cuts (`scene ≥ 0.30`) | Fine Motion Beats (`MAD@4fps`) | Avg Beat Interval | Loudness | LRA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ref 1 (Quadcopter) | `720×1280` @ 30 fps (`h264`/`aac` 48 kHz) | 161.9 s | 7 (all after 92 s) | 51 peaks (med MAD `11.3`) | ~3.1 s | `-14.1 LUFS` | `2.1 LU` |
| Ref 2 (Cooling box) | `720×1280` @ 30 fps (`h264`/`aac` 44.1 kHz) | 135.6 s | 1 (at 0.1 s) | 27 peaks (med MAD `17.9`) | ~4.8 s | `-14.1 LUFS` | `2.4 LU` |
| Ref 3 (Fixed-wing) | `720×1280` @ 30 fps (`h264`/`aac` 44.1 kHz) | 126.4 s | 1 (at 0.1 s) | 6 peaks (med MAD `20.1`) | Continuous flow | `-14.2 LUFS` | `2.5 LU` |
| Ref 4 (Jetpack) | `720×1280` @ 30 fps (`h264`/`aac` 44.1 kHz) | 126.3 s | 1 (at 0.1 s) | 1 peak (med MAD `23.8`) | Continuous flow | `-14.2 LUFS` | `2.6 LU` |

**Production target for our renders:** Upgrade output resolution to **`1080×1920` (9:16), `30 fps`, `h264` (`yuv420p`), `aac` stereo `48 kHz`**, exported to `export/`.

---

## 1. Hook (0:00 – 0:10)

All 4 references share the same **4-beat "DIY-to-Fail" visual hook formula** inside the first 10 seconds:

1. **0.0 – 3.5 s — Instant action & playful shortcut:** Opens mid-motion (zero title card, zero logo, zero "Hey guys"). Hands or props immediately assemble a humorous, absurdly simple DIY version of the subject (1–2 quick visual pops or whip-pan reveals).
2. **3.5 – 4.5 s — Mock triumph beat:** A brief ~0.5–1.0 s hold/reveal framing the finished makeshift build.
3. **4.5 – 7.5 s — Comedic failure:** The makeshift version immediately fails in a visually obvious, exaggerated way (cannot lift, melts/leaks, flops over, shoots the wrong direction) so the viewer sees the *problem* before hearing theory.
4. **7.5 – 10.0 s — Root-cause visual overlay:** Colored motion arrows/streaks appear directly on the failed build (airflow, heat, thrust, gravity) to launch into the real engineering explanation.

**Audio density in the hook:** `4–8` sharp transient spikes (`>+8 dB` over the prior 0.3 s median) inside the first 10 seconds — roughly **one tactile visual/audio accent every 1.2–2.5 seconds** — paired with immediate spoken narration starting at `0.0 s`.

**How to apply originally:** Script an original everyday analogy or naive prototype for *your* topic, open directly on its assembly at frame 1, break it visually by second 5–7, and introduce your first diagram arrow by second 8–10.

---

## 2. Cut Pace & Visual Rhythm

The signature feel is **"one continuous world, constant camera motion"** rather than rapid MTV-style jump cuts:

- **Hard cuts are rare:** 3 of 4 videos have **zero mid-video hard cuts** above `scene ≥ 0.30`; the fourth holds one continuous sequence for the first **92 seconds** before using 7 hard cuts (`92.6 s`, `94.2 s`, `111.2 s`, `119.1 s`, `141.7 s`, `154.9 s`, `156.2 s`) for internal cutaway close-ups (circuitry, gauges, indoor/outdoor swaps).
- **Visual-change cadence:** Even without hard cuts, camera pushes, orbits, prop pop-ins, cutaway reveals, and whip pans create a **new visual focal point every 3–5 seconds** on average (`Ref 1`: ~3.1 s; `Ref 2`: ~4.8 s), and continuous tracking motion keeps frame-to-frame change high (`median MAD@4fps = 11.3–23.8` across the corpus).
- **Cut-to-caption alignment:** When a hard cut *does* occur (e.g., `Ref 1` at `92.6 s`), it lands cleanly **on a caption chunk boundary** and **on action** (a prop entering the frame immediately within `0.2–0.4 s` after the cut).
- **Runtime pacing arc (~2:05 – 2:40):**
  1. `0:00 – 0:10`: Naive build → comedic fail hook.
  2. `0:10 – 0:45`: Core physical problem & first real mechanism (close-up cutaway).
  3. `0:45 – 1:40`: Iterative upgrades — each problem triggers one clear visual fix + analogy (2–3 micro-cycles).
  4. `1:40 – end`: Edge case / real-world constraint / final payoff landing back in the opening setting.

---

## 3. Fonts & Hierarchy

Observed on-screen text is minimal, clean, and strictly hierarchical (no cluttered paragraphs or corner watermarks):

| Element | Recommended Free Font Equivalents | Weight & Case | Size (`1080×1920` scaled) | Styling |
| --- | --- | --- | --- | --- |
| **Primary Captions** | **Poppins**, **Nunito**, or **Montserrat** (geometric, rounded bowls, single-story `a`, strong legibility) | Bold / ExtraBold (`700–800`), sentence case | **`54–62 px`** (`line-height: 1.18–1.25`) | Crisp `#181818` outer stroke (`4–5 px`, round join) + soft drop shadow (`0 4px 10px rgba(0,0,0,0.45)`) |
| **Data Pill Badges** (e.g., rates, weights, durations) | Same geometric sans family | ExtraBold (`800`), short phrase (`≤ 12 chars`) | **`42–48 px`** inside rounded pill (`radius: 999px`) | Yellow (`#f3df2d`) or coral-red fill, `#181818` border (`4 px`), subtle drop shadow |
| **Floating Numeric Callouts** (e.g., temps, angles) | Same family or condensed geometric (`Rubik` / `Archivo` ExtraBold) | Black (`900`), tabular numerals | **`76–96 px`** | Filled `#f3df2d` or `#ffffff` with heavy `#181818` outline (`5–6 px`), anchored beside the active prop |
| **Diegetic Prop Labels** (tanks, dials, scales) | Clean sans (`Inter` / `Poppins`) | Bold (`700`), uppercase | Context-sized in scene | Flat painted surface look with subtle ink outline matching the illustration |

*Scale note:* On the `720×1280` reference frames, single-line caption glyph height measures `32–36 px` (~`2.5–2.8%` of frame height), which scales proportionally to `48–54 px` cap height (`~54–62 px` CSS `font-size`) at `1080×1920`.

---

## 4. Colour System

The palette pairs a **warm, daylight, muted-storybook world** (medium brightness `0.63–0.69`, moderate saturation `0.34–0.49`) with **high-contrast neon-clean explainer overlays** so force/data graphics instantly pop off the background.

### World / Environment Palette (Sampled Averages & Key Midtones)
| Role | Hex Range | Usage |
| --- | --- | --- |
| Daylight Sky | `#76a7b1` – `#9ec5c8` | Clean upper backdrop that reserves space for white/yellow captions |
| Warm Sand / Wood / Floor | `#8e7a61` – `#9a998a` (mean frame tone) | Ground planes, roofs, props, courtyards |
| Terracotta / Rust Accent | `#884422` – `#995533` (top saturated tones) | Tiles, brick, wood trim, secondary props |
| Painted Teal / Sage | `#4b806d` – `#85b9c2` | Hero mechanical housings, doors, water tanks |
| Dark Ink Outline | `#181818` – `#221d1a` | Consistent cartoon/technical outlines around props, text, and badges |

### Explainer Overlay & UI Palette (High Contrast)
| Role | Hex | Usage |
| --- | --- | --- |
| Primary Text Fill | `#ffffff` | Standard caption words and dial faces |
| Keyword Highlight & Progress Bar | `#f3df2d` (`#f2db17` bar) | Emphasized caption words, pill badges, bottom progress track |
| Airflow / Cool / Thrust Vector | `#59ebb7` | Wind ribbons, downward lift streaks, cool fluid arrows |
| Heat / Energy / Stress Vector | `#dc6e21` | Heat arrows, exhaust bursts, compression indicators |
| Danger / Alert / Comparison Tag | `#cc5566` – `#d94336` | Warning zones, opposing gauges, contrast weight tags |

**Contrast rule:** Keep the upper 20–25% of each composition relatively calm (sky, soft wall, blurred backdrop) so captions read effortlessly without needing a heavy solid background rectangle.

---

## 5. Caption Position & Animation

### Placement (`1080×1920` Canvas)
- **Vertical band:** **Upper-middle safe zone** — centered vertically around **`15.7% – 18.9%` from the top** (measured on `720×1280` at `y ≈ 165–270 px`, center `~201–242 px`; at `1080×1920`, place around **`y = 260–380 px`**).
  - Keeps captions safely below platform top chrome while leaving the **entire lower 72–75% unobstructed** for props, characters, diagrams, and mobile UI buttons.
- **Horizontal:** Horizontally centered, max width **`78–84%`** of frame (`~840–900 px` on `1080 px`), side padding `≥ 90 px`.
- **Line structure:** **2–5 words per chunk**, 1 line preferred (max 2 short lines).

### Animation Pattern (Word-by-Word Progressive Reveal)
1. **Anticipation / fade-in:** Each incoming word enters at **~35–50% opacity** (slightly ghostly with its dark outline already visible) immediately before its spoken timestamp, giving the eye a smooth forward lead.
2. **Active settle:** On its spoken beat, the word snaps smoothly to **100% opacity** (`~80–120 ms`, subtle ease-out; optional tiny `1.0 → 1.05 → 1.0` scale nudge in HyperFrames without jitter).
3. **Selective keyword coloring:** **Do not** color every active word identically. Keep connector/filler words **`#ffffff`** and highlight only **1–2 high-meaning concept words per chunk** (nouns, action verbs, numbers, punchlines) in **golden yellow `#f3df2d`** (subtle warm vertical highlight feel).
4. **Hard chunk swap:** When a phrase completes, clear the chunk cleanly and begin the next chunk at the start of the next spoken phrase — aligned with any camera beat or cut.

### Bottom-Edge Mini Progress Bar
- A thin **`6 px` tall** (`4 px` on `720×1280`) bright yellow bar (`#f2db17`) flush along the very bottom edge from `0% → 100%` of runtime.
- A tiny custom **outlined flat icon representing the video's subject** rides the leading edge from left to right (gives effortless retention feedback without cluttering the frame).

---

## 6. Transitions

Instead of flashy stock wipes or spinning presets, transitions stay physically grounded inside the world:

1. **Continuous Camera Move (Primary, ~75% of shifts):** Push-in, pull-back, orbit, or dolly glide connecting the wide scene directly to a close-up cutaway or internal mechanism.
2. **Fast Horizontal Whip Pan (`~0.25–0.40 s`):** Rapid camera pan with directional horizontal motion blur to snap attention between two adjacent points (observed in `Ref 4` around `2.0 s` and `3.5 s` in the hook). Pair with a soft short whoosh.
3. **Cut-on-Action Hard Cut (Secondary, rare):** Instantaneous cut only when entering/exiting a radically different scale (e.g., macro chip view, dial close-up, or indoor/outdoor reset), landing exactly on a prop moving into frame and a new caption chunk.
4. **Quick Sky/White Flash (`~0.10–0.25 s`):** Occasional brief bright flash (observed in `Ref 3` around `111–120 s`) to bridge big spatial/time jumps (e.g., sky flight → ground landing).

---

## 7. Sound Effects & Audio Mix

### Mix Targets (Measured Across All 4 Videos)
- **Integrated loudness:** **`-14.0 LUFS`** (`Ref` range: `-14.1` to `-14.2 LUFS`) — ready for Shorts/Reels/TikTok without platform turn-down.
- **Loudness range (compression):** Very tight **`2.1 – 2.6 LU`** (`p10 ≈ -23 to -27 dB`, `p50 ≈ -15 dB`, `p90 ≈ -10 dB`) so voiceover remains clear on phone speakers in noisy environments.
- **Zero dead air:** `0–2` silence events (`< -35 dB` for `≥ 0.3 s`) across entire 2+ minute runtimes — layer a quiet, warm ambient/music bed under continuous, tightly-edited voiceover.
- **Tonal balance (average FFT energy):**
  - Sub `< 120 Hz`: **15–19%** (warm impacts, subtle bed)
  - Low-mid `120–400 Hz`: **51–53%** (voice body, foley warmth)
  - Mid `400–3000 Hz`: **26–30%** (speech intelligibility)
  - High `> 3000 Hz`: **2–3%** (gentle air, zero harsh hiss)
  - Spectral centroid: **`~1550 – 1760 Hz`** (warm, easy-to-listen midrange mix)

### SFX Placement & Types (Event Density: **~31–38 transients/min**, ~1 every **1.6–1.9 s**)
Sync subtle, punchy spot SFX (newly generated or royalty-free) to visual events — never overpowering the narrator:
- **Assembly / prop pop-ins:** Soft wooden/plastic *pop*, *clack*, or *click* as parts appear.
- **Whip pans & camera zooms:** Short filtered *whoosh* (`150–300 ms`) pitched to motion direction.
- **Force vectors & airflow / heat / steam:** Gentle *hiss*, *rush*, *flutter*, or rising *hum* matched to animated streaks.
- **Comedic fail beats:** Brief *thud*, *boing*, *rattle*, or *deflate* cue — duck background bed slightly right before the hit.
- **Badges / numeric callouts / gauges:** Crisp light *tick*, *blip*, or *ping* (`1–2 frames` offset from appearance).
- **Hard cutaway transitions:** Subtle low *swoosh + soft thump* to anchor the scale shift.

---

## 8. Quick Production Checklist (For Future Renders)

- [ ] **Originality check:** Brand-new script, characters/visuals, voiceover (e.g., `edge-tts`), and royalty-free/synthesized SFX & music — nothing copied from `reference/`.
- [ ] **Specs:** `1080×1920`, `30 fps`, `h264`/`yuv420p`, `aac 48 kHz`, saved to `export/`.
- [ ] **Hook:** Instant action at `0.0 s`, naive build → fail → arrow overlay within `10 s`.
- [ ] **Captions:** Upper-middle band (`y ≈ 260–380 px`), bold rounded geometric sans, dark outline + shadow, 2–5 words, incoming word ghosted `35–50%` → crisp `#ffffff` with 1–2 `#f3df2d` keywords.
- [ ] **Progress bar:** `6 px` `#f2db17` bottom bar + tiny subject icon riding the leading edge.
- [ ] **Motion & transitions:** Continuous camera feel, whip pans (`0.3 s`) or cut-on-action on caption boundaries, focal change every `3–5 s`.
- [ ] **Audio:** Mastered to **`-14 LUFS`**, tight LRA (`2–3 LU`), zero dead air, spot SFX every `1.5–2 s`.
