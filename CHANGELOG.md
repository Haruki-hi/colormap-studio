# Changelog

All notable changes to Colormap Studio are documented here.

## v1.5.1 — 2026-11-30

### Fixed
- Test tab: opening a dataset from the gallery showed it with "Current (from Generator)" instead of the colormap chosen in the gallery. The gallery and detail selectors now always show the same colormap (a change made in the detail view is kept when going back to the gallery)

## v1.5 — 2026-11-12

### Changed
- **★ now means what it says**: a ★ color is a specified color and is kept close to the chosen color (R); a color whose ★ was removed by right-click is only a starting point and may move more (R′). Until now the ★ had no effect: every square with a color was treated as specified. Results are unchanged as long as no ★ is removed
- Tutorial: the how-to guide comes first, with a table of contents; a "shortest 3 steps" box; each step is a short list instead of long paragraphs; small figures for the color squares and for the display after optimization; the Test tab is explained; the parameter table uses plain words; the background chapters follow under their own heading
- Tutorial (English): rewritten in natural English instead of a literal translation
- Tutorial: emphasized text was pale lavender on white; it is now dark indigo
- Generator: a one-line "1 Choose → 2 Optimize → 3 Export" guide with a link to the Tutorial; "Candidates of specified colors" is now "Colors of the colormap"; explanations appear when the pointer rests on a score, an advanced parameter or a color square
- Exports record which squares were ★ (`specified_slots`)

## v1.4.2 — 2026-11-12

### Fixed
- Test tab: the color bar was drawn inside each picture at the data's own resolution, so on small data (e.g. Topography, 61 × 87) it was blurred, its labels overlapped and it hid part of the data. Each view now has its own color bar with min / mid / max labels **under** the picture
- Test tab: the tooltip showed a wrong color for the Math and Sample datasets (it applied the hidden CT windowing sliders); it now shows the color actually drawn
- Test tab: value labels use one format (at most 2 decimals, no trailing zeros)

## v1.4.1 — 2026-11-11

### Changed
- Tutorial: the note on what the CVD simulation covers now only states that it is based on dichromacy
- `LICENSE`: copyright holders are Haruki Hisazaki and Go Tanaka (Graduate School of Science, Nagoya City University)

## v1.4 — 2026-11-11

### Added
- **Seed** (Advanced parameters): leave it empty for a different result each time, or enter the seed of an earlier run to reproduce it. The seed used by the last run is shown below the score
- **Before/after comparison**: after an optimization, the colormap before the run is drawn under each preview bar (normal and each CVD simulation) and every score is shown as "before → after"
- **Python (matplotlib) export**: `colormap.py` defines `cmap` / `cmap_r` (`ListedColormap`) and can be imported as is
- **Conditions recorded in exports**: the JSON and Python files carry the method, source colormap, CVD types, weights and SA parameters, seed, scores before/after, app version and the representative colors
- Tutorial: what the CVD simulation covers (dichromacy), the upload stays in the browser, seed, before/after, the new export, free use of the colormaps made here
- `LICENSE` (MIT for the code; colormaps made with the site are free to use)

### Changed
- JSON export is now `{ "metadata": {...}, "colors": [...] }` (it was a bare array of colors). CSV and PNG are unchanged
- Narrow screens: the page no longer scrolls sideways

## v1.3.4 — 2026-10-15

### Changed
- Tutorial: reworded "誤ったカラーマップ" (a colormap that does not convey differences in the data correctly), renamed "最適化エンジン" to "最適化のしくみ" / "How Optimization Works"
- Tutorial: the objective function (U / F / Q / S, with both formulas) now lives in "Two Methods"; the optimization section only describes the search and the parameters (w_f and the Consistency default 0.8 added)
- Tutorial: the How-to-use guide starts with a map of the Generator screen whose numbered circles match steps 1–6

## v1.3.3 — 2026-10-15

### Fixed
- Test tab: the research maps used by Consistency (ds9_a, ds9_b, Earth, Drywet, World, Seis) can now be chosen in the colormap selectors of both the gallery and the detail view; they are drawn from their original 256 colors

## v1.3.2 — 2026-10-15

### Changed
- Uniformity now behaves like Consistency before generation: while a preset or an uploaded colormap is shown unmodified, the score is the **original 256-color colormap's own** (the research evaluator's "existing colormap" value), with the heading "E · Uniformity (original colormap)". After a color is edited or a colormap is generated the 15-color colormap is scored, as before. Custom has no original, so it always scores the 15-color colormap

## v1.3.1 — 2026-10-15

### Fixed
- Consistency: before anything is edited or generated, the score now shows the **original colormap's own** values (the "existing colormap" value of the research evaluator), so F̂ is exactly 0 and the heading reads "E · Consistency (original colormap)". Previously it scored the 15-color reconstruction of the original, which differs from the original (F̂ ≈ 1 for seis / ds9_a, ≈ 4 for Earth) — not a quantization effect. After a color is edited or a colormap is generated, the colormap being scored is the 15-color one, as before

## v1.3 — 2026-10-15

### Added
- **Consistency method.** A "Method" toggle at the top of the Generator selects between *Uniformity* (the existing method, which equalizes neighboring color differences) and *Consistency*, which keeps an existing colormap's own pattern of color differences (for example a deliberately larger step between sea and land) while making it hold up for CVD. The two measure different things, so both are available. Ported from the research code (`test_weight_consist.c`):
  - objective E = w_F·F + w_Q·Q + w_S·S, with F built from how consistently each CVD type sees the neighboring color differences, plus the drift from the original colormap's differences; initial weights 0.1 / 0.8
  - the 15 representative colors are taken at equal steps of color difference along the original 256-color colormap (so they are not evenly spaced) and the colormap is rebuilt from their positions — in the preview, the export and the Test page
  - it starts from an existing colormap, so there is no Custom in this method; at least one CVD type must be selected
  - the generated colormap is evaluated on the 256 colors at every 8th point plus the last (as for Uniformity), with F compared against the original colormap's color differences at the same points; shown as F′ = 100·F, FP′/FD′/FT′ = 100·σ, Q′, S′ and the mean ΔE shift F̂
- Reference colormaps for Consistency: ds9_a, ds9_b, Earth, Drywet, World and Seis (research maps) in addition to the standard presets; an uploaded colormap works in both methods
- The Tutorial (Japanese and English) has a new section comparing the two methods and explaining F, and the usage guide mentions the method choice
- The active method is shown by the toggle, a colored top edge on the control panel, the score heading and the Optimize button label; each method remembers its own weights

## v1.2 — 2026-10-02

### Added
- Upload an existing colormap and improve it: choose "Upload colormap (image / CSV)…" in the preset list and load a horizontal colormap image (PNG, JPEG, BMP, …), a PPM, or a CSV of RGB (0–255 or 0–1) or L\*a\*b\* values. 15 colors are extracted from it with the same strict extraction as the presets and placed in the strip, ready for Optimize
- CSV column headers (R,G,B or L\*,a\*,b\*) are honored; without a header, negative values mean L\*a\*b\* and everything else is read as RGB

### Changed
- The score breakdown is shown as U′ = 100·U and Q′, S′ = 1000·Q, 1000·S with one decimal place, so the values are easier to read and compare. The total E is unchanged

## v1.1 — 2026-10-02

### Changed
- The color strip now has 15 slots instead of 16. An odd count puts slot 7 exactly at the center color of a diverging colormap. The two required endpoints are now slots 0 and 14, and the strip fills the full width like the preview bar below it
- Presets are re-extracted from the reference 256-color maps with strict extraction (positions i·(w−1)/(n−1), linear interpolation), the same as the research code
- The score shown for the generated colormap, before and after generation, is now evaluated on the 256-color colormap sub-sampled at indices 0, 8, …, 248 plus the last point 255 (33 points) instead of on the representative colors. The formula, CVD types and weights are unchanged; the optimization objective itself is unchanged

### Removed
- The Leaf_NASA preset

## v1.0 — 2026-09-13

Initial public release.

### Features
- Interactive colormap generator with 16-slot color strip, editable in CIE L\*a\*b\* / RGB
- Simulated annealing optimizer that automatically fills in unspecified slots while keeping manually chosen colors close to their original position
- Color Vision Deficiency (CVD) simulation and optimization for Protan (P), Deutan (D), and Tritan (T) types
- Preset colormaps (Viridis, Plasma, Turbo, Jet, RdYlGn, Spectral, RdGn, Leaf_NASA) plus a Custom mode
- Test page with a gallery of procedural patterns, sample datasets, and real images to preview a colormap under normal and CVD-simulated vision
- Bilingual (Japanese / English) in-app tutorial covering colormap theory, CVD, the optimization objective, and a step-by-step usage guide
- Export to JSON, CSV, and PNG

### Fixes and refinements folded into this release
- Fixed the Test tab gallery being empty due to a circular module dependency
- Fixed the optimizer stalling from a parameter name mismatch
- Converted all-caps UI labels to sentence case; renamed "Control Points" to "Candidates of specified colors"
- Renamed the Q score term from "Quality" to "CVD contrast" to match what it actually measures
- Replaced the plain-text objective function with a typeset formula (E = w_u U + w_q Q + w_s S)
- Custom preset now resets to just the two endpoint colors (red/blue) instead of leaving stale colors behind
- Removed the Lenna test image (copyright) and added public-domain sample images instead
- Removed the unsupported claim that NASA/Nature/Science discourage the Jet colormap
- Removed Analytic Mode from both the Test page and the tutorial
- Fixed the color picker panel not closing after clicking "Apply"
- Rewrote the tutorial's "How to Use" guide in plainer language, explaining what actually happens at each step
- Raised the minimum font size app-wide for readability
- Fixed a canvas sizing bug that made the colormap preview bar a different height from the CVD simulation preview bars
- Fixed misaligned title/badge/image edges in the tutorial's Jet vs Viridis comparison
