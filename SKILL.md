---
name: scientific-figure-pro
description: >-
  Unified 4-regime × 6-channel scientific figure engineering standard and
  zero-rework closed-loop compiler/linter workflow (`rg-audit fig-audit`,
  `research-guardrails v1.3.0`). Covers (1) `arch` ML/DL & complex-systems /
  control architecture diagrams, (2) `map` GIS & cartographic spatial maps,
  (3) `chart` statistical data charts, and (4) `composite` heterogeneous
  multi-panel plates across color (OKLCH/Crameri/CVD), clarity (TrueType vector
  & effective print DPI), relative sizing (1:1 print font ladder & cross-panel
  scale parity), transparency (alpha occlusion), stroke-width hierarchy, and
  layout (coordinate-level collision/clip/tag alignment + manuscript `--series`
  style lock), while strictly deferring multi-variant (`A/B/C`) aesthetic choice
  to human selection.
---

# Scientific Figure Pro — 4-Regime × 6-Channel Zero-Rework Technical Standard

## Why This Skill Exists
Ad-hoc LLM/VLM figure plotting causes repeated rework and cross-pass style drift because:
1. **Cross-Regime Visual Sign Reversal**: Visual rules flip optimal sign across **Architecture Diagrams (`arch`)**, **GIS Spatial Maps (`map`)**, **Statistical Charts (`chart`)**, and **Multi-Panel Composites (`composite`)** (e.g., high background color fill & closed neatlines are mandatory in GIS maps, pastel container zones are optimal in architecture plates, and both are anti-patterns in statistical charts).
2. **Coordinate-Blind Pixel Critique**: Free-form VLM critique says *"make labels cleaner"* without giving exact `[x0, y0, x1, y1]` pt coordinates, causing blind trial-and-error loops.
3. **Cross-Figure Series Drift**: Generating `Fig. 1..Fig. K` in separate passes produces inconsistent font families, tick sizes, and spine stroke weights.

This skill enforces a **deterministic compile-time vector+perceptual scene-graph audit loop (`rg-audit fig-audit`)** before any figure is shown to the user or compiled into a manuscript.

---

## 1. Unified Four-Regime Visual Grammar (`--regime {auto,arch,map,chart,composite}`)

| Regime | Scope | Mandatory Regime-Specific Quantitative Rules | Coordinate Skills |
| :--- | :--- | :--- | :--- |
| **`arch`**<br>(Class I · 架构图) | ML/DL neural plates, physics-guided pipelines, complex systems & control/cybernetics block diagrams | • Labels **may** sit inside pastel/tinted module containers (`#EFF4FA`, `#EEF7F2`, `#FDF7EA`), **never** cross container edges or collide with sibling labels.<br>• Balanced plate aspect ratio (`W:H` in `1.15:1 – 1.85:1`, warning outside `0.45–2.8`), orthogonal low-crossing connector routing (`<= 0.12 pt/pt²`), sub-operator chips avoiding dead right-half voids.<br>• Embedded data thumbnails `>= 300 DPI` (floor `250 DPI`). | Use `ml-architecture-diagram-craft` primitives (`IsoPlate`) when 3D+2D tensors/thumbnails apply. |
| **`map`**<br>(Class II · GIS 地图) | Choropleth, continuous remote-sensing rasters, basin/reserve boundary maps, BACI spatial buffers | • High spatial fill (`up to 96%`) and closed map neatlines/frames are **valid**.<br>• Continuous colorbars/ramps **must be perceptually lightness-monotonic in OKLCH** (Crameri *batlow / lajolla / viridis / cividis*; zero rainbow/jet reversals; pass `--allow-diverging-cmap` ONLY for zero-centered diverging anomalies).<br>• Explicit water/land figure-ground hierarchy, scale/coordinate cues, and label-over-map local contrast `ΔL >= 0.22`. | Pair with Cartopy / GeoPandas / PyMuPDF vector coastlines + `>= 300 DPI` clipped raster layers. |
| **`chart`**<br>(Class III · 统计图) | Event-study DiD, line/ribbon, bar/histogram, scatter, forest/dot-whisker, Pareto frontier | • High data-to-ink & clean `#FFFFFF` background (`bg_fill_ratio <= 0.50`; open top/right spines).<br>• Strict stroke-width hierarchy: **`w_data >= w_axis >= w_grid`** (`w_axis` `0.7–0.85 pt`, `w_grid` `0.4–0.5 pt`, `w_data` `1.1–1.8 pt`; **ban** `>= 2.2 pt` clunky box borders).<br>• Shaded CI/ribbon transparency `0.12 <= alpha <= 0.35` (**ban** `alpha == 1.0` opaque polygons occluding earlier curves or `alpha < 0.05` invisible bands).<br>• Categorical palette `<= 4–5` restrained hues separated in Oklab & simulated deuteranopia. | Mine real journal replication scripts first per `journal-figure-craft`. |
| **`composite`**<br>(Class IV · 复合多面板) | Heterogeneous `a–f` plates combining GIS maps, statistical charts, and/or schematics | • **1:1 Cross-Panel Typography Parity**: Never rescale independently exported sub-figures by different factors! Median tick & body physical pt sizes across sub-panels must stay within `--max-panel-font-ratio 1.45` (target `<= 1.15`).<br>• **Panel-Tag Lattice Alignment**: Row- and column-shared panel tags (`a, b, c` or `(a), (b)`) must align within `<= 2.5 pt` (`<= 0.88 mm`) baseline/left-edge tolerance. | Compose on a single unified `159.20 mm` GridSpec/IsoPlate canvas so `1 pt` is identical across every sub-panel. |

---

## 2. Universal Six-Channel Physical Floor (Applies to ALL Four Regimes)

1. **Exact 1:1 Print Width (`--target-width-mm 159.2`)**:
   - Standard ISO A4 (`25.4 mm` margins) double-column canvas = **`159.20 mm` (`6.2677 in` / `451.28 pt`)**; single-column = `88.00 mm`; *Nature* full-width = `180.00 mm`.
   - **NEVER** rely on implicit `bbox_inches="tight"` post-hoc rescaling that warps physical font points; fix `figsize=(159.2/25.4, H_mm/25.4)` with explicit margins and embed at `1.000×` scale.
2. **Typography & TrueType Embedding (`--require-font "Times New Roman"`, `--min-font-pt 6.5`)**:
   - Default typeface = **Times New Roman** (`pdf.fonttype = 42`, `mathtext.fontset = "stix"`, zero Type-3 bitmap fonts, zero missing `.notdef` glyphs).
   - Standard physical ladder: Panel tags **`11–12 pt` Bold** > Axis/Zone titles **`9.5–10.5 pt`** > Ticks & legends **`8.0–9.0 pt`** > Micro-annotations **`>= 7.0 pt`** (hard error floor `6.5 pt`, with automatic exemption for short adjacent super/subscripts like `Mg ha⁻¹` or `10⁵`).
3. **Color Contrast (`--min-oklch-contrast 0.22`)**: Every text span must achieve `|ΔL_OKLCH| >= 0.22` against its actual underlying container fill or spatial raster patch.
4. **Clarity (`--pure-vector` or `--min-raster-dpi 250`)**: Pure vector (`0` bitmaps) for statistical charts and schematics without data tiles; `>= 300 DPI` (hard floor `250 DPI`) for GIS spatial rasters and authentic remote-sensing thumbnails.
5. **Zero Collisions, Zero Clips & Zero Tool Leaks**: `0` text-to-text overlaps, `0` page-border clips, and `0` leaked internal tokens (`Codex`, `Antigravity`, `C:\`, `D:\`).

---

## 3. Mandatory Closed-Loop Zero-Rework Execution Protocol

Whenever generating or revising scientific figures, run this exact 4-step closed loop:

### Step 1 — Lock Manuscript Style Config Upfront (Prevents Multi-Pass Style Drift)
Define one shared style dictionary (`FONT = "Times New Roman"`, `WIDTH_MM = 159.2`, `TICK_PT = 8.5`, `LABEL_PT = 10.0`, `TAG_PT = 11.5`, `SPINE_LW = 0.75`, `DATA_LW = 1.35`, `PALETTE = [...]`) imported by **every** `make_fig*.py` script in the paper.

### Step 2 — Compile & Run `rg-audit fig-audit` Automated Scene-Graph Repair Loop
```powershell
$RG = "rg-audit"

# 1) Single pure-vector statistical chart or composite:
& $RG fig-audit --figure Fig1.pdf --regime chart --require-font "Times New Roman" --pure-vector --json-out fig1_audit.json

# 2) GIS map or architecture diagram with real 300+ DPI spatial thumbnails:
& $RG fig-audit --figure Fig2_Map.pdf --regime map --require-font "Times New Roman" --min-raster-dpi 300
& $RG fig-audit --figure FigS3_Arch.pdf --regime arch --require-font "Times New Roman" --min-raster-dpi 300

# 3) Multi-variant candidates (verifies hygiene & parity; keeps winner DEFERRED_TO_HUMAN):
& $RG fig-audit --variants Fig1_A.pdf Fig1_B.pdf Fig1_C.pdf --require-font "Times New Roman"

# 4) Manuscript-wide cross-figure consistency lock (eliminates cross-figure font/stroke drift!):
& $RG fig-audit --series Fig1.pdf Fig2.pdf Fig3.pdf Fig4.pdf --require-font "Times New Roman" --strict
```
- If `rg-audit fig-audit` returns exit code `1` (`FAIL`), read `repair_actions[]` (`bbox_pt`, `elements`, `measured`, `target`, `fix_hint`) and apply the exact coordinate/parameter fix in code immediately — **never show a technically defective draft to the user**!

### Step 3 — Mandatory Visual Inspection (`read_file`)
After `rg-audit fig-audit` exits `0` (`PASS`), visually inspect the rendered `600 DPI` PNG via `read_file` (and compiled A4 manuscript pages when embedded) to confirm semantic clarity and visual balance.

### Step 4 — Human-First Multi-Variant Selection (`human-figure-selection.md`)
When presenting multiple clean design variants (`Variant A`, `Variant B`, `Variant C`), **never** auto-crown a machine winner (`aesthetic_winner_selection = DEFERRED_TO_HUMAN`). Show all clean variants side-by-side with clickable `file:///` links and pause for user selection.
