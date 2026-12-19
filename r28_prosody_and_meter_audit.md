# Round 28 (`H106`) — Prosodic Breath-Group Rhythm, Initial-Consonant Alliteration, Coda-Rhyme Chaining & Vowel Assonance Audit

**Agent:** `phonetic-decoder`  
**Date:** 2026-12-19  
**Input Dataset:** Directly loaded from `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` (`SHA-256: 13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`; `31` lines, `36` parenthetical/visual clauses, `187` unified tokens; `103` `H63` non-`CORE_6` alphabetic stems).  
**Statistical Benchmarks:** `1,000` length-matched **Natural English prose clause draws** (`15,000` clauses from `/usr/share/doc`) & `1,000` **Zero-Truncated Poisson nulls** (Part 1), plus **`10,000` within-mode permutations** across `Lag 1, 2, 3` and `Same-Line` with Benjamini–Hochberg FDR across all `11` valid de-confounded core tests (Parts 2–3).

---

## Executive Verdict (`H106`: FALSIFIED FOR STANDALONE POETIC METER, CODA-RHYME CHAINING, ASSONANCE & INDEPENDENT ALLITERATION — PHONETIC ECHO LIVES STRICTLY IN `-SE/-E`/`n-` AFFIX CADENCE & `H66` `ed ≤ 1` SELF-MUTATIONS)

1. **Breath-Group / Clause Rhythm — Memo-Pad Line Packing (Poisson), NOT Poetic Meter (`Part 1`):**
   - Visual/parenthetical clauses (`n = 36`: `med 5.0` tokens / `7.0` sonority beats / `21.0` chars; `CV = 0.417–0.434`) and physical lines (`n = 31`: `med 6.0` tokens / `8.0` beats / `23.0` chars; `CV = 0.316–0.332`) are completely stationary across all `4` physical sittings (`Kruskal–Wallis all p ≥ 0.140`, Clause `KW p = 0.546–0.911`).
   - Although tighter than open English prose clauses (`EngCV = 0.564–0.575`, `z = -2.43 to -4.10, p = 0.0010–0.0050`), they match a **zero-truncated Poisson count process** (`Clause tokens CV = 0.434 vs. PoisCV 0.432 ± 0.053, z = +0.04, p = 0.527`; `Line beats CV = 0.332 vs. PoisCV 0.342, z = -0.24, p = 0.430`), demonstrating physical memo-pad line-width and telegraphic todo-bullet packing rather than metrical syllable counting.
2. **De-Confounded Stem Coda-Rhyme Chaining (`C_last`) & Internal Vowel Assonance (`V_int`) — `100%` NULL (`Part 2`):**
   - Once surface `-SE`/`-E` suffixes are stripped, adjacent stem-final coda rhyming is **exact random chance** across every scope and lag: `NON_CORE6 Lag-1 = 9/74 (12.2% vs. 12.4% null, z = -0.07, p = 0.5828)`; excluding exact stem repeats `7/72 (9.7% vs. 12.0%, z = -0.64, p = 0.6905)`; `Same-Line 18/157 (11.5% vs. 12.5%, p = 0.6940)`; `Mode A L1 p = 0.452`, `Mode B L1 p = 0.775`; `Hyphen chains L1 2/10 (20.0% vs. 12.5%, p = 0.3577; 1/9 = 11.1%` excl. `TRSE-TRSE`).
   - Non-terminal internal vowel assonance (`V_int`) is likewise **exact chance**: `NON_CORE6 Lag-1 = 3/13 (23.1% vs. 23.9%, z = -0.07, p = 0.6373)`; `Same-Line = 4/15 (26.7% vs. 24.2%, p = 0.4973)`.
3. **Initial-Consonant Alliteration (`C_first`) — Cleanly Explained Away by `n-` Clitic Runs + `H66` `ed ≤ 1` Local Self-Mutations (`Part 2–3`):**
   - **Surface confound exposed:** Raw unstripped `C_first` shows an apparent `Lag-1` spike (`16/74 = 21.6% vs. 10.9%, z = +3.25, p = 0.0026`) inflated by consecutive pre-consonantal `n-` clitic bursts (`L02 nPInSE nPBSE`, `L28 nTRLE nTSRCROnE`).
   - **Stripping `n-`:** De-confounded stem `C_first` at `Lag-1` drops to a sub-FDR nominal lift (`12/74 = 16.2% vs. 8.3%, z = +2.56, raw p = 0.0157`, **`11`-test `BH-FDR q = 0.1727` [NS]**), vanishes below null at `Lag-2` (`4.4%, p = 0.909`), `Lag-3` (`4.0%, p = 0.899`), `Same-Line` (`10.2%, p = 0.224`), and inside lexical hyphen chains (`2/10 = 20.0%, p = 0.206`; `1/9 = 11.1%` excl. `TRSE-TRSE`).
   - **Crucial `H66` De-Confounding:** Five of the `12` Lag-1 stripped alliteration pairs (`5/12`) are literally `ed ≤ 1` verbatim repeats or `H66` local single-letter self-mutations (`L02 nPInSE–nPBSE [ed=1]`, `L20 TRSE–TRSE [ed=0]`, `L20 mKSE–n-mRSE [ed=1]`, `L21 SAEOnSE–SE [ed=1]`, `L22 PTE–2PTE [ed=0]`). **Removing those `5` `ed ≤ 1` pairs collapses Lag-1 alliteration straight to `7 / 69 = 10.1%` vs. `8.3%` null (`exact binom p = 0.348` — pure chance)!**

---

## 1. Part 1 — Breath-Group, Clause & Line Beat Regularity (`36` Clauses, `31` Lines)

Syllable-beat proxy (`n_bt`) counts vowel nuclei (excluding silent final `-E` after consonants) plus Clements (1990) sonority local maxima inside unbroken consonant runs (`min 1` beat per token).

| Unit & Metric | `Mean` | `Med` (`IQR`) | **Obs `CV`** | `1,000` Zero-Trunc. Poisson `CV` (`z, p_lo`) | `1,000` English Prose Clause `CV` (`z, p_lo`) | 4-Sitting `KW H (p)` |
| :--- | ---: | :---: | ---: | :---: | :---: | :---: |
| **Clauses (`n = 36`) — Tokens** | `5.19` | `5.0` (`3.8–7.0`) | **`0.434`** | `0.432 ± 0.053` (`+0.04, 0.5265`) | `0.566 ± 0.054` (`-2.47, 0.0050`) | `0.54` (`0.9110`) |
| **Clauses (`n = 36`) — Beats** | `7.33` | `7.0` (`5.0–10.0`) | **`0.434`** | `0.368 ± 0.045` (`+1.45, 0.9191`) | `0.575 ± 0.058` (`-2.43, 0.0020`) | `1.18` (`0.7590`) |
| **Clauses (`n = 36`) — Chars** | `22.08` | `21.0` (`16.8–29.0`) | **`0.417`** | `0.212 ± 0.025` (`+8.21, 1.0000`) | `0.564 ± 0.056` (`-2.61, 0.0040`) | `2.13` (`0.5460`) |
| **Lines (`n = 31`) — Tokens** | `6.03` | `6.0` (`5.0–7.0`) | **`0.327`** | `0.405 ± 0.053` (`-1.47, 0.0799`) | `0.567 ± 0.061` (`-3.90, 0.0010`) | `4.57` (`0.2065`) |
| **Lines (`n = 31`) — Beats** | `8.48` | `8.0` (`6.0–11.0`) | **`0.332`** | `0.342 ± 0.045` (`-0.24, 0.4296`) | `0.572 ± 0.061` (`-3.94, 0.0010`) | `3.38` (`0.3369`) |
| **Lines (`n = 31`) — Chars** | `25.42` | `23.0` (`20.0–32.5`) | **`0.316`** | `0.196 ± 0.025` (`+4.77, 1.0000`) | `0.566 ± 0.061` (`-4.10, 0.0010`) | `5.49` (`0.1395`) |

- **Per-Sitting Clause Means (`P1 / Sit 1 / Sit 2 / Sit 3`):** Tokens `5.3 / 4.8 / 5.5 / 4.8` (`KW p = 0.911`); Beats `7.1 / 6.6 / 8.4 / 7.2` (`p = 0.759`); Chars `22.1 / 19.2 / 25.2 / 20.3` (`p = 0.546`) — showing uniform, unmetrical telegraphic bullet lengths across all four writing sessions.

---

## 2. Part 2 — Alliteration, Coda-Rhyme Chaining & Vowel Assonance (`10,000` Within-Mode Permutations)

### 2A. Complete Multi-Scope & Multi-Lag Permutation Matrix

| Phonological Feature | Scope | **Lag-1** Obs (Null, `z`, `p`) | **Lag-2** Obs (Null, `z`, `p`) | **Lag-3** Obs (Null, `z`, `p`) | **Same-Line** Obs (Null, `z`, `p`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Alliteration (Stripped `C_first`)** | `ALL_TOKENS` (`incl. CORE_6`) | `14/130 = 10.8%` (`9.3%, +0.63, 0.309`) | `6/99 = 6.1%` (`9.2%, -1.12, 0.912`) | `6/69 = 8.7%` (`9.3%, -0.17, 0.631`) | `33/393 = 8.4%` (`9.3%, -0.63, 0.762`) |
| | **`NON_CORE6` (`H63` stems)** | **`12/74 = 16.2%` (`8.3%, +2.56, 0.0157`)*** | `2/45 = 4.4%` (`8.4%, -0.98, 0.909`) | `1/25 = 4.0%` (`8.4%, -0.82, 0.899`) | `16/157 = 10.2%` (`8.4%, +0.88, 0.224`) |
| | `NON_CORE6` (excl. exact dup) | `10/72 = 13.9%` (`8.0%, +1.94, 0.0265`) | `2/45 = 4.4%` (`8.0%, -0.91, 0.893`) | `1/25 = 4.0%` (`8.0%, -0.75, 0.885`) | `14/155 = 9.0%` (`8.0%, +0.52, 0.262`) |
| | `NON_CORE6` Mode A / Mode B | `14.9% (0.091)` / `18.5% (0.057)` | `7.7% (0.649)` / `0.0% (1.000)` | `0.0% (1.000)` / `9.1% (0.623)` | `10.8% (0.243)` / `9.4% (0.423)` |
| **Alliteration (Raw Unstripped `C_first`)** | `NON_CORE6` *(confounded by `n-`)* | `16/74 = 21.6%` (`10.9%, +3.25, 0.0026`) | `6/45 = 13.3%` (`10.9%, +0.55, 0.360`) | `2/25 = 8.0%` (`11.0%, -0.49, 0.786`) | `26/157 = 16.6%` (`10.9%, +2.44, 0.018`) |
| **Coda-Rhyme (Stripped `C_last`)** | `ALL_TOKENS` (`incl. CORE_6`) | `16/130 = 12.3%` (`12.2%, +0.05, 0.518`) | `7/99 = 7.1%` (`12.1%, -1.59, 0.970`) | `6/69 = 8.7%` (`12.1%, -0.89, 0.859`) | `40/393 = 10.2%` (`12.1%, -1.18, 0.906`) |
| | **`NON_CORE6` (`H63` stems)** | **`9/74 = 12.2%` (`12.4%, -0.07, 0.583`)** | `3/45 = 6.7%` (`12.6%, -1.23, 0.939`) | `5/25 = 20.0%` (`12.7%, +1.12, 0.198`) | `18/157 = 11.5%` (`12.5%, -0.42, 0.694`) |
| | `NON_CORE6` (excl. exact dup) | `7/72 = 9.7%` (`12.0%, -0.64, 0.691`) | `3/45 = 6.7%` (`12.3%, -1.19, 0.932`) | `5/25 = 20.0%` (`12.3%, +1.21, 0.177`) | `16/155 = 10.3%` (`12.2%, -0.74, 0.743`) |
| | `NON_CORE6` Mode A / Mode B | `12.8% (0.452)` / `11.1% (0.775)` | `3.8% (0.964)` / `10.5% (0.787)` | `28.6% (0.066)` / `9.1% (0.824)` | `11.8% (0.491)` / `10.9% (0.850)` |
| **Vowel Assonance (`V_int`)** | `ALL_TOKENS` (`incl. CORE_6`) | `5/18 = 27.8%` (`22.1%, +0.60, 0.363`) | `1/6 = 16.7%` (`21.1%, -0.27, 0.762`) | `0/1 = 0.0%` (`19.6%, -0.49, 1.000`) | `6/25 = 24.0%` (`21.8%, +0.28, 0.457`) |
| | **`NON_CORE6` (`H63` stems)** | **`3/13 = 23.1%` (`23.9%, -0.07, 0.637`)** | `1/2 = 50.0%` (`26.1%, +0.77, 0.455`) | `0/0` *(empty, excl. FDR)* | `4/15 = 26.7%` (`24.2%, +0.23, 0.497`) |

*\*`11`-test BH-FDR across all valid core de-confounded `NON_CORE6` tests (`C_first` [4 lags] + `C_last` [4 lags] + `V_int` [3 valid lags]): **`0 / 11` survive `BH-FDR q < 0.05` (`min BH-q = 0.1727` for `C_first Lag-1`; second-lowest `BH-q = 0.822`)**!*

### 2B. De-Confounding the `12` Lag-1 Stripped Alliteration Pairs From `H66` (`ed ≤ 1`)
The `12` observed Lag-1 `NON_CORE6` stripped-`C_first` matches are:
- **`5` `ed ≤ 1` verbatim repeats / `H66` local motor self-mutations:** `L02 nPInSE–nPBSE (PN/PB, ed=1)`, `L20 TRSE–TRSE (TR/TR, ed=0)`, `L20 mKSE–n-mRSE (MK/MR, ed=1)`, `L21 SAEOnSE–SE (SN/S, ed=1)`, `L22 PTE–2PTE (PT/PT, ed=0)`.
- **`7` `ed ≥ 2` distinct-stem pairs:** `L01 mND–mKnE (M, ed=2)`, `L01 mKnE–MRSE (M, ed=2)`, `L05 CRSLE–CITRSE (C, ed=3)`, `L08 TENE–TFRNE (T, ed=2)`, `L19 mUNSAISTEN–mU (M, ed=5)`, `L28 nTRLE–nTSRCROnE (T, ed=4)`, `L30 mRE–mUNDDLSE (M, ed=4)` (`4/7` `M`-onset).
- **Exact `ed ≥ 2` residual rate:** **`7 / 69 = 10.1%` vs. `8.3%` null (`exact one-sided binom p = 0.348` — PURE CHANCE!)**.

---

## 3. Part 3 — Lexical Hyphen Chains (`L05, L14, L15, L20`, `n = 14` Non-Code Chain Tokens)

| Line | Lexical Hyphen Chain (`H70`) | Stripped `C_first` | Stripped `C_last` |
| :---: | :--- | :---: | :---: |
| `L05` | `nTOSNENTXSE - CRSLE - CITRSE` | `[T, C, C]` | `[X, L, R]` |
| `L14` | `GLSE - SE` | `[G, S]` | `[L, S]` |
| `L15` | `mTSE - CTSE - WSE - FRTSE` | `[M, C, W, F]` | `[T, T, S, T]` |
| `L20` | `KLSE - LRSTE - TRSE - TRSE - mKSE` | `[K, L, T, T, M]` | `[L, T, R, R, K]` |

- **Alliteration inside hyphen chains:** `Lag-1 = 2/10 (20.0% vs. 8.5%, p = 0.2057; 1/9 = 11.1%` excl. `TRSE–TRSE`); `Same-Chain = 2/20 (10.0% vs. 8.6%, p = 0.5011)` — **NULL**.
- **Coda-rhyme inside hyphen chains:** `Lag-1 = 2/10 (20.0% vs. 12.5%, p = 0.3577; 1/9 = 11.1%` excl. `TRSE–TRSE`); `Same-Chain = 4/20 (20.0% vs. 12.6%, p = 0.2340)` — **NULL**.

---

## 4. Cognitive Synthesis (`H102 + H106`)

Combining `H102` (subvocalized English-phonotactic syllable structure inside each non-code stem) with `H106` (zero poetic meter, zero coda-rhyme chaining, zero assonance, and zero standalone alliteration beyond `n-` clitic bursts and `H66`'s `ed ≤ 1` motor self-mutations) sharpens the exact mental portrait of Ricky McCormick's writing: he subvocalized **individual English-like open/liquid-final syllables** wrapped in habitual **`-SE/-E` / `n-` affix cadence** and occasional **single-letter `ed ≤ 1` local motor re-uses (`H66`)**, paced into ordinary **Poisson memo-pad todo bullets (`med 5.0` tokens / `7.0` beats)** — NOT rhymed verse, spoken poetry, or alliterative chants.
