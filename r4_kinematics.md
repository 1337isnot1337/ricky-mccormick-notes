# Round 4 Forensic Report: Physical Handwriting Micro-Kinematics Audit

> [!WARNING]
> **Errata (`H92a` / `E22`, R25 self-audit, 2026-12-19 — supersedes conflicting lines below):**
> 1. **Bottom cutoffs / sheet size:** The statement that *"both originals were small memo/half-sheets"* is superseded by `H57` (`r11_paper_provenance.md`): both B&W scans end in razor-flat digital white-outs (`y = 888` on `P1`, `y = 1108` on `NOTES`), so `P1`'s physical lower sheet length below `y = 888` is unobservable on public scans.
> 2. **Upward `↑` arrow stroke order:** Test 2(c)'s claim that the `↑` arrow was *"added after both boxes were drawn"* from crossing/overshoot is withdrawn (`#320` / `H92a` FDE limit: ink crossing order cannot be established from a 150-DPI B&W photocopy).
> 3. **`L26 [2/Z]UNE` (`Test 2(d)`):** The `0/1` unlooped form vs. `4/4` looped `2`s is accurately observed, but on `n = 1` vs. `4`, exact Fisher `p = 0.200` (unpowered). Treat `L26 [2/Z]UNE` as genuinely ambiguous rather than proven `Z`.

**Auditor:** `glyph-auditor`
**Sources analyzed directly (original scans):**
- **P1:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg` (`1225×1584`, grayscale)
- **NOTES:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg` (`1224×1584`, grayscale)

---

## Executive Summary of Audited Findings

1. **Test 2(a) — Bare Non-`-E` Candidate Copied Tags vs. Endogenous `-E/-SE` Body Text: NO Uniform "Slow Visual-Copying" Kinematic Signature.**
   - After controlling for page scale, toner smudges, border grazing, and a critical `AR < 1` moment-slant confound (resolved via synthetic-validated Sobel edge-normal vertical slant), the 14 candidate bare tags (`(ACSm))`, `AL-PRPPIT`, `XLYPPIY`, `D-W-m-Y`, `mPL`, `XDRLX`, `XORL`, `InC`, `InG`, `1/2`, `99.84,5`, `WLD'S`, `XL'R`, `DULmT`) are **kinematically indistinguishable** from fluent `-E/-SE` body text in stroke width (`MW p = 0.52–0.97`), retrace ratio (`p = 0.45–0.94`), local ink contrast (`p = 0.11–0.997`), intra-token spacing (`p = 0.44–0.997`), objective overwrite density (`10.3–15.0%` vs. `14.1–17.9%`), and P1 vertical slant (`+7.27° vs. +6.17°, p = 0.758`).
   - **Two isolated within-line height elevations survive strict same-line control:**
     - **P1 L04 `AL-PRPPIT XLYPPIY`** is significantly taller (`H = 23.0 vs. 18.0 px`, `MW p = 0.0218` within L04; `p = 0.0052` vs. P1 body) and uses deliberate serifed capital `I`s, yet retains identical stroke width (`4.14 vs. 4.11 px`, `p = 0.916`) and vertical slant (`+4.6° vs. +5.9°`, `p = 1.000`).
     - **NOTES L26 `99.84,5`** is taller than L26 letters (`H = 27.0 vs. 22.5 px`, `p = 0.0478`), consistent with normal handwritten numerals.
     - `D-W-m-Y mPL XDRLX`, `ACSm`, `InC`, `InG`, `1/2`, and `DULmT` (on already-tall L18, within-line `p = 0.653`) show **zero** distinct copying kinematics.

2. **Test 2(b) — P1 vs. NOTES & Across NOTES Boxes 1–5: Same Hand, Different Composition Dynamics (Single Controlled Sitting on P1 vs. Three Multi-Burst Regimes Running Into Memo-Sheet Bottom on NOTES).**
   - **Scan/paper geometry:** Pure-white photocopy cutoffs reveal **both originals were small memo/half-sheets** (`y = 887 px` on P1; `y = 1107 px` on NOTES) copied at **different contrast exposures** (P1 median ink gray `49.0`, FBI circled `P1` `54.0` vs. NOTES clean ink `24.0`, printed `NOTES` header `4.0`). Raw ink darkness differences between P1 and NOTES (`Δcontrast = -18.5`) are therefore a photocopy-exposure confound, not a pen change.
   - **Same writer motor slant:** True vertical-stroke slant is statistically identical across both pages (**P1 `+6.71°` vs. NOTES `+7.63°`, `MW p = 0.485`**).
   - **P1 = Single uninterrupted, highly uniform sitting:** Zero height drift (`ρ = -0.008, p = 0.89`), zero width drift (`ρ = +0.009, p = 0.87`), uniform inter-line pitch (`dY = 51.1 ± 3.0 px`), and rock-steady baseline slope across all 13 lines (**`+0.77° ± 0.19°`**, 13/13 positive).
   - **NOTES = Three distinct baseline-angle & pressure/compression regimes:**
     - **Two sharp baseline-slope reversals (`KW H = 11.86, p = 0.0027`):** Box 1 (L14–L18) slopes **5/5 downward** (`+1.70° ± 0.95°`); Boxes 2–3 main body (L19–L26) flips **8/8 upward** (`-1.31° ± 0.65°`, incl. L21 `-0.82°`, `MW p = 0.0025`); and L27–L31 (Box 3 bottom + Boxes 4–5) flips **5/5 downward again** (`+1.18° ± 0.84°`, `MW p = 0.0025`).
     - **Progressive top-to-bottom compression & stroke thickening (strictly non-grazing lines):** Glyph height shrinks from `23.0 px` (Box 1) → `21.0 px` (Box 3) → `19.0 px` (Box 4, `KW H = 28.35, p = 3.07e-6`; `ρ = -0.240, p = 0.00013`) while line pitch compresses from `49–53 px` (Box 3) to `35 px` (Box 4) as text hits the memo-sheet bottom edge (`y = 1107 px`). Simultaneously, stroke width steps up from Box 1 (`3.84 px`) to Boxes 2–5 (`4.35–4.40 px`, `KW H = 32.85, p = 3.46e-7`; `ρ = +0.352, p = 1.18e-8`) while local ink contrast stays flat (`243.0–245.8, p = 0.21–0.93`), ruling out a vertical copier illumination gradient.

3. **Test 2(c) — P1 Parentheses & NOTES 5 Boxes + Upward `↑` Arrow: Same Pen, Drawn Post-Text (Boxes Contemporaneous With Box-by-Box Pressure Gradient; Arrow Added Last).**
   - **P1 parentheses (`n = 21`)** are statistically indistinguishable from P1 text (`n = 318`) and narrow single-stroke letters (`n = 38`) in stroke width (`3.93 vs. 4.02/4.05 px`, `p = 0.30/0.28`), retrace (`3.42 vs. 3.47/3.52`, `p = 0.52/0.45`), and core gray (`p = 0.17/0.28`) — drawn inline with the same pen.
   - **NOTES 5 boxes (`n = 17` clean non-overlapping segments)** are thinner (`sw_mean = 3.09 px`, IQR `2.88–3.31`) than both NOTES single-stroke letters (`3.91 px, p < 0.0001`) and multi-stroke letters (`3.83 px, p = 0.0001`), with indistinguishable core contrast (`p = 0.07–0.15`). Crucially, box borders mirror the **exact same top-to-bottom thickening & darkening gradient** as the text (`Box 1: 2.77 px / gray 76.6` → `Box 4: 3.59 px / gray 6.5`; `y` vs. `sw_mean` `ρ = +0.498, p = 0.042`; `y` vs. `core_gray` `ρ = -0.671, p = 0.0032`). Coupled with rapid-sweep ballpoint thinning (~20% narrower on long arcs) and borders deforming around pre-existing letters, this indicates **the same ballpoint pen boxing each block shortly after writing it**.
   - **Upward `↑` arrow (`Box 2 → Box 1`)** is heavily reinforced (`sw_mean = 4.90 px, retrace = 4.09`), bridging pre-existing Box 1 and Box 2 borders and slightly overshooting Box 1's bottom line — added **after** both boxes were drawn.

4. **Test 2(d) — `L26 [2/Z]UNE` vs. All Four Confirmed `2`s: Complete Motor-Loop Dissociation Strongly Favoring `Z` (`ZUNE`).**
   - **4/4 unambiguous `2`s** (`L22 2PTE`, `L23 29`, `L28 1n2`, `L30 1/2`) share an **invariant cursive bottom-left crossover loop with a downward-right tail**.
   - **`L26 [2/Z]UNE`** is the **only one of the five** that omits this motor loop entirely (`0/1`), forming a sharp acute `<` bottom-left corner into a flat horizontal base, with the straightest diagonal (`lin_rms = 1.44 px` vs. `1.92–3.23 px`) and full uppercase dimensions (`H = 26, W = 22 px` vs. `17–23 × 14–18 px` for the four `2`s). While an unusually careful unlooped `2` cannot be excluded with 100% certainty (top bar starts at `0.43 W`), kinematically **`Z` (`ZUNE`, e.g., *zone* / *June*) is strongly supported** and distinctly separated from the writer's 4/4 digit-`2` habit.

---

## 1. Methodology & Confound Controls

### Ink Extraction, Segmentation & Visual QC
- **Smudge-resistant local background subtraction:** Morphological closing with a `19×19` elliptical kernel estimates local paper + broad toner-smudge background `bg`; ink mask = `(bg - img) >= diff_thresh` (primary `42`; full sensitivity verified at `35` and `55`).
- **Explicit exclusion of corrupted zones:**
  - P1 left notebook vertical rule (`x <= 133`) masked out.
  - Eight smudged x-zones on NOTES right side (`L16 x>740`, `L17 x>735`, `L18 x>790`, `L20 x>730`, `L22 x>690`, `L23 x>795`, `L28 x∈[760,945]`, `L29 x∈[750,900]`) excluded from all clean kinematic tests (yielding `761` clean components out of `823` total, and `607` clean full-height non-parenthesis glyphs with `H >= 14 px, W <= 38 px` to exclude lowercase `n`, hyphens, dots, and merged blobs).
  - Five NOTES lines physically grazed by hand-drawn box borders (`L19, L21, L27, L30, L31`) were both border-stripped (`45×1` morphological opening) AND explicitly flagged (`graze=True`), with every major test replicated strictly on **non-grazing lines only**.
  - Seven touching parenthesis-letter contacts (`L01`, `L08`, `L10`, `L11`, `L12`, `L27`) were cleanly split at verified x-cutpoints and visually audited via full-page color-coded bounding-box overlays.

### Kinematic Metrics & Self-Audit of Slant Artifact
- **Geometry:** Bounding-box `H`, `W`, aspect ratio `AR = H/W`, ink fill density `area/(H*W)`, intra-token edge-to-edge gap `dx_gap` (`-2..14 px`), baseline slope (OLS linear regression of glyph bottom `y` vs. `x` in degrees; `+` = sloping downward left-to-right), inter-line vertical pitch `dY`.
- **Stroke width & retrace:** `sw_med` / `sw_mean` / `sw_p90` = `2 × Euclidean distanceTransform(mask)` evaluated on the morphological skeleton; `retrace = area / n_skel` (effective mean width; spikes on retraced/overwritten strokes); local ink contrast `ΔGray = median(bg[skel] - gray[skel])`.
- **Slant confound caught & fixed:** Standard central-moment principal-axis slant (`0.5·atan2(-2μ11, μ02-μ20)`) jumps toward `±45°–90°` on wide `AR < 1` letters (`E, S, m`), falsely making `BODY -E/-SE` look `20°` more slanted than narrow-letter bare tags (`p = 0.0002`). Replacing it with **Sobel vertical-stroke edge-normal slant** (restricted to near-vertical stroke boundaries `|gx| > 1.2|gy|`, `mag > 60`; validated on a synthetic `+19.7°` bar → `+18.43°` measured) completely eliminates the `AR < 1` bias.

---

## 2. Quantitative Results

### 2(a). Bare Non-`-E` Candidate Copied Tags vs. Endogenous `-E/-SE` Body Text

| Comparison (Clean `H >= 14, W <= 38`) | `nA / nB` | `H` med (px) | `W` med (px) | `AR` med | `sw_mean` (px) | `retrace` | `contrast` | `vSlant` (Sobel) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pooled All 14 Bare Tags vs. Body** | 47 / 380 | 21.0 vs 19.5 (`p=0.052`) | 19.0 vs 20.5 (`p=0.082`) | **1.17 vs 0.95** (`p=0.0001`*) | 4.11 vs 4.13 (`p=0.736`) | 3.63 vs 3.60 (`p=0.735`) | 234.5 vs 237.0 (`p=0.235`) | — |
| **Within P1: Bare Alpha vs. P1 Body** | 25 / 168 | 21.0 vs 18.5 (`p=0.051`) | 16.0 vs 19.0 (`p=0.045`) | **1.29 vs 0.95** (`p=0.0002`*) | 3.97 vs 4.01 (`p=0.971`) | 3.62 vs 3.45 (`p=0.937`) | 221.0 vs 225.0 (`p=0.196`) | `+7.27°` vs `+6.17°` (`p=0.758`) |
| **Within P1: L04 `AL-PRPPIT XLYPPIY` vs. P1 Body** | 13 / 168 | **23.0 vs 18.5** (`p=0.0052`) | 17.0 vs 19.0 (`p=0.189`) | **1.29 vs 0.95** (`p=0.0009`*) | 4.14 vs 4.01 (`p=0.581`) | 3.82 vs 3.45 (`p=0.777`) | 221.0 vs 225.0 (`p=0.203`) | `+4.63°` vs `+6.17°` (`p=0.841`) |
| **Within P1 L04 ONLY (`AL-PRPPIT XLYPPIY` vs. L04 Body)** | 13 / 8 | **23.0 vs 18.0** (`p=0.0218`) | — | — | 4.14 vs 4.11 (`p=0.916`) | — | — | `+4.6°` vs `+5.9°` (`p=1.000`) |
| **Within NOTES: Bare Alpha vs. NOTES Body** | 17 / 212 | 21.0 vs 21.0 (`p=0.444`) | 22.0 vs 22.0 (`p=0.980`) | 1.04 vs 0.95 (`p=0.351`) | 4.04 vs 4.23 (`p=0.716`) | 3.53 vs 3.75 (`p=0.549`) | 243.0 vs 243.0 (`p=0.997`) | `+12.40°` vs `+6.47°` (`p=0.016`) |
| **Within NOTES (No-Graze): `DULmT, 99.84,5, XL'R` vs. Clean Body** | 11 / 195 | **27.0 vs 21.0** (`p=0.0005`†) | 24.0 vs 23.0 (`p=0.143`) | 1.08 vs 0.95 (`p=0.122`) | 4.26 vs 4.23 (`p=0.629`) | 3.53 vs 3.74 (`p=0.716`) | 246.0 vs 244.0 (`p=0.580`) | — |

*\*`AR` elevation on P1 bare tags reflects letter composition (`I, P, T, L, Y` vs. wide rounded `E, S, m`); under width stratification on P1, narrow chars (`W <= 17`) show `H = 18.5 vs 19.0 (p = 0.985)` and `AR = 1.42 vs 1.29 (p = 0.076)`, while wide chars (`W > 17`, mainly L04) retain taller `H = 23.0 vs 18.0 (p < 0.0001)`.*
*†Driven by L18 (`DULmT 27.0` vs. same-line L18 body `TUNSE 24.0, p = 0.653`), L26 numerals (`99.84,5 27.0` vs. same-line body `22.5, p = 0.0478`), and L29 (`AU XL'R 23.0` vs. same-line body `20.0, p = 0.0676`).*

- **Intra-token edge-to-edge letter spacing:** P1 `bare_alpha` `7.50 px` (`n=18`) vs. P1 `BODY` `7.00 px` (`n=140`, `MW p = 0.444`); NOTES `bare_alpha` `6.50 px` (`n=6`) vs. NOTES `BODY` `6.00 px` (`n=157`, `MW p = 0.997`).
- **Objective overwrite/retrace outlier density (top-15% `retrace` within page):** P1 `bare_alpha` `3/29 (10.3%)` vs. P1 `BODY` `30/168 (17.9%)`; NOTES `bare_alpha` `3/20 (15.0%)` vs. NOTES `BODY` `30/213 (14.1%)`. No excess retracing in bare tags.

#### Per-Tag Breakdown (Clean Full-Height Glyphs `H >= 14 px`)
| Tag | Line | Page | `n` | `H` med | `W` med | `AR` | `sw_mean` | `retrace` | `contrast` | Graze |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `ACSm` | L01 | P1 | 3 | 18.0 | 12.0 | 1.37 | 3.81 | 3.62 | 210.0 | No |
| `InC` | L02 | P1 | 2 | 15.5 | 11.5 | 1.50 | 3.61 | 4.19 | 220.5 | No |
| `AL-PRPPIT` | L04 | P1 | 8 | **23.5** | 19.5 | 1.27 | 3.94 | 3.36 | 224.2 | No |
| `XLYPPIY` | L04 | P1 | 5 | 20.0 | 15.0 | 1.43 | 4.35 | 3.82 | 221.0 | No |
| `InG` | L08 | P1 | 3 | 19.0 | 25.0 | 0.80 | 4.23 | 3.65 | 234.0 | No |
| `WLD'S` | L13 | P1 | 4 | 21.5 | 19.0 | 1.18 | 4.14 | 3.14 | 219.0 | No |
| `DULmT` | L18 | NOTES | 5 | **27.0** | 26.0 | 1.00 | 4.00 | 3.25 | 247.0 | No |
| `99.84,5` | L26 | NOTES | 3 | **27.0** | 24.0 | 1.12 | 4.66 | 4.02 | 238.0 | No |
| `XL'R` | L29 | NOTES | 3 | **25.0** | 22.0 | 1.04 | 4.04 | 3.53 | 246.0 | No |
| `1/2` | L30 | NOTES | 2 | 18.5 | 17.0 | 1.12 | 4.08 | 3.67 | 245.0 | Yes |
| `D-W-m-Y` | L31 | NOTES | 3 | 21.0 | 23.0 | 1.17 | 4.64 | 3.94 | 244.5 | Yes |
| `mPL` | L31 | NOTES | 2 | 14.5 | 19.5 | 0.83 | 4.23 | 3.83 | 238.2 | Yes |
| `XDRLX` | L31 | NOTES | 4 | 19.5 | 17.0 | 1.01 | 3.81 | 3.14 | 235.5 | Yes |

*(Note: `L27 XORL` glyphs had `H < 14` after border-strip due to heavy Box-3 bottom-border grazing across `3 XORL`.)*

---

### 2(b). Page P1 vs. Page NOTES & Across NOTES Boxes 1–5

| Comparison | `n` | `H` med | `W` med | `sw_mean` | `retrace` | `contrast` | `vSlant` (Sobel) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1 (L01–L13, clean non-paren)** | 318 | 19.0 | 19.0 | 4.02 | 3.47 | 225.0* | `+6.71°` |
| **NOTES (no-graze: L14–18, 20, 22–26, 28–29)** | 249 | **21.0** (`p=1.1e-9`) | **22.0** (`p<1e-9`) | **4.23** (`p=4.4e-5`) | **3.76** (`p=0.0003`) | 243.5* (`p<1e-9`) | `+7.63°` (`p=0.485`) |
| **NOTES Box 1 (L14–L18)** | 69 | **23.0** | **24.0** | **3.84** | **3.42** | 243.0 | — |
| **NOTES Box 2 (L20 no-graze / L19–20 all)** | 20 / 32 | 24.0 / 21.0 | 21.5 / 20.5 | **4.35** / 4.35 | 3.83 / 3.86 | 245.8 / 243.8 | — |
| **NOTES Box 3 (L22–26 no-graze / L22–27 all)** | 114 / 124 | 21.0 / 20.5 | 21.0 / 21.0 | **4.36** / 4.34 | 3.84 / 3.83 | 243.5 / 243.0 | — |
| **NOTES Box 4 (L28–29 no-graze / L28–30 all)** | 46 / 55 | **19.0** / 19.0 | 22.0 / 22.0 | **4.38** / 4.40 | 3.83 / 3.87 | 243.0 / 243.0 | — |
| **NOTES Box 5 (L31, grazed)** | 9 | 19.0 | 18.0 | 4.26 | 3.73 | 236.0 | — |
| **Kruskal-Wallis Boxes 1–4 (no-graze)** | 249 | `H=28.35, p=3.07e-6` | `H=14.88, p=0.0019` | `H=32.85, p=3.46e-7` | `H=20.40, p=1.40e-4` | `H=6.78, p=0.079` | — |

*\*P1 vs. NOTES contrast difference (`225 vs 243.5`) is confounded by photocopy exposure (FBI `P1` mark gray = `54.0` vs. printed `NOTES` header = `4.0`). Height and stroke-width shifts are **threshold-invariant** across `diff_thresh = 35, 42, 55` (`P1 vs NOTES(ng)`: `H p <= 7.2e-8`, `SW p <= 9.2e-5` at all three thresholds).*

#### Baseline-Slope Regimes & Top-to-Bottom Drift
- **P1 (L01–L13):** Uniform `+0.77° ± 0.19°` (13/13 positive; range `+0.39°` to `+1.16°`), zero height drift (`ρ = -0.008, p = 0.89`), steady `dY = 51.1 ± 3.0 px` (note L08 is locally taller `22.0 px` and wider `27.0 px` as the Step-1 indented header above triad L09–L11).
- **NOTES Three Regimes (`KW H = 11.86, p = 0.0027`):**
  1. **Box 1 (L14–L18):** `5/5` downward (`+1.70° ± 0.95°`, `H = 23.0 px`, `sw = 3.84 px`), followed by a `135 px` vertical gap.
  2. **Box 2 + Box 3 main (L19–L26):** `8/8` upward (`-1.31° ± 0.65°`, incl. L21 top-edge `-0.82°`; Box 1 vs. Box 2–3 `MW p = 0.0025`), thicker strokes (`sw = 4.35–4.36 px`), steady `dY = 45.5–53.0 px`.
  3. **Box 3 bottom + Boxes 4–5 (L27–L31):** `5/5` downward (`+1.18° ± 0.84°`; Box 2–3 vs. L27–31 `MW p = 0.0025`), compressed height (`19.0 px`) and compressed line pitch (`dY = 35.0 px` on L28–L29) as the writing hits the bottom edge of the memo sheet (`y = 1107 px`).

---

### 2(c). Parentheses, 5 Hand-Drawn Boxes & Upward `↑` Arrow (Stroke-Unit Level)

| Stroke Class (Independent Units) | `n` | `sw_mean` med (IQR) | `retrace` med | `core_gray` med | `contrast` med | MW vs. Same-Page Single-Stroke Letters |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| **P1 Parentheses** | 21 | 3.93 | 3.42 | 21.0 | 230.0 | `sw p=0.278`, `retrace p=0.452`, `gray p=0.278` (SAME PEN) |
| **P1 Narrow Single-Stroke Letters (`W<=13`)** | 38 | 4.05 | 3.52 | 27.5 | 224.5 | (baseline) |
| **NOTES Parentheses** | 5 | 4.42 (4.19–4.61) | 3.59 | 5.0 | 243.0 | Matches NOTES Boxes 2–3 text (`4.35–4.36 px`, SAME PEN) |
| **NOTES 5 Box Border Segments** | 17 | **3.09** (2.88–3.31) | **2.32** | 20.0 | 229.0 | `sw p<0.0001`, `retrace p<0.0001`, `gray p=0.138`, `ctr p=0.134` |
| **NOTES Single-Stroke Letters (`L,C,1,/`)** | 17 | 3.91 (3.73–4.13) | 3.27 | 12.5 | 242.5 | (baseline; indistinguishable from multi-stroke `p=0.814`) |
| **NOTES Multi-Stroke Letters (`E,T,R,K,H`)** | 21 | 3.83 (3.58–4.20) | 3.32 | 16.0 | 239.0 | `vs single: sw p=0.814, gray p=0.965` |
| **NOTES Upward `↑` Arrow (Box 2 → Box 1)** | 1 | **4.90** | **4.09** | 17.5 | 228.0 | Heavily retraced shaft + arrowhead connecting pre-existing borders |

- **Box-by-box border progression mirrors text stroke thickening:** `Box 1` (`n=7`, `sw=2.77 px, gray=76.6`) → `Box 2` (`n=2`, `sw=2.92, gray=41.2`) → `Box 3` (`n=4`, `sw=3.32, gray=23.2`) → `Box 4` (`n=2`, `sw=3.59, gray=6.5`) → `Box 5` (`n=2`, `sw=3.06, gray=14.0`). Across all 17 segments, vertical position `y` correlates with thicker strokes (`ρ = +0.498, p = 0.0421`) and darker core ink (`ρ = -0.671, p = 0.0032`), tracking the Box 1→4 text pressure/ink-flow increase while text ink contrast stays flat (`p = 0.933`).

---

### 2(d). Forensic 6×–8× Re-Inspection of `L26 [2/Z]UNE` vs. All Four Confirmed `2`s

| Glyph | Line | `H` (px) | `W` (px) | `H/W` | `sw` (px) | Top-bar `x` span | Diagonal Angle | Diag Linear RMS | Bottom-Left Motor Loop + Down-Right Tail? |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2`** (`2PTE`) | L22 | 23 | 15 | 1.53 | 4.00 | `[0.21..1.00]` | `+33.6°` | 2.58 px | **YES** (cursive crossover loop + tail) |
| **`2`** (`29`) | L23 | 20 | 14 | 1.43 | 4.00 | `[0.15..1.00]` | `+25.0°` | 1.92 px | **YES** (cursive crossover loop + tail) |
| **`2`** (`1n2`) | L28 | 18 | 18 | 1.00 | 2.80 | `[0.29..1.00]` | `+35.3°` | 3.23 px | **YES** (cursive crossover loop + tail) |
| **`2`** (`1/2`) | L30 | 17 | ~17* | ~1.00 | 2.80 | `[0.15..0.45]`* | `+46.1°` | 2.66 px | **YES** (cursive crossover loop + tail) |
| **`[2/Z]`** (`[2/Z]UNE`) | L26 | **26** | **22** | 1.18 | 3.40 | `[0.43..1.00]` | `+42.5°` | **1.44 px** | **NO** — sharp `<` corner into flat horizontal base |

*\*On L30 `1/2`, the bottom tail touches Box 4's bottom border (visually verified at 5× magnification to carry the identical bottom-left cursive loop).*

- **Kinematic Verdict on `[2/Z]UNE`:** Every confirmed digit `2` on the page (`4/4`) is produced by an **invariant cursive bottom-left crossover-loop motor program**. `L26 [2/Z]UNE` breaks that `4/4` template completely—executing an unlooped sharp acute `<` corner into a flat baseline at full uppercase height (`26×22 px`, matching `U, N, E`). While an unusually neat unlooped `2` cannot be ruled out with 100% certainty (top bar begins right of the lower-left vertex at `0.43 W`), **block capital `Z` (`ZUNE`, consistent with *zone* or phonetic *June*) is kinematically favored over `2`**.

---

## 3. Overall Physical-Kinematics Synthesis

- **Single writer across both pages** (identical vertical-stroke Sobel slant `+6.71°` vs. `+7.63°`, `p = 0.485`; identical letterform allographs and `n`/`N` split).
- **No evidence of slow visual copying on the 14 bare tags as a class** — `D-W-m-Y mPL XDRLX`, `ACSm`, `InC`, `InG`, `1/2`, `DULmT` (within L18) flow at the same stroke width, spacing, contrast, and slant as endogenous `-E/-SE` text. Only **P1 L04 `AL-PRPPIT XLYPPIY`** stands out visually (taller `+5 px` within-line, `p = 0.0218`, with deliberate serifed `I`s, while maintaining normal pen width and slant).
- **Composition dynamics differ sharply between the two memo sheets:** **P1** is a single controlled, uniformly aligned sitting (`+0.77° ± 0.19°`, zero height drift); **NOTES** shows three distinct baseline-angle & pressure/compression bursts (`Box 1` downward/lighter → `Boxes 2–3` upward/heavier → `L27–31` downward/compressed against the memo-sheet bottom edge), with the 5 enclosures added post-text using the same ballpoint pen in rapid sweeping arcs and the heavily retraced `↑` arrow added last.
