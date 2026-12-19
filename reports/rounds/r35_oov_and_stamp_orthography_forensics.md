# Round 35 (`H133`): Geminate-Cluster Anomaly Audit in `3B_OOV` Monsters & Non-Cipher Orthography Stress-Tests (Environmental Print, ITU E.161 Phone Keypad & QWERTY Adjacency)

**Agent:** `phonetic-decoder` · **Date:** 2026-12-19 · **Target Hypothesis:** `H133` (Exact canonical audit of adjacent doubled letters [`XX`] across all `187` unified tokens / `760` letters in `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, benchmarked against `4` real baselines including live `H126` Freedmen's Bureau semi-literate AAVE letters, paired with `10,000`-permutation null tests for environmental-print label codes, `ITU E.161` phone-keypad slips, and `QWERTY` keyboard-adjacency artifacts).

---

## 1. Executive Summary

1. **Verdict (`H133` — SPLIT: `FALSIFIED` for `3B_OOV` Geminate Excess, Environmental-Print Codes, T9 Keypad & QWERTY Slips / `PROVEN` for Extreme Corpus-Wide Geminate *Suppression* [`4.3×–13.2×` Below All `4` Baselines] & `L ≥ 6` Length Localization):**
   - **Critical Ground-Truth Correction on `3B_OOV` Monsters:** Direct inspection of `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` corrects the informal impression that `5/6` `3B_OOV` tokens carry adjacent doubled consonants (`JNNUTKE` and `CJJCTRS` do **not** exist in canonical TSV — `J = 0` corpus-wide; their canonical forms are `L24 NUnUTRE` [`T2`, `0` doubles] and `L25 nCUTCTRS` [`T3A`, `0` doubles]). The exact **`6` `3B_OOV` monsters** (`nTOSNENTXSE, vRGLSnE, NOPFSE, mUNSAISTEN, nTSRCROnE, mUNDDLSE`) contain only **`1 / 6 (16.7%)`** geminate token (`L30 mUNDDLSE`, `DD`) vs. **`3 / 181 (1.66%)`** in the remaining corpus (**1-sided Fisher `p = 0.1232` NS**; pair-level `1/45 [2.22%]` vs. `3/542 [0.55%]`, **`p = 0.2738` NS**).
   - **The True Discovery — Massive Corpus-Wide Geminate *Suppression* (`4 / 587 = 0.68%` of Intra-Token Letter Pairs; `4 / 187 = 2.14%` of Tokens):** Every single adjacent doubled letter in the entire `760`-letter manuscript belongs exclusively to **`PP` (`2×`: adjacent `L04` visual mirror pair `PRPPIT` + `XLYPPIY`)** and **`DD` (`2×`: English compound/double-stop `L07 GDDmnSE` [*god-damn*] + `L30 mUNDDLSE`)** — with **`0 / 587` occurrences of `EE, SS, TT, LL, RR, NN`**! Compared against `4` real baselines, McCormick **suppresses** geminates dramatically:
     - **`13.2×` below Ricky's own i.i.d. letter frequency (`IC = 8.99%`):** `4/587` vs. expected `52.8/587` (**`exact binom p = 4.75 × 10⁻¹⁹`**).
     - **`10.6×` below Disemvoweled English (`common_3k` Zipf):** `0.68%` vs. `7.21%` pairs (**`p = 1.67 × 10⁻¹⁴`**).
     - **`5.2×` below Standard English (`common_3k` Zipf):** `0.68%` vs. `3.54%` pairs (`18.4%` tokens, **`p = 7.04 × 10⁻⁶`**).
     - **`4.3×` below Real Freedmen's Bureau Semi-Literate AAVE (`8` live UMD FSSP diplomatic letters, `7,959` tokens, `26,997` pairs):** `0.68%` vs. `782/26,997 = 2.90%` pairs (`9.2%` tokens, **`exact Fisher p = 1.77 × 10⁻⁴`**).
   - **Strict `L ≥ 6` Length Localization (`4 / 4 = 100%`):** All `4` geminate tokens sit inside long `L ≥ 6` tokens (`4/35 = 11.4%` vs. `0/152 = 0.0%` for `L ≤ 5`, **`Fisher p = 0.0011`**; pairs `4/209 [1.91%]` vs. `0/378 [0.00%]`, **`p = 0.0158`**), confirming that Ricky's productive phonotactic engine follows one-consonant-per-phoneme simplification except at two real English `DD` boundaries (`GDDmnSE, mUNDDLSE`) and one unique `L04` visual twin echo (`PRPPIT / XLYPPIY`).
2. **Environmental-Print / Packaging / Rx Label Fragmentation (`FALSIFIED`, `p = 0.5771`):** Against a pre-specified `77`-code 1999 US Rx/hospital/packaging/postal inventory, the `12` target tokens (`6` `3B_OOV` + `PRPPIT/XLYPPIY` + `4` visual `CORE_6` cores `NCBE, XL, RCBRN, RCMSP`) yield **`5` code hits across `5/12` tokens** (`XS, ST, XL, XL, RN`) — **indistinguishable from `10,000` length-matched Ricky-marginal random strings (`5.03 ± 2.17`, exact `perm p = 0.5771` total / `0.3899` tokens)**; furthermore `0/12` contain digits (unlike alphanumeric NDC/lot/UPC codes) and `6/12` wear Ricky's personal `-SE/-E/n-` affixes.
3. **Phone-Keypad (`ITU E.161 / T9`) & `QWERTY` Keyboard-Adjacency Slip Nulls (`FALSIFIED`, All `p ≥ 0.075`):** Across `10,000` random `26`-letter relabelings preserving token and digraph structure, **zero** subsets (`Full Corpus`, `6 3B_OOV`, `L04 PRPPIT+XLYPPIY`, or `36 Visual CORE_6 Stamps`) show significant T9 same-key enrichment (`all p ≥ 0.0750`; `3B_OOV p = 0.6964`), QWERTY key-adjacency (`all p ≥ 0.1101`; `PRPPIT+XLYPPIY 0.0%` non-identical `p = 1.0000`), or shortened QWERTY distance (`all p ≥ 0.3555`). Even `PRPPIT`'s `6/6` top-row letters (`43.4%` corpus top-row share) fails `×35` `L ≥ 6` Bonferroni correction (`raw p = 0.0067, Bonf = 0.2346` NS).

---

## 2. Exact Canonical Geminate (`XX`) Census & `4`-Baseline Suppression Proof

### 2.1 Complete Inventory of All `4` Geminate Tokens (`4 / 587 = 0.68%` Pairs) & Exact `6` `3B_OOV` Tokens

| Token (`Line`) | `H63` Tier | `CORE_6` Stamp? | Length (`alpha`) | Adjacent `XX` Geminates | Structural Classification |
| :--- | :---: | :---: | ---: | :---: | :--- |
| **`L04 PRPPIT`** | `NA_CODE` | `NO` | `6` | **`PP`** (`pos 2–3`) | Adjacent `L04` visual twin echo (`PRPPIT` / `XLYPPIY`) |
| **`L04 XLYPPIY`** | `NA_CODE` | `YES` (`XL*`) | `7` | **`PP`** (`pos 3–4`) | Adjacent `L04` visual twin echo (`PRPPIT` / `XLYPPIY`) |
| **`L07 GDDmnSE`** | `T1` | `NO` | `7` | **`DD`** (`pos 1–2`) | Real English compound boundary (`god-damn` `D+D`) |
| **`L30 mUNDDLSE`** | **`3B_OOV`** | `NO` | `8` | **`DD`** (`pos 3–4`) | Sole `3B_OOV` geminate (`muddle/Monday` `D+D` stop) |
| `L05 nTOSNENTXSE` | `3B_OOV` | `NO` | `11` | *none* | `0` adjacent doubles |
| `L06 vRGLSnE` | `3B_OOV` | `NO` | `7` | *none* | `0` adjacent doubles |
| `L07 NOPFSE` | `3B_OOV` | `NO` | `6` | *none* | `0` adjacent doubles |
| `L19 mUNSAISTEN` | `3B_OOV` | `NO` | `10` | *none* | `0` adjacent doubles |
| `L28 nTSRCROnE` | `3B_OOV` | `NO` | `9` | *none* | `0` adjacent doubles |

- **Exact `3B_OOV` Concentration Test:** `1 / 6 (16.7%)` vs. `3 / 181 (1.66%)` tokens (**1-sided Fisher `p = 0.1232` NS**); `1 / 45 (2.22%)` vs. `3 / 542 (0.55%)` pairs (**`p = 0.2738` NS**).
- **Exact `L ≥ 6` Length Localization Test:** `4 / 35 (11.4%)` vs. `0 / 152 (0.0%)` tokens (**`Fisher p = 0.0011`**); `4 / 209 (1.91%)` vs. `0 / 378 (0.00%)` pairs (**`p = 0.0158`**).

### 2.2 Geminate Suppression Against `4` Real Benchmarks

| Corpus / Baseline | Adjacent `XX` Pair Rate | Token Rate (`≥1 XX`) | Suppression Ratio vs. McCormick | Exact `p`-Value (1-Sided Less) |
| :--- | ---: | ---: | ---: | ---: |
| **Ricky McCormick (`mccormick_canonical_tokens.tsv`)** | **`4 / 587 (0.68%)`** | **`4 / 187 (2.14%)`** | `1.0×` *(Ref)* | — |
| **1. Ricky i.i.d. Letter Marginal (`IC = 8.99%`)** | `52.8 / 587 (8.99%)` | — | **`13.2×` suppression** | **`4.75 × 10⁻¹⁹`** *(binom)* |
| **2. Disemvoweled English (`common_3k` Zipf)** | `7.21%` | `18.2%` | **`10.6×` suppression** | **`1.67 × 10⁻¹⁴`** *(binom)* |
| **3. Standard English (`common_3k` Zipf)** | `3.54%` | `18.4%` | **`5.2×` suppression** | **`7.04 × 10⁻⁶`** *(binom)* |
| **4. Real Freedmen's Bureau Semi-Literate AAVE** *(8 live UMD FSSP docs, `7,959` toks, `26,997` pairs)* | `782 / 26,997 (2.90%)` | `9.2%` | **`4.3×` suppression** | **`1.77 × 10⁻⁴`** *(Fisher)* |

*(Live UMD FSSP diplomatic source URLs fetched via `curl` on `2026-12-19` from `https://www.freedmen.umd.edu/sampdocs.htm`: `https://www.freedmen.umd.edu/rice.htm`, `https://www.freedmen.umd.edu/Bright.htm`, `https://www.freedmen.umd.edu/Chanie.htm`, `https://www.freedmen.umd.edu/Colyer.htm`, `https://www.freedmen.umd.edu/Golden.htm`, `https://www.freedmen.umd.edu/Head.htm`, `https://www.freedmen.umd.edu/Scruggs.htm`, `https://www.freedmen.umd.edu/Soule.htm`.)*

---

## 3. Environmental-Print / Label Fragmentation, `ITU E.161` Keypad & `QWERTY` Null Tests

### 3.1 Environmental-Print / Rx / Packaging Code Substring Test (`10,000` Trials)
Testing the `12` target strings (`6` `3B_OOV` + `PRPPIT`, `XLYPPIY` + `4` visual `CORE_6` cores `NCBE, XL, RCBRN, RCMSP`) against a pre-specified `77`-code 1999 US Rx/hospital/retail/postal code list (`RX, MG, ML, TAB, CAP, PRN, BID, TID, OTC, NDC, LOT, EXP, ER, ICU, MD, RN, BP, HR, IV, EKG, XS, SM, LG, XL, XXL, OZ, LB, QT, PT, PKG, UPC, SKU, QTY, MO, IL, FL, STL, ST, RD, AVE, HWY, RTE, ZIP, PO`, etc.):
- **Observed Hits:** Exactly **`5` hits across `5 / 12` tokens** (`nTOSNENTXSE → XS`, `mUNSAISTEN → ST`, `XLYPPIY → XL`, `XL → XL`, `RCBRn → RN`; **`0` hits** in `vRGLSnE, NOPFSE, nTSRCROnE, mUNDDLSE, PRPPIT, nCBE, RCmSP`).
- **Matched Random-String Null (`10,000` Ricky-Marginal Draws of Identical Lengths):** Mean **`5.03 ± 2.17`** hits → **exact `perm p (total) = 0.5771`**, **`p (tokens) = 0.3899`** (**CLEAN NULL — zero enrichment above random letter overlap!**).
- **Structural Refutation:** **`0 / 12`** target tokens contain digits (contradicting alphanumeric NDC/lot/UPC/expiry label strings), whereas **`6 / 12`** carry Ricky's own `-SE/-E` and `n-` personal affixes.

### 3.2 `ITU E.161` Phone Keypad (`T9`) & `QWERTY` Keyboard-Adjacency Permutation Tests (`10,000` Relabelings)

Preserving exact token and digraph frequencies while randomly permuting the `26` letters onto `ITU E.161` buttons (`2=ABC..9=WXYZ`) and staggered US `QWERTY` coordinates (`adj` = Euclidean key distance `≤ 1.5`):

| Corpus Slice (`n` Pairs / Non-Identical) | T9 Same-Key Obs vs. Null (`p_10k`) | T9 Non-Ident (`p_10k`) | QWERTY Adj Obs vs. Null (`p_10k`) | QWERTY Non-Ident (`p_10k`) | QWERTY Mean Dist Obs vs. Null (`p_short`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Full Corpus (`187` toks, `587 / 583`)** | `17.5%` vs `9.8%` (`0.0750`) | `17.0%` (`0.0750`) | `25.7%` vs `17.6%` (`0.1101`) | `25.2%` (`0.1101`) | `3.196` vs `3.365` (`0.3555`) |
| **`6` `3B_OOV` Monsters (`45 / 44`)** | `8.9%` vs `11.1%` (`0.6964`) | `6.8%` (`0.6964`) | `15.6%` vs `18.8%` (`0.6986`) | `13.6%` (`0.6986`) | `3.308` vs `3.315` (`0.5141`) |
| **`L04` Twins `PRPPIT+XLYPPIY` (`11 / 9`)** | `36.4%` vs `25.7%` (`0.2305`) | `22.2%` (`0.2305`) | `18.2%` vs `31.9%` (`1.0000`) | **`0.0%` (`1.0000`)** | `3.180` vs `2.761` (`0.7423`) |
| **`36` Visual `CORE_6` Stamps (`139 / 138`)** | `20.1%` vs `10.0%` (`0.1474`) | `19.6%` (`0.1474`) | `10.8%` vs `17.7%` (`0.6845`) | `10.1%` (`0.6845`) | `3.142` vs `3.357` (`0.3916`) |

- **Post-Hoc `QWERTY` Top-Row Check on `L04 PRPPIT / XLYPPIY`:** Because `E, R, T, P, Y, I, O, W, U` already account for **`43.4%`** of all letters in McCormick's corpus, `PRPPIT`'s `6/6` top-row letters (`raw p = 0.0067`) fails Bonferroni correction across the `35` `L ≥ 6` tokens (`Bonf p = 0.2346` NS), and `16` tokens (`L ≥ 4`) hit `≥ 75%` top-row purely from high-frequency English letters (`PRSE, DPRE, TENE, PRTSE, TOTE`).

---

## 4. Mechanistic Synthesis & Workspace Hygiene

1. **Why Geminates Are Suppressed `4.3×–13.2×` Across the Manuscript:** A writer subvocalizing consonant skeletons (`H102`) writes **one consonant glyph per spoken consonant phoneme**, collapsing English orthographic doubles (`SS→S, LL→L, TT→T, RR→R, NN→N`) to `0 / 587`. The sole `4` exceptions split cleanly into **`2` real English `DD` stop-geminates** (`L07 GDDmnSE` = *god-damn*, `L30 mUNDDLSE`) and **`1` unique adjacent `L04` visual mirror pair** (`PRPPIT` / `XLYPPIY`, to be pixel-audited by `@glyph-auditor` in `H134`).
2. **Workspace Hygiene:** All temporary HTML downloads and scripts in `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/phonetic_r35/` were deleted immediately after verification.
