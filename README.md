# Scientific Figure Pro (`v1.3.0`)

<p align="center">
  <img src="assets/social_preview.png" alt="Scientific Figure Pro v1.3.0" width="100%">
</p>

**Unified 4-Regime (`arch` / `map` / `chart` / `composite`) × 6-Channel Scientific Figure Engineering Standard & Zero-Rework Scene-Graph Linter Workflow**  
**统一四类科研图表范式（架构图 / GIS 地图 / 统计图 / 复合多面板）× 六通道物理印制标准的零返工闭环工程规范**

[![License: MIT](https://img.shields.io/badge/License-MIT-005C47.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-v1.3.0-FD550A.svg)](SKILL.md)
[![Linter](https://img.shields.io/badge/Compiler%20Gate-rg--audit%20fig--audit-1E293B.svg)](https://github.com/chengqing198-lang/research-guardrails)

---

## Why `scientific-figure-pro`?

Generic plotting rules fail across scientific disciplines because **optimal visual design flips sign across figure regimes**:
- High spatial color coverage (`up to 96%`) and closed neatlines are **mandatory** in **GIS Spatial Maps (`map`)**,
- Soft pastel container zones (`#EFF4FA`, `#EEF7F2`, `#FDF7EA`) are **optimal** in **ML/Systems Architecture Diagrams (`arch`)**,
- Both are **visual anti-patterns** in **Statistical Charts (`chart`)**, which require open top/right spines and pure `#FFFFFF` high data-to-ink canvases, and
- **Heterogeneous Multi-Panel Plates (`composite`)** suffer jarring typography distortion whenever sub-panels are exported separately and rescaled post-hoc.

`scientific-figure-pro` formalizes the **4-Regime × 6-Channel quantitative standard** paired with [`rg-audit fig-audit` (`research-guardrails v1.3.0`)](https://github.com/chengqing198-lang/research-guardrails) to emit exact `[x0, y0, x1, y1]` pt `repair_actions[]` at compile time while keeping aesthetic variant selection strictly **`DEFERRED_TO_HUMAN`**.

---

## Four-Regime × Six-Channel Specification Matrix

| Regime | Target Visual Domain | Key Quantitative Rules | Companion Craft Skill |
| :--- | :--- | :--- | :--- |
| **`arch`** | ML/DL neural plates, physics-guided pipelines, control block diagrams | Pastel container zones allowed; zero border-crossing labels; `W:H` in `1.15:1–1.85:1`; sub-operator chips preventing empty right-half boxes; data tiles `>= 300 DPI` | [`ml-architecture-diagram-craft`](https://github.com/chengqing198-lang/ml-architecture-diagram-craft) |
| **`map`** | Choropleths, remote-sensing rasters, BACI spatial buffers, basin maps | Spatial fill up to `96%` + closed neatlines valid; OKLCH lightness-monotonic continuous ramps (Crameri / Viridis / Cividis); label-over-map `|ΔL_OKLCH| >= 0.22` | Cartopy / GeoPandas + `rg-audit fig-audit --regime map` |
| **`chart`** | Event-study DiD, forest plots, ribbons, histograms, Pareto frontiers | Pure `#FFFFFF` canvas (`bg_fill <= 0.50`), open top/right spines, stroke hierarchy `w_data >= w_axis >= w_grid`, ribbon `0.12 <= alpha <= 0.35`, `<= 4–5` CVD-safe hues | [`journal-figure-craft`](https://github.com/chengqing198-lang/journal-figure-craft) |
| **`composite`** | Multi-panel `a–f` plates mixing maps, charts, and schematics | Unified `159.20 mm` canvas (`1.000×` embed scale); cross-panel median font parity `<= 1.45` (target `<= 1.15`); row/column panel-tag alignment `<= 2.5 pt` (`0.88 mm`) | Unified `GridSpec` / `IsoPlate` + `--series` lock |

### Universal Six-Channel Physical Floor
1. **Exact `1:1` ISO A4 Print Width**: `159.20 mm` (`451.28 pt`) double-column / `88.00 mm` single-column / `180.00 mm` *Nature* full-width — zero `bbox_inches="tight"` distortion.
2. **Embedded TrueType Times New Roman**: `pdf.fonttype = 42`, `mathtext.fontset = "stix"`, panel tags `11–12 pt` Bold > labels `9.5–10.5 pt` > ticks `8.0–9.0 pt` (floor `6.5 pt`).
3. **OKLCH Perceptual Contrast**: `|ΔL_OKLCH| >= 0.22` on every text span against its local background patch.
4. **Vector / Effective Print DPI**: `--pure-vector` for charts; `>= 300 DPI` (floor `250 DPI`) for spatial rasters & thumbnails.
5. **Coordinate-Level Zero Collision & Clip**: `0` positive-area text overlaps, `0` page-edge clips, `0` leaked tool tokens.
6. **Human-First Variant Selection**: Multi-variant (`A/B/C`) checks verify technical parity while locking `aesthetic_winner_selection = DEFERRED_TO_HUMAN`.

---

## Quick Start

```bash
# Install skill into your coding agent
git clone https://github.com/chengqing198-lang/scientific-figure-pro.git ~/.agents/skills/scientific-figure-pro

# Pair with research-guardrails v1.3.0 CLI
pip install git+https://github.com/chengqing198-lang/research-guardrails.git
rg-audit fig-audit --figure Fig1.pdf --regime chart --require-font "Times New Roman" --pure-vector
rg-audit fig-audit --series Fig1.pdf Fig2.pdf Fig3.pdf Fig4.pdf --require-font "Times New Roman" --strict
```

---

## Citation & License

Released under the [MIT License](LICENSE). See [`CITATION.cff`](CITATION.cff) (`ORCID: 0009-0005-4884-3861`).
