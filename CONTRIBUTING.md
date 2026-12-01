# Contributing to Colorado Compute Brand

Colorado Compute builds in the open, for the community, by the community. Anyone can fork this repository, propose asset expansions, add FIBO 2.0 or Meshy 3D templates, or improve accessibility contrast checks via pull request.

## Contribution Rules

1. **Maintain Dual-Palette Accessibility.** Verify every new text and background color pair meets `4.5:1` WCAG 2.1 AA contrast (`3:1` large display / graphics) using `python3 tools/build_brand.py --check`.
2. **Respect Character & Fantasy IP Hygiene.** Keep the five Gnomes (`Miner`, `Maker`, `Stargazer`, `Runner`, `Warden`) and places (`Home Workbench`, `Gatehouse`, `Sunlit Campus Workshop`, `Geothermal Hall`, `Star Works`, `Stargazer's Observatory`) 100% original. Never place third-party game, film, or studio trademarks into code, assets, or prompts.
3. **Keep Copy Plain and Consistent.** Follow voice rules: zero em dashes, zero en dashes, zero prose semicolons, `"renewable energy"` for solar/wind/geothermal, and future tense (`"can"` / `"toward"`) for fusion.
4. **Never Hand-Edit `dist/`.** Edit source files in `tokens/`, `data/`, or `assets/`, then regenerate `dist/` with `python3 tools/build_brand.py`.
5. **Licensing.** Docs and brand assets ship under `CC0 1.0` ([`LICENSE`](LICENSE)), and scripts/code ship under `CC0-1.0 OR 0BSD` ([`LICENSES/0BSD.txt`](LICENSES/0BSD.txt)).
6. **Security.** Never commit secrets, personal emails outside public organizational contacts, or unpublished drafts. See [`SECURITY.md`](SECURITY.md).
