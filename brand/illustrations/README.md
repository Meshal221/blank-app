# Atheer Illustration Library

Status: **v0.2: style approved. Not used in the app yet.**

## Purpose

This folder holds original illustrations drawn **only for Atheer**: empty states, onboarding and invitations. The goal is one recognisable visual family that matches the product UI (stickers, tape labels, Morse lines) instead of generic stock art.

The style rules live in [`docs/ATHEER_ILLUSTRATION_STYLE.md`](../../docs/ATHEER_ILLUSTRATION_STYLE.md). Read that first.

## Structure

```
brand/illustrations/
├── source/     editable SVG originals: the only source of truth
├── exported/   PNG/WebP exports, only if a platform ever needs raster (empty for now)
├── previews/   review images only (light and dark). Never ship these.
└── README.md
```

## Current set (prototype)

| File | Used for | Accents |
|---|---|---|
| `source/atheer_empty_community.svg` | No communities joined yet | sky, coral, ultra |
| `source/atheer_no_nearby_posts.svg` | Nothing posted within your radius | mint, ultra (+ map neutrals) |
| `source/atheer_event_invitation.svg` | Local event / private invitation | butter, lilac |

## File naming

`atheer_<context>_<subject>.svg`: lowercase snake_case, in English, describing **the state or the moment**, not the picture.

- ✓ `atheer_empty_community.svg`, `atheer_no_nearby_posts.svg`, `atheer_event_invitation.svg`, `atheer_walkie_talkie.svg`, `atheer_local_discovery.svg`
- ✗ `image1.svg`, `final.svg`, `new.svg`, `asset.svg`, `man_with_teapot.svg`

Variants use a suffix: `atheer_event_invitation_compact.svg`. Dark mode is **not** a separate file (see "Dark mode" below).

## Allowed palette

Use only the Atheer tokens listed in the style guide (§3):
- ink, white, paper, line, muted
- ultra
- the six people colors and their tints
- map ground and map road
- the three *proposed* skin tones, once approved

Budget per illustration: **ink + white + at most 2 people colors + 1 tint**. Amber only for live or voice. Never use emergency red.

## SVG restrictions

Every file in `source/` must:

- use `viewBox="0 0 320 240"`
- contain only `<svg>`, `<title>`, `<g transform="translate/rotate/scale">` and `<path>`
- have no `<text>`, `<image>`, base64, external URLs, `<script>`, `<style>`, event handlers, `<filter>`, blur, gradients, masks, patterns, `<use>`, or `opacity`
- have **no `stroke-dasharray`**. Android VectorDrawable and Compose `ImageVector` do not support it, so dashes are drawn as real path segments.
- use only hex colors that exist in the palette above
- stay **under 10 KB** and under ~60 paths

These limits keep each asset convertible 1:1 to Android VectorDrawable and Compose `ImageVector`, and cheap to draw on low-end phones.

Quick check:

```bash
grep -cEi 'base64|href|<script|<image|<filter|gradient|dasharray|<text|<style|<mask|<pattern|<use|opacity| on[a-z]+=' brand/illustrations/source/*.svg
# every file must print 0
```

## Dark mode

Only two roles touch the screen background:
- the flat **shadow**: `#DAD6CF` in light, `#2A2D33` in dark
- **signal** lines drawn directly on the background: `#2E3BF0` in light, `#7C86FF` in dark

Everything else sits on a white die-cut border and needs no change. When these assets are integrated, swap those two colors at runtime (for example, by tinting those paths in the generated `ImageVector`). Do not maintain a second SVG set. `previews/*_dark.png` shows the result.

## How to create a new illustration

1. **Brief:** write one line: *state + Atheer noun*, for example "no lost items reported in your street". For empty states, show the **empty container**, not the missing thing.
2. **Reuse the building blocks** from the existing SVGs:
   - person bust (hair: crop, quiff, bun or hijab; neckline: crew, vneck or collar; optional beard and glasses)
   - squircle sticker with a white border and flat shadow
   - dashed slot
   - Morse line
   - map tile
   - hand capsule
3. **Pick a palette:** two people colors at most. Check that the state is not "owned" by one skin tone or gender across the library.
4. **Draw on the 320 × 240 canvas** with 3 px ink outlines, 27 % squircle radii, and tilts between −6° and +6°.
5. **Check:** run the SVG restriction check above, render light and dark previews, and compare side by side with the existing three at 140 dp.
6. **Ask for approval** before the file is added to `source/` or used in the app.

## How AI agents (Claude, Codex, …) should use this library

- Before drawing anything, read `docs/ATHEER_ILLUSTRATION_STYLE.md` and open the existing SVGs in `source/`. Reuse their geometry, don't reinvent it.
- Write SVG by hand or by script. **Never** download, trace or re-draw assets from public libraries such as unDraw, Blush, Icons8/Ouch, Storyset, GetIllustrations or Freepik. They may be looked at for research only.
- Never edit an approved file in place. Propose a new version and wait for approval.
- Never wire illustrations into screens, navigation or resources without an explicit request.

## How designers should extend it

- Import any SVG from `source/` into Figma (drag and drop). Paths stay editable, and the colors map to the variables in `أثير · الألوان`.
- Keep the canvas at 320 × 240, the stroke at 3, the radius rule and the tilt rule.
- Export back as SVG with "Outline text" on, "Include id attributes" off, and no "Simplify stroke". Then run the restriction check.
- New motifs (for example a new hair shape or a new object family) need a style-guide update **before** they are used. Keep them global: no culture-specific costume or object as the hero.

## Agent rule

> Any future AI agent must reuse the Atheer illustration style guide.
> Do not introduce a new illustration style without explicit approval.
> Do not use stock illustration assets in production.
> Do not replace existing approved illustrations without approval.
