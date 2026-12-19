# Round 36 (`H139`) — Static 2D Baseline Curvature, Sitting-Specific Tilt, and Within-Line / Within-Sitting Fatigue Drift

**Agent:** `glyph-auditor` · **Date:** 2026-12-19 · **Target Hypothesis:** `H139` (Static 2D baseline linear tilt, quadratic arch/sag curvature, sitting-specific baseline angle, and within-line / top-to-bottom fatigue & compression drift across all `31` lines of `P1` and `NOTES` on the March 29, 2011 raw FBI `Q = 6.67` master scans).  
**Forensic Standard:** Strictly **static 2D ink morphology** (`ANSI/ASB Standard 070-22` photocopy limits — zero claims of dynamic pen velocity, pen pressure dynamics, stroke direction, or chronological writing speed).

**Primary Source Artifacts Inspected:**
- Raw `P1` Master (`1225×1584`, `Q = 6.67`, `150 DPI`): [fbi_2011_raw_p1_1225x1584.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg`)
- Raw `NOTES` Master (`1224×1584`, `Q = 6.67`, `150 DPI`): [fbi_2011_raw_notes_1224x1584.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg`)
- Canonical Token Inventory (`187` tokens across `L01–L31`): [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
- Prior Sitting Cross-Reference (`H109`/`H123`): [r32_p1_vs_notes_motor_proximity.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r32_p1_vs_notes_motor_proximity.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r32_p1_vs_notes_motor_proximity.md`)

---

## 1. Executive Summary (`H139` — SPLIT Verdict)

**Headline Verdict (`H139`):** **`PROVEN`** for massive unruled-vs.-ruled baseline dispersion (`7.87×` tilt `SD`, `2.49×` curvature `|Δy_mid|`, `1.88×` baseline `RMS`) and an abrupt, **`100%` zero-overlap sitting-specific baseline tilt reversal** on `NOTES` that independently re-discovers `H109`'s exact `3`-sitting boundaries (`L18|L19` `Δ = -2.56°`, `L26|L27` `Δ = +2.87°`, `10,000`-perm ANOVA `F = 31.84, p = 0.0001`) — **vs. `CLEAN NULL` (Falsified)** for global unidirectional right-end droop, within-line fatigue/compression shrinkage (`≥ 8` tokens `all p ≥ 0.096`), and top-to-bottom within-sitting fatigue drift (`0/28` height/aspect/ink trends reach `p < 0.05` across all `4` sittings).

1. **Matched Substrate / Scan Skew Calibration (`0.006°` Agreement Between Sheets):**
   - `P1` ink-masked pre-printed horizontal wide-ruled lines (`n = 11` lines across `y = 228..788`): median clockwise tilt **`+0.694°`** (`mean = +0.827°`, `SD = 0.632°`).
   - `NOTES` machine-printed `"N O T E S"` top header (`5` crisp letters across `x = 484..708`): centroid clockwise tilt **`+0.688°`** (bottom-baseline `+1.026°`).
   - Because both FBI scans share an identical `~+0.69°` substrate tilt (`|Δ| = 0.006°`), every cross-page and within-page finding is invariant across raw scan coordinates and substrate-calibrated coordinates.
2. **Unruled `NOTES` vs. Wide-Ruled `P1` — Substrate Guidance Dominates Baseline Straightness (`PROVEN`):**
   - Wide-ruled `P1` (`n = 13` lines) tracks its printed lines with near-zero relative tilt (**`+0.088° ± 0.202°`**, `10k`-perm vs. `0°` `p = 0.1373` NS), tiny curvature (`|Δy_mid| = 1.93 px`), and tight linear `RMS` (`1.54 px`).
   - Unruled `NOTES` (`n = 18` lines) exhibits **`7.87×` larger tilt dispersion** (`SD = 1.588°` vs. `0.202°`, **`10k`-perm `ΔSD p = 0.0001`**, `Levene p < 10⁻⁴`), **`8.15×` larger absolute tilt** (`|θ_rel| = 1.378°` vs. `0.169°`, **`perm p = 0.0001`**), **`2.49×` larger unsigned quadratic midpoint curvature** (`|Δy_mid| = 4.80 px` vs. `1.93 px`, **`perm p = 0.0058`**; glyph-level `2.97×`: `6.24` vs. `2.10 px`, **`perm p = 0.0006`**), and **`1.88×` larger linear baseline wobble** (`RMS = 2.90 px` vs. `1.54 px`, **`perm p = 0.0062`**).
   - Pooled across all `18` `NOTES` lines, there is **no uniform unidirectional droop or arch** (signed tilt `-0.631°` vs. `+0.088°`, `perm p = 0.1223` NS; signed `Δy_mid = +1.97 px` vs. `+1.04 px`, `perm p = 0.5723` NS) precisely because `NOTES` flips baseline polarity abruptly between sittings.
3. **Independent Baseline-Angle Re-Discovery of `H109`'s `3` `NOTES` Sittings (`PROVEN`, `F = 31.84, p = 0.0001`, `100%` Zero-Overlap):**
   - On the **exact same physical sheet of unruled paper (`NOTES`, zero scan-rotation confound)**:
     - **`NOTES Sit 1` (`L14–L18`, Mode A, `n = 5`):** Level to gentle downward droop (`θ_rel = +0.424° ± 0.872°`, raw `+1.112°`, `4/5 > 0`, `vs. 0° p = 0.3096` NS; indistinct from `P1`, `perm p = 0.1869`).
     - **`NOTES Sit 2` (`L19–L26`, Mode B, `n = 8`):** **Unanimous `8 / 8` steep upward right-end climb (`0 / 8` positive!)** — `θ_rel = -2.138° ± 0.622°` (raw `-1.450°`, range **`[-3.04° .. -0.98°]`**, **`10k`-perm `vs. 0° p = 0.0085`**; glyph-level `-2.276° ± 0.584°`, `p = 0.0072`).
     - **`NOTES Sit 3` (`L27–L31`, Mode A, `n = 5`):** **Abrupt return to downward droop** (`θ_rel = +0.727° ± 1.023°`, raw `+1.415°`, `5/5` positive raw, peaking at `+2.03° [+30.8 px]` on `L30` and `+1.62° [+13.8 px]` on `L31`; indistinguishable from `Sit 1`, `Δ = +0.304°`, `perm p = 0.6140`, `MW p = 1.0000`).
   - Exact within-sheet transitions: **`Sit 1 → Sit 2` `Δ = -2.562°` (`10k`-perm `p = 0.0006`, `MW p = 0.0016`, `0%` range overlap)** and **`Sit 2 → Sit 3` `Δ = +2.865°` (`10k`-perm `p = 0.0006`, `MW p = 0.0016`, `0%` range overlap)** — a direct static geometric footprint of re-angling the unruled sheet by `~2.6°–2.9°` between Mode-A (`Sit 1, Sit 3`) and Mode-B (`Sit 2`) writing sessions.
4. **Within-Line & Top-to-Bottom Within-Sitting Fatigue / Compression Drift (`CLEAN NULL` on Size, Aspect & Contrast):**
   - On the primary `#487` long lines (`≥ 8` TSV tokens, `n = 6`: `L01, L03, L04, L06, L12, L23`), First-Third vs. Last-Third paired tests are **`100%` NULL** on height `H` (`-6.2%`, `sign-perm p = 0.5017`; uppercase-only `-6.0%`, `p = 0.3689`), aspect `W/H` (`-2.1%`, `p = 0.8154`; uppercase `+0.6%`, `p = 0.9364`), ink fill (`+6.4%`, `p = 0.3864`), background-subtracted ink contrast `bg - G` (`+1.8%`, `p = 0.1286`), and raw darkness `255 - G` (`-0.5%`, `p = 0.5377`).
   - Across extended full-width cohorts (`≥ 7` tokens `n = 13` and span `≥ 550 px` `n = 23`), height `H`, aspect `W/H`, ink contrast `bg - G`, and raw darkness remain **`100%` NULL (`all p ≥ 0.095`)**; only thresholded glyph area/fill shows a mild right-end **increase** (`+28.5%` uppercase area on `n = 23`, `p = 0.0023`), opposite to fatigue shrinkage and localized on unruled `NOTES` (`p = 0.0082`, vs. ruled `P1 p = 0.1491` NS) where the right-margin photocopy toner halo slightly thickens segmented ink boundaries without altering contrast (`bg - G p = 0.381` NS).
   - Top-to-bottom within every sitting (`P1`, `Sit 1`, `Sit 2`, `Sit 3`), **`0 / 28`** height, aspect, fill, contrast, or darkness Spearman trends reach `p < 0.05` (`all 10k`-perm `p ≥ 0.080`), confirming complete within-sitting stationarity (`H60`/`H122`/`H123`).

---

## 2. Methodology, Smudge Hygiene & Sign Conventions

1. **Smudge-Free `31`-Line Extraction & Visual Audit:** All `771` aligned glyphs across `186` matched tokens (`31 / 31` lines) were segmented directly from `bg - img ≥ 44` (`bg = grey_closing(img, 17×17)`), aligned to [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) via DP, and **visually verified line-by-line** on a full-page `31`-line overlay before finalizing. Visual QA caught and excluded right-margin photocopier toner smudge specks beyond the true text ends of `NOTES L19` (`x > 775`), `L22` (`x > 822` and `y > 652` sub-baseline smudge), and `L20/L21`, and cleanly isolated `L30` (`1/2 mUNDDLSE`) directly above the curved bottom enclosure border (`y ≤ 1039`) and `L31` (`D-W-M-Y MPL XDRLX`) inside the lower-left box (`x = 260..695, y = 1026..1068`).
2. **Exact Mathematical Definitions (Image Coordinates: `+x` Right, `+y` Down):**
   - **Linear Baseline Tilt `θ_raw` (`deg`):** `arctan(m)` from OLS fit `y(x) = m·x + b` to per-token vertical centroids `(x_c, y_c)` (with full robustness replication on per-glyph centroids). **`+θ` = downward right-end droop; `-θ` = upward right-end climb.**
   - **Substrate-Calibrated Relative Tilt `θ_rel` (`deg`):** `θ_raw - θ_substrate`, where `θ_substrate(P1) = +0.694°` (`11` wide-ruled lines) and `θ_substrate(NOTES) = +0.688°` (printed `"N O T E S"` header).
   - **Endpoint Vertical Drift `Δy_end` (`px`):** `m · (x_max - x_min)` (total vertical rise/drop across the line's horizontal span).
   - **Quadratic Midpoint Deflection `Δy_mid` (`px`):** From quadratic fit `y(u) = c₂·u² + c₁·u + c₀` on normalized horizontal coordinate `u ∈ [-1, +1]`, the midpoint deflection relative to the endpoint chord is `Δy_mid = y_quad(0) - 0.5·[y_quad(-1) + y_quad(+1)] = -c₂`. **`+Δy_mid` = downward U-bowl sag in the middle; `-Δy_mid` = upward rainbow arch in the middle.**
   - **Linear Residual `RMS` (`px`):** Root-mean-square vertical deviation around the linear baseline fit.
   - **Controls Against Confounders:** Within-line and top-to-bottom fatigue tests were run on **(a) ALL aligned glyphs AND (b) UPPERCASE-ONLY glyphs** (excluding shorter lowercase cursive `m/n` to eliminate letter-mix bias), and measured **BOTH background-subtracted local ink contrast (`bg - mean_gray`) AND raw darkness (`255 - mean_gray`)** to separate genuine ink contrast from photocopy illumination shading. All permutation tests use **`10,000` iterations** (fixed seed `20261219`).

---

## 3. Complete `31`-Line Static 2D Baseline Table (`P1` & `NOTES`)

| Line | Sitting | Matched Tokens | Aligned Glyphs | Token Span (`px`) | Raw Token Tilt `θ_raw` | Rel Token Tilt `θ_rel` | Endpoint Drift `Δy_end` | Quad Mid-Sag `Δy_mid` | Linear `RMS` (`px`) | Rel Glyph Tilt | Glyph `Δy_mid` | Med `H` (`px`) | Med `W/H` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `L01` | `P1` | `8/8` | `22` | `711` | `+0.86°` | `+0.16°` | `+10.6 px` | `+4.8 px` | `3.59` | `+0.15°` | `+0.3 px` | `16.5` | `1.062` |
| `L02` | `P1` | `6/6` | `31` | `745` | `+1.01°` | `+0.31°` | `+13.1 px` | `+0.4 px` | `1.05` | `+0.31°` | `+0.3 px` | `20.0` | `1.000` |
| `L03` | `P1` | `9/9` | `36` | `864` | `+0.73°` | `+0.04°` | `+11.0 px` | `-2.0 px` | `1.29` | `-0.00°` | `-1.8 px` | `18.0` | `1.052` |
| `L04` | `P1` | `8/8` | `35` | `880` | `+1.02°` | `+0.33°` | `+15.7 px` | `+1.1 px` | `1.13` | `+0.32°` | `+1.7 px` | `19.0` | `0.938` |
| `L05` | `P1` | `7/7` | `33` | `859` | `+0.90°` | `+0.21°` | `+13.5 px` | `+1.1 px` | `0.91` | `+0.18°` | `+2.1 px` | `18.0` | `1.176` |
| `L06` | `P1` | `11/11` | `35` | `877` | `+0.64°` | `-0.06°` | `+9.7 px` | `+2.8 px` | `1.53` | `-0.09°` | `+3.2 px` | `18.0` | `1.211` |
| `L07` | `P1` | `7/7` | `35` | `832` | `+0.72°` | `+0.02°` | `+10.4 px` | `+1.8 px` | `0.86` | `+0.02°` | `+2.2 px` | `17.0` | `1.143` |
| `L08` | `P1` | `5/5` | `23` | `656` | `+0.72°` | `+0.03°` | `+8.3 px` | `-1.1 px` | `1.64` | `+0.03°` | `-0.7 px` | `23.0` | `1.174` |
| `L09` | `P1` | `5/5` | `19` | `367` | `+0.98°` | `+0.29°` | `+6.3 px` | `-1.1 px` | `0.74` | `+0.26°` | `-0.9 px` | `19.0` | `0.933` |
| `L10` | `P1` | `5/5` | `19` | `422` | `+0.27°` | `-0.42°` | `+2.0 px` | `+0.2 px` | `1.46` | `-0.36°` | `+1.6 px` | `20.0` | `0.947` |
| `L11` | `P1` | `5/5` | `19` | `448` | `+0.88°` | `+0.19°` | `+6.9 px` | `+3.6 px` | `2.43` | `+0.28°` | `+6.5 px` | `19.0` | `1.000` |
| `L12` | `P1` | `10/10` | `35` | `795` | `+0.79°` | `+0.10°` | `+11.0 px` | `-1.6 px` | `1.79` | `+0.01°` | `-2.0 px` | `17.0` | `1.071` |
| `L13` | `P1` | `4/4` | `16` | `394` | `+0.65°` | `-0.05°` | `+4.4 px` | `+3.4 px` | `1.58` | `-0.31°` | `+4.1 px` | `21.5` | `0.774` |
| `L14` | `Sit 1` | `4/4` | `16` | `469` | `-0.09°` | `-0.78°` | `-0.8 px` | `+4.4 px` | `1.98` | `-0.64°` | `+7.2 px` | `24.5` | `0.892` |
| `L15` | `Sit 1` | `5/5` | `20` | `587` | `+0.87°` | `+0.18°` | `+8.9 px` | `+6.2 px` | `2.62` | `+0.17°` | `+7.4 px` | `21.0` | `1.234` |
| `L16` | `Sit 1` | `4/4` | `20` | `485` | `+1.70°` | `+1.01°` | `+14.4 px` | `-0.2 px` | `1.30` | `+0.87°` | `-2.4 px` | `24.0` | `1.053` |
| `L17` | `Sit 1` | `6/7` | `22` | `674` | `+2.18°` | `+1.49°` | `+25.7 px` | `+0.5 px` | `2.28` | `+1.43°` | `+3.9 px` | `24.0` | `1.068` |
| `L18` | `Sit 1` | `4/4` | `15` | `429` | `+0.90°` | `+0.21°` | `+6.7 px` | `+3.0 px` | `1.41` | `+0.17°` | `+8.1 px` | `23.0` | `1.000` |
| `L19` | `Sit 2` | `3/3` | `15` | `292` | **`-2.36°`** | **`-3.04°`** | `-12.0 px` | `-1.4 px` | `0.59` | `-3.15°` | `-3.6 px` | `23.0` | `1.000` |
| `L20` | `Sit 2` | `7/7` | `25` | `715` | **`-1.50°`** | **`-2.19°`** | `-18.7 px` | `-2.9 px` | `2.99` | `-2.15°` | `-3.7 px` | `26.0` | `0.870` |
| `L21` | `Sit 2` | `3/3` | `13` | `302` | **`-1.82°`** | **`-2.51°`** | `-9.6 px` | `+0.3 px` | `0.12` | `-2.66°` | `+5.5 px` | `16.0` | `1.312` |
| `L22` | `Sit 2` | `6/6` | `21` | `615` | **`-1.84°`** | **`-2.53°`** | `-19.8 px` | `-8.5 px` | `4.94` | `-2.75°` | `-6.2 px` | `20.0` | `1.071` |
| `L23` | `Sit 2` | `8/8` | `27` | `695` | **`-1.58°`** | **`-2.27°`** | `-19.2 px` | `+6.4 px` | `5.12` | `-2.24°` | `+5.3 px` | `22.0` | `0.875` |
| `L24` | `Sit 2` | `6/6` | `27` | `706` | **`-1.09°`** | **`-1.77°`** | `-13.4 px` | `+8.6 px` | `3.45` | `-2.19°` | `+9.8 px` | `23.0` | `1.000` |
| `L25` | `Sit 2` | `5/5` | `25` | `661` | **`-0.30°`** | **`-0.98°`** | `-3.4 px` | `+11.7 px` | `5.31` | `-1.28°` | `+13.2 px` | `22.0` | `0.941` |
| `L26` | `Sit 2` | `7/7` | `33` | `806` | **`-1.12°`** | **`-1.81°`** | `-15.8 px` | `+2.7 px` | `2.48` | `-1.79°` | `+4.4 px` | `24.0` | `0.923` |
| `L27` | `Sit 3` | `6/6` | `23` | `605` | `+0.86°` | `+0.17°` | `+9.1 px` | `+3.5 px` | `3.02` | `+0.15°` | `+3.1 px` | `13.0` | `1.158` |
| `L28` | `Sit 3` | `6/6` | `32` | `799` | `+0.50°` | `-0.19°` | `+6.9 px` | `+6.0 px` | `2.98` | `-0.30°` | `+9.6 px` | `20.0` | `1.168` |
| `L29` | `Sit 3` | `7/7` | `29` | `782` | `+0.69°` | `+0.00°` | `+9.4 px` | `+7.6 px` | `3.03` | `+0.17°` | `+9.7 px` | `20.0` | `1.188` |
| `L30` | `Sit 3` | `7/7` | `23` | `649` | `+2.72°` | `+2.03°` | `+30.8 px` | `-7.2 px` | `4.91` | `+1.92°` | `-1.2 px` | `16.0` | `1.067` |
| `L31` | `Sit 3` | `6/6` | `12` | `343` | `+2.31°` | `+1.62°` | `+13.8 px` | `-5.3 px` | `3.64` | `+2.19°` | `-7.8 px` | `18.0` | `0.901` |

---

## 4. Formal Hypothesis Tests: Ruled `P1` vs. Unruled `NOTES` & `4`-Sitting Baseline Structure

### Table 4A — Wide-Ruled `P1` (`n = 13`) vs. Unruled `NOTES` (`n = 18`, `10,000` Permutations)

| Baseline Metric | `P1` Mean (Med, `SD`) | `NOTES` Mean (Med, `SD`) | `Δ (NOTES − P1)` / Ratio | `10k`-Perm `p` (2-sided) | Mann–Whitney `p` | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Tilt Dispersion `SD(θ_rel)` (`deg`)** | `0.202°` | **`1.588°`** | **`7.87×`** (`+1.386°`) | **`0.0001`** | `Levene < 10⁻⁴` | **PROVEN** |
| **Unsigned Token Tilt `\|θ_rel\|` (`deg`)** | `0.169°` (`0.164`, `0.134`) | **`1.378°`** (`1.556`, `0.966`) | **`+1.208°`** (`8.15×`) | **`0.0001`** | **`0.0010`** | **PROVEN** |
| **Unsigned Glyph Tilt `\|θ_gly,rel\|` (`deg`)** | `0.178°` (`0.180`, `0.136`) | **`1.456°`** (`1.608`, `1.016`) | **`+1.278°`** (`8.18×`) | **`0.0005`** | **`0.0008`** | **PROVEN** |
| **Unsigned Token Curvature `\|Δy_mid\|` (`px`)** | `1.928` (`1.643`, `1.356`) | **`4.803`** (`4.861`, `3.253`) | **`+2.876 px`** (`2.49×`) | **`0.0058`** | **`0.0154`** | **PROVEN** |
| **Unsigned Glyph Curvature `\|Δy_mid\|` (`px`)** | `2.098` (`1.771`, `1.705`) | **`6.235`** (`5.870`, `3.122`) | **`+4.138 px`** (`2.97×`) | **`0.0006`** | **`0.0002`** | **PROVEN** |
| **Token Linear Baseline `RMS` (`px`)** | `1.538` (`1.461`, `0.765`) | **`2.898`** (`2.984`, `1.517`) | **`+1.360 px`** (`1.88×`) | **`0.0062`** | **`0.0087`** | **PROVEN** |
| **Glyph Linear Baseline `RMS` (`px`)** | `2.569` (`2.023`, `1.260`) | **`4.304`** (`3.858`, `1.670`) | **`+1.735 px`** (`1.68×`) | **`0.0026`** | **`0.0017`** | **PROVEN** |
| **Signed Token Tilt `θ_rel` (`deg`)** | `+0.088°` (`+0.099`, `0.202`) | `-0.631°` (`-0.485`, `1.588`) | `-0.719°` | `0.1223` | `0.1672` | **NULL** *(split by sitting)* |
| **Signed Token Curvature `Δy_mid` (`px`)** | `+1.035` (`+1.097`, `2.169`) | `+1.973` (`+2.881`, `5.558`) | `+0.938 px` | `0.5723` | `0.4350` | **NULL** *(both arches & sags)* |

### Table 4B — `4`-Sitting Baseline Tilt & Curvature Breakdown (`P1` / `Sit 1` / `Sit 2` / `Sit 3`)

| Sitting (`Lines`, `n`) | Mode | Rel Token Tilt `θ_rel` Mean (`SD`) [Range] | Raw Tilt `θ_raw` Mean | `> 0°` (`θ_rel`) | vs. `0°` Sign-Perm `p` | Rel Glyph Tilt Mean (`SD`) | Quad Mid-Sag `Δy_mid` Mean (`SD`) | Linear `RMS` Mean (`SD`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`P1`** (`L01–13`, `n=13`) | `A` | **`+0.088°`** (`0.202°`) `[-0.42°..+0.33°]` | `+0.783°` | `10/13` | `0.1373` | `+0.061°` (`0.221°`) | `+1.04 px` (`2.17`) | `1.54 px` (`0.77`) |
| **`NOTES Sit 1`** (`L14–18`, `n=5`) | `A` | **`+0.424°`** (`0.872°`) `[-0.78°..+1.49°]` | `+1.112°` | `4/5` | `0.3096` | `+0.400°` (`0.784°`) | `+2.79 px` (`2.65`) | `1.92 px` (`0.56`) |
| **`NOTES Sit 2`** (`L19–26`, `n=8`) | **`B`** | **`-2.138°`** (`0.622°`) **`[-3.04°..-0.98°]`** | **`-1.450°`** | **`0/8`** | **`0.0085`** | **`-2.276°`** (`0.584°`) | `+2.11 px` (`6.62`) | `3.13 px` (`2.00`) |
| **`NOTES Sit 3`** (`L27–31`, `n=5`) | `A` | **`+0.727°`** (`1.023°`) `[-0.19°..+2.03°]` | `+1.415°` | `4/5` | `0.3203` | `+0.826°` (`1.143°`) | `+0.93 px` (`6.74`) | `3.52 px` (`0.82`) |

- **4-Sitting Omnibus Tests:**
  - `θ_rel` (token centroids): **`Kruskal–Wallis H = 17.899 (p = 0.0005)`**, **`10,000`-perm ANOVA `F = 31.840 (p = 0.0001)`**.
  - `θ_raw` (uncalibrated scan coordinates): **`Kruskal–Wallis H = 17.817 (p = 0.0005)`**, **`10,000`-perm ANOVA `F = 31.899 (p = 0.0001)`**.
  - `θ_gly,rel` (glyph centroids): **`Kruskal–Wallis H = 18.125 (p = 0.0004)`**, **`10,000`-perm ANOVA `F = 35.098 (p = 0.0001)`**.
  - Linear `RMS`: **`Kruskal–Wallis H = 10.135 (p = 0.0175)`**, **`10,000`-perm ANOVA `F = 4.869 (p = 0.0098)`**.
  - Signed `Δy_mid` (curvature polarity): `Kruskal H = 0.940 (p = 0.8158)`, `F = 0.245 (p = 0.8638)` (NS).
- **Key Pairwise `θ_rel` Contrasts (`10,000`-Perm / Mann–Whitney):**
  - **`Sit 1` vs. `Sit 2` (same sheet):** **`Δ = -2.562°` (`perm p = 0.0006`, `MW p = 0.0016`)** — `0%` range overlap!
  - **`Sit 2` vs. `Sit 3` (same sheet):** **`Δ = +2.865°` (`perm p = 0.0006`, `MW p = 0.0016`)** — `0%` range overlap!
  - **`Sit 1` vs. `Sit 3` (same sheet, both Mode A):** `Δ = +0.304°` (`perm p = 0.6140`, `MW p = 1.0000` — statistically indistinguishable!).
  - **`P1` vs. `Sit 2`:** **`Δ = -2.226°` (`perm p = 0.0001`, `MW p < 0.0001`)**.
  - **`P1` vs. `Sit 1`:** `Δ = +0.336°` (`perm p = 0.1869`, `MW p = 0.2887` NS); **`P1` vs. `Sit 3`:** `Δ = +0.639°` (`perm p = 0.0467`, `MW p = 0.6331`, driven purely by bottom-squeezed `L30/L31`).
- **Autocorrelation-Proof Changepoint & Leave-`L30/L31`-Out Fortification (`H141` Audit Addition):**
  - **Exhaustive `C(17, 2) = 136` Contiguous `3`-Block Changepoint Test on `NOTES` (`L14..L31`):** Controlling `100%` for contiguous-line spatial autocorrelation along the unruled sheet, `H109`'s pre-specified sitting boundaries **`(L18|L19, L26|L27)`** achieve **`F = 24.881`** — **exact rank `#1 / 136` (`p = 0.0074`)** among all possible contiguous `3`-block partitions of `NOTES` (`#1 / 91`, `p = 0.0110` for block size `≥ 2`), beating `#2` `('L18|L19', 'L27|L28')` (`F = 15.02`) by `+9.86` F-units.
  - **Leave-`L30/L31`-Out Sensitivity (`Sit 3 = L27–L29` only: `[+0.17°, -0.19°, 0.00°]`):** Dropping manually ROI-isolated `L30` and boxed `L31` completely still preserves `0%` range overlap against `Sit 2` (`[-3.04°..-0.98°]`, `Δ = +2.131°`, `10k-perm p = 0.0059`, exact `MW p = 0.0121` = theoretical minimum `2/C(11,3)`, `3`-sitting `F = 26.138, p = 2.8×10⁻⁵`).

---

## 5. Within-Line Fatigue / Compression Drift & Top-to-Bottom Within-Sitting Drift

### Table 5A — Paired First-Third (`T1`) vs. Last-Third (`T3`) Within-Line Tests (`10,000` Sign-Flip Permutations)

| Cohort (`n` Lines) | Filter | Metric | `T1` Mean → `T3` Mean | `Δ (T3 − T1)` (`%`) | Lines `T3 > T1` | Sign-Perm `p` | Wilcoxon `p` | Mean Line `ρ` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Primary `#487`: `≥ 8` Tokens (`n=6`)** *(L01,L03,L04,L06,L12,L23)* | All Glyphs | Height `H` (`px`) | `18.75 → 17.58` | `-1.17` (`-6.2%`) | `2/6` | `0.5017` | `0.5000` | `-0.074` |
| **Primary `#487`: `≥ 8` Tokens (`n=6`)** | Upper-Only | Height `H` (`px`) | `19.42 → 18.25` | `-1.17` (`-6.0%`) | `1/6` | `0.3689` | `0.3750` | `-0.053` |
| **Primary `#487`: `≥ 8` Tokens (`n=6`)** | All / Upper | Aspect `W/H` | `1.02→1.00` / `0.99→1.00` | `-2.1%` / `+0.6%` | `3/6` / `3/6` | `0.815` / `0.936` | `0.844` / `1.000` | `+0.092` / `+0.095` |
| **Primary `#487`: `≥ 8` Tokens (`n=6`)** | All / Upper | Ink Fill | `0.43→0.46` / `0.43→0.47` | `+6.4%` / `+8.5%` | `4/6` / `4/6` | `0.386` / `0.251` | `0.438` / `0.219` | `+0.007` / `+0.047` |
| **Primary `#487`: `≥ 8` Tokens (`n=6`)** | All / Upper | Ink Contrast (`bg−G`) | `162.7→165.6` / `162.3→165.7` | `+1.8%` / `+2.1%` | `5/6` / `5/6` | `0.129` / `0.096` | `0.156` / `0.094` | `+0.071` / `+0.117` |
| **Primary `#487`: `≥ 8` Tokens (`n=6`)** | All / Upper | Raw Darkness (`255−G`) | `168.6→167.8` / `168.2→168.0` | `-0.5%` / `-0.1%` | `1/6` / `3/6` | `0.538` / `0.810` | `0.438` / `1.000` | `-0.147` / `-0.091` |
| **Extended: `≥ 7` Tokens (`n=13`)** | Upper-Only | Height `H` / `W/H` | `19.96→20.69` / `0.99→1.03` | `+3.7%` / `+4.5%` | `8/13` / `8/13` | `0.345` / `0.368` | `0.515` / `0.414` | `+0.102` / `+0.111` |
| **Extended: `≥ 7` Tokens (`n=13`)** | Upper-Only | Ink Contrast / Darkness | `168.9→168.4` / `174.8→173.4` | `-0.3%` / `-0.8%` | `10/13` / `8/13` | `0.878` / `0.674` | `0.216` / `0.787` | `+0.086` / `-0.054` |
| **Extended: `≥ 7` Tokens (`n=13`)** | Upper-Only | Ink Fill / Area (`px²`) | `0.43→0.47` / `158.2→197.5` | `+10.1%` / `+24.9%` | `9/13` / `11/13` | `0.027` / `0.0092` | `0.022` / `0.0081` | `+0.109` / `+0.158` |
| **All Full-Width (`≥ 550 px`, `n=23`)** | Upper-Only | Height `H` / `W/H` | `20.28→21.11` / `1.03→1.06` | `+4.1%` / `+2.8%` | `15/23` / `14/23` | `0.342` / `0.506` | `0.258` / `0.445` | `+0.089` / `+0.068` |
| **All Full-Width (`≥ 550 px`, `n=23`)** | Upper-Only | Ink Contrast / Darkness | `170.7→169.0` / `176.6→174.3` | `-1.0%` / `-1.3%` | `15/23` / `13/23` | `0.626` / `0.345` | `0.520` / `0.846` | `+0.040` / `-0.098` |
| **All Full-Width (`≥ 550 px`, `n=23`)** | Upper-Only | Ink Fill / Area (`px²`) | `0.41→0.45` / `160.6→206.3` | `+8.0%` / `+28.5%` | `16/23` / `17/23` | `0.020` / `0.0023` | `0.020` / `0.0037` | `+0.113` / `+0.152` |
| **`NOTES` Full-Width (`n=14`)** | Upper-Only | Height `H` / Area (`px²`) | `20.68→22.29` / `165.9→226.6` | `+7.8%` / `+36.6%` | `11/14` / `11/14` | `0.190` / `0.0082` | `0.068` / `0.0100` | `+0.137` / `+0.227` |
| **`P1` Full-Width (`n=9`)** | Upper-Only | Height `H` / Area (`px²`) | `19.67→19.28` / `152.2→174.7` | `-2.0%` / `+14.7%` | `4/9` / `6/9` | `0.770` / `0.1491` | `0.563` / `0.1641` | `+0.015` / `+0.036` |

**Zero-Overclaim Note on Right-End Ink Area:** Notice that the mild left-to-right **increase** in segmented ink area (`+28.5%` on `n = 23`, opposite to fatigue shrinkage) occurs specifically on unruled `NOTES` (`+36.6%, p = 0.0082`, vs. ruled `P1 +14.7%, p = 0.149` NS) while local ink contrast `(bg - G)` stays flat (`NOTES p = 0.381`, `P1 p = 0.095`). Direct visual inspection of the `NOTES` scan confirms heavy photocopy toner shading along the right third (`x ≈ 750..1000`), which slightly expands binary thresholded stroke widths on the right side of `NOTES` without indicating a dynamic increase in pen pressure.

### Table 5B — Top-to-Bottom Within-Sitting Drift (`10,000`-Permutation Spearman `ρ`)

| Sitting (`Lines`, `n`) | All-Glyph `H` `ρ` (`p`) | Upper-Only `H` `ρ` (`p`) | All-Glyph `W/H` `ρ` (`p`) | Upper-Only `W/H` `ρ` (`p`) | Ink Fill `ρ` (`p`) | Contrast (`bg−G`) `ρ` (`p`) | Darkness (`255−G`) `ρ` (`p`) | Rel Tilt `θ_rel` `ρ` (`p`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`P1`** (`L01–13`, `n=13`) | `+0.332` (`0.270`) | `+0.194` (`0.521`) | `-0.272` (`0.374`) | `-0.063` (`0.839`) | `+0.066` (`0.831`) | `+0.170` (`0.571`) | `-0.027` (`0.937`) | `-0.407` (`0.176`) |
| **`Sit 1`** (`L14–18`, `n=5`) | `-0.359` (`0.629`) | `-0.359` (`0.626`) | `+0.100` (`0.948`) | `+0.205` (`0.767`) | `+0.700` (`0.235`) | `+0.500` (`0.453`) | `+0.500` (`0.447`) | `+0.700` (`0.229`) |
| **`Sit 2`** (`L19–26`, `n=8`) | `+0.036` (`0.943`) | `+0.036` (`0.938`) | `-0.180` (`0.677`) | `+0.048` (`0.940`) | `-0.381` (`0.369`) | `-0.333` (`0.423`) | `-0.333` (`0.428`) | `+0.762` (`0.037`)\* |
| **`Sit 3`** (`L27–31`, `n=5`) | `+0.154` (`0.832`) | `+0.154` (`0.831`) | `-0.600` (`0.352`) | `-0.900` (`0.080`) | `-0.200` (`0.777`) | `-0.300` (`0.689`) | `0.000` (`1.000`) | `+0.600` (`0.344`) |

*\*Nominal `p = 0.0371` for `Sit 2` baseline tilt relaxing from `-3.04°` (`L19`) toward `-0.98° / -1.81°` (`L25–L26`) does not survive multiple-testing correction across the `32`-test table (`BH-FDR q > 0.50`). Across all `28` height, aspect, fill, contrast, and darkness tests, `0 / 28` reach even nominal `p < 0.05`.*

---

## 6. Forensic Synthesis & ANSI/ASB `070-22` Compliance

1. **Convergence With `H60`, `H109`, `H122`, and `H123`:** Static 2D baseline geometry supplies an independent physical pillar for the multi-sitting pocket-notebook model: McCormick wrote cleanly along wide-ruled `P1` (`θ_rel = +0.09° ± 0.20°`), shifted into `3` discrete unruled `NOTES` sittings marked by an abrupt `-2.56° / +2.87°` sheet-angle flip isolating Mode-B `Sit 2` (`8/8` upward-climbing lines, `F = 31.84, p = 0.0001`), and maintained completely stationary letter height, aspect ratio, and ink contrast both across long lines (`≥ 8` tokens `all p ≥ 0.096`) and from top to bottom within every sitting (`0/28` trends `p < 0.05`).
2. **ANSI/ASB Standard `070-22` Boundaries:** All reported quantities are static 2D pixel measurements extracted from `150 DPI` `Q = 6.67` FBI photocopies/scans. No dynamic writing speed, real-time muscle fatigue, stroke-order, or pen-pressure waveform claims are made; right-margin ink-area inflation on `NOTES` is explicitly attributed to photocopy toner shading rather than human motor force.
