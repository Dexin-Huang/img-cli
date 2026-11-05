# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Default OpenAI model is now `gpt-image-2.6-sunburst` (Images 2.6, released 2026-11-04; previously `gpt-image-2.5-sunburst`). `--model` overrides per call (e.g. `gpt-image-2.6-flare` for speed); `IMG_OPENAI_MODEL` sets the default. `--quality` accepts the new `xhigh` and `max` levels.
- Edit sidecars record the input image as `source`.
- Gemini provider now defaults to `gemini-nano-banana-2.1` (Nano Banana 2.1, GA 2026-10-06), replacing `gemini-3.1-flash-image-preview` (shut down 2026-10-29). `IMG_GEMINI_MODEL` sets the default; `--model` overrides per call.
- New `--thinking minimal|medium|high` flag for the Gemini provider (Nano Banana 2.1's configurable thinking level).

### Added
- `codex` provider (`--provider codex` or `IMG_PROVIDER=codex`): generates and edits through the Codex CLI's built-in `image_gen` tool on your Codex/ChatGPT login, no `OPENAI_API_KEY`. One read-only, non-interactive `codex exec` per image; `--ref` and edit inputs are attached with `-i` and passed as referenced images; the result is copied from `~/.codex/generated_images/` with a sidecar `codex` block (CLI version, agent model, session, revised prompt, pixels, seconds). Tunables: `IMG_CODEX_TIMEOUT`, `IMG_CODEX_MODEL`, `IMG_CODEX_BIN`.
- `--transparent` (codex only) and `--n N` variants (`<name>-1.png` …) on `generate` and `edit`.
- `IMG_PROVIDER` sets the default provider.
- `img bundle <board>` — full brand asset ZIP from a brand board: SVG variants, favicons, app/PWA/store icons, social cards, webmanifest, palette, guidelines.
- `img color-trace <image>` — flat icon art → crisp color-preserving SVG plus the full iOS/web raster icon set and zip. Auto-detects the palette (`--colors` to override), floods rounded corners full-bleed, traces each color as one smoothed potrace layer. Complements the silhouette-only `extract-mark`.
- Skill: prompt gallery (`references/gallery-icons.md`) with four worked app-icon examples, and three composition rules (verbs-and-shapes, structure-then-goal, literal text in quotes).

### Changed
- `img install --venv` now provisions numpy + cairosvg alongside pillow + potracer, and upgrades existing venvs instead of skipping them.

## [0.1.0] — 2026-04-26

### Added
- Initial release: plug-and-play install via `npm install -g github:Dexin-Huang/img-cli`.
- `img init` — interactive secure setup for `OPENAI_API_KEY` (and optional `GEMINI_API_KEY`); seeds library, installs Claude Code skill, optionally bootstraps Python venv.
- `img install --skills` / `--venv` — discrete subcommands for the parts `init` automates.
- `img extract-mark <board>` — pipeline that extracts an isolated logo mark from a brand identity board and vectorizes to SVG via potrace.
- `img viewer` — Node http server at `localhost:3000` for reviewing outputs with verdict buttons, notes, and inline mark extraction.
- Curated style library: `brand-board`, `studio-luxury`, `macicon-tactile`, `logo`, `photo`, `watercolor`, `technical`, `ui-mockup`.
- Stackable composition primitives: `--mod`, `--ref`, `--no`, `--style` with structured-brief prompt assembly.
- Sidecar JSON next to every generated image recording the full recipe (prompt, style, mods, refs, negatives, size, ratio, quality, provider, model).
- Cross-machine state: `~/.img-cli/.env` for keys, `~/.img-cli/library/` for the user library, `~/.img-cli/.venv/` for the vectorizer.

### Notes
- Provider-pluggable: `gpt-image-2` (default) and `gemini-3.1-flash-image-preview`. Flip the default by editing one constant.
- Zero npm dependencies. Externals: Python 3 (for `extract-mark`), `ffmpeg` (for `remove-bg`).
