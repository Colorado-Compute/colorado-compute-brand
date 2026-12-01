# Colorado Compute Brand Guidelines

**Organization:** Colorado Compute (trade name of **Colorado AI Action**, a 501(c)(4) social welfare organization, IRS determination pending).
**Standing Motto:** **Build the next computers here, for every Coloradan.** *(Terminal period in all standalone lockups, footers, and sign-offs.)*
**Campaign Hero Line:** **The next computers can make life better for every Coloradan.**
**Front-Page Assistant:** **Ask Colorado Compute** ("the assistant" in running text).

---

## 1. Logo & Mark Construction (Flag-C Lamp Crew)

Every logo renders an inverted Colorado flag on a rounded `64`-unit artboard: Turquoise `#22B2C2` field, horizontal white middle stripe, deep Pine Green `#20543C` annular `"C"` (outer radius `21.3`, inner radius `11.5`, opening half-angle `35°` centered at `(31, 32)`), and Flag Gold `#FFC72C` disc (radius `11.4`, Evergreen `#143D2B` outline). Five Flag Gold lamps (`radius 3.1`, `0.7`-unit Evergreen keyline, `16.8` units from center) trace the five rungs of the Compute Ladder along the C with thin white network spokes.

| Placement Size | File to Use | Rule |
|---|---|---|
| **`200px` and larger** | `assets/logo/colorado-compute-logo.svg`, `-1000.png`, `-400.png`, `mark.svg` | Always use the full 5-lamp Flag-C mark. Keep the `0.7`-unit Evergreen keyline around the lamps (mandatory `5.62:1` / stripe readability guard). |
| **Under `200px` (favicons, badges)** | `assets/logo/colorado-compute-favicon.svg`, `-256.png`, `-64.png`, `mark_on_ink.svg` | Use the simplified mark (C plus disc, without lamps or spokes) so small screens stay crisp. |
| **Horizontal & Vertical Lockups** | `assets/wordmark/wordmark_horizontal.svg`, `wordmark.svg` | Pair the Flag-C mark with `COLORADO COMPUTE` and the standing motto. Never alter proportions by hand; regenerate from master SVG. |

---

## 2. Dual Palette System (Sister Alignment + Production Bridge)

Colorado Compute maintains a governed bridge between the production **Flag-C Palette (`v1`)** currently deployed on `coloradoai.us` and the **State of Colorado Sister Palette (`v2`, locked `2026-12-01`)** aligning with sibling org **Colorado Startups**.

### v2 State of Colorado Sister Palette (Target System, Locked `2026-12-01`)

| Token | Hex | Role & Placement | Verified WCAG Contrast |
|---|---|---|---|
| **State Blue** | `#001970` | Primary identity ink, headings, dark rails, and buttons on light grounds | **`15.29:1`** on White (`AAA`), **`10.47:1`** on State Yellow (`AAA`) |
| **State Yellow** | `#FFD100` | Primary button fill and bright highlight badge (pairs with State Blue text only) | **`10.47:1`** text contrast with `#001970` (`AAA`), graphic only on white |
| **State Red** | `#C3002F` | Protect alerts, key callouts, and high-visibility highlights | **`6.25:1`** on White (`AA+`) |
| **Mountain Teal** | `#35647E` | Govern accent, community tags, and elevation charts | **`6.41:1`** on White (`AA+`), **`5.82:1`** on Surface `#F2F4F8` |
| **Night Navy** | `#000A33` | Deepest structural floor and terminal/hero contrast containers | **`19.24:1`** with White (`AAA`) |
| **Surface / White** | `#F2F4F8` / `#FFFFFF` | Card panels (`Surface`) and clean page canvas (`White`) | Clean light-first canvas (`13.89:1` with State Blue) |

### v1 Live Flag-C Palette (Production Web & Print)

| Token | Hex | Role & Pillar Mapping | Verified WCAG Contrast |
|---|---|---|---|
| **Paper / Ink** | `#F7F3EB` / `#15191F` | Page canvas and primary body copy | **`15.94:1`** (`AAA`) |
| **Turquoise** | `#22B2C2` | Logo field and graphic fills (shapes only, never small text) | `2.28:1` on White (`graphic only`) |
| **Pine Green / Evergreen** | `#20543C` / `#143D2B` | Logo C, outlines, interactive links, and dark green bands | **`7.92:1`** / **`10.95:1`** on Paper (`AAA`) |
| **Flag Gold / Gold Ink** | `#FFC72C` / `#8B5E14` | **Lead Pillar**: display gold shapes (`#FFC72C`) and readable small text (`#8B5E14`) | **`5.12:1`** Gold Ink on Paper (`AA`) |
| **Alpine Teal / Teal Ink** | `#1C8A7C` / `#0F5E55` | **Govern Pillar**: large teal headlines (`#1C8A7C`) and small body labels (`#0F5E55`) | **`6.89:1`** Teal Ink on Paper (`AAA`) |
| **Terracotta** | `#8C4A2A` | **Protect Pillar**: warm safeguard accent (`#8C4A2A`), safe for body copy | **`6.07:1`** on Paper (`AA+`) |

**Strict Accessibility Rule:** Every body text element requires at least **`4.5:1`** WCAG 2.1 AA contrast. Never set `#FFC72C`, `#FFD100`, or `#22B2C2` as text on light paper or white backgrounds.

---

## 3. Typography & Pillar Hierarchy

| Stack | Display Family | Body Family | Monospace Family | Use |
|---|---|---|---|---|
| **Core Editorial (Web / Print)** | `IBM Plex Serif` (`400`, `600`, `700`) | `Work Sans` (`400`, `500`, `600`, `700`) | `JetBrains Mono` (`400`, `500`) | Bundled SIL OFL TTFs in `assets/fonts/`. Statutory diffs, policy briefs, and live website routes. |
| **Sister Alignment (Colorado Startups Match)** | `Aileron` | `Atkinson Hyperlegible` | `JetBrains Mono` | Cross-org campaign hubs, interactive calculators, and shared ecosystem infographics. |

### Locked Three-Pillar Order & Copy Discipline

1. **Lead (Gold):** Photonic processors, open-weight models, **Solar**, **Geothermal (Planetary)**, and **Star (Fusion)** compute energy, and Colorado quantum leadership.
2. **Govern (Teal):** Fast civil courts, mandatory early mediation, single-member LLC *pro se* rights (`C.R.S. § 13-1-127`), contradictory-law cleanup, and open-weight public workflows.
3. **Protect (Terracotta):** Six named harms, individual private right of action, independent State AG enforcement, and gatehouse compute safeguards (new renewable power, zero potable water waste, annual telemetry).

---

## 4. The 5-Rung Compute Ladder (Fixed Order & Naming)

Rung names and sequence (`1` through `5`, with **Quantum** beside the ladder) never change across documentation, code, or artwork.

| Rung | Canonical Label | Tone & Tense Rule | What Coloradans Get |
|---|---|---|---|
| **1** | **Personal computer** | Present tense | Open-weight intelligence right on your desk (`today`). |
| **2** | **Data center** | Present rules | Enforced Protect standards: new renewable power, zero drinking water waste, annual public reporting. |
| **3** | **Solar computer** | Modal (`"can"` / `"toward"`) | Campuses can run on sunlight plus batteries, without drawing utility power or town water away from homes. |
| **4** | **Planetary computer** | Modal (`"can"` / `"toward"`) | Geothermal compute can return surplus baseload heat, electricity, and treated water to host towns. |
| **5** | **Star computer** | Strictly future tense | Commercial fusion remains on the horizon (`2030s+`); CSU ATLAS anchors research today while brownfield interconnects stay ready. |
| **Beside** | **Quantum** | Discovery layer | Invents what comes next (`NIST`, `CU Boulder`, `JILA`, `Elevate Quantum`) and sits beside the ladder as the Stargazer. |

---

## 5. Voice & Style Non-Negotiables

- **Punctuation hygiene:** Use periods, commas, colons, or parentheses instead of Unicode em-dash or en-dash characters or prose semicolons.
- **Visual-first brevity:** Put interactive charts, maps, tables, and numbers ahead of prose, keeping sentences under `30` words.
- **Positive energy vocabulary:** Say `"renewable energy"` (or solar, geothermal, wind) for existing power, state capacity explicitly in megawatts (`MW`), and keep `"unlimited fusion"` strictly future tense.
- **Precise entity names:** Always write **National Laboratory of the Rockies (formerly NREL)** on first reference, and use accurate neutral terms (`"AI providers"`, `"hyperscalers"`, `"AI data centers"`) matching [`data/voice.yaml`](../data/voice.yaml).
