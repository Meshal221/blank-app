# Atheer Illustration Style Guide

Status: **v0.2: style approved (3 prototype illustrations).** Nothing here is integrated into the app yet.

Source of truth for colors and shape language: Figma file `1hHJFPP0ysiMPocLA8YuFE`:
- page `01 · الأسس والمبادئ` (boards E1 and E2)
- variable collection `أثير · الألوان`
- the `Sticker` component (`89:96`)

If Figma and this document disagree, Figma wins. Update this file to match it.

---

## 1. The idea in one line

**In Atheer, people are stickers.** Every illustration is built from flat, tilted sticker cut-outs with a white die-cut border. It uses the same objects the product UI already uses: stickers, tape labels, dashed empty slots and the Morse progress line. The illustrations should look like part of the interface, not art pasted on top of it.

## 2. Visual principles

| # | Principle | In practice |
|---|---|---|
| 1 | Sticker, not scene | Subjects are cut-outs with a white border. There are no full-bleed backgrounds and no horizons. |
| 2 | One idea per picture | One subject and at most one supporting object. You should be able to read it at 120 dp. |
| 3 | Global and human, not generic | Everyday neighbourhood moments that read the same in any city: coffee with a neighbour, a street, a notice board. There is no culture-specific costume or object as the main subject, and no laptops-on-desks or rocket ships. |
| 4 | Warm but grown-up | Friendly faces with calm expressions. No exaggerated cartoon anatomy and no mascots. |
| 5 | Silhouette first | Every shape must read as a flat silhouette in one color. Detail is the last layer, never the first. |
| 6 | Same hand | Every illustration uses the same stroke, radius, tilt, face and shadow rules. |

## 3. Palette

All values below are taken from the Figma variables. **Do not add colors.** The only exception is the skin tones marked *proposed*, which need approval.

### 3.1 Roles

| Role | Token (Figma) | Hex | Use in illustrations |
|---|---|---|---|
| **Primary** | `ultra/أزرق البث` | `#2E3BF0` | Signal elements: radius rings, Morse lines, the "create" (+) tag |
| **Neutral: outline** | `ink/حبر` | `#111315` | Outlines, eyes, hair, beards, glasses |
| **Neutral: surface** | `white/أبيض` | `#FFFFFF` | Die-cut borders, cards, mugs |
| **Neutral: base** | `paper/ورق` | `#F4F2EE` | The screen background (never drawn inside the art) |
| **Neutral: soft** | `line/خط` | `#DAD6CF` | Flat shadow, secondary bars, map blocks |
| **Neutral: muted** | `icon/inactive-on-dark` | `#8E93A6` | Dashed "empty slot" outlines |
| **Accent (people)** | `people/coral` `mint` `butter` `lilac` `sky` `pink` | `#FF6B4A` `#2BB39A` `#FFC93C` `#8C6CF2` `#3FA2F7` `#FF5DA2` | A person's clothing, held stickers, objects. **Two per illustration at most.** |
| **Accent tints** | `tint/*` | `#F2B8A0` `#9FD3C7` `#FFD37A` `#C9B6F2` `#A7C4FF` `#F6A5C0` | Secondary rings and quiet fills |
| **Map** | `map/ground`, `map/road` | `#E8E2D6`, `#F8F5EF` | Only inside a map-tile sticker |
| **Warning / Live** | `amber/كهرمان الهواء` | `#FF9F1C` | **Reserved.** Only for something that is live or voice right now (on air, recording). Never decorative. |
| **Success** | `text/success`, `people/mint` | `#17715F`, `#2BB39A` | Success-state illustrations (future), with mint as the lead accent |
| **Danger** | `text/danger`, `emergency/طوارئ` | `#C23A1E`, `#E0232A` | **Not used in illustrations.** Emergency flows use UI, not art. |

### 3.2 Illustration-only tokens (proposed, need approval)

Atheer has no skin tones in its palette. Three are proposed, pulled from the warm side of the palette so they sit next to coral and butter:

| Token | Hex | Note |
|---|---|---|
| `illustration/skin-1` | `#F2B8A0` | Same value as `tint/coral` |
| `illustration/skin-2` | `#C98B6B` | New |
| `illustration/skin-3` | `#8A5A44` | New |

### 3.3 Per-illustration budget

- ink + white + **one or two** people colors + at most one tint + one skin tone per person.
- `ultra` counts as one of the two accents when it is used as a fill. It does not count when it is the thin signal line.
- Never use amber unless the picture shows something live.
- Never use all the people colors in one picture. The only exception is a row of tiny "guest" chips, where 3 colors may appear as data.

## 4. Canvas

- `viewBox="0 0 320 240"` (4:3) for every illustration. One canvas size keeps the visual weight identical across screens.
- Keep a **12 px safe margin** inside the canvas for the die-cut border and the shadow.
- The background is transparent. The screen provides `paper` (light) or `surface/ink-2` (dark).

## 5. Strokes

| Element | Width | Color | Caps and joins |
|---|---|---|---|
| Main outline | **3** | ink | round / round |
| Small details (collar, glasses, steam) | 2.5–3 | ink / muted | round |
| Morse and signal lines | 4 | `signal` (ultra) or ink | round (a dot is a 1 px segment with a round cap) |
| Dashed empty slot | 3, dash 9 / gap 7 | muted | round |
| White die-cut border | 12 drawn *under* the shape (≈ 6 visible) | white | round |

Rules:
- Outlines are **controlled**: one weight and no taper.
- Held stickers and tags have **no ink outline**. They follow the Figma `Sticker` component: a color fill plus a white border only.
- Dashes are real geometry, never `stroke-dasharray` (see the README, SVG rules).

## 6. Shape language

- **Squircle everywhere.** Corner radius ≈ **27 % of the short side**, taken from the Figma sticker (radius 30 on a 110 width). Tags use the smaller tape radius (≈ 30 % of their height).
- **No plain circles or plain squares** for containers. Circles are allowed only for eyes and for radius rings.
- **Tilt:** every sticker is rotated between **−6° and +6°**. Neighbouring stickers alternate sign. Nothing sits at exactly 0°, except a character's own face features, which rotate with the sticker.
- Objects are frontal and flat, built from 2–6 primitive shapes (a mug is a squircle body and a handle curve).

## 7. Characters

Characters are **busts** (head and shoulders), like a person sticker in the app. Full bodies are out of scope for v1.

### 7.1 Proportions (local units, origin = bottom centre of the bust)

| Part | Size | Radius |
|---|---|---|
| Shoulders and body | 84 × 42, sloped shoulders (not a pill) | 20 at the shoulders |
| Neck | 14 × 14 | 4 |
| Head | 34–40 wide × 44–48 tall (see face shapes) | 14–20 |
| Ears (not with hijab or face-framing hair) | 9 × 12, at eye level | 4.5 |
| Face opening (hijab variant) | 34 × 42 | 15 |
| Total bust height | ≈ 116 | |

To scale a character, use the group `scale`. Never redraw it at a new size, because the stroke-to-body ratio must stay the same. The smallest scale in a composition is **0.8**. Below that the face stops reading at 140 dp.

**Face shapes.** Each character gets its own head shape, so the characters stay distinct even as silhouettes:

| Shape | Size | Radius | Example |
|---|---|---|---|
| Square | 40 × 46 | 14 | Bearded man |
| Long | 34 × 48 | 16 | Woman with bun |
| Round | 40 × 44 | 20 | Man with glasses |
| Hijab | 34 × 42 | 15 | Woman in hijab |

### 7.2 Body and clothing

- **The clothing carries the person's color.** Each character wears one people color, the same way every person in the app owns a color. There are no patterns, prints, textures or folds.
- **Clothing type is shown with one neckline cue only:**
  - `crew`: a curved neckline line (t-shirt)
  - `vneck`: a skin V plus one centre line (open cardigan)
  - `collar`: two white collar points (shirt)
  - `hijab`: no neckline. The top shows below the drape.
- **Hair is always ink**, as one flat shape. The approved hair shapes are:
  - `crop`: short hair with a clear, curved hairline that never touches the ears or the beard
  - `quiff`: raised, side-swept volume on top (a taller silhouette)
  - `bun`: hair framing the face with a centre parting, plus a squircle bun on top
  - `hijab`: the tint of the person's color. It hugs the head, narrows at the chin and drapes over the shoulders, with a thin **white underscarf** band around the face.
- **Accessories (optional, ink):** a jaw beard and rounded-square glasses with side arms.
- There are no culture-specific costumes, uniforms, hats or jewellery.
- Any new hair shape, neckline or accessory must follow the same bust and must be approved first.

### 7.3 Face

- **Eyes:** two ink dots (r 3.1, 16 apart), at 47 % of the head height.
- **Brows:** light ink strokes (2.4). Use `soft` (straight, angled slightly outward) or `arch` (a small curve). With glasses, lift them 3 units above the frames.
- **Mouth:**
  - `smile`: a curve 14 wide (the default)
  - `calm`: a small closed smile 10 wide, for empty and waiting states. **Never a flat line.**
- **Beard:** solid ink along the jaw, from ear level down. It leaves the mouth clear.
- No nose, cheeks, lashes, teeth or shading.

### 7.4 Hands, arms and body simplification

- **Hands** appear only when the character holds something. Each hand is a skin-tone capsule (16 × 11, radius 5.5, ink outline) placed **on the object's edge**, with two short knuckle lines, so it reads as gripping. There are no separate fingers.
- **Arms** appear only together with hands. They are sleeves in the clothing color: an ink tube (15) with a clothing-color tube (9) inside, running in a short, gentle curve from the shoulder to the hand. They never loop outside the body silhouette.
- No legs, no poses and no gestures in v1.

### 7.5 Representation

- The library should look like any city's street: use all three skin tones and mix hair shapes, hijab, beards, glasses and ages across the set.
- Never let one skin tone or one gender "own" a state (for example, always the same person for errors).

## 8. Backgrounds

- No background plates, horizons or skies.
- A "place" is shown as a **map-tile sticker** (a squircle using the map tokens), not as a landscape.
- **No text inside artwork.** Dates, times and labels become ink bars or a Morse line, so the art works in Arabic, English and at any font scale.

## 9. Shadows and depth

- One **flat offset shadow**: offset (4, 6), drawn in the `shadow` role (`line` in light mode).
- No blur, gradients, opacity, glows or inner shadows.
- Stacking is shown only through overlap and the white border.

## 10. Perspective

Flat and frontal. No isometric, no 3D and no vanishing points. Depth comes only from overlap order.

## 11. Signature motifs

| Motif | Meaning | Rule |
|---|---|---|
| **Morse line** (· — · ·) | "On air", signal or time, the app's progress language | Dot = 1 px with a round cap, dash = 12 px, gap = 8 px, stroke 4 |
| **Dashed empty slot** | "A sticker could go here". Matches the S54 empty state in Figma | Squircle, dash 9 / gap 7, muted |
| **Blank held sticker** | "Be the first". A coral or people-color sticker with no content | Fill plus white border, no ink outline |

## 12. Icons and illustrations

- UI icons stay **Phosphor**, as in Figma. Illustrations do not reuse Phosphor glyphs.
- The one allowed glyph inside art is a plain geometric **+** (white, stroke 4) on an ultra tag.
- Never place a UI icon on top of an illustration.
- On-screen size:
  - Phone: **140–180 dp** wide, centred above the title.
  - Tablet: **240 dp** maximum. Do not stretch to fill.

## 13. Light and dark mode

Only two roles touch the screen background. These are the only values that change:

| Role | Light | Dark |
|---|---|---|
| `shadow` | `line` `#DAD6CF` | `surface/dark-card` `#2A2D33` |
| `signal` (lines drawn directly on the background) | `ultra` `#2E3BF0` | `text/ultra-on-dark` `#7C86FF` |

Everything else sits on a white die-cut border, so it reads on both backgrounds without changes. **Do not create a second, redrawn dark set.**

## 14. Prohibited

- Photorealism, 3D, clay or glossy renders, gradients, the "AI glow" look.
- Generic SaaS scenes (people on giant phones, floating charts, rockets, laptops).
- Anime, manga, watercolor, oil, chalk, crayon, sketchy or hand-wobbled lines.
- Downloaded, traced or re-drawn stock art (unDraw, Blush, Icons8/Ouch, Storyset, GetIllustrations, Freepik and similar).
- Imitating a specific living illustrator.
- Flags, political or religious symbols, brand logos, and text inside artwork.
- National or traditional costume as the main subject. Atheer's illustrations are global.
- Amber used as decoration. Emergency red used in art.
- More than two people colors (except the small guest-chip row).

## 15. Correct and incorrect

| ✓ Correct | ✗ Incorrect |
|---|---|
| A tilted bust sticker with a white border and a flat shadow | An upright character standing on a floor line with a soft blurred shadow |
| Each person has their own face shape, hair shape and neckline | Identical heads that differ only by color |
| Hands grip the object's edge, with two knuckle lines | Floating skin circles |
| One color per person (clothing), ink hair | Rainbow clothing, patterned outfits, colored hair |
| An empty state shows the **empty container** (dashed slots, empty radius) | An empty state shows a crowd, or the thing that is missing |
| A Morse line for time or signal | Written dates or "8:00 PM" inside the art |
| Two coffee mugs for "meet-up" | Champagne, party poppers, or a culture-specific object as the hero |
| Radius 27 % squircles | Perfect circles and sharp squares |
| 2 accents per picture | A rainbow of all six people colors |

## 16. Rule for AI agents

> Any future AI agent must reuse the Atheer illustration style guide.
> Do not introduce a new illustration style without explicit approval.
> Do not use stock illustration assets in production.
> Do not replace existing approved illustrations without approval.
