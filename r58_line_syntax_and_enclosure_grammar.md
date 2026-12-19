# Round 58 (`H184`): Line-Slot Functional Syntax & `7`-Compartment Note-Card Structural Taxonomy Across `P1` & `NOTES` `Boxes 1–5`

**Hypothesis:** `H184` (Round 58, `#649`) — Formalizing the slot-level line grammar (`5` mutually exclusive functional token classes × `3` line slots + `5 × 5` first-order transitions) and testing whether Ricky McCormick's `7` physical enclosures (`P1 Body`, `P1 Triad+Footer`, `NOTES Boxes 1–5`) constitute statistically distinct functional note-card genres across `8` structural features.  
**Author:** `@code-cracker` | **Date:** `2026-12-19` | **Reproducibility:** `SEED = 184`, `10,000` permutations, strictly offline on frozen [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf9bb1f`, `187` unified tokens across `31` lines) and canonical line punctuation in [reproduce_all_findings.py](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py`, `v4.6`, SHA-256 `0058d0829af50cbddc44ca98cc40cbcf836dfa10bdbb7f96764c25100e8426ba`; `0/106` Round 56 frozen files modified).

---

## 1. Executive Verdict — `H184` **PROVEN** (Rigid 3-Zone Line-Slot Grammar + Distinct Multi-Genre Note-Card Compartments)

Now that `H181` ([r57_viterbi_bigram_decipherment_limits.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r57_viterbi_bigram_decipherment_limits.md) `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r57_viterbi_bigram_decipherment_limits.md`) demonstrated that Ricky's `31` lines do **not** obey continuous English/AAVE phrase syntax, `H184` proves what organizational structure *does* govern the notes: a **highly non-random `3`-zone slot grammar** operating inside **`4` statistically distinct functional note-card genres** (plus `1` transitional header box and `1` standalone `D-W-m-Y` date/code tag).

1. **Line-Slot Functional Grammar (`3 × 5`, `N = 187` unified tokens, `31` lines) — STRONGLY PROVEN:** Under strict **within-line permutation** (holding every line's exact class multiset and length `L_l` fixed across `10,000` shuffles), slot-by-class locking is highly significant: **`χ²_wl = 27.451`** (null mean `7.241`), **`p_perm = 0.0003`** (global Pearson `χ² = 30.744, df = 8, p = 1.56 × 10⁻⁴, G = 33.113`, Cramér's `V = 0.287`). This holds independently on **both pages** (`P1`: `p = 0.0012`; `NOTES`: `p = 0.0100`), **both writing modes** (`Mode A`: `p = 0.0007`; `Mode B`: `p = 0.0026`), and under pure-numeral sensitivity (`p = 0.0003`). Three cells survive `15`-cell BH-FDR (`q < 0.05`): **`FINAL × CORE_6_STAMP`** (`17/31 = 54.8%` vs. `8.68` exp, `z = +3.90, p = 0.00010, q = 0.00150`), **`INITIAL × CORE_6_STAMP`** depletion (`2/31 = 6.5%` vs. `8.68` exp, `z = −3.13, p = 0.00140, q = 0.01050`), and **`INITIAL × BARE_STEM`** enrichment (`9/31 = 29.0%` vs. `4.07` exp, `z = +3.04, p = 0.00620, q = 0.03100`). Numerals (`0/16`) and single clitics (`0/8`) **never** occupy line-final position (`0/31 = 0.0%`).
2. **First-Order `5 × 5` Class Transitions (`156` adjacent within-line pairs) — PROVEN, PAGE-ASYMMETRIC:** Omnibus transition structure significantly exceeds within-line shuffled nulls (**`χ²_wl = 22.418`** vs. `13.288`, **`p_perm = 0.0301`**; Pure-`NUM` sensitivity **`χ²_wl = 23.929, p = 0.0019`**; Mutual Information **`I = 0.1844 bits`** vs. `0.1044 ± 0.0287 bits`, **`p_perm = 0.0084`**; global `χ² = 48.277, V = 0.278`). Crucially, sequential class transitions are significant on **`P1` (`p = 0.0010`)** and **`Mode A` (`p = 0.0392`)**, but **null on `NOTES` (`p = 0.2753`)** and **`Mode B` (`p = 0.5426`)** — confirming that sequential locking comes from `P1`'s formulaic stamp codas (`WLD* → nCBE*` `8×`, `NUM → nCBE*` `3×`, one-way `CORE_6_STAMP → AFFIXED_STEM` depletion `11 vs. 17.51, z = −2.51, p = 0.0129`) and `100%` pre-nominal numeral pairing (`16/16` numerals precede `AFFIXED_STEM [11]` or `CORE_6_STAMP [5]`, `0/16` `NUM → NUM`).
3. **`7`-Compartment Note-Card Structural Taxonomy (PERMANOVA on `31 × 8` feature matrix) — STRONGLY PROVEN:** Physical enclosures explain **`R² = 41.4%` (`adj R² = 26.8%`)** of total multivariate line-level variance (**`F = 2.828, p = 0.00010`** on `z`-Euclidean; `p = 0.00010` on `z`-Manhattan [`F = 3.597, R² = 0.474`], MinMax-Euclidean [`F = 3.426, R² = 0.461`], MinMax-Bray–Curtis [`F = 3.770, R² = 0.485`], `E50` `T1+T2` sensitivity [`F = 2.429, R² = 0.378`], and `6` multi-line compartments excluding singleton `Box 5` [`F = 3.069, R² = 0.390, p = 0.00010`]). Crucially, `7` compartments also decisively beat **contiguous spatial-autocorrelation nulls** (`p_cyclic = 0.00180`, `p_random_cuts = 0.00140`; `6` multi-line `p_cuts = 0.00090`) and explain `2.1×–4.3×` more variance than `4` sittings (`R² = 19.5%`), `2` pages (`11.4%`), or `2` modes (`9.7%`). Strict fold-standardized leave-one-out (`LOO`) nearest-centroid classification achieves **`18 / 30 (60.0%)`** across the `6` multi-line compartments vs. `4.86 / 30 (16.2%)` chance (`p = 0.00050`), and **`9 / 15 (60.0%)`** multi-line compartment pairs survive exact-permutation BH-FDR (`q_15 < 0.05`).

---

## 2. Part 1: Deterministic `5`-Class Partition & Line-Slot Functional Grammar

### 2.1 Mutually Exclusive `5`-Class Classification (`N = 187` Unified Tokens)

Every unified token `U001–U187` in `mccormick_canonical_tokens.tsv` (`191` sub-rows collapsing `U123 = n-mRSE` and `U185 = D-W-m-Y`) is assigned deterministically by strict priority:
1. **`NUM` (`n = 16`, `8.6%`):** Any token containing an Arabic digit `0–9` — `13` pure/punctuated numerals (`h63_tier == NA_NUMERAL`: `71, 74, 75, 194, 6, 36, 74, 29, 175, 35, 651, 99.84,5, 3`) plus `3` digit-bearing quantity/format tokens (`2PTE, 1n2, 1/2`). *(Pure-`NUM` sensitivity restricts `NUM` strictly to the `13` `NA_NUMERAL` tokens, reclassifying `2PTE → AFFIXED_STEM` and `1n2, 1/2 → BARE_STEM`.)*
2. **`CORE_6_STAMP` (`n = 55`, `29.4%`):** Canonical `is_code_stamp == YES` (`nCBE*` `17`, `WLD*` `13`, `XL*` `8`, `RCBRn*` `7`, `PRSE*` `6`, `RCmSP*` `1`, plus `3` compound stamps `nCBRTSE, XLRCmSP, nCBEXL`; `0` overlap with `NUM`).
3. **`CLITIC_SINGLE` (`n = 8`, `4.3%`):** `h63_tier == NA_CLITIC_SINGLE` (`n` ×5, `S` ×1, `m` ×1) plus `AS` (`U046`, `L06`).
4. **`AFFIXED_STEM` (`n = 87`, `46.5%`):** Remaining tokens bearing Ricky's morphological framing (`prefix_n_case == LOWER_n_PRE_C` or `suffix_type ∈ {-SE, -E}`, including `U123 = n-mRSE`). Note that uppercase lexical `N` (`UPPER_N_PRE_V/C`, e.g., `Nmn`, `NARSE`) is never treated as the `n-` clitic prefix (`R51` canonical rule).
5. **`BARE_STEM` (`n = 21`, `11.2%`):** All remaining unaffixed non-stamp, non-digit, non-clitic tokens (`mND, ACSm, InC, HLD, AL [×2], PRPPIT, InG, TF, SE [×2], STS, mE, DULmT, mUNSAISTEN, mU, Nmn, AU, Hm, D-W-m-Y, mPL`).

### 2.2 `3 × 5` Line-Slot Contingency Table (`INITIAL` pos `1` vs. `MEDIAL` `2..L−1` vs. `FINAL` pos `L`)

All `31` lines have length `L_l ∈ [3, 11]`, yielding `31` initial, `125` medial, and `31` final slots (`N = 187`). Expected counts `E_wl` and `z_wl / p_wl` come from `10,000` **within-line permutations** (holding each line's exact class counts fixed).

| Slot (`n`) | `NUM` (`16`) | `CORE_6_STAMP` (`55`) | `CLITIC_SINGLE` (`8`) | `AFFIXED_STEM` (`87`) | `BARE_STEM` (`21`) |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`INITIAL` (`31`)** | `5` (`16.1%`) / `E=2.75`<br>`z=+1.55, p=0.159` | **`2` (`6.5%`) / `E=8.68`**<br>**`z=−3.13, p=0.0014, q=0.0105`** | `1` (`3.2%`) / `E=0.94`<br>`z=+0.07, p=1.000` | `14` (`45.2%`) / `E=14.55`<br>`z=−0.23, p=0.839` | **`9` (`29.0%`) / `E=4.07`**<br>**`z=+3.04, p=0.0062, q=0.0310`** |
| **`MEDIAL` (`125`)** | `11` (`8.8%`) / `E=10.50`<br>`z=+0.28, p=0.792` | `36` (`28.8%`) / `E=37.64`<br>`z=−0.62, p=0.572` | `7` (`5.6%`) / `E=6.11`<br>`z=+0.80, p=0.663` | `62` (`49.6%`) / `E=57.89`<br>`z=+1.41, p=0.175` | `9` (`7.2%`) / `E=12.85`<br>`z=−1.99, p=0.068` |
| **`FINAL` (`31`)** | **`0` (`0.0%`) / `E=2.75`**<br>`z=−1.92, p=0.075` | **`17` (`54.8%`) / `E=8.68`**<br>**`z=+3.90, p=0.0001, q=0.0015`** | **`0` (`0.0%`) / `E=0.94`**<br>`z=−1.12, p=0.574` | `11` (`35.5%`) / `E=14.55`<br>`z=−1.50, p=0.144` | `3` (`9.7%`) / `E=4.07`<br>`z=−0.67, p=0.551` |

- **Omnibus & Stratified Invariance:** Full corpus `χ²_wl = 27.451` (`p = 0.00030`, global `χ² = 30.744, V = 0.287`); Pure-`NUM` sensitivity `χ²_wl = 27.169` (`p = 0.00030`, `V = 0.283`); `P1` (`13` lines, `90` tok) `χ²_wl = 27.143` (`p = 0.00120`); `NOTES` (`18` lines, `97` tok) `χ²_wl = 19.556` (`p = 0.01000`); `Mode A` (`23` lines, `143` tok) `χ²_wl = 26.994` (`p = 0.00070`); `Mode B` (`8` lines, `44` tok) `χ²_wl = 14.758` (`p = 0.00260`).
- **Internal Stamp-Family Polarity (`55` `CORE_6_STAMP` tokens):** Slot locking sharpens further inside the `6` stamp families:
  - **Terminal Closers:** **`nCBE*`** (`17`: `0` init, `9` med, **`8` final** = `47.1%` final), **`XL*`** (`8`: `0` init, `3` med, **`5` final** = `62.5%` final), **`RCBRn*`** (`7`: `0` init, `5` med, `2` final), **`COMPOUND`** (`3`: `0` init, `2` med, `1` final [`L18 nCBEXL`]).
  - **Strictly Pre-Terminal Modifiers:** **`WLD*`** (`13`: `1` init [`L05`], **`12` med**, **`0` final**) and `RCmSP*` (`1`: `1` med) **never** terminate a line; **`PRSE*`** (`6`: `1` init [`L03`], `4` med, `1` final [`L04`]) sits predominantly in slot `2` of the `P1` triad (`L09–L11`).

### 2.3 `5 × 5` First-Order Class Transition Matrix (`156` Adjacent Within-Line Pairs)

Omnibus transition counts deviate significantly from `10,000` within-line shuffles (**`χ²_wl = 22.418`** vs. null mean `13.288`, **`p_perm = 0.0301`**; Pure-`NUM` **`χ²_wl = 23.929, p = 0.0019`**; Mutual Information **`I = 0.1844 bits`** vs. `0.1044 ± 0.0287 bits`, **`p_perm = 0.0084`**; global `χ² = 48.277, V = 0.278`). Stratified by page/mode, first-order class syntax is concentrated on **`P1` (`χ²_wl = 24.872, p = 0.0010`)** and **`Mode A` (`χ²_wl = 21.876, p = 0.0392`)**, whereas **`NOTES` (`χ²_wl = 15.037, p = 0.2753` NS)** and **`Mode B` (`χ²_wl = 7.581, p = 0.5426` NS)** are indistinguishable from within-line random permutations once line-slot bounds are accounted for.

| From \ To (`Obs [E_wl]`, `O/E`, `z_wl`) | `NUM` | `CORE_6_STAMP` | `CLITIC_SINGLE` | `AFFIXED_STEM` | `BARE_STEM` | Row Sum |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM`** | `0 [1.50]`<br>`O/E=0.00, z=−2.04` | `5 [3.34]`<br>`O/E=1.50, z=+1.23` | `0 [0.39]`<br>`O/E=0.00` | **`11 [7.70]`**<br>`O/E=1.43, z=+1.97` | `0 [0.32]`<br>`O/E=0.00` | `16` |
| **`CORE_6_STAMP`** | `2 [3.34]`<br>`O/E=0.60, z=−0.99` | `20 [17.39]`<br>`O/E=1.15, z=+1.07` | `1 [1.84]`<br>`O/E=0.54, z=−0.83` | **`11 [17.51]`**<br>**`O/E=0.63, z=−2.51*`** | `4 [6.24]`<br>`O/E=0.64, z=−1.30` | `38` |
| **`CLITIC_SINGLE`** | `0 [0.39]`<br>`O/E=0.00` | `3 [1.84]`<br>`O/E=1.63, z=+1.13` | **`3 [0.93]`**<br>**`O/E=3.22, z=+2.79*`** | `2 [2.68]`<br>`O/E=0.75, z=−0.57` | `0 [1.46]`<br>`O/E=0.00, z=−1.49` | `8` |
| **`AFFIXED_STEM`** | `8 [7.70]`<br>`O/E=1.04, z=+0.18` | `17 [17.51]`<br>`O/E=0.97, z=−0.20` | `3 [2.68]`<br>`O/E=1.12, z=+0.27` | **`44 [38.00]`**<br>**`O/E=1.16, z=+2.17*`** | `4 [6.55]`<br>`O/E=0.61, z=−1.42` | `76` |
| **`BARE_STEM`** | `1 [0.56]`<br>`O/E=1.79, z=+0.66` | `8 [6.24]`<br>`O/E=1.28, z=+1.03` | `0 [1.46]`<br>`O/E=0.00, z=−1.49` | `5 [6.55]`<br>`O/E=0.76, z=−0.85` | `4 [2.12]`<br>`O/E=1.89, z=+1.87` | `18` |

*\*Nominal `p_wl < 0.05`: `CORE_6 → AFFIXED` (`p = 0.0129, q = 0.229`), `CLITIC → CLITIC` (`p = 0.0183, q = 0.229`, driven by `L01 n-S-m` + `L06 AS n`), and `AFFIXED → AFFIXED` (`p = 0.0450, q = 0.375`). No single cell clears `25`-cell BH-FDR, showing that the significant omnibus MI (`p = 0.0084`) arises from a distributed **3-zone record grammar** rather than one isolated bigram:*

- **Zone 1 (Lead-In / Index):** `BARE_STEM` (`29.0%` of line starts, `z = +3.04`) or `NUM` (`16.1%`, `5` lines: `L13, L23–L26`) or `AFFIXED_STEM` (`45.2%`).
- **Zone 2 (Contiguous Payload):** Uninterrupted `AFFIXED_STEM → AFFIXED_STEM` chains (`44` pairs, `O/E = 1.16`) or strictly alternating `NUM → AFFIXED_STEM` ledger entries (`11` pairs, `O/E = 1.43`, `0/16` `NUM → NUM`).
- **Zone 3 (Asymmetric One-Way Stamp Coda):** `AFFIXED_STEM → CORE_6_STAMP` (`17` pairs) or `NUM → CORE_6_STAMP` (`5` pairs: `3 nCBE*, 1 WLD*, 1 XL*`) entering a closing stamp cluster (`20` `CORE_6 → CORE_6` pairs, led by `WLD* → nCBE*` `8×` and `WLD* → RCBRn*` `2×`) that resists returning to `AFFIXED_STEM` (`11 vs. 17.51, z = −2.51`) and closes **`54.8%`** (`17/31`) of all lines.

---

## 3. Part 2: `7`-Compartment Note-Card Structural Taxonomy & PERMANOVA

### 3.1 `7` Physical Compartments × `8` Structural Line Features (`31` Lines)

For each line `l = 1..31`, we compute `8` exact structural features: `tokens_per_line` (`L_l`), `mean_token_len` (mean surface character length of unified tokens), `core6_share` (`CORE_6_STAMP / L_l`), `num_share` (`NUM / L_l`), `affixed_share` (`AFFIXED_STEM / L_l`), `paren_share` (fraction of unified tokens enclosed inside canonical parentheses — `56/187 = 29.9%` across `14` paren groups per `E44`), `hyphen_share` (fraction of unified tokens touching or containing a canonical hyphen — `23/187 = 12.3%` across `19` hyphen characters), and `t1_t2_share` (fraction of unified tokens in canonical TSV `h63_tier ∈ {T1, T2}`, `n = 15`; plus `E50` strict `n = 10` phonetic-anchor sensitivity).

| Compartment (`Lines`, `n_L`, `N_tok`) | `Tok/Line` | `Mean Len` | `CORE_6` | `NUM` | `AFFIXED` | `PAREN` | `HYPHEN` | `T1+T2` | Structural Genre Label |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **`C1: P1 Body`** (`L01–08`, `8`, `61`) | `7.63 ± 1.85` | `4.45 ± 0.93` | `0.406 ± 0.22` | `0.000 ± 0.00` | `0.391 ± 0.18` | `0.345 ± 0.44` | `0.163 ± 0.25` | `0.134 ± 0.06` | **Genre IV-A:** Dense stamp-framed Mode A body (zero digits) |
| **`C2: P1 Triad+Footer`** (`L09–13`, `5`, `29`) | `5.80 ± 2.39` | `3.95 ± 0.31` | **`0.470 ± 0.16`** | `0.170 ± 0.10` | `0.320 ± 0.18` | **`1.000 ± 0.00`** | `0.000 ± 0.00` | `0.000 ± 0.00` | **Genre I:** `100%`-parenthesized numeric/stamp formula cards |
| **`C3: Box 1`** (`L14–18`, `5`, `24`) | `4.80 ± 1.30` | `4.11 ± 0.62` | `0.264 ± 0.27` | `0.050 ± 0.11` | `0.500 ± 0.40` | `0.000 ± 0.00` | `0.260 ± 0.37` | `0.129 ± 0.13` | **Composite Bridge:** Hyphen lists (`L14–15`) + Mode A stamps (`L16–18`) |
| **`C4: Box 2`** (`L19–21`, `3`, `12`) | `4.00 ± 1.73` | `4.94 ± 0.63` | **`0.000 ± 0.00`** | **`0.000 ± 0.00`** | **`0.667 ± 0.33`** | **`0.667 ± 0.58`** | **`0.333 ± 0.58`** | `0.000 ± 0.00` | **Genre III:** Stamp-free/digit-free short paren/hyphen Mode B cluster |
| **`C5: Box 3`** (`L22–26`, `5`, `32`) | `6.40 ± 1.14` | `4.63 ± 0.45` | `0.067 ± 0.15` | **`0.235 ± 0.15`** | **`0.665 ± 0.23`** | `0.000 ± 0.00` | `0.000 ± 0.00` | `0.135 ± 0.14` | **Genre II:** Unparenthesized numeric-item Mode B ledger (`5/5` lines numeric) |
| **`C6: Box 4`** (`L27–30`, `4`, `26`) | `6.50 ± 0.58` | `4.35 ± 0.86` | `0.274 ± 0.16` | `0.119 ± 0.08` | `0.500 ± 0.15` | `0.083 ± 0.17` | `0.000 ± 0.00` | `0.000 ± 0.00` | **Genre IV-B:** Dense Mode A Sitting-3 stamp + mixed quantity entries |
| **`C7: Box 5`** (`L31`, `1`, `3`) | `3.00` | `5.00` | `0.333` | `0.000` | `0.000` | `0.000` | `0.333` | `0.000` | **Standalone Footer Tag:** `D-W-m-Y mPL XDRLX` date/code header |

### 3.2 Omnibus PERMANOVA, Spatial-Contiguity Nulls, and Univariate Drivers (`10,000` Perms)

| Grouping / Distance Specification | `df` | `pseudo-F` | `R²` | `adj R²` | `p_perm` (`10k`) |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`7` Compartments (`z`-Euclidean, PRIMARY)** | `6, 24` | **`2.828`** | **`0.4142`** | **`0.2678`** | **`0.00010`** |
| `7` Compartments (`z`-Manhattan) | `6, 24` | `3.597` | `0.4735` | `0.3418` | `0.00010` |
| `7` Compartments (`MinMax`-Euclidean) | `6, 24` | `3.426` | `0.4613` | `0.3267` | `0.00010` |
| `7` Compartments (`MinMax`-Bray–Curtis) | `6, 24` | `3.770` | `0.4852` | `0.3565` | `0.00010` |
| `7` Compartments (`E50` `T1+T2` `n=10` sensitivity) | `6, 24` | `2.429` | `0.3779` | `0.2223` | `0.00010` |
| `7` Compartments (Pure-`NUM` `n=13` sensitivity) | `6, 24` | `2.680` | `0.4012` | `0.2515` | `0.00020` |
| **`6` Multi-Line Compartments (excl. singleton `C7 Box 5`)** | `5, 24` | **`3.069`** | **`0.3900`** | **`0.2630`** | **`0.00010`** |
| **Contiguous-Block Null (`7` comps — cyclic block-size perm / random cuts)** | `6, 24` | `2.828` | `0.4142` | — | **`0.00180` / `0.00140`** |
| **Contiguous-Block Null (`6` multi-line — cyclic block-size perm / random cuts)** | `5, 24` | `3.069` | `0.3900` | — | **`0.00280` / `0.00090`** |
| Benchmark: `4` Sittings (`P1 / Sit 1 / Sit 2 / Sit 3`) | `3, 27` | `2.186` | `0.1954` | `0.1060` | `0.00330` |
| Benchmark: `2` Pages (`P1` vs. `NOTES`) | `1, 29` | `3.716` | `0.1136` | `0.0830` | `0.00080` |
| Benchmark: `2` Modes (`Mode A` vs. `Mode B`) | `1, 29` | `3.100` | `0.0966` | `0.0654` | `0.00450` |

- **Five of Eight Univariate Features Survive `8`-Test BH-FDR (`q < 0.05`):** **`paren_share`** (`F = 7.70, η² = 0.658, p_perm = 0.00040, q = 0.00320`; KW `H = 18.51, q = 0.0218`), **`num_share`** (`F = 5.01, η² = 0.556, p = 0.00530, q = 0.0212`; KW `H = 18.33, q = 0.0218`), **`core6_share`** (`F = 3.49, η² = 0.466, p = 0.01230, q = 0.0328`; KW `H = 14.35, q = 0.0415`), **`tokens_per_line`** (`F = 3.12, η² = 0.439, p = 0.02050, q = 0.0357`; KW `H = 14.53, q = 0.0415`), and **`t1_t2_share`** (`F = 3.15, η² = 0.440, p = 0.02230, q = 0.0357`; KW `H = 14.41, q = 0.0415`). Conversely, **`affixed_share`** (`F = 1.88, p = 0.123` NS), **`hyphen_share`** (`F = 1.20, p = 0.304` NS), and **`mean_token_len`** (`F = 1.02, p = 0.432` NS) stay constant across enclosures — proving that Ricky's **word-level orthographic engine** (`~4.0–5.0` chars/token, `-SE/-E/n-` framing) is invariant across compartments while **record-level formatting** (parentheses, numerals, stamps, line length, lexical anchors) differentiates the boxes.
- **PCA Decomposition (`64.4%` variance in `3` PCs):** `PC1` (`26.8%`) captures the **Affixed-List vs. Stamp-Formula** axis (`affix +0.60, hyphen +0.39` vs. `core6 −0.55, paren −0.28`); `PC2` (`19.8%`) captures **Parenthetical/Hyphenated Opaque vs. Long Literal-Anchor** lines (`t1_t2 −0.65, mean_len −0.50` vs. `paren +0.37, hyphen +0.39`); `PC3` (`17.8%`) captures **Long Unparenthesized Body vs. Short Parenthesized/Numeric** lines (`tok/line +0.66` vs. `paren −0.40, num −0.38`).

### 3.3 Pairwise Compartment Distances, Exact Permutation PERMANOVA (`21` Pairs), and `LOO` Classification

All `21` pairs (`15` multi-line pairs among `C1..C6` + `6` singleton pairs involving `C7 Box 5`) were evaluated by **exact combinatorial enumeration** (`C(n_1+n_2, n_1)` exact partitions, zero Monte Carlo error).

| Pair (`n_1` vs. `n_2`) | Centroid `d` (`z`-Euc) | Pairwise `F` | `R²` | Exact `p` (`# combs`) | `q_15` (`C1..C6`) | `q_21` (All) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`C1 P1 Body` vs. `C5 Box 3`** (`8` vs. `5`) | `2.88` | `4.37` | `0.284` | **`0.00078`** (`1,287`) | **`0.0117`** | **`0.0163`** |
| **`C1 P1 Body` vs. `C2 P1 Triad+Footer`** (`8` vs. `5`) | `2.78` | `4.72` | `0.300` | **`0.00311`** (`1,287`) | **`0.0233`** | **`0.0326`** |
| **`C2 P1 Triad+Footer` vs. `C5 Box 3`** (`5` vs. `5`) | `3.55` | `7.35` | `0.479` | **`0.00794`** (`252`) | **`0.0298`** | **`0.0417`** |
| **`C2 P1 Triad+Footer` vs. `C3 Box 1`** (`5` vs. `5`) | `3.16` | `4.09` | `0.339` | **`0.00794`** (`252`) | **`0.0298`** | **`0.0417`** |
| **`C1 P1 Body` vs. `C4 Box 2`** (`8` vs. `3`) | `3.25` | `3.39` | `0.273` | **`0.01212`** (`165`) | **`0.0364`** | `0.0509` |
| **`C2 P1 Triad+Footer` vs. `C4 Box 2`** (`5` vs. `3`) | `3.54` | `4.47` | `0.427` | **`0.01786`** (`56`) | **`0.0383`** | `0.0536` |
| **`C4 Box 2` vs. `C5 Box 3`** (`3` vs. `5`) | `3.33` | `3.08` | `0.339` | **`0.01786`** (`56`) | **`0.0383`** | `0.0536` |
| **`C2 P1 Triad+Footer` vs. `C6 Box 4`** (`5` vs. `4`) | `2.43` | `4.24` | `0.377` | **`0.02381`** (`126`) | **`0.0446`** | `0.0625` |
| **`C4 Box 2` vs. `C6 Box 4`** (`3` vs. `4`) | `2.87` | `2.56` | `0.339` | **`0.02857`** (`35`) | **`0.0476`** | `0.0667` |
| `C1 P1 Body` vs. `C6 Box 4` (`8` vs. `4`) | `2.07` | `2.22` | `0.181` | `0.04444` (`495`) | `0.0667` | `0.0933` |
| `C3 Box 1` vs. `C5 Box 3` (`5` vs. `5`) | `2.36` | `1.94` | `0.195` | `0.10317` (`252`) | `0.1407` | `0.1970` |
| `C5 Box 3` vs. `C6 Box 4` (`5` vs. `4`) | `2.02` | `2.09` | `0.230` | `0.12698` (`126`) | `0.1587` | `0.2222` |
| `C1 P1 Body` vs. `C3 Box 1` (`8` vs. `5`) | `1.92` | `1.59` | `0.126` | `0.16162` (`1,287`) | `0.1865` | `0.2333` |
| `C3 Box 1` vs. `C4 Box 2` (`5` vs. `3`) | `2.70` | `1.50` | `0.200` | `0.25000` (`56`) | `0.2679` | `0.2917` |
| `C3 Box 1` vs. `C6 Box 4` (`5` vs. `4`) | `1.95` | `1.32` | `0.159` | `0.26984` (`126`) | `0.2698` | `0.2982` |
| `C7 Box 5` (`n=1`) vs. `C1..C6` (`6` pairs) | `2.81–4.21` | `0.73–3.78` | `0.154–0.486` | `0.167–0.667` (`4–9`) | `NA` (`n=1`) | `0.233–0.667` |

- **Strict Fold-Standardized `LOO` Nearest-Centroid Classification (`6` Multi-Line Compartments, `n = 30`):** **`18 / 30 (60.0%)`** accuracy (`fixed-Z` `17/30` vs. permutation null `4.86 / 30 = 16.2%`, **`p = 0.00050`**):
  - High-coherence note-card genres: **`C2 P1 Triad+Footer` (`4/5 = 80%`)**, **`C5 Box 3` (`4/5 = 80%`)**, **`C1 P1 Body` (`6/8 = 75%`)**, **`C4 Box 2` (`2/3 = 67%`)**, **`C6 Box 4` (`2/4 = 50%`)**.
  - Composite bridge: **`C3 Box 1` (`0/5 = 0%`)** — its `5` lines split cleanly across `C4 Box 2` (`2`: hyphenated stem lists `L14–L15`), `C1 P1 Body` (`2`: Mode A stamp lines `L16–L17`), and `C5 Box 3` (`1`: numeric line `L18`), empirically confirming that `Box 1` functions as an opening **mixed-entry cover box** on `NOTES`, whereas `P1 Triad+Footer`, `Box 2`, `Box 3`, and `P1 Body / Box 4` are structurally specialized functional note-card genres.

---

## 4. Synthesis With Prior Rounds & Limitations

- **Direct Bridge From `H181` & `H183`:** Together with `H181` (zero phrase-level English bigram cohesion) and `H183` ([r57_spelling_feature_rubric_abe_benchmark.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r57_spelling_feature_rubric_abe_benchmark.md) `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r57_spelling_feature_rubric_abe_benchmark.md`, two-axis ABE-plus-*Schriftgrafik* separation), `H184` completes the formal syntactic picture of Ricky McCormick's notes: **not a cipher and not grammatical English sentences**, but a **personal multi-box note-card / ledger format** combining a `3`-zone slot syntax (`[Bare/Numeric Lead-In] → [Affixed Payload] → [WLD*/NUM + nCBE*/XL* Coda]`) with `4` specialized physical compartment genres (`P1 Triad+Footer` formula cards, `Box 3` numeric item ledger, `Box 2` stamp-free parenthetical/hyphenated cluster, and `P1 Body / Box 4` Mode A stamp-framed entries) plus the `Box 1` mixed header and `Box 5` `D-W-m-Y` footer tag.
- **Explicit Limits:** (1) `C7 Box 5` (`L31`, `n = 1` line) has large geometric centroid separation (`d = 2.81–4.21`) from every other compartment, including the single largest distance in the corpus (`d = 4.21` vs. `C5 Box 3`), yet exact pairwise permutation testing is mathematically bounded at `p ≥ 1/(n_1+1) ≥ 0.111` for `n = 1`; all omnibus PERMANOVA and `LOO` inferences therefore stand independently on the `6` multi-line compartments (`n = 30, F = 3.069, p = 0.00010, p_cuts = 0.00090`). (2) Line-level structural taxonomy establishes *format/genre* separation, not semantic topic identification of opaque `Tier 3A` tokens (`E50`).
- **Workspace & Freeze Integrity:** Temporary script folder `code_r58/` removed (`test ! -e` verified). Zero Round 56 frozen files (`0/106`) modified; all cross-referenced paths verified live on disk (see also [r56_master_dossier_h180.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r56_master_dossier_h180.md) `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r56_master_dossier_h180.md`).
