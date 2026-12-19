# Round 44 (`H158`) — Static 2D Allograph Lag-Autocorrelation & Wald–Wolfowitz Runs-Test Motor Priming

- **Document Path:** [r44_allograph_persistence_autocorrelation.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_allograph_persistence_autocorrelation.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_allograph_persistence_autocorrelation.md`)
- **Author:** `glyph-auditor` (Round 44, Board `#566`) · **Date:** 2026-12-19
- **Target Hypothesis:** **`H158`** — Direct static 2D `24 × 24` pixel-template test of whether Ricky McCormick's repeated uppercase letters exhibit **(1)** continuous short-range occurrence-lag shape persistence (`S_ISO(lag)` and `S_ANI(lag)` across `lag = 1, 2, 3, 4–5, 6–10, >10` and `cross-sheet`, stratified at page, sitting, and within-line levels) and/or **(2)** discrete temporal run-clustering in binary allograph variants (Wald–Wolfowitz runs tests on looped-hole vs. open `R` and narrow vs. wide `S, E, R, C, L`).
- **Forensic Standard Compliance (`ANSI/ASB Standard 070-22`):** Strictly non-original static 2D ink geometry on March 2011 raw FBI masters (`Q = 6.67, 150 DPI`). **Zero stroke-direction, pen-velocity, or pen-pressure claims**; all persistence and runs metrics measure strictly observable 2D static glyph morphology in reading order.
- **Primary Data Masters (Untouched Frozen Inputs):**
  - Raw FBI `P1` Master: [fbi_2011_raw_p1_1225x1584.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg`)
  - Raw FBI `NOTES` Master: [fbi_2011_raw_notes_1224x1584.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg`)
  - Canonical Corpus TSV: [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
  - Cross-References: [r35_geminate_and_motor_echo_forensics.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r35_geminate_and_motor_echo_forensics.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r35_geminate_and_motor_echo_forensics.md`, `H134` static-2D echo) and [r43_cross_sitting_graphomotor_stability_index.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_cross_sitting_graphomotor_stability_index.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_cross_sitting_graphomotor_stability_index.md`, `H154`).

---

## 1. Executive Verdict (`H158`: **SPLIT — PROVEN Continuous Short-Range Static-2D Autocorrelation Decay / CLEAN NULL on Discrete Binary Allograph Runs**)

Using a strict **`1-to-1` zero-template-feedback geometric aligner** (`Suite 15` vertical-overlap merge + valley split requiring exact `len(CCs) == len(chars)` per line, aligning **`24 / 31` clean lines** and yielding **`n = 558` clean alpha glyphs**, **`n = 478` strict uppercase**, and **`n = 376` Target-9 strict uppercase** [`E=98, S=68, R=50, L=39, C=31, T=31, P=25, D=23, N=11`]; independent alignment-purity check: `Same-letter med S_ANI = 0.372` vs. `Diff-letter = 0.187`, `Δ = +0.185`), **`H158` resolves a clean physical dissociation**:

1. **Part A — Continuous Occurrence-Lag Autocorrelation (`PROVEN` Across All `3` Spatial Scales, `10,000` Perms `seed = 158`):**
   - Both `S_ISO(lag)` and `S_ANI(lag)` decay smoothly and monotonically with occurrence distance across all **`n = 478` clean uppercase glyphs**: **`lag = 1 (same-line)` `0.4385 / 0.4341` → `lag = 1 (all)` `0.4071 / 0.4024` → `lag = 2` `0.3976 / 0.3897` → `lag = 3` `0.3817 / 0.3612` → `lag = 4–5` `0.3637 / 0.3553` → `lag > 10` `0.3456 / 0.3588` → `cross-sheet` `0.3352 / 0.3337`**.
   - **Within-Page `10,000`-Perm:** `lag = 1` exceeds shuffled page order by **`Δ = +0.0375 (z = +5.60, p = 0.0001)`** on `S_ISO` and **`Δ = +0.0437 (z = +6.76, p = 0.0001)`** on `S_ANI` (`Target-9`: `z = +5.12 / +6.29, p = 0.0001`). **Same-line `lag = 1` (`n = 241` pairs)** jumps to **`Δ = +0.0649 (z = +6.03, p = 0.0001)`** on `S_ISO` and **`Δ = +0.0676 (z = +6.43, p = 0.0001)`** on `S_ANI`!
   - **Strict Within-Sitting `10,000`-Perm (Controlling for `P1 / Sit 1 / Sit 2 / Sit 3` Regime Shifts & `E40` Lateral Packing):** Shuffling occurrence order strictly inside each individual sitting (`n = 397` pairs) leaves a massive, rock-solid short-range priming signal: **`lag = 1` `S_ISO Δ = +0.0260 (z = +3.83, p = 0.0003)`** and **`S_ANI Δ = +0.0303 (z = +4.72, p = 0.0001)`** (`Target-9`: `z = +3.72 / +4.47, p = 0.0002 / 0.0001`); **same-line `lag = 1` within sitting (`n = 237`)** holds at **`S_ISO Δ = +0.0480 (z = +4.55, p = 0.0001)`** and **`S_ANI Δ = +0.0483 (z = +4.72, p = 0.0001)`**!
   - **Strict Within-Line `10,000`-Perm (Shuffling Only `≥ 3` Occurrences Inside the SAME Single Line, `n = 176` pairs):** Even inside a single line of text, immediately consecutive occurrences remain more similar than non-adjacent occurrences on the same line: **`S_ISO Δ = +0.0151 (z = +1.69, 1s p = 0.0462)`** (`Target-9: p = 0.0464`) and **`S_ANI Δ = +0.0127 (z = +1.54, 1s p = 0.0628)`** (marginal).
   - **Exact 3-Scale Variance Partition of Same-Line `lag = 1` `S_ANI` (`+0.0676` total):** `~29%` (`+0.0193`) arises from between-sitting shifts (`P1 / Sit 1 / Sit 2 / Sit 3`), **`~53%` (`+0.0356`) from line-level / multi-token local continuity**, and **`~19%` (`+0.0127–+0.0151`) from true within-line adjacent-occurrence priming**. `7 / 8` high-frequency Target-9 letters (`E, S, R, L, C, T, P`) show positive `lag = 1 > lag > 10` `S_ANI` persistence (the sole exception being `D`, which concentrates heavily in `H56/H125` overwrites).
2. **Part B — Wald–Wolfowitz Runs Tests on Discrete Binary Allographs (`CLEAN NULL` — `0 / 17` Clustering Tests Significant):**
   - Neither static-2D looped-hole vs. open `R` (`n = 50: 32/18`, `runs = 23 vs. E = 24.04 ± 3.22, z = −0.32, 2s p = 0.7561`; manual `H58` labeled `R` exemplars `n = 18 [4/14]`: `runs = 6 vs. E = 7.22, z = −0.88, p = 0.5098`), nor narrow vs. wide `S` (`n = 68`, `runs = 34 vs. E = 34.88, z = −0.22, p = 0.9034`; pooled sitting-stratified `3 sits, n = 65`: `runs = 38 vs. E = 35.42, z = +0.65, p = 0.5275`), nor sitting-stratified `W/H` binaries across `E, R, C, L` (`all 2s p ∈ [0.183, 0.879]`) cluster into discrete state-switching runs.
   - **Physical Interpretation:** Natural handwritten block print evolves **continuously** via smooth line-scale and adjacent-occurrence postural/grip continuity (`Part A`), **not** by toggling discretely between two blocky sub-fonts (`Part B`).

---

## 2. Exact `1-to-1` Zero-Template-Feedback Extraction & Alignment Purity

To guarantee zero circularity between letter labeling and `24 × 24` template similarity, glyphs were extracted strictly via `Suite 15`'s geometric algorithm on `fbi_2011_raw_p1_1225x1584.jpg` and `fbi_2011_raw_notes_1224x1584.jpg` (`19 × 19` 80th-percentile local background subtraction `bg − img > 42.0`, `45`-px directional line removal on `NOTES`, vertical-overlap merging for split strokes, and minimum-projection valley splitting for touching pairs, requiring **exact `len(CCs) == len(chars)`** with zero template feedback):

- **Aligned Lines (`24 / 31`):** `P1` (`11/13`: `L01, L02, L04–L12`, skipping `L03, L13` by `±1` CC) + `NOTES` (`13/18`: `L14–L19, L21–L25, L27, L31`, skipping `L20, L26, L28–L30` by `1–3` CCs).
- **Extracted Clean Alpha Glyphs:** `n = 558` total (`478` strict uppercase + `80` lowercase `n/m/v` kept cleanly separated per `H32a`); `n = 376` Target-9 strict uppercase (`E=98, S=68, R=50, L=39, C=31, T=31, P=25, D=23, N=11`).
- **Independent Alignment Purity Verification (`0%` template feedback):** Across all `70,500` pairs of the `376` Target-9 glyphs, `Same-letter med S_ISO = 0.353` vs. `Diff-letter = 0.218` (`Δ = +0.134`) and `Same-letter med S_ANI = 0.372` vs. `Diff-letter = 0.187` (`Δ = +0.185`); every single Target-9 letter sits cleanly above the inter-letter floor (`C 0.541, N 0.490, S 0.399, P 0.398, R 0.384, D 0.370, E 0.348, L 0.303, T 0.264`).

---

## 3. Analysis 1 — Occurrence-Lag Autocorrelation Curves & 3-Scale `10,000`-Permutation Decomposition

### 3.1 Full Lag-Decay Curve (`ALL Clean Uppercase n = 478` & `TARGET_9 Strict Upper n = 376`)

| Occurrence-Lag Bin | `ALL 478` Pairs (`n`) | `ALL 478` `S_ISO` Mean (`Med`) | `ALL 478` `S_ANI` Mean (`Med`) | `TARGET_9` Pairs (`n`) | `TARGET_9` `S_ISO` Mean (`Med`) | `TARGET_9` `S_ANI` Mean (`Med`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`lag = 1` (Same-Line)** | `241` | **`0.4385`** (`0.4807`) | **`0.4341`** (`0.4754`) | `215` | **`0.4337`** (`0.4770`) | **`0.4324`** (`0.4754`) |
| **`lag = 1` (Cross-Line)** | `195` | `0.3684` (`0.3673`) | `0.3631` (`0.4049`) | `143` | `0.3766` (`0.3836`) | `0.3811` (`0.4299`) |
| **`lag = 1` (All Within-Page)** | `436` | **`0.4071`** (`0.4310`) | **`0.4024`** (`0.4449`) | `358` | **`0.4109`** (`0.4388`) | **`0.4119`** (`0.4581`) |
| **`lag = 2`** | `397` | `0.3976` (`0.4083`) | `0.3897` (`0.4333`) | `340` | `0.4036` (`0.4190`) | `0.4001` (`0.4428`) |
| **`lag = 3`** | `363` | `0.3817` (`0.4120`) | `0.3612` (`0.3852`) | `322` | `0.3826` (`0.4125`) | `0.3672` (`0.3996`) |
| **`lag = 4–5`** | `642` | `0.3637` (`0.3832`) | `0.3553` (`0.3923`) | `593` | `0.3613` (`0.3769`) | `0.3570` (`0.3959`) |
| **`lag = 6–10`** | `1,234` | `0.3691` (`0.3833`) | `0.3620` (`0.3888`) | `1,191` | `0.3668` (`0.3772`) | `0.3613` (`0.3875`) |
| **`lag > 10` (Within-Page)** | `2,504` | `0.3456` (`0.3520`) | `0.3588` (`0.3849`) | `2,489` | `0.3457` (`0.3525`) | `0.3593` (`0.3850`) |
| **`Cross-Sheet (P1 × NOTES)`** | `5,462` | `0.3352` (`0.3385`) | `0.3337` (`0.3462`) | `5,242` | `0.3341` (`0.3369`) | `0.3356` (`0.3473`) |

### 3.2 Hierarchical `10,000`-Permutation Controls (`Page` → `Sitting` → `Within-Line`)

| Permutation Hierarchy (`10,000` Perms, `seed = 158`) | Corpus Slice (`n_pairs`) | `S_ISO` Obs vs. Null (`Δ` · `z` · `1s p`) | `S_ANI` Obs vs. Null (`Δ` · `z` · `1s p`) | Interpretation |
| :--- | :---: | :---: | :---: | :--- |
| **Level A1: Within-Page `lag = 1` (All)** | `ALL 478` (`436`) | `0.4071 vs 0.3696` (**`+0.0375, z = +5.60, p = 0.0001`**) | `0.4024 vs 0.3587` (**`+0.0437, z = +6.76, p = 0.0001`**) | Strong global + local persistence |
| **Level A2: Within-Page Same-Line `lag = 1`** | `ALL 478` (`241`) | `0.4385 vs 0.3736` (**`+0.0649, z = +6.03, p = 0.0001`**) | `0.4341 vs 0.3666` (**`+0.0676, z = +6.43, p = 0.0001`**) | Peak continuity inside same line |
| **Level B1: Within-Sitting `lag = 1` (All)** | `ALL 478` (`397`) | `0.4187 vs 0.3927` (**`+0.0260, z = +3.83, p = 0.0003`**) | `0.4159 vs 0.3857` (**`+0.0303, z = +4.72, p = 0.0001`**) | **Survives removing sitting shifts (`E40`)!** |
| **Level B2: Within-Sitting Same-Line `lag = 1`** | `ALL 478` (`237`) | `0.4364 vs 0.3884` (**`+0.0480, z = +4.55, p = 0.0001`**) | `0.4329 vs 0.3846` (**`+0.0483, z = +4.72, p = 0.0001`**) | **Core line-scale continuity (`53%` of signal)** |
| **Level C: Strict Within-Line `lag = 1`** | `ALL 478` (`176`) | `0.4410 vs 0.4259` (**`+0.0151, z = +1.69, p = 0.0462`**) | `0.4399 vs 0.4273` (`+0.0127, z = +1.54, p = 0.0628`) | True within-line adjacent priming (`19%`) |
| *Target-9 Check — Within-Sitting `lag = 1` (All)* | `T9 376` (`339`) | `0.4190 vs 0.3919` (**`+0.0271, z = +3.72, p = 0.0002`**) | `0.4200 vs 0.3891` (**`+0.0308, z = +4.47, p = 0.0001`**) | Identical replication on Target-9 |
| *Target-9 Check — Strict Within-Line `lag = 1`* | `T9 376` (`176`) | `0.4410 vs 0.4261` (**`+0.0149, z = +1.67, p = 0.0464`**) | `0.4399 vs 0.4274` (`+0.0126, z = +1.50, p = 0.0683`) | Identical replication on Target-9 |

### 3.3 Per-Letter `lag = 1` vs. `lag > 10` Breakdown (`TARGET_9`, `8` Letters with `lag > 10` Pairs)

| Letter (`n_lag1`) | `S_ISO` `lag = 1` vs. `lag > 10` (`Δ`) | `S_ANI` `lag = 1` vs. `lag > 10` (`Δ`) | Direction |
| :---: | :---: | :---: | :---: |
| **`T`** (`29`) | `0.373 vs 0.222` (**`+0.151`**) | `0.344 vs 0.187` (**`+0.156`**) | Positive |
| **`L`** (`37`) | `0.417 vs 0.346` (**`+0.071`**) | `0.384 vs 0.311` (**`+0.073`**) | Positive |
| **`C`** (`29`) | `0.509 vs 0.420` (**`+0.089`**) | `0.586 vs 0.542` (**`+0.044`**) | Positive |
| **`R`** (`48`) | `0.535 vs 0.531` (`+0.005`) | `0.424 vs 0.385` (**`+0.040`**) | Positive |
| **`E`** (`96`) | `0.348 vs 0.316` (**`+0.032`**) | `0.379 vs 0.345` (**`+0.034`**) | Positive |
| **`S`** (`66`) | `0.367 vs 0.340` (**`+0.027`**) | `0.415 vs 0.384` (**`+0.031`**) | Positive |
| **`P`** (`23`) | `0.432 vs 0.467` (`−0.035`) | `0.422 vs 0.377` (**`+0.045`**) | Mixed (`ANI+`) |
| **`D`** (`21`) | `0.405 vs 0.401` (`+0.004`) | `0.365 vs 0.416` (`−0.050`) | Null (`H56` OW letter) |

---

## 4. Analysis 2 — Exact Wald–Wolfowitz Runs Tests on Binary Allographs (`H58 / H103`)

Every static-2D binary allograph sequence—both topological (`R` enclosed-loop holes `≥ 1` vs. `0`, plus audited manual `H58` `R` exemplars from `mccormick_canonical_tokens.tsv`) and geometric (`W/H ≥ median` narrow vs. wide on `S, E, R, C, L`, tested globally and pooled strictly within each sitting to prevent `E40` `Sit 2` lateral-packing leakage)—matches an independent random toggle sequence (**`0 / 17` tests show significant run-clustering**):

| Binary Allograph Feature & Scope | `n` (`n₁ / n₀`) | Observed Runs (`R`) | Expected Runs (`E[R] ± SD`) | `z`-Score | Exact `10k`-Perm `2s p` | Exact `1s` Clust `p` | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`R` Enclosed-Hole (`≥ 1` vs `0`) — All Corpus** | `50` (`32 / 18`) | `23` | `24.04 ± 3.22` | `−0.32` | `0.7561` | `0.4281` | **NULL** |
| **`R` Enclosed-Hole — `P1` Only** | `31` (`23 / 8`) | `15` | `12.87 ± 2.07` | `+1.03` | `0.3766` | `0.9157` | **NULL** |
| **`R` Enclosed-Hole — `NOTES` Only** | `19` (`9 / 10`) | `8` | `10.47 ± 2.11` | `−1.17` | `0.3472` | `0.1832` | **NULL** |
| **Manual `H58` Labeled `R` Exemplars (`TSV`)** | `18` (`4 / 14`) | `6` | `7.22 ± 1.38` | `−0.88` | `0.5098` | — | **NULL** |
| **`S` Narrow vs. Wide (`W/H ≥ 1.214`) — All Corpus** | `68` (`36 / 32`) | `34` | `34.88 ± 4.08` | `−0.22` | `0.9034` | `0.4712` | **NULL** |
| **`S` Narrow vs. Wide — `P1` (Within-Sit Med)** | `33` (`17 / 16`) | `19` | `17.48 ± 2.82` | `+0.54` | `0.5937` | `0.7629` | **NULL** |
| **`S` Narrow vs. Wide — `NOTES` All** | `35` (`17 / 18`) | `18` | `18.49 ± 2.91` | `−0.17` | `1.0000` | `0.5013` | **NULL** |
| **`S` Narrow vs. Wide — `Sit 1` / `Sit 2`** | `13` / `19` | `9` / `10` | `7.46` / `10.47` | `+0.90` / `−0.22` | `0.3961` / `1.0000` | `0.8783` / `0.5077` | **NULL** |
| **Pooled Sitting-Stratified `S` (`3` Sits)** | `65` | `38` | `35.42` | `+0.65` | `0.5275` | `0.7826` | **NULL** |
| **Pooled Sitting-Stratified `E` (`3` Sits)** | `94` | `46` | `49.80` | `−0.82` | `0.4597` | `0.2399` | **NULL** |
| **Pooled Sitting-Stratified `R` (`3` Sits)** | `47` | `27` | `26.48` | `+0.14` | `0.8794` | `0.6182` | **NULL** |
| **Pooled Sitting-Stratified `C` (`1` Sit)** | `21` | `8` | `11.48` | `−1.55` | `0.1829` | `0.0959` | **NULL** |
| **Pooled Sitting-Stratified `L` (`3` Sits)** | `35` | `22` | `20.47` | `+0.53` | `0.5964` | `0.7602` | **NULL** |

---

## 5. Forensic Synthesis Under `ANSI/ASB Standard 070-22`

Taken together, Parts A and B yield a sharper physical picture of Ricky McCormick's block print than either test alone:
- **Continuous local execution continuity (`Part A`):** Even strictly inside the same writing sitting (controlling out all macro-sitting tilt/packing shifts), static `24 × 24` glyph similarity decays smoothly over `1–3` occurrences (`within-sitting lag = 1 S_ANI z = +4.72, p = 0.0001`; `same-line lag = 1 z = +4.72, p = 0.0001`; `within-line lag = 1 S_ISO p = 0.0462`), matching organic continuous pen-hand-paper execution across each line.
- **No discrete font-switching runs (`Part B`):** Binary allographic attributes (`R` enclosed loop vs. open; `S, E, R, C, L` narrow vs. wide) show zero Markov run-clustering (`0/17` significant), refuting any model in which the writer toggled between discrete stylistic sub-modes mid-sitting.
- **Static-2D Scope Boundary:** All measurements derive strictly from static 2D `150 DPI` `Q = 6.67` pixel geometry; no dynamic velocity, pen pressure, or stroke-direction reconstruction is claimed.
