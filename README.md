<p align="center">
  <img src="assets/logo.png" alt="img-cli" width="140">
</p>

<h1 align="center">img-cli</h1>

<p align="center">
  <strong>A taste-forward image-generation CLI built on <code>gpt-image-2</code>.</strong>
</p>

<p align="center">
  Curated style library &nbsp;·&nbsp; brand-identity boards &nbsp;·&nbsp; SVG mark extraction &nbsp;·&nbsp; Claude Code integration
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/node-%3E%3D18-brightgreen.svg" alt="Node >= 18"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/dependencies-0-orange.svg" alt="Zero npm Dependencies"></a>
</p>

---

## Why it exists

The model is the executor, not the strategist. Most image-gen CLIs are thin wrappers around an API and produce category-average results. `img-cli` is a **personal prompt library** that turns `gpt-image-2` into a taste-forward image tool — named-canon styles, stackable composition primitives, reference-anchored generation, and a brand-identity-board format that plays to the model's strength at composing dense, cohesive layouts rather than isolated marks.

## Quick start

```bash
npm install -g github:Dexin-Huang/img-cli
img generate "a single matte ceramic bottle of hand wash" --style studio-luxury
```

That's it. Two commands. The first time you generate, `img` prompts inline for your `OPENAI_API_KEY` (hidden input, saved to `~/.img-cli/.env`) — no separate setup step. Output lands in `./output/` of whatever directory you ran `img` from.

Optional follow-ups, run only when you actually need them:

```bash
img install --skills                  # register the Claude Code skill (so /image works)
img viewer                            # starts localhost:3000 to review outputs
```

Or run `img init` once if you'd rather set everything up upfront in a single guided pass instead of lazy-on-first-use.

Working from a clone? `npm link` in the repo puts `img` on PATH (the checkout stays the library), or call `node /path/to/img-cli/img.js` directly.

## What it generates

The dominant pattern is **brand-identity boards** — a single image that is a 16-tile cohesive identity system (logo lockups, wordmarks, app icons, posters, typography specimens, color palette, mockups). Plays to what `gpt-image-2` is genuinely good at:

<p align="center">
  <img src="assets/brandboard-imgcli.png" alt="img-cli brand identity board" width="640">
</p>

Then extract a clean SVG mark from any board with a single command:

```bash
img extract-mark output/brandboard-foo.png
# → output/brandboard-foo-mark.png   (isolated, black-on-white)
# → output/brandboard-foo-mark.svg   (real vector path, drop into Figma)
```

## Commands

| Group | Commands |
|---|---|
| **Setup** | `init`, `install --skills`, `install --venv` |
| **Generate** | `generate`, `edit`, `remove-bg`, `extract-mark` |
| **Library** | `styles`, `mods`, `refs`, `save-style`, `save-mod`, `save-ref` |
| **Review** | `viewer` (browser at `localhost:3000`) |

Run `img help` for the full flag surface.

## Composition flags

```
--style S         Base preset (one per call)        — see `img styles`
--mod NAME        Stackable prompt modifier         — repeatable
--ref NAME|PATH   Reference image (library or path) — repeatable
--no PHRASE       Negative prompt phrase            — repeatable
--size 1K|2K|4K|<W>x<H>
--ratio 1:1|16:9|3:2|...
--quality low|medium|high|xhigh|max|auto
--provider openai|gemini|codex      — default openai; IMG_PROVIDER sets it
--model ID                          — e.g. gpt-image-2.6-flare (default gpt-image-2.6-sunburst)
--transparent                       — transparent background (codex only)
--n N                               — N variants → <name>-1.png … <name>-N.png
```

## Codex provider (no API key)

`--provider codex` (or `IMG_PROVIDER=codex`) renders through the Codex CLI's built-in `image_gen` tool on your ChatGPT/Codex login — no `OPENAI_API_KEY`. Needs `codex` on PATH and `codex login` done once.

```bash
IMG_PROVIDER=codex img generate "a chibi villager turnaround sheet" --ratio 16:9 -o output/villager.png
IMG_PROVIDER=codex img edit output/villager.png "swap the cap for a pompom beanie" -o output/villager-beanie.png
img generate "face decal" --provider codex --transparent --n 4
```

Each image is one non-interactive `codex exec` (read-only sandbox, empty scratch workspace, your `~/.codex/config.toml` ignored) that calls `image_gen` once; the result is copied from `~/.codex/generated_images/<session>/` into `./output/`. Styles, mods, refs and negatives assemble exactly as for other providers; `--ref` images and the `edit` input are attached with `-i` and handed to `image_gen` as referenced images. The sidecar gains a `codex` block: CLI version, agent model, session id, source path, Codex's revised prompt, pixel size, seconds.

Limits: `image_gen` takes no size or quality parameters, so `--ratio` is passed as prompt text and `--size`/`--quality` are ignored (outputs are ~1.2K: 1254×1254 square, 1672×941 at 16:9). Expect ~25–40 s per image; it draws on your Codex usage limits. `IMG_CODEX_TIMEOUT` (seconds, default 300) bounds each call; `IMG_CODEX_MODEL` / `--model` choose the Codex agent model, not the image model; `IMG_CODEX_BIN` overrides the `codex` binary.

## How it works

```
your prompt + chosen style preset + stacked modifiers + named refs + negatives
            └──────────────────┬────────────────────┘
                               ▼
                   structured-brief assembly
                               │
                               ▼
                          gpt-image-2
                               │
                               ▼
              output/<name>.png  +  <name>.json sidecar
                                     (full recipe recorded)
```

Every generation writes a sidecar JSON next to the image with the exact recipe — prompt, full assembled prompt, style, mods, refs, negatives, size, ratio, quality, provider, model, timestamp. Reproducible and auditable.

## Library

After `img init`, your library lives at `~/.img-cli/library/{styles,mods,refs}/` (or in the repo if you cloned it for development). The package ships eight curated style presets — `studio-luxury` (Aesop / Kinfolk product still-life), `brand-board` (full identity systems), `macicon-tactile` (Things 3 / Bear pillowy macOS icons), `logo` (single-silhouette brand marks), plus generic `photo`, `watercolor`, `technical`, `ui-mockup`.

Grow it with `img save-style`, `img save-mod`, `img save-ref`. Package upgrades won't clobber your additions.

## Claude Code integration

`img install --skills` installs a Claude Code skill at `~/.claude/skills/img-cli/` (or `$CLAUDE_CONFIG_DIR/skills/img-cli/`). After that, `/image <prompt>` from any project routes through `img` with style-inference and per-project output paths.

## Troubleshooting

- **`Missing OPENAI_API_KEY`** — run `img init`, or use `--provider codex` with a Codex login.
- **`Codex produced no image`** — check `codex login status` and your Codex usage limits; the error lists Codex's own message.
- **`extract-mark` fails with venv-related error** — run `img install --venv` (needs Python 3 on PATH).
- **`remove-bg` fails** — needs `ffmpeg` on PATH.
- **`fetch failed` mid-generation** — transient OpenAI flake; retry. The CLI exits non-zero so a wrapping script can detect it.

## Stability

`v0.1.0`. The CLI surface (`generate`, `edit`, `remove-bg`, `extract-mark`, library commands) is stable. The output sidecar JSON schema is stable — older sidecars from earlier versions remain readable. Minor version bumps may add fields to sidecars (additive) or new commands; major version bumps may rename or remove things.

## License

MIT — see [LICENSE](LICENSE).
