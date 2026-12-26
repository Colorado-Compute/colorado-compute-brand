# AGENTS.md: Colorado Compute Brand

Instructions for coding agents and contributors working in `Colorado-Compute/colorado-compute-brand`. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) first.

| Topic | Rule |
| --- | --- |
| Scope | Brand tokens, original assets, and accessibility checks for Colorado Compute (`CC0-1.0` docs/assets, `CC0-1.0 OR 0BSD` scripts) |
| Checks | Edit sources under `tokens/`, `data/`, or `assets/` (never hand-edit `dist/`). Run `python3 tools/build_brand.py` and `python3 tools/build_brand.py --check` (`4.5:1` WCAG 2.1 AA contrast) |
| IP & Voice Hygiene | Keep characters and places original with zero third-party trademarks. Zero em dashes, zero en dashes, zero prose semicolons. Use `"renewable energy"` for solar/wind/geothermal and future tense for fusion |
| Shipping | Branch off `main`, commit with `git commit -s` (DCO), push, and open a pull request. Never push directly to `main` |
| Security | Never commit secrets or unpublished drafts. Report vulnerabilities privately via [`SECURITY.md`](SECURITY.md) |
