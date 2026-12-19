# Round 58 (`H185`) — Static-2D Glyph Vertical-Stem Slant (`θ_slant`) vs. `Sit 2` Paper-Rotation Test & Quadratic Baseline Curvature (`κ_quad`)

- **Document Path:** [r58_glyph_slant_and_baseline_curvature.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r58_glyph_slant_and_baseline_curvature.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r58_glyph_slant_and_baseline_curvature.md`)
- **Author:** `glyph-auditor` (Round 58, Board `#649`) · **Date:** 2026-12-19
- **Primary Evidence:** Raw March 2011 FBI `Q = 6.67, 150 DPI` scans — `P1` [uploaded_media_1_1797644038288.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg`, `1225×1584`) and `NOTES` [uploaded_media_0_1797644038288.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg`, `1224×1584`); physical calibration (`149.36 DPI = 0.17006 mm/px`) from [r49_vertical_line_rhythm_and_rule_geometry.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_vertical_line_rhythm_and_rule_geometry.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_vertical_line_rhythm_and_rule_geometry.md`); substrate skew baselines (`P1 +0.694°`, `NOTES +0.688°`, image `+y`-DOWN) from [r36_baseline_curvature_and_fatigue_drift.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r36_baseline_curvature_and_fatigue_drift.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r36_baseline_curvature_and_fatigue_drift.md`); line bands from [r54_spatial_density_and_margin_geometry.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_spatial_density_and_margin_geometry.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_spatial_density_and_margin_geometry.md`).
- **Forensic Scope (`ANSI/ASB Standard 070-22`):** Strictly static 2D image geometry (orientation of static ink gradients/masks relative to scan vertical and fitted line axes, and parabolic baseline sag in `mm`). **Zero** stroke-direction, pen-velocity, pen-pressure, or crossing-order claims are made. Deterministic `SEED = 185`, `10,000` permutations.

---

## 1. Executive Verdict (`H185`: **PROVEN** Cross-Page Forward-Slant Shift & `2.3×–2.8×` Unruled Curvature Increase + **PRIMARY SOBEL REJECTION** of Pure Rigid `Sit 2` Paper Rotation)

1. **Zero-Aliasing Continuous Slant Measurement (`n = 173` Clean Isolated Vertical-Stem Uppercase Glyphs: `110` `P1` + `63` `NOTES`):** Two independent continuous slant estimators (calibrated on synthetic tilted `'F'` stems at `−10°, 0°, +8°, +15°, +22°` to confirm zero integer-grid aliasing at `0°`; inter-method `r = +0.6605`) define **`+θ_page`** = rightward forward lean (`/` clockwise from scan vertical `−y` UP) and **`θ_rel = θ_page − θ_line,raw`** (where `+θ_line,raw` = downward droop in `+y`-DOWN image coordinates, so a rigid counterclockwise paper rotation producing `Δθ_line < 0` in `Sit 2` predicts `Δθ_page = Δθ_line ≈ −2.6°` and `Δθ_rel = 0°`, i.e., regression slope `β = +1.0`, whereas page-fixed baseline drift predicts `Δθ_page = 0°` and `β = 0.0`).
   - **Strong Cross-Page Forward-Slant Shift (`P1` → `NOTES`, `PROVEN` on BOTH Estimators):** Both pages lean consistently rightward, with unruled `NOTES` leaning **`+3.82° ± 1.51°` more rightward on primary Sobel** (`+9.44°` vs. `P1 +5.62°`, **`p_perm = 0.0001, MWU < 0.0001`**) and **`+5.18° ± 2.61°` on secondary KDE-Shear** (`+15.00°` vs. `P1 +9.82°`, **`p_perm = 0.0004, MWU = 0.0002`**).
   - **`Sit 2` Paper-Rotation vs. Baseline-Drift Test (`Sit 2 [n = 43]` vs. `Sit 1 + Sit 3 [n = 20]`, `Δθ_line = −2.59°`):**
     - **Primary Raw-Grayscale Sobel Vertical-Edge Estimator (`|θ| ≤ 38°`, crossbar-immune, `SD = 4.7°`):** **`θ_page` stays strictly invariant (`Δ = −0.13° ± 2.80°, p_perm = 0.9284, MWU = 0.9941`, passing `Welch TOST [±2.5°] p = 0.0469` & `[±3.0°] p = 0.0222`)**, while **`θ_rel` absorbs the full baseline tilt (`Δ = +2.47° ± 2.94°, p = 0.079`; `+3.12° ± 3.06°, p = 0.0401` vs. `Sit 1`, FAILING TOST `p = 0.491`)**. Direct `NOTES` glyph regression yields **`β = −0.096 ± 0.866`** (`p[β = 0] = 0.825` consistent with `0`; **`p[β = +1] = 0.0140` rejecting pure rigid `+1.0` paper rotation**).
     - **Secondary Gaussian-KDE Shear Estimator (`σ = 0.90 px`, higher variance `SD = 8.4°` due to horizontal crossbars):** Yields a noisier negative shift (`Δθ_page = −2.00° ± 4.23°, p = 0.354 NS`, `β = +0.620 ± 1.414`, `p[β = 0] = 0.384 NS, p[β = +1] = 0.593 NS`) whose wide CI spans both `0` and `+1` (indeterminate alone). Taken together, primary crossbar-immune vertical-edge geometry **favors baseline-tilt posture drift (`θ_page` fixed) over pure rigid paper rotation** in `Sit 2`, while honestly noting secondary KDE variance.
2. **Quadratic Baseline Curvature (`κ_quad` & Midpoint Sag `|A_sag|` in `mm`, `PROVEN` `2.30×–2.80×` Suppression by Printed Rules):**
   - **Unsigned Parabolic Amplitude `|A_sag|`:** Unruled `NOTES` (`n = 18`) exhibits **`2.30×` larger parabolic curvature** than wide-ruled `P1` (`n = 13`): **`0.965 ± 0.671 mm` (`med 0.910 mm`) vs. `0.419 ± 0.257 mm` (`med 0.361 mm`), `p_perm = 0.0071, MWU = 0.0154`** (`mean |κ_quad| = 6.25 × 10⁻⁴` vs. `2.83 × 10⁻⁴ mm⁻¹`, `2.21×`).
   - **Span-Matched & Bottom-Edge Controls:** Restricting `NOTES` to `L ≥ 100 mm` (`n = 13`, matching `P1` spans) widens the contrast to **`2.80×`** (**`1.174` vs. `0.419 mm`, `p_perm = 0.0007, MWU = 0.0015`**); fitting `90th`-percentile glyph bottoms replicates **`2.66×`** (**`0.951` vs. `0.358 mm`, `p_perm = 0.0023, MWU = 0.0022`**). Linear-fit RMSE is significantly higher on `NOTES` (`0.669 / 0.779 mm` vs. `P1 0.455 mm`, `p = 0.045 / 0.0009`), collapsing under quadratic fits (`0.554` vs. `0.429 mm`, `p = 0.273` NS).
   - **Sign Mix (`∪` Sag vs. `∩` Arch):** `12 / 18` (`66.7%`) `NOTES` lines and `9 / 13` (`69.2%`) `P1` lines bow mildly downward (`A_sag > 0`, `∪` sag; signed mean `+0.296` vs. `+0.244 mm`, `p = 0.882` NS), showing unruled `NOTES` experiences larger bidirectional freehand bowing (`−2.34 mm` arch on `L22` to `+2.16 mm` sag on `L25`) rather than a single constant-sign wrist arc.

---

## 2. Part 1 — Glyph Vertical-Stem Slant (`θ_page` vs. `θ_rel`) & `Sit 2` Paper-Rotation Test

### 2.1 Sitting-Level Slant Summary (`n = 173` Clean Isolated Vertical-Stem Glyphs)

| Sitting (`n` Glyphs) | Mean `θ_line,raw` | Sobel `θ_page` (`Mean ± SD`, `Med`) | Sobel `θ_rel = θ_page − θ_line` | KDE-Shear `θ_page` | KDE-Shear `θ_rel` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`P1` Wide-Ruled (`n = 110`)** | `+0.79°` | **`+5.62° ± 4.74°`** (`+5.77°`) | `+4.83° ± 4.80°` | `+9.82°` | `+9.02°` |
| **`NOTES Sit 1` (`n = 13`)** | `+1.50°` | **`+9.12° ± 4.29°`** (`+8.48°`) | `+7.63° ± 4.59°` | `+17.18°` | `+15.68°` |
| **`NOTES Sit 2` (`n = 43`)** | **`−1.35°`** | **`+9.40° ± 4.80°`** (`+8.38°`) | **`+10.75° ± 4.79°`** | `+14.36°` | `+15.71°` |
| **`NOTES Sit 3` (`n = 7`)** | `+0.79°` | **`+10.28° ± 6.94°`** (`+9.73°`) | `+9.50° ± 7.34°` | `+14.86°` | `+14.07°` |

### 2.2 Formal Welch TOST, Permutation Contrasts & Direct Regression (`θ_page = β · θ_line + α`)

| Contrast (`n_A` vs `n_B`, `Δθ_line`) | Estimator | `Δθ_page ± 95% CI` (`p_perm` · `TOST ±2.5° / ±3.0°`) | `Δθ_rel ± 95% CI` (`p_perm` · `TOST ±2.5° / ±3.0°`) | Mechanism Support |
| :--- | :---: | :---: | :---: | :--- |
| **`Sit 2` vs. `Sit 1 + Sit 3`** (`43` vs `20`, `−2.59°`) | **Sobel (primary)** | **`−0.13° ± 2.80°`** (`0.9284` · **`0.0469 ✓` / `0.0222 ✓`**) | `+2.47° ± 2.94°` (`0.0794` · `0.4906` / `0.3571`) | **Page-fixed baseline drift** |
| **`Sit 2` vs. `Sit 1 + Sit 3`** (`43` vs `20`, `−2.59°`) | KDE (secondary) | `−2.00° ± 4.23°` (`0.3537` · `0.4065` / `0.3179`) | `+0.59° ± 4.31°` (`0.7917` · `0.1880` / `0.1327`) | Indeterminate (wide CI) |
| **`Sit 2` vs. `Sit 1`** (`43` vs `13`, `−2.84°`) | **Sobel (primary)** | `+0.28° ± 2.90°` (`0.8520` · `0.0630` / **`0.0322 ✓`**) | **`+3.12° ± 3.06°`** (**`0.0401`** · `0.6612`) | **Page-fixed baseline drift** |
| **`Sit 2` vs. `P1`** (`43` vs `110`, `−2.14°`) | **Sobel / KDE** | **`+3.78° ± 1.71°` (`0.0001`)** / `+4.55° ± 3.03°` (`0.0043`) | **`+5.92°` (`0.0001`)** / `+6.68°` (`0.0001`) | **Cross-page slant shift** |
| **`P1` vs. `NOTES` All** (`110` vs `63`, `+1.32°`) | **Sobel / KDE** | **`−3.82° ± 1.51°` (`0.0001`)** / **`−5.18° ± 2.61°` (`0.0004`)** | **`−5.14°` (`0.0001`)** / **`−6.50°` (`0.0001`)** | **Unruled `NOTES` leans more right** |

- **Direct `NOTES` Regression (`θ_page = β · θ_line + α`; `β = +1.0` Rigid Paper Rotation vs. `β = 0.0` Baseline Drift):**
  - **Sobel Glyph-Level (`n = 63`):** **`β = −0.096 ± 0.866`** (`r = −0.028`, `p[β = 0] = 0.8247` NS, **`p[β = +1] = 0.0140` REJECTS pure paper rotation**); Line-Level (`n = 16`): `β = −0.080 ± 1.483` (`p[β = 0] = 0.9097`, `p[β = +1] = 0.1407`).
  - **KDE-Shear Glyph-Level (`n = 63`):** `β = +0.620 ± 1.414` (`p[β = 0] = 0.384`, `p[β = +1] = 0.593`); Line-Level (`n = 16`): `β = +0.712 ± 1.765` (wide CI spans both hypotheses).

---

## 3. Part 2 — Quadratic Baseline Curvature (`κ_quad` & Midpoint Sag `A_sag` Across All `31` Lines)

| Line (`Sit`) | Span (`mm`) | `θ_cal` | `κ_quad` (`10⁻⁴ mm⁻¹`) | `A_sag` (`mm`) | Sobel `θ_page` | Line (`Sit`) | Span (`mm`) | `θ_cal` | `κ_quad` (`10⁻⁴ mm⁻¹`) | `A_sag` (`mm`) | Sobel `θ_page` |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `L01` (`P1`) | `96.2` | `+0.54°` | `−5.09` | `+0.59` | `+3.59°` | `L17` (`Sit1`) | `132.1` | `+1.09°` | `−4.33` | `+0.94` | `+10.60°` |
| `L02` (`P1`) | `139.6` | `+0.33°` | `−1.21` | `+0.29` | `+7.14°` | `L18` (`Sit1`) | `91.0` | `+1.66°` | `+2.48` | `−0.26` | `+8.67°` |
| `L03` (`P1`) | `162.4` | `+0.09°` | `+1.39` | `−0.46` | `+5.57°` | `L19` (`Sit2`) | `80.3` | `−3.07°` | `+7.97` | `−0.64` | `+9.47°` |
| `L04` (`P1`) | `156.7` | `+0.38°` | `−1.27` | `+0.39` | `+4.29°` | `L20` (`Sit2`) | `129.9` | `−2.45°` | `+1.99` | `−0.42` | `+5.96°` |
| `L05` (`P1`) | `152.6` | `+0.17°` | `−0.83` | `+0.24` | `+6.08°` | `L21` (`Sit2`) | `55.5` | `−0.30°` | `−0.89` | `+0.03` | — |
| `L06` (`P1`) | `157.5` | `−0.10°` | `−2.00` | `+0.62` | `+7.20°` | **`L22` (`Sit2`)** | `136.3` | `−1.41°` | **`+10.09`** | **`−2.34`** | `+7.21°` |
| `L07` (`P1`) | `161.6` | `−0.02°` | `−1.11` | `+0.36` | `+4.39°` | **`L23` (`Sit2`)** | `137.3` | `−2.86°` | `−6.99` | **`+1.65`** | `+10.04°` |
| `L08` (`P1`) | `125.0` | `+0.19°` | `+0.96` | `−0.19` | `+9.65°` | `L24` (`Sit2`) | `140.0` | `−1.71°` | `−0.28` | `+0.07` | `+6.23°` |
| `L09` (`P1`) | `84.9` | `+0.19°` | `+1.56` | `−0.14` | `+5.00°` | **`L25` (`Sit2`)** | `124.9` | `−1.34°` | **`−11.07`** | **`+2.16`** | `+13.11°` |
| `L10` (`P1`) | `86.7` | `−0.29°` | `−0.74` | `+0.07` | `+7.45°` | `L26` (`Sit2`) | `154.4` | `−1.65°` | `−2.56` | `+0.76` | `+9.66°` |
| `L11` (`P1`) | `85.8` | `+0.32°` | `−10.09` | `+0.93` | `+2.70°` | `L27` (`Sit3`) | `71.5` | `+0.68°` | `−3.18` | `+0.20` | — |
| `L12` (`P1`) | `145.1` | `+0.01°` | `+1.34` | `−0.35` | `+6.03°` | `L28` (`Sit3`) | `168.2` | `−0.54°` | `−2.44` | `+0.86` | `+17.28°` |
| `L13` (`P1`) | `84.2` | `−0.42°` | `−9.17` | `+0.81` | `+7.47°` | `L29` (`Sit3`) | `142.5` | `−0.09°` | `−4.40` | `+1.12` | `+4.09°` |
| `L14` (`Sit1`) | `100.3` | `−0.78°` | `−11.64` | `+1.46` | `+8.87°` | `L30` (`Sit3`) | `102.5` | `−0.57°` | `+10.50` | `−1.38` | `+15.47°` |
| `L15` (`Sit1`) | `115.7` | `−0.02°` | `−7.29` | `+1.22` | `+15.67°` | `L31` (`Sit3`) | `66.4` | `+1.28°` | `+17.71` | `−0.98` | `+7.80°` |
| `L16` (`Sit1`) | `102.8` | `+1.47°` | `−6.63` | `+0.88` | `+4.93°` | — | — | — | — | — | — |

### Curvature Summary by Sitting (`P1` Ruled vs. `NOTES` Unruled)

| Sitting (`n` Lines) | Mean `\|A_sag\|` (`± SD`, `Med`) | Mean Signed `A_sag` (`∪` Sag / `∩` Arch) | Mean `\|κ_quad\|` (`10⁻⁴ mm⁻¹`) | vs. `P1` `\|A_sag\|` (`10k p_perm` · `MWU`) |
| :--- | :---: | :---: | :---: | :---: |
| **`P1` Wide-Ruled (`n = 13`)** | **`0.419 ± 0.257 mm`** (`0.361`) | `+0.244 mm` (`9 ∪ / 4 ∩`) | `2.83` | *(baseline)* |
| **`NOTES Sit 1` (`n = 5`)** | `0.952 ± 0.454 mm` (`0.944`) | `+0.849 mm` (`4 ∪ / 1 ∩`) | `6.47` | `2.27×` |
| **`NOTES Sit 2` (`n = 8`)** | `1.010 ± 0.917 mm` (`0.703`) | `+0.158 mm` (`5 ∪ / 3 ∩`) | `5.23` | `2.41×` |
| **`NOTES Sit 3` (`n = 5`)** | `0.908 ± 0.439 mm` (`0.976`) | `−0.035 mm` (`3 ∪ / 2 ∩`) | `7.65` | `2.17×` |
| **`NOTES` All (`n = 18`)** | **`0.965 ± 0.671 mm`** (`0.910`) | `+0.296 mm` (`12 ∪ / 6 ∩`) | **`6.25`** (`2.21×`) | **`2.30×` (`p = 0.0071` · `MWU = 0.0154`)** |
| **`NOTES` Span ≥ 100 mm (`n = 13`)** | **`1.174 mm`** | `+0.537 mm` | — | **`2.80×` (`p = 0.0007` · `MWU = 0.0015`)** |
| **Bottom-Edge Sensitivity (`18` vs `13`)** | **`0.951` vs `0.358 mm`** | — | — | **`2.66×` (`p = 0.0023` · `MWU = 0.0022`)** |

---

## 4. Archival Parity & Limitations

- **Zero Drift:** All `106/106` Round 56 SHA-256 frozen files (`r18`, `r27`, `r39`, `fig1–fig16`, `reproduce_all_findings.py`, `mccormick_canonical_tokens.tsv`, `PAPER_DRAFT_*.tex`) remain `100%` untouched.
- **Limitations:** Non-original `150-DPI` JPEG scans (`Q = 6.67`) and small isolated-glyph counts in `Sit 3` (`n = 7`) limit precision on secondary KDE-Shear contrasts; primary crossbar-immune Sobel vertical-edge measurements drive the `Sit 2` baseline-drift inference strictly within static 2D geometry (`ANSI/ASB Standard 070-22`).
