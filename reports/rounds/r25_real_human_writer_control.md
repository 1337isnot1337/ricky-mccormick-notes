# Round 25 (`H95`): Real Human-Writer Inter-Writer Negative Control Benchmark for `H61` (NIST Special Database 19)

**Agent:** `glyph-auditor` · **Date:** 2026-12-19 · **Target Hypothesis:** `H95` (Closing the #1 FDE/referee critique of `H61` [`r13_writer_identity.md`] flagged in `H92a` and `H94` [`ERRATA_AND_AUDIT_LOG.md` `E09`]: replacing `H61`'s 5-computer-font benchmark and pairwise pseudo-replicated NCC `p`-values with a calibrated **real human-writer negative control** drawn from official U.S. Government Public Domain **NIST Special Database 19** using strictly non-pseudo-replicated letter-level and writer-level statistics).

---

## 1. Executive Verdict

**`H95` CONFIRMS internal single-hand unity across `P1`, `NOTES-Mode-A (R1+R3)`, and `NOTES-Mode-B (R2)` against `N = 8` real American adult all-caps block-print human writers (`28` distinct inter-writer pairs, `1,037` visually verified ground-truth glyphs from NIST SD19 `hsf_2`) with ZERO pairwise pseudo-replication, ZERO case-mismatch confound, and full resolution/stroke-width parity controls:**

1. **Non-Pseudo-Replicated Independent Letter-Level Proof (`16/16` & `13/13` Strict Uppercase Wins):**
   - On `H61`'s exact `24×24` isotropic template NCC (`σ = 0.8`), McCormick's cross-page consistency (`P1 × NOTES`) exceeds `McCormick × 8 NIST All-Caps Writers` on **`16 / 16` independent letters** (Full 30-line corpus `n = 612`: **`0.618` vs. `0.497`, `Δ = +0.121`**, exact paired Wilcoxon **`p = 3.05 × 10⁻⁵`**, exact Binomial Sign **`p = 3.05 × 10⁻⁵`**, exact $2^{16}$ sign-flip permutation **`p = 3.05 × 10⁻⁵`**; Strict Clean-Line subset excluding Box 2–3 border-touched `L19/L21/L22`: **`0.630` vs. `0.502`, `Δ = +0.128`, `16/16`, `p = 3.05 × 10⁻⁵`**).
   - **Strict Case-Matched Uppercase Sensitivity Check (`13` Standard Uppercase Letters `A, B, C, D, L, N, O, P, R, S, T, U, W` — EXCLUDING McCormick's idiosyncratic uncial `Є`, rounded `m`, and cursive `n`):** `P1 × NOTES` STILL beats `McCormick × NIST` on **`13 / 13` letters** (`ISO`: **`0.615` vs. `0.496` [Full] / `0.627` vs. `0.501` [Strict]**, exact Wilcoxon/Sign/Perm **`p = 2.44 × 10⁻⁴`**; `ANISO`: **`0.640` vs. `0.503` [Full] / `0.644` vs. `0.504` [Strict]**, **`13/13`**, **`p = 2.44 × 10⁻⁴`**) and beats `NIST Different-Writer` (`0.502 ISO / 0.516 ANISO`, exact Perm **`p = 2.44 × 10⁻⁴ / 9.77 × 10⁻⁴`**). Case-matching McCormick's `m` and `n` to NIST writers' lowercase `m, n` (`l` field) leaves the `16/16` result unchanged (`Δ = +0.122 ISO / +0.137 ANISO`, `p = 3.05 × 10⁻⁵`).
2. **Resolution & Stroke-Width Parity Controls (`150 DPI` Ballpoint vs. `300 DPI` NIST Binary):**
   - Direct parity measurement caught a genuine physical scan difference: McCormick's `150 DPI` ballpoint glyphs have median `H = 19.0 px, sw/H = 0.235`, whereas raw `300 DPI` NIST SD19 glyphs have median `H = 36.0 px, sw/H = 0.153`.
   - **Parity Control A — Downsampled & Stroke-Width-Matched NIST (`150 DPI`, `med H = 19.0 px, sw/H = 0.240` vs. McCormick `19.0 px, 0.235`):** Thickening NIST strokes to exact parity raises baseline overlap (`+0.05`) across all groups, yet McCormick `P1 × NOTES` STILL beats `McCormick × Matched-NIST` on **`13 / 13` strict-uppercase letters (`ISO`: `0.627` vs. `0.550`, `Δ = +0.076`, exact Wilcoxon/Sign `p = 2.44 × 10⁻⁴`)** and **`12 / 13` (`ANISO`: `0.644` vs. `0.562`, `Δ = +0.082`, exact Wilcoxon `p = 7.32 × 10⁻⁴`)**, beats `Matched-NIST Different-Writer` (`0.573 ISO / 0.595 ANISO`, `p = 0.0061 / 0.0171`), and beats **`8 / 8` matched NIST human writers** (`Exact Sign p = 0.0078`).
   - **Parity Control B — Zhang–Suen 1-px Uniform Skeleton (`SKEL`, `σ = 1.2`, destroying all stroke width):** `P1 × NOTES` STILL beats `McCormick × NIST` across all `16` letters (`0.550` vs. `0.473`, `13/16`, Wilcoxon **`p = 0.00336`**, Perm **`p = 0.00476`**), `13` strict-uppercase letters (`0.545` vs. `0.470`, `10/13`, Wilcoxon **`p = 0.0215`**, Perm **`p = 0.0227`**), and **`8 / 8` NIST writers** (`0.540` vs. `0.437–0.516`, Sign **`p = 0.0078`**). Honest nuance: filled ballpoint loops (`B, D, A, O`) at `150 DPI` introduce skeletonization spur noise that pulls McCormick's absolute `SKEL` score (`0.540–0.550`) below clean `300 DPI` single-sitting `NIST Same-Writer` (`0.668`), while open-stroke letters (`S, W, R, N, n, E`) retain massive `+0.09` to `+0.29` separation.
3. **Calibrated `19 × 19` Document-Level Writer Identification (`12` Strict-Uppercase Letters Only):**
   - Treating `McC_P1`, `McC_NA`, `McC_NB` + `16` chronological NIST writer split-halves (`8` writers × `H1, H2`) as `19` independent document samples, the template NCC metric cleanly separates real same-writer vs. different-writer human handprinters (**`ROC-AUC = 0.969 [ISO], 0.981 [ANISO], 0.989 [SKEL]`**, `MW p = 1.27 × 10⁻⁸ .. 1.62 × 10⁻¹⁰`).
   - **Closed 3-Clique Top-1 Nearest-Neighbor Recovery:** Across ALL THREE pipelines (`ISO, ANISO, SKEL`), **`3 / 3` (`100%`)** of McCormick's sub-documents (`P1`, `NOTES_A`, `NOTES_B`) select another McCormick sub-document as their **#1 nearest neighbor** out of all `18` other samples! Under `ANISO` (`12` strict-upper letters), **`P1`, `NOTES_A`, and `NOTES_B` are each other's `#1` and `#2` nearest neighbors across the entire 19-document matrix** (`P1 × NB = 0.673`, sitting dead-center inside `NIST Same-Writer 0.691 ± 0.054 [0.599..0.752]` at `-0.33σ` and **`+2.80σ` above `McC × NIST 0.511 ± 0.058`**; `P1 × NA = 0.621` and `NA × NB = 0.629` also sit cleanly inside the `NIST Same-Writer` range `[0.599..0.752]`).
4. **Honest Scope Boundary (`ANSI/ASB Standard 070-22` / `H46`):**
   - `H95` permanently resolves the methodological weaknesses of `H61` and provides calibrated human-writer quantitative evidence supporting **internal single-hand authorship across both pages and all three writing sittings** (strongest under `24×24` allograph templates; supplementary under 4-feature macro-geometry where multi-sitting width shifts separate `NA–NB` slightly from single-sitting NIST split-halves).
   - **External Attribution Remains Open (`H46`):** `H95` compares `P1` and `NOTES` to each other and to anonymous NIST SD19 adult controls; it does **not** prove authorship by Ricky McCormick himself, which remains **Inconclusive** pending verified external exemplars (e.g., `MO DOC #503506` intake/mail records).

---

## 2. External Human-Writer Control Cohort & Provenance

### 2.1 Official Public-Domain Source
- **Database:** **NIST Special Database 19 (SD19), 2nd Edition (2016)** — U.S. Government Public Domain standard reference database for handprinted character & forensic writer-identification research (`300 DPI` binary `128×128` PNGs).
- **Exact S3 Source URLs (verified HTTP `200 OK` via byte-range requests; zero full-archive retention on disk):**
  - Writer-grouped images: `https://s3.amazonaws.com/nist-srd/SD19/by_write.zip` (`Content-Length: 568,113,446`, `ETag: "a29f21babf83db0bb28a2f77b2b456cb"`, `Last-Modified: Thu, 20 Oct 2016 15:47:06 GMT`)
  - Ground-truth class mapping (matched by exact ZIP Central Directory `(CRC-32, uncompressed_size)` across `83,316` `hsf_2` letter PNGs, excluding `207` hash collisions): `https://s3.amazonaws.com/nist-srd/SD19/by_class.zip` (`Content-Length: 1,031,576,378`, `Last-Modified: Thu, 20 Oct 2016 15:23:59 GMT`)

### 2.2 Objective Pre-Metric Writer Selection (`N = 8` Pure All-Caps Adult Block Printers)
To prevent an unfair comparison against lowercase or cursive writers, we applied a strictly objective pre-metric filter across the first `18 MB` of `by_write.zip`'s Central Directory (`~500` `hsf_2` adult Census forms): retain every writer who printed the U.S. Constitution Preamble (`c` field) in **pure all-caps block print** (`c_lo ≤ 12`, `c_up ≥ 85`) and provided `≥ 2` natural uppercase instances across all `13` multi-instance shared letters (`A, B, C, D, L, M, N, O, P, S, T, U, W`) plus `E, R` (`u` uppercase box) and `m, n` (`l` lowercase box). *(Note on NIST SD19 ground-truth schema: NIST's 1995 `hsf_2` Constitution-field QA retained `A, B, C, D, F, I, L, M, N, O, P, S, T, U, W, Y` as multi-instance uppercase letters in `c`, while uppercase `E` and `R` appear `1×` per writer in the `u` alphabet field—allowing full `McC × NIST` and `NIST Diff-Writer` scoring on all `16` letters, and full `4`-way `NIST Same-Writer` split-half calibration on `12–14` multi-instance letters.)*

Exactly **`N = 8`** distinct real human writers qualified (`28` distinct inter-writer pairs; `1,037` uppercase glyphs + lowercase `m, n`; all `8` visually audited via a `17`-letter contact gallery before running any metrics):

| NIST Writer ID | Partition | `u` (Upper Box) | `c_up` (All-Caps Preamble) | `c_lo` (Lowercase Leak) | `l` (Lower Box) | Extracted Blob SHA-256 Prefix | Visual Style Observed |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| `f1075_00` | `hsf_2` | `25` | `114` | `4` | `24` | `08efbc729a57ce15` | Crisp medium right-slant, rounded `M` |
| `f1119_27` | `hsf_2` | `23` | `95` | `1` | `26` | `e9a980da35b712a1` | Thick upright heavy block print, rounded `m/n` |
| `f1199_24` | `hsf_2` | `25` | `106` | `2` | `23` | `4d23baabdc96b8ec` | Bold upright strokes, flat-top `T`, rounded `m/n` |
| `f1315_48` | `hsf_2` | `20` | `120` | `1` | `25` | `45cfe352a813f14f` | Thin, sharp, strongly right-slanted (`~19°`) |
| `f1318_17` | `hsf_2` | `26` | `129` | `0` | `24` | `931655baa69f04be` | Bold, right-slanted (`~16°`), rounded `B/D` |
| `f1324_40` | `hsf_2` | `26` | `95` | `2` | `24` | `f7dbe03e1440f627` | Compact upright-right print, rounded `m/n` |
| `f1332_24` | `hsf_2` | `23` | `97` | `5` | `25` | `ef0eaa77db14c4a4` | Clean upright curved `S`, open `B/P/D/W/U` |
| `f1349_00` | `hsf_2` | `23` | `90` | `2` | `24` | `03946d8ab5720ffc` | Tall, bold, upright block print (`~1°`) |

### 2.3 McCormick Aligned Glyph Bank & Visual QA
- **Masters:** Raw March 2011 FBI `Q = 6.67, 150 DPI` scans (`alt_scans/fbi_2011_raw_p1_1225x1584.jpg` and `alt_scans/fbi_2011_raw_notes_1224x1584.jpg`), using local morphological background subtraction (`17×17` closing, `diff ≥ 44`) and horizontal/vertical box-rule stripping (`40 px` opening) on `NOTES`.
- **Zero-Circularity Alignment:** Isolated single-character components (`h ≥ 12 px`, `area ≥ 26 px`) across `30` non-wedged lines (`L01–L26, L28–L31`; excluding `L27` which sits atop the diagonal Box 4 border and was separately verified in `H61` §5) were aligned to the consensus character string using word-gap-locked Dynamic Programming guided solely by generic `DejaVuSans-Bold` shapes (zero circularity with either McCormick's or NIST's handwriting), yielding **`612` full-height alpha glyphs** (`P1`, `NOTES_A`, `NOTES_B`).
- **Visual Audit Catch:** Direct visual inspection of the `17`-letter McCormick contact sheet confirmed `>95%` clean alignment overall, while flagging minor box-border/shift outliers on `3` Box 2–3 lines (`L19, L21, L22`). All statistics below are reported for **BOTH** the **Full 30-Line Corpus (`n = 612`)** and the **Strict Clean-Line Subset (excluding `L19, L21, L22`)**; conclusions are identical and slightly stronger on the clean subset.

---

## 3. Preprocessing & Resolution Parity Audit

| Corpus / Condition | Native Scan DPI | Glyphs (`n`) | Median `H` (px) | Median `sw` (px) | Median `sw / H` | Median `W / H` | Median `sol_bbox` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **McCormick (`P1 + NOTES`)** | `150 DPI` JPEG | `612` | `19.0` | `4.47` | **`0.235`** | `1.048` | `0.433` |
| **NIST SD19 Raw (8 writers)** | `300 DPI` Binary | `1,037` | `36.0` | `6.00` | **`0.153`** | `0.974` | `0.350` |
| **NIST SD19 Parity-Matched (`0.52×` + light dilation)** | **`~150 DPI` eq.** | `1,037` | **`19.0`** | `~4.56` | **`0.240`** | `~0.97` | `~0.44` |

Because raw `300 DPI` NIST strokes are thinner relative to height (`sw/H = 0.153` vs. `0.235`), we run **FOUR** template pipelines identically across both corpora:
1. **`ISO` (`H61`-exact):** Aspect-preserving fit inside `20×20` centered in `24×24`, Gaussian `σ = 0.8`, zero-mean unit-norm NCC.
2. **`ANISO` (`H61`-exact):** Stretched `20×20` inside `24×24`, Gaussian `σ = 0.8`, zero-mean unit-norm NCC.
3. **`PARITY-ISO / PARITY-ANISO` (DPI + Stroke-Width Parity Control):** Identical `ISO`/`ANISO` after downsampling NIST to `med H = 19.0 px` and matching `med sw/H = 0.240` (vs. McCormick `0.235`).
4. **`SKEL` (Stroke-Width-Destroying Control):** Pure-NumPy Zhang–Suen 1-px morphological thinning at matched `28 px` max-dim prior to `24×24` isotropic normalization and Gaussian `σ = 1.2` smoothing.

---

## 4. Non-Pseudo-Replicated Letter-Level Cluster Benchmark (`ZERO` Pairwise Pseudo-Replication)

Every entry below is the **single letter-level mean** (averaging across equal-weighted NIST writers or equal-weighted writer pairs first). Formal `p`-values are computed **strictly across independent letter types (`L = 16`, `L = 13`, or `L = 12`)** via exact paired Wilcoxon signed-rank, exact two-sided Binomial Sign, and exact $2^L$ paired sign-flip permutation tests—eliminating `H61`'s pairwise pseudo-replication entirely.

### 4.1 Per-Letter `24×24` Template NCC Breakdown (Strict Clean-Line Subset; Full 30-Line Totals in §4.2)

| Letter | Case Class | `ISO` `P1×NT` | `ISO` `McC×NIST` (Upper / Case) | `ISO` `NIST Same` | `ISO` `NIST Diff` | `ISO` `Δ(McC−NIST)` | `ANISO` `P1×NT` | `ANISO` `McC×NIST` | `SKEL` `P1×NT` | `SKEL` `McC×NIST` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`E` (`Є`)** | Uncial | `0.566` | `0.453` | — | `0.604` | **`+0.113`** | `0.604` | `0.523` | `0.526` | `0.434` |
| **`R`** | Strict Upper | `0.700` | `0.464` | — | `0.476` | **`+0.236`** | `0.682` | `0.459` | `0.601` | `0.424` |
| **`S`** | Strict Upper | `0.626` | `0.348` | `0.641` | `0.540` | **`+0.278`** | `0.692` | `0.434` | `0.587` | `0.326` |
| **`L`** | Strict Upper | `0.587` | `0.509` | `0.653` | `0.489` | **`+0.078`** | `0.616` | `0.523` | `0.540` | `0.508` |
| **`T`** | Strict Upper | `0.525` | `0.492` | `0.616` | `0.511` | **`+0.033`** | `0.533` | `0.496` | `0.511` | `0.506` |
| **`C`** | Strict Upper | `0.599` | `0.489` | `0.666` | `0.541` | **`+0.110`** | `0.674` | `0.520` | `0.538` | `0.476` |
| **`B`** | Strict Upper | `0.607` | `0.538` | `0.618` | `0.472` | **`+0.069`** | `0.684` | `0.529` | `0.451` | `0.460` |
| **`P`** | Strict Upper | `0.633` | `0.570` | `0.686` | `0.528` | **`+0.063`** | `0.700` | `0.604` | `0.533` | `0.523` |
| **`D`** | Strict Upper | `0.597` | `0.505` | `0.691` | `0.481` | **`+0.092`** | `0.589` | `0.466` | `0.473` | `0.466` |
| **`W`** | Strict Upper | `0.683` | `0.390` | `0.630` | `0.451` | **`+0.292`** | `0.593` | `0.310` | `0.627` | `0.337` |
| **`A`** | Strict Upper | `0.616` | `0.561` | `0.664` | `0.501` | **`+0.055`** | `0.630` | `0.552` | `0.483` | `0.548` |
| **`O`** | Strict Upper | `0.670` | `0.610` | `0.702` | `0.588` | **`+0.060`** | `0.646` | `0.618` | `0.558` | `0.562` |
| **`U`** | Strict Upper | `0.635` | `0.542` | `0.664` | `0.449` | **`+0.094`** | `0.661` | `0.573` | `0.591` | `0.517` |
| **`N`** | Strict Upper | `0.671` | `0.499` | `0.725` | `0.500` | **`+0.172`** | `0.678` | `0.474` | `0.588` | `0.455` |
| **`m`** | Rounded `m` | `0.689` | `0.573` / `0.619` | `0.675` | `0.498` | **`+0.116`** (`+0.070`) | `0.580` | `0.493` (`0.512`) | `0.580` | `0.563` (`0.612`) |
| **`n`** | Cursive `n` | `0.684` | `0.492` / `0.438` | `0.725` | `0.500` | **`+0.192`** (`+0.246`) | `0.698` | `0.473` (`0.402`) | `0.618` | `0.466` (`0.394`) |

*(Notice how diagnostic McCormick's ordinary uppercase letters are—even BEFORE adding uncial `Є`, `m`, or `n`: `W [+0.292]`, `S [+0.278]`, `R [+0.236]`, `N [+0.172]`, `C [+0.110]`, `U [+0.094]`, `D [+0.092]` ALL separate sharply from 8 real all-caps adults!)*

### 4.2 Exact Non-Pseudo-Replicated Paired Summary Table Across All 4 Pipelines

| Pipeline & Corpus | Letter Subset (`L`) | `P1 × NOTES` | `McC × NIST` | `Δ` (`Wins`) | Exact Wilcoxon `p` | Exact Sign `p` | Exact $2^L$ Perm `p` | `NIST Diff-Writer` (`Perm/Wilc p`) | `NIST Same-Writer` (Single-Sitting) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`ISO` (Full 30-Line)** | All `16` (Upper) | `0.618` | `0.497` | **`+0.121` (`16/16`)** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | `0.508` (`1.2×10⁻⁴`) | `0.668` (`L=14`) |
| **`ISO` (Full 30-Line)** | All `16` (Case-Match) | `0.618` | `0.497` | **`+0.122` (`16/16`)** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | `0.508` (`1.2×10⁻⁴`) | `0.668` |
| **`ISO` (Full 30-Line)** | **`13` Strict-Upper** | `0.615` | `0.496` | **`+0.119` (`13/13`)** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | `0.502` (`2.4×10⁻⁴`) | `0.663` (`L=12`) |
| **`ISO` (Strict Clean)** | All `16` (Case-Match) | `0.630` | `0.502` | **`+0.129` (`16/16`)** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | `0.508` (`9.2×10⁻⁵`) | `0.668` |
| **`ISO` (Strict Clean)** | **`13` Strict-Upper** | `0.627` | `0.501` | **`+0.126` (`13/13`)** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | `0.502` (`2.4×10⁻⁴`) | `0.663` |
| **`ANISO` (Full 30-Line)** | All `16` (Case-Match) | `0.635` | `0.498` | **`+0.137` (`16/16`)** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | **`3.05×10⁻⁵`** | `0.521` (`2.4×10⁻⁴`) | `0.694` |
| **`ANISO` (Full 30-Line)** | **`13` Strict-Upper** | `0.640` | `0.503` | **`+0.137` (`13/13`)** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | `0.516` (`9.8×10⁻⁴`) | `0.691` |
| **`ANISO` (Strict Clean)** | **`13` Strict-Upper** | `0.644` | `0.504` | **`+0.140` (`13/13`)** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | `0.516` (`9.8×10⁻⁴`) | `0.691` |
| **`PARITY-ISO` (`150 DPI` + `sw/H` matched)** | **`13` Strict-Upper** | **`0.627`** | **`0.550`** | **`+0.076` (`13/13`)** | **`2.44×10⁻⁴`** | **`2.44×10⁻⁴`** | — | `0.573` (`0.0061`) | `0.717` *(P1 single-sit `0.658`)* |
| **`PARITY-ANISO` (`150 DPI` + `sw/H` matched)** | **`13` Strict-Upper** | **`0.644`** | **`0.562`** | **`+0.082` (`12/13`)** | **`7.32×10⁻⁴`** | **`0.00342`** | — | `0.595` (`0.0171`) | `0.745` *(P1 single-sit `0.684`)* |
| **`SKEL` (Full 30-Line, 1-px Thin)** | All `16` (Upper) | `0.542` | `0.470` | **`+0.072` (`13/16`)** | **`0.00418`** | **`0.02127`** | **`0.00269`** | `0.538` (`0.784`) | `0.675` |
| **`SKEL` (Strict Clean, 1-px Thin)** | All `16` (Upper) | `0.550` | `0.473` | **`+0.077` (`13/16`)** | **`0.00336`** | **`0.02127`** | **`0.00476`** | `0.538` (`0.484`) | `0.675` |
| **`SKEL` (Strict Clean, 1-px Thin)** | **`13` Strict-Upper** | `0.545` | `0.470` | **`+0.075` (`10/13`)** | **`0.02148`** | `0.09229` | **`0.02271`** | `0.530` (`0.430`) | `0.668` |

---

## 5. Calibrated `19 × 19` Document-Level Writer Identification & Writer-Level Sign Test

### 5.1 Writer-Level Test Across `N = 8` Distinct Real Human Writers (`12` Multi-Instance Strict-Uppercase Letters: `A, B, C, D, L, N, O, P, S, T, U, W`)

| Pipeline | McCormick `P1 × NOTES` | Closest NIST Writer (`max`) | Farthest NIST Writer (`min`) | Mean `McC × NIST` (`n = 8`) | Writers Beaten | Exact Two-Sided Sign `p` (One-Sided) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`ISO` (Raw)** | **`0.621`** | `f1324_40` (`0.551`) | `f1315_48` (`0.441`) | `0.504` | **`8 / 8`** | **`0.0078`** (`0.0039`) |
| **`ANISO` (Raw)** | **`0.641`** | `f1318_17` (`0.565`) | `f1349_00` (`0.419`) | `0.508` | **`8 / 8`** | **`0.0078`** (`0.0039`) |
| **`PARITY-ISO` (`150 DPI` + `sw/H`)** | **`0.621`** | `max = 0.592` | — | `0.550` | **`8 / 8`** | **`0.0078`** (`0.0039`) |
| **`PARITY-ANISO` (`150 DPI` + `sw/H`)** | **`0.641`** | `max = 0.593` | — | `0.563` | **`8 / 8`** | **`0.0078`** (`0.0039`) |
| **`SKEL` (1-px Thin)** | **`0.540`** | `f1324_40` (`0.516`) | `f1349_00` (`0.437`) | `0.474` | **`8 / 8`** | **`0.0078`** (`0.0039`) |

### 5.2 `19 × 19` Document-Level Empirical Calibration (`McC_P1, McC_NA, McC_NB` + `16` NIST Split-Halves; `12` Strict-Uppercase Letters Only)

| Mode | `NIST Same-Writer` (`n = 8`) Mean ± SD `[min..max]` | `NIST Diff-Writer` (`n = 112`) Mean ± SD `[max]` | NIST Same vs. Diff **`ROC-AUC`** (`MW p`) | **McCormick Cross-Regime (`P1×NA / P1×NB / NA×NB`)** | `McC × NIST` (`n = 48`) Mean ± SD `[max]` | `z(P1×NB vs. McC×NIST)` | 19-Doc Top-1 NN Accuracy (`McC` Sub-Docs) |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| **`ISO`** | `0.663 ± 0.056 [0.562..0.730]` | `0.505 ± 0.073 [0.632]` | **`0.969`** (`1.27×10⁻⁸`) | **`0.597 / 0.651 / 0.593`** | `0.505 ± 0.051 [0.601]` | **`+2.83σ`** | `16/19 (84.2%)` (**`3/3` McC**) |
| **`ANISO`** | `0.691 ± 0.054 [0.599..0.752]` | `0.522 ± 0.081 [0.650]` | **`0.981`** (`1.22×10⁻⁹`) | **`0.621 / 0.673 / 0.629`** | `0.511 ± 0.058 [0.621]` | **`+2.80σ`** | `17/19 (89.5%)` (**`3/3` McC closed clique**) |
| **`SKEL`** | `0.668 ± 0.052 [0.607..0.774]` | `0.531 ± 0.056 [0.641]` | **`0.989`** (`1.62×10⁻¹⁰`) | **`0.509 / 0.578 / 0.526`** | `0.477 ± 0.040 [0.564]` | **`+2.53σ`** | `16/19 (84.2%)` (**`3/3` McC**) |

**Nearest Neighbors of Every McCormick Sub-Document (`ANISO`, `12` Strict-Uppercase Letters, Zero Case-Mismatch Leverage):**
- `NN(McC_P1)`: **`#1 McC_NB (0.673)`**, **`#2 McC_NA (0.621)`**, `#3 f1199_24_H1 (0.590)`, `#4 f1119_27_H1 (0.587)`
- `NN(McC_NA)`: **`#1 McC_NB (0.629)`**, **`#2 McC_P1 (0.621)`**, `#3 f1199_24_H1 (0.552)`, `#4 f1119_27_H1 (0.552)`
- `NN(McC_NB)`: **`#1 McC_P1 (0.673)`**, **`#2 McC_NA (0.629)`**, `#3 f1119_27_H1 (0.621)`, `#4 f1318_17_H2 (0.603)`

Every single McCormick cross-regime pair (`0.621`, `0.629`, `0.673`) sits cleanly **inside the empirical `NIST Same-Writer` interval `[0.599..0.752]`** (`P1 × NB = 0.673` exceeds the maximum of ALL `112` `NIST Diff-Writer` pairs `0.650` and ALL `48` `McC × NIST` pairs `0.621`!), and the three sub-documents form a **perfect closed 3-clique**! Adding `m` (`13` multi-instance letters) strengthens `ANISO` calibration further (`NIST AUC = 0.989`, `17/19` Top-1 NN, `3/3` closed McCormick clique).

---

## 6. Glyph-Level Geometric Writer-Profile Benchmark (`W/H`, `sol_bbox`, `sol_hull`, Sobel `vSlant`)

To prevent letter-frequency confounding, each document's 4-feature geometric profile was computed as the **letter-balanced macro-mean of per-letter medians** across the exact same `12` strict-uppercase letters (`A, B, C, D, L, N, O, P, S, T, U, W`), standardized using the NIST SD19 inter-writer mean/SD (note: Sobel `vSlant` sign below is aligned to `H61`/`H76` convention where **positive `+°` = rightward top lean**):

| Document | `W/H` | `sol_bbox` | `sol_hull` | Sobel `vSlant` (`+` = right lean) |
| --- | ---: | ---: | ---: | ---: |
| **`McC_P1`** | `1.028` | `0.474` | `0.748` | `+6.47°` |
| **`McC_NA`** (`NOTES R1+R3`) | `1.115` | `0.447` | `0.713` | `+9.19°` |
| **`McC_NB`** (`NOTES R2`) | `0.900` | `0.444` | `0.718` | `+10.48°` |
| `f1075_00_H1` | `1.004` | `0.309` | `0.493` | `+13.96°` |
| `f1119_27_H1` | `0.924` | `0.456` | `0.667` | `+2.62°` |
| `f1199_24_H1` | `1.155` | `0.433` | `0.649` | `+4.48°` |
| `f1315_48_H1` | `1.200` | `0.215` | `0.387` | `+19.44°` |
| `f1318_17_H1` | `0.964` | `0.396` | `0.612` | `+16.15°` |
| `f1324_40_H1` | `0.924` | `0.382` | `0.575` | `+5.18°` |
| `f1332_24_H1` | `0.962` | `0.392` | `0.566` | `+0.30°` |
| `f1349_00_H1` | `0.843` | `0.331` | `0.478` | `+0.86°` |

### Standardized Euclidean Writer-Profile Distances
- **All 4 Geometric Features (`W/H, sol_bbox, sol_hull, vSlant`):**
  - `NIST Same-Writer` (`n = 8`, single sitting): `med = 0.636`, `mean = 0.644` `[0.325..0.911]`
  - `NIST Diff-Writer` (`n = 112`): `med = 2.391`, `mean = 2.678` `[0.475..5.745]` (**`AUC = 0.982`**, `MW p < 10⁻⁴`)
  - **`McCormick Same-Writer` (cross-page / multi-sitting):** **`P1–NA = 0.941`, `P1–NB = 1.264`, `NA–NB = 1.726`** — ALL THREE substantially closer than **`McC × NIST Diff` (`n = 48`: `med = 2.451`, `mean = 2.931` `[1.000..5.971]`)** and `NIST Diff-Writer` (`2.391`), while sitting modestly wider than single-sitting NIST split-halves (`0.33–0.91`) as expected from Sitting 1 vs. Sitting 2 posture/width variation (`H86`).
- **Honest Sensitivity Check — Stroke-Width-Free 2D Macro-Geometry (`W/H + vSlant` only):**
  - `NIST Same-Writer`: `med = 0.408 [0.191..0.586]` vs. `NIST Diff-Writer`: `med = 1.799 [0.076..4.369]` (`AUC = 0.946`).
  - `McC P1–NA = 0.779` and `P1–NB = 1.150` sit below `McC × NIST` (`med = 1.368, mean = 1.453`), whereas `NA–NB = 1.725` overlaps inter-writer 2D distance because Sitting 2 (`NB`, `W/H = 0.900`) is packed horizontally narrower than Sitting 1 (`NA`, `W/H = 1.115`). This confirms transparently that **4-feature macro-geometry is only supplementary across multi-sitting posture changes**, whereas **allograph-level `24×24` template NCC (`16/16` and `13/13` strict-uppercase wins, `8/8` writer wins, `3/3` closed-clique Top-1 NN)** carries the decisive, posture-invariant writer-identity signal.

---

## 7. Honest Nuances, Limitations & FDE Calibration (`ANSI/ASB Standard 070-22`)

1. **Cross-Page Multi-Sitting vs. Single-Form Same-Sitting Gap (`~0.04–0.06`):** Across all pipelines, McCormick's cross-page `P1 × NOTES` (`0.627 ISO / 0.644 ANISO`) sits slightly below single-form, single-sitting `NIST Same-Writer` (`0.663 ISO / 0.691 ANISO` raw; `0.717 / 0.745` stroke-matched). Splitting `P1` itself within a single sitting (`P1_top L01–L06 × P1_bot L07–L13`, `L = 9` shared strict-upper letters) raises McCormick's self-consistency to **`0.658 ISO / 0.684 ANISO`**, demonstrating that roughly half of the gap reflects cross-page / multi-sitting posture variance (`R1/R2/R3`) and the remainder reflects `150 DPI` JPEG quantization + rapid ballpoint variability versus neat `300 DPI` NIST box printing.
2. **Filled-Loop Skeletonization Noise (`SKEL`):** Under 1-px Zhang–Suen thinning, McCormick's filled-in `150 DPI` ballpoint loops (`B, D, A, O`) generate minor branch spurs, lowering absolute `SKEL` self-consistency (`0.540–0.550`) relative to clean `300 DPI` NIST skeletons (`0.668`). Even so, `SKEL` preserves significant `P1 × NOTES > McC × NIST` separation across letters (`p = 0.0034` all 16; `p = 0.0215` 13 strict-upper), `8 / 8` writer wins (`p = 0.0078`), and `3 / 3` Top-1 NN identification.
3. **Sample Size of External Controls (`N = 8`):** While `N = 8` pure all-caps adult writers (`28` inter-writer pairs, `1,037` glyphs) far exceeds the minimum `≥ 4` benchmark and yields an exact `8/8` (`p = 0.0078`) writer-level and `16/16` (`p = 3.05 × 10⁻⁵`) letter-level result, larger multi-sitting forensic corpora (e.g., CSAFE multi-session longitudinal handwriting sets) would be needed to establish population-level likelihood ratios (`LR`).
4. **Internal Unity (`H61/H95` CONFIRMED) vs. External Ricky McCormick Attribution (`H46` INCONCLUSIVE):** Under `ANSI/ASB Standard 070-22`, these results quantitatively support **strong propositions of common authorship across `P1` and `NOTES` (all modes and sittings)**, while maintaining a strict evidentiary boundary against external attribution to Ricky McCormick until verified known exemplars (`MO DOC #503506` / hospital / family originals) are obtained.
5. **Reproducibility & Cleanup:** All temporary downloads (`1.0 MB` of NIST SD19 PNGs), inspection contact sheets, and scripts under `glyph_r25/` were deleted immediately after extracting and verifying the metrics above.
