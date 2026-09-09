---
name: img-cli
description: Generate images via gpt-image-2 with a curated style library, brand-board generation, and SVG mark extraction. Use when the user asks for any image-generation task — logos, app icons, hero shots, brand identity boards, illustrations, photos, or vector marks.
---

# img-cli — Claude Code skill

The user has installed `img-cli` globally. Invoke it as `img <command>` from any working directory. Output images land in `./output/` of the current cwd, with a `<filename>.json` sidecar recording the recipe.

## When to use

- User says: "generate", "make", "create", "render" + image/logo/icon/poster/photo/illustration/mockup
- User says: "brand board", "identity system", "moodboard"
- User says: "extract logo as svg", "vectorize", "trace this image"
- User shares an image and asks to edit it

## Quick reference

```bash
img generate "<prompt>" [--style S] [--mod M] [--ref R] [--no PHRASE] [--quality Q] [-o file]
img edit <image> "<instruction>" [-o file]
img remove-bg <image> [-o file]
img extract-mark <brand-board.png> [-o file.svg]
img color-trace <image.png> [-o DIR] [--colors "#bg,#c2,.."]
img styles                # list available presets
img mods                  # list prompt modifiers
img refs                  # list named reference images
```

## Style routing (infer from user request)

If the user did not pass `--style`, infer one from natural-language hints:

- "brand board", "identity system", "moodboard" → `--style brand-board` (use `--quality high` and `--size 2K`)
- "logo", "brand mark", "icon", "app icon", "favicon" → `--style logo`
- "macOS icon", "tactile icon", "Apple Design Award" → `--style macicon-tactile`
- "studio shot", "product shot", "hero shot", "Aesop", "Kinfolk" → `--style studio-luxury`
- "photo", "photorealistic" → `--style photo`
- "watercolor", "painted" → `--style watercolor`
- "ui mockup", "interface" → `--style ui-mockup`
- "diagram", "schematic", "technical drawing" → `--style technical`
- Ambiguous → omit `--style`

## Output path convention

- If user passed `-o`, honor it.
- Otherwise: write to `./output/gen-YYYY-MM-DDTHH-MM-SS.png` for generation and `./output/edit-YYYY-MM-DDTHH-MM-SS.png` for edits.
- Output paths are relative to the cwd where `img` is invoked.

## Brand identity workflow (the high-leverage pipeline)

When a user asks for a logo, brand identity, app icons, or any complete visual identity for a project, **do not generate a single logo directly** — model-generated isolated logos are competent-not-iconic. Instead, run the two-step brand pipeline. It generalizes to any brand, any industry.

### Step 1 — Generate the brand identity board

Compose a structured brief and pass it as the prompt to `--style brand-board`. The brief should cover these axes (don't skip any — each one anchors a different decision the model has to make):

```
Brand: <name> — <one-line description>.
Personality: <3-5 adjectives>.
Industry: <category>.
Audience: <who uses it, what they care about>.
Mood: <a sensory image: "morning light through a gym window", "candle-lit library evening">.
Typography: <face character, with named exemplars: "geometric sans-serif (the spirit of Söhne, GT America)">.
Shape language: <how the mark should feel — "sharp angular", "soft custom geometry", "single iconic gesture">.
Color direction: <accent + neutral, with hex if known>.
Visual elements: <what the supporting tiles should show — UI, photography, data viz, patterns>.
Style keywords: <3-5 vibe descriptors>.
Aesthetic references: <3-5 named brands/studios that anchor the canon>.
```

Then:

```bash
img generate "<the full brief above>" --style brand-board --quality high -o output/brandboard-<slug>.png
```

This produces a 16-tile cohesive identity system at 2K resolution: hero poster, app icons at multiple scales, wordmark lockups, typography specimen, UI mockups, color palette, business card, t-shirt mockup, and one tile dedicated to the canonical mark isolated on white (labeled "PRIMARY MARK / VECTOR ASSET"). Cost: ~$0.30, runtime: ~2 min.

### Step 2 — Extract the canonical mark + SVG

```bash
img extract-mark output/brandboard-<slug>.png -o output/<slug>-logo.svg
# → output/<slug>-logo.png   (clean black silhouette, model-cleaned from the board)
# → output/<slug>-logo.svg   (vector, traced via potrace from the silhouette)
```

The pipeline is two steps: model edit ("create a clean mark from this brand board") then potrace. The output PNG is monochrome black silhouette (potracer is single-color); the actual brand-color version of the mark lives inside the brand board itself (tile 02 PRIMARY MARK + every applied tile).

### Step 3 — Bundle the complete asset set

```bash
img bundle output/brandboard-<slug>.png --color "#HEX" --name "BrandName"
# → output/<slug>-brand.zip  (25 files, ~4 MB)
```

This composes the canonical mark into every standard surface your project needs and zips it: SVG (brand-color, mono-light, mono-dark variants), favicons (`.ico` + multi-size PNGs), `apple-touch-icon`, PWA icons (192/512 + maskable), iOS App Store 1024, Android Play Store 512, Windows `.ico`, macOS `.icns`, OG/Twitter/LinkedIn/GitHub social cards (composited locally with the brand color + name in real type), `site.webmanifest`, `palette.json`, `brand-guidelines.md`, plus the brand board itself.

The bundle reads the brand board's sidecar JSON to auto-infer the brief, brand name, and primary color when possible. Override any of them via flags. Pure Pillow — zero API spend per bundle. Runtime ~5s.

### Optional Step 4 — Use the assets

- **SVG**: drop into Figma / inline into HTML. The bundle's `logo.svg` is already brand-colored.
- **PNG silhouette**: use as-is for monochrome contexts, or recolor in Pillow / any image editor.
- **Colored mark**: also extractable from the brand board's tile 02 (`PRIMARY MARK / VECTOR ASSET`).
- **Other applied forms** (app icon, t-shirt, business card): all visible as tiles in the brand board.

### Failure modes to watch

- **Safety filter false positive**: gpt-image-2 occasionally rejects benign brand-board edits with `safety_violations=[abuse]`. Retry once — almost always succeeds.
- **Model picks wrong tile during extract**: if the brand board tile is busy or the canonical mark is hard to identify, the silhouette can come out wrong. Re-run extract-mark — different sample, often fixes it.
- **Brief too vague**: outputs default to category averages. The named exemplars (Stripe, Strava, Aesop, Tracksmith, etc.) are what produce on-brand specifics. Always include 3-5 references.

## Composition primitives

Three rules carry most of the quality:

1. **Verbs and shapes, not adjective stacks.** "An arc that crosses the X-height" beats "modern, clean, minimalist." Adjectives produce category averages; verbs and shapes produce specifics. Logos and marks especially benefit from the structured-brief format.
2. **Structure, then goal.** Order the prompt background → subject → details → constraints. Establish the scene and frame first, then the hero subject, then the fine details, then what to avoid. The model commits to early tokens, so lead with the composition you want, not the subject in isolation.
3. **Literal text in straight quotes.** Any words that must appear in the image go in straight double-quotes — `a storefront sign reading "EBISU"`. Unquoted text gets paraphrased or garbled; quoted text is reproduced far more reliably. For dense or multi-line text, also pass `--quality high`.

Stack additional primitives:
- `--mod NAME` for modifiers (e.g. `--mod golden-hour`)
- `--ref NAME|PATH` for visual reference anchors
- `--no PHRASE` for negative constraints

## Prompt gallery

Worked examples — proven prompt → result pairs — live in `references/`, loaded on demand. Read the matching file before composing a prompt in that category; the examples encode what actually renders well rather than what sounds good.

- `references/gallery-icons.md` — app icons and brand marks across stylistic directions

## Color vector trace (crisp SVG from flat icon art)

`img extract-mark` produces a **black silhouette** SVG only. When the user wants a color-preserving vector of flat icon/logo art (e.g. a generated app icon), use:

```bash
img color-trace <image.png> [-o DIR] [--colors "#bg,#c2,#c3"] [--max-colors N] [--no-flood] [--no-zip]
```

It auto-detects the palette (override with `--colors`, background first), floods rounded corners full-bleed, snaps pixels to the palette, traces each color as one smoothed potrace layer, and emits: a crisp layered color SVG, the full iOS/web raster icon set (App Store 1024 → favicon 16 + `.ico`), and a zip. Uses the same venv as extract-mark (`img install --venv`).

Scope: **flat art only** (2-6 colors). Gradients are deliberately flattened — that's what makes it crisp. For painterly output, keep the raster PNG. Tiny accent colors (<1% of pixels) are merged into the nearest palette color by auto-detection — pass `--colors` explicitly when a small accent must survive.

Do not swap the implementation to vtracer: its Python binding segfaults (Python 3.14) when passed any keyword argument. The worker script (`scripts/color_trace.py` in the img-cli repo) documents this and two other landmines (potracer's inverted foreground polarity, nonzero winding) — read it before modifying.

## Reviewing output

```bash
img viewer
# starts localhost:3000 — grid of all output/ images with verdict buttons + extract-mark button
```

## Error handling

- `Missing OPENAI_API_KEY` → tell user to run `img init`.
- `extract-mark` fails with "venv missing" → tell user to run `img install --venv`.
- Other stderr → surface verbatim, do not retry silently.
