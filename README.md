# Colorado Compute Brand

**Build the next computers here, for every Coloradan.**

Open-source brand system for **Colorado Compute**, sister policy organization to **Colorado Startups**. Includes locked Flag-C Lamp Crew logos, State of Colorado sister palette tokens, WCAG 2.1 contrast verification, 5-Rung Compute Ladder standards, the Gnomes cast bible, and FIBO 2.0 / LTX-V 2.5 / Meshy 3D art direction.

```mermaid
flowchart LR
  T["tokens/*.yaml\nPalettes, Type & Charts"] --> B["tools/build_brand.py\nWCAG & Parity Gate"]
  D["data/*.yaml\nVoice & 5-Rung Ladder"] --> B
  A["assets/\nFlag-C SVGs, PNGs & Fonts"] --> H["board/brand-board.html\nInteractive Brand Specimen"]
  B --> X["dist/\nCSS, JSON & Chart Theme"]
  B --> H
  X --> S["website · policies · campuses"]
```

## Quick Directory

| Folder / File | Purpose | Key Output |
|---|---|---|
| [`guidelines/BRAND_GUIDELINES.md`](guidelines/BRAND_GUIDELINES.md) | Authoritative name, Flag-C construction, State Sister + Flag-C palettes, typography, and voice rules | Complete human specification |
| [`art/DIRECTION.md`](art/DIRECTION.md) | Visual-first & gamified art direction (**FIBO 2.0**, **LTX-V 2.5**, **Meshy 3D**, **Rive**) | Production pipeline rules & IP guardrails |
| [`cast/GNOMES_BIBLE.md`](cast/GNOMES_BIBLE.md) | All `5` Gnomes (`Miner`, `Maker`, `Stargazer`, `Runner`, `Warden`) & `6` Ladder locations | Parametric roles, colors & clean prompts |
| [`tokens/brand_tokens.yaml`](tokens/brand_tokens.yaml) | Machine-readable Flag-C (`v1`) and State of Colorado Sister (`v2`) tokens | Emits `dist/tokens.css`, `dist/tokens.json`, `dist/brand.json` |
| [`tokens/chart_theme.yaml`](tokens/chart_theme.yaml) | Accessible chart series, gauges, map fills, and categorical ramps | Emits `dist/chart-theme.json` |
| [`data/ladder.yaml`](data/ladder.yaml) & [`data/voice.yaml`](data/voice.yaml) | Canonical 5-Rung Compute Ladder order (`Personal` to `Star` + `Quantum`) & voice guardrails | Tested on every CI push |
| [`assets/`](assets/logo/colorado-compute-logo.svg) | Flag-C Lamp Crew SVGs, `6` Compute Ladder scene PNGs (`assets/scenes/`), `3` motion loops (`assets/clips/`), `3` Meshy 3D GLBs (`assets/3d/`), banners, and OFL fonts | Ready for web, print, and 3D |
| [`art/prompts/`](art/prompts/fibo_2_0_scenes.json) | Palette-locked FIBO 2.0 scene and LTX-V 2.5 video clip structured specs | Cloud media queue |
| [`board/brand-board.html`](board/brand-board.html) | Open in any browser or [GitHub Pages](https://colorado-compute.github.io/colorado-compute-brand/board/brand-board.html) to inspect logos, palettes, type, cast cards, and 3D assets | Live interactive reference specimen |

## Palette Architecture (WCAG 2.1 AA+ Verified)

| Layer | Core Tokens | Contrast Floor (Verified) |
|---|---|---|
| **v2 Sister Identity (Locked `2026-12-01`)** | State Blue `#001970`, State Yellow `#FFD100`, State Red `#C3002F`, Mountain Teal `#35647E`, Night Navy `#000A33` | State Blue on White `15.29:1`, State Blue on Yellow `10.47:1`, Mountain Teal `6.41:1`, State Red `6.25:1` |
| **v1 Live Flag-C System (Production Web)** | Turquoise `#22B2C2`, Pine Green `#20543C`, Evergreen `#143D2B`, Flag Gold `#FFC72C`, Gold Ink `#8B5E14`, Alpine Teal `#1C8A7C`, Teal Ink `#0F5E55`, Terracotta `#8C4A2A`, Paper `#F7F3EB`, Ink `#15191F` | Ink on Paper `15.94:1`, Pine on Paper `7.92:1`, Teal Ink `6.89:1`, Gold Ink `5.12:1` |

## Build & Verify Locally

```bash
python3 tools/build_brand.py          # Rebuild dist/ tokens & verify WCAG contrast
python3 tools/build_brand.py --check  # Fail on contrast regression, banned strings, or stale dist/
```

## License & Legal Notice

All brand documentation and artwork here are released under [`CC0 1.0`](LICENSE), and build tools are dual-licensed `CC0-1.0 OR 0BSD` ([`0BSD`](LICENSES/0BSD.txt)). See [`TRADEMARKS.md`](TRADEMARKS.md) for open brand reuse permissions.

*Legal notice: Colorado Compute is the trade name of Colorado AI Action, a 501(c)(4) social welfare organization (IRS determination pending). Branding aligns with the State of Colorado sister palette without claiming official state agency endorsement.*
