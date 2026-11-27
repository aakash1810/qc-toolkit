# qc-toolkit
# QC Toolkit

A single-file, phone-friendly quality toolkit with three tabs. One HTML file, no build step, no dependencies except an optional Google Font (falls back to system fonts offline).

- **Live site:** https://aakash1810.github.io/qc-toolkit/
- **Repo:** https://github.com/aakash1810/qc-toolkit (public, GitHub Pages from `main` / root)
- **File:** `index.html` (the whole app)
- **Owner:** aakash1810 (QA role)
- **Original build:** Claude, 2026-11-27
- **Sibling project:** Thread Calculator, separate repo https://github.com/aakash1810/thread-calculator (live at https://aakash1810.github.io/thread-calculator/)

## How to update it

1. Paste this README into a Claude chat, attach the current `index.html` (download it from the repo), and describe the change.
2. Claude sends back an updated file. Keep the name `index.html` (rename it if it comes back as `qc-toolkit.html`).
3. In the GitHub repo: **Add file → Upload files**, upload it, commit to `main`. Pages redeploys in about a minute.

Claude cannot push to this repo directly, so uploads are manual.

## Global

- Decimals selector (2 to 5, default 4) in the header affects all three tabs.
- Light and dark theme follow the phone setting.
- Every tab opens with example data so it shows a result straight away. Overwrite it with real readings.

## Tab 1: SPC / Cpk

- Paste or type measurements (spaces, commas or new lines). Enter LSL and/or USL (one-sided specs work).
- Subgroup size 1 (individual readings, I-MR chart) or 2 to 10 (X-bar and R chart). Incomplete trailing subgroup is dropped with a note.
- Outputs: Cp, Cpu, Cpl, Cpk (within sigma), Pp, Ppk (overall sigma), mean, min/max, sigma, readings out of spec, expected PPM, verdict (Cpk 1.67+ excellent, 1.33+ capable, 1.0+ marginal, under 1.0 not capable).
- Charts: histogram with normal curve and spec limits; control chart (individuals or X-bar) and range chart.
- Control signals: point beyond control limit (red), 8 in a row on one side of the centre line, 6 in a row trending (amber).
- Warnings: fewer than 25 readings, skewed data (|skewness| > 1).
- Formulas: within sigma = MR-bar / 1.128 (individuals) or R-bar / d2 (subgroups); I chart limits = mean +/- 2.66 MR-bar; X-bar limits use A2; range limits use D3 and D4; PPM from normal distribution.

## Tab 2: GD&T

All 14 characteristics, chosen from a dropdown grouped by category:

- **Form:** flatness, straightness, circularity (roundness), cylindricity.
- **Orientation:** perpendicularity, parallelism, angularity.
- **Location:** position, concentricity, symmetry.
- **Runout:** circular runout, total runout.
- **Profile:** profile of a line, profile of a surface.

Each shows a short description of the zone shape, datum use and which modifiers are allowed. Each gives PASS or FAIL, margin, % of tolerance used, and a "Copy summary" button for NCRs. An optional datum reference text field goes into the summary.

How each works:

- **Flatness, cylindricity, circularity, surface straightness/perpendicularity/parallelism/angularity:** enter the zone value directly, or a min and max indicator reading, or a list of readings (spread = highest minus lowest). Circularity also has a two-point diameter option (largest minus smallest, divided by 2), with a warning about lobing.
- **Axis versions of straightness, perpendicularity, parallelism, angularity:** diameter zone. Enter the zone diameter or X/Y axis offsets (zone = 2 x radial offset). Supports RFS, MMC and LMC with bonus tolerance.
- **Position:** hole/pin (diameter zone) from deviations or from actual and basic coordinates, or slot/tab (width zone) from the centre-plane offset. Position = 2 x radial distance (or 2 x offset). Supports RFS, MMC and LMC bonus.
- **Concentricity:** list of X Y median-point offsets from the datum axis, one per cross-section. Value = 2 x largest radial offset. No modifiers.
- **Symmetry:** list of signed offsets from the datum plane. Value = 2 x largest offset. No modifiers.
- **Circular and total runout:** list of FIM readings, or min/max pairs per line. Worst reading must be within tolerance.
- **Profile of a line / surface:** list of signed deviations (plus = outside the material). Zone modes: equal bilateral, unilateral outside, unilateral inside. Also shows the smallest equal bilateral tolerance that would pass.
- **Size and modifier block** (position and axis tolerances): internal or external feature, smallest and largest size limits, actual size, modifier. Shows MMC and LMC size, bonus, allowed total, virtual condition, resultant condition, a bonus tolerance table from MMC to LMC, and fails the part if its size is out of limits.
  - Bonus: MMC = departure from MMC size; LMC = departure from LMC size.
  - Virtual condition: MMC or RFS = MMC size +/- tolerance (external plus, internal minus); LMC = LMC size -/+ tolerance.
  - Resultant condition: MMC modifier = LMC size -/+ (tolerance + size range); LMC modifier = MMC size +/- (tolerance + size range); RFS = LMC size -/+ tolerance.

## Tab 3: Gauge R&R

- Crossed study, ANOVA method (AIAG style). Choose parts (2 to 20), operators (2 to 5), trials (2 to 5). Optional tolerance (USL - LSL) adds %tolerance.
- Enter readings in the grid, or paste from a spreadsheet (one row per part, columns = operator 1 trials, then operator 2 trials, and so on).
- Outputs: %GRR of study variation with verdict (under 10% acceptable, 10 to 30% marginal, over 30% not acceptable), number of distinct categories (want 5+), table of std dev / %study variation / %contribution / %tolerance for repeatability, reproducibility, part-to-part and total, bar chart, and full ANOVA table with p-values.
- The part x operator interaction is kept if its p-value is below 0.25, otherwise pooled into repeatability.
- Study variation uses 6 sigma.

## Checks done

- F-distribution p-values checked against known critical values (F(2,2)=19, F(1,10)=4.965, F(5,20)=2.711 all give 0.05).
- Normal CDF checked (Phi(1.96) = 0.975).
- Cpk and PPM checked on the example data by hand.
- GD&T bonus, virtual and resultant conditions checked on hole and pin examples.

## Known limits and ideas for later

- SPC assumes roughly normal data. No non-normal capability (Cpk from percentiles).
- X-bar and R constants cover subgroup sizes 2 to 10 only.
- Gauge R&R is crossed only (not nested or attribute/kappa studies). No X-bar/R by operator charts.
- GD&T: no datum shift (modifier on datum features), no composite or multi-segment frames, no projected tolerance zone, no statistical tolerance. Concentricity and symmetry follow ASME Y14.5 (median points).
- Ideas: sampling plan lookup (AQL, ANSI/ASQ Z1.4), NCR and first-article form, hardness and surface finish converters, torque and bolt preload, save/export results.

## Prompt to give Claude when asking for changes

> I have a single-file QC toolkit (`index.html`, repo aakash1810/qc-toolkit, hosted on GitHub Pages at aakash1810.github.io/qc-toolkit). The README above describes what it does. I will attach the current file. Please make this change: ...
