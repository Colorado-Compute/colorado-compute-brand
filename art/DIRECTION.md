# Colorado Compute Art Direction (`v1.0`)

**Visual-First Rule:** Every web page, policy brief, campus blueprint, and dashboard leads with an interactive visual, chart, map, 3D model, or process diagram ahead of explanatory paragraphs.

---

## 1. Approved Four-Tool Production Pipeline

| Medium | Approved Tool | Output Target | Hard Rule |
|---|---|---|---|
| **Structured Stills & Key Art** | **FIBO 2.0** (`VGL` structured JSON prompts) | Hero plates, Gnome scenes, policy concept cards, Open Graph cards (`1200x630`) | Palette-locked hexes, real Colorado Front Range landforms recognizable underneath the fantasy layer. |
| **Motion & Explainer Clips** | **LTX-V 2.5** (`10 to 15s` silent loops) | Website `/compute/` campus flythroughs, Front Range energy/heat flows, policy clips | `MP4` (`H.264`) + `WebM` (`VP9`), crisp daylight lighting, no dark muddy shadows. |
| **3D Game Assets** | **Meshy 3D** (`GLB` / `USDZ`) | Interactive Solar, Geothermal, and Star Compute Campuses, photonic glass chips, Gnome crew figures | Explicit credit confirmation before any paid cloud job; keep polygon budgets browser-light. |
| **Interactive UI & Diagrams** | **Rive / Inline SVG / Canvas** | Compute Ladder XP bars, Solar Calendar wheels, Land Tax parcel maps, district partition sims | Every animated widget must degrade cleanly to static SSR HTML without JavaScript. |

---

## 2. Six Non-Negotiable Visual Rules

1. **Colorado First, Fantasy Layer Second:** Scenes start from recognizable Front Range light, Clear Creek / Flatirons / San Luis Valley / Eastern Plains silhouettes, and industrial glass-and-timber architecture before adding playful maker-guild warmth.
2. **Light-Forward Canvas:** Default web surfaces, crest badges, and diagram grounds stay on crisp white (`#FFFFFF`), surface (`#F2F4F8`), or warm paper (`#F7F3EB`). Never bury charts inside murky pure-black voids (`#000000`).
3. **Every Scene Leads With Human Benefit:** Show warm homes heated by geothermal surplus, sunlit labs, fast stamped civic permits, and bright photonic wafers (`Vescent` optical interconnects), keeping community benefit ahead of empty data-center buildings (since `82%` of Colorado voters oppose a data center in their city or town per Magellan Strategies, Aug to Sep `2026`).
4. **Zero Third-Party Trademarks:** Keep all character names, guild workshops, and art prompts 100% original. Never place copyrighted game, book, studio, or film franchise names into shipped prompts or code.
5. **No AI-Generated Real People:** Real Coloradans appear only in real, consented photography (`site/public/people/`). Generative stills depict Gnomes, places, architecture, and optical hardware.
6. **Clean IP & Contrast Hygiene:** Run `python3 tools/build_brand.py --check` and SVG optimization (`< 100 KB` icons, `<= 1.5 MB` WebM clips) before merging any PR.
