# Round 7 Analysis: Lexicon-Free MDL/BPE Sub-Word Grammar Induction & Dissection of `AL-PRPPIT XLYPPIY` and `mUN-`

**Author:** `code-cracker`
**Scope:** (1) Unsupervised, lexicon-free Byte-Pair Encoding (BPE) and Minimum Description Length (MDL) sub-word grammar induction (`k = 1..40` merges) on McCormick's exact 759-character consensus stream (`raw` continuous AND space-delimited) benchmarked against 5 length-matched control generators (`30` draws each); (2) targeted structural and probabilistic dissection of the two remaining localized anomalies: `AL-PRPPIT XLYPPIY` (P1 L04) and the `NOTES`-exclusive `mUN-` family (`mUNSAISTEN`, `mU NARSE`, `1/2 mUNDDLSE`).

---

## Executive Summary

1. **Lexicon-Free MDL/BPE Automatically Rediscovers the Corpus's Exact Compositional Anatomy:** With **zero** English dictionary, **zero** linguistic prior, and **zero** human labeling, greedy BPE+MDL (`k* = 21` space-delimited merges) independently recovers every major structural unit identified across Rounds 1–6: **`SE`** (`k=1`, `-126.5` bits), **`CB`** (`k=2`, `-89.1`), **`RSE`** (`k=3`, rediscovering the Round 3 liquid-coda suffix!), **`NCB`→`NCBE`** (`k=4–5`, `-87.6`), **`LD`→`WLD`** (`k=6,8`, `-87.2`), **`XL`** (`k=12`, `-14.2`), **`LSE`** (`k=13`), **`RCB`→`RCBR`→`RCBRNSE`** (`k=15–16,21`, 7-char induced formula), **`PRSE`** (`k=17`), and **`BSE`** (`k=20`, `-11.2`). In raw continuous mode (`k* = 16`), BPE additionally fuses the exact 7-char super-formula **`WLDNCBE`** (`k=14`, 7×, `-15.3` bits).
2. **Dead-Center MDL Match to *Hamptonese*-Style Template Pseudo-Writing (`G14`), Separated by `5.4σ–17.8σ` from Markov-2 & Prefix-Truncated English:** In space-delimited mode, McCormick achieves **`13.2%` MDL compression** (`MDL* = 4.109` b/ch, `R@15 = 0.734`, `R@25 = 0.678`, `R@40 = 0.625`, `MaxSub = 7`), sitting dead-center on **`G14` *Hamptonese*-Template** (`12.3%`, `MDL* = 4.010`, `z_MDL* = +0.83`, `z_Save = +0.39`). By contrast, McCormick compresses dramatically better than **Plain English** (`8.3%`, `z_MDL* = -2.70`), **Disemvoweled English** (`5.1%`, `z_MDL* = -3.02`), **Order-2 Character Markov** (`4.1%`, `z_MDL* = -5.38`, `z_Save = +9.45`, `MaxSub = 2.9`), and **Prefix-Truncated English + `(-E/-SE)`** (`3.8%`, `z_MDL* = -5.63`, `z_Save = +17.77`, `k* = 1.4`).
3. **`AL-PRPPIT XLYPPIY` (P1 L04) — Motor-Echo / Visual-Rhythm Riffing Best Supported:** Combines 3 independent extreme statistical outliers in a 15-char span (`2/3` corpus `Y`s inside 7-char `XLYPPIY`, `p = 2.18e-4`; `5` `P`s in 15 chars, `p = 1.77e-4`; ONLY `2` `PP` tokens in 181 sitting adjacent, `p = 1.11e-2`) plus `#57`'s taller height (`23 vs 18 px, p = 0.0218`) at identical fluent pen width (`4.14 vs 4.11 px`). Local single-letter remaps of `P` (`0/26` hits) and `PP`-collapse (`0` hits for `LPRPT`/`XLYPY`/`YPY`; only `PARAPET` for `PRPT`) both fail. Shared `PPI` (`LCS = 3`) + parallel `AL-`/`XL` prefixes + palindromic `Y-P-P-I-Y` match the corpus's adjacent motor-echo doublet pattern (`LRSE↔RLSE`, `LSPnSE↔nGSPSE`, `mUNSAISTEN↔mUNARSE`).
4. **`mUN-` Family (`mUNSAISTEN`, `mU NARSE`, `1/2 mUNDDLSE`) — Non-Significant Page Split (`p = 0.248`) & Alliterative Box-2 Doublet:** Exclusivity to NOTES (`3/99` vs. `0/90` P1) is not statistically significant (`Fisher p = 0.248`); 2 of 3 tokens form an alliterative doublet (`Jaccard = 0.67, LCS = 3`) in Box 2 L19 right at the `↑` insertion arrow origin. All 3 tokens have **`0` exact skeleton matches** in 85k `en-US.dic`, and calendar/money compounds require heavy edits (`rawED = 5–9, skED = 3–6`), leaving `1/2 mUNDDLSE` (sitting above `D-W-m-Y`) as a plausible *month/money* ear-spelling seed on L30 while Box 2 L19 acts as an echoic header motif.

---

## 1. Lexicon-Free Unsupervised BPE & MDL Sub-Word Grammar Induction

### 1.1 Exact MDL Formulation & Controls
At merge step $k \in \{0, 1, \dots, 40\}$, the total description length is:
$$\text{MDL}(k) = L_k \cdot H_0(\text{stream}_k) + \sum_{j=1}^{k} 2 \log_2(|\Sigma_0| + j - 1)$$
where the first term is exact empirical zeroth-order entropy coding of the compressed sequence of length $L_k$, and the second term is the exact codebook cost of specifying each binary merge rule $(a, b) \to c$. In **Space-Delimited Mode**, word-boundary sentinels `_` block cross-word merges; in **Raw Continuous Mode**, all `759` alpha characters form one continuous stream. Five controls (`30` independent 759-char draws each): **(a)** Plain English prose (local stdlib docstrings filtered to `en-US.dic`), **(b)** Disemvoweled English prose, **(c)** Length-matched Prefix-Truncated English (`common_3k`) + McCormick's `-E`/`-SE`/`n-` rates, **(d)** *Hamptonese*-Style Template Pseudo-Writing (`G14`: McCormick anchor proportions + English-phonotactic Markov stems + `{-E,-SE,-RE,-RSE}`), and **(e)** Order-2 Character Markov trained directly on McCormick's own character trigrams.

### 1.2 Benchmark Comparison Table (`Space-Delimited` & `Raw Continuous`)

| Corpus / Control (`30` Draws, `N = 759` Chars) | `MDL_0` | `MDL*` | `Save%` | `k*` | `R@15` | `R@25` | `R@40` | `MaxSub` | `z_MDL*` | `z_Save` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **SPACE-DELIMITED: McCORMICK OBSERVED** | **`4.731`** | **`4.109`** | **`13.2%`** | **`21`** | **`0.734`** | **`0.678`** | **`0.625`** | **`7`** | — | — |
| (d) *Hamptonese*-Template (`G14`) | `4.572` | **`4.010`** | **`12.3%`** | `16.6` | `0.723` | `0.670` | `0.622` | `6.1` | **`+0.83`** | **`+0.39`** |
| (a) Plain English Prose | `4.970` | `4.557` | `8.3%` | `35.2` | `0.807` | `0.741` | `0.672` | `7.3` | `-2.70` | `+1.65` |
| (b) Disemvoweled English | `4.948` | `4.699` | `5.1%` | `23.6` | `0.822` | `0.773` | `0.721` | `4.5` | `-3.02` | `+2.58` |
| (e) Order-2 Char Markov (MC) | `4.709` | `4.517` | `4.1%` | `8.1` | `0.791` | `0.741` | `0.690` | `2.9` | **`-5.38`** | **`+9.45`** |
| (c) Prefix-Trunc Eng + `(-E/-SE)` | `4.615` | `4.440` | `3.8%` | `1.4` | `0.796` | `0.748` | `0.699` | `2.0` | **`-5.63`** | **`+17.77`** |
| **RAW CONTINUOUS: McCORMICK OBSERVED** | **`3.865`** | **`3.405`** | **`11.9%`** | **`16`** | **`0.668`** | **`0.598`** | **`0.536`** | **`7`** | — | — |
| (d) *Hamptonese*-Template (`G14`) | `3.716` | `3.305` | `11.1%` | `13.7` | `0.660` | `0.595` | `0.531` | `5.5` | `+0.97` | `+0.34` |
| (e) Order-2 Char Markov (MC)* | `3.855` | `3.430` | `11.0%` | `19.9` | `0.669` | `0.594` | `0.520` | `5.0` | `-0.33` | `+0.50` |
| (a) Plain English Prose | `4.107` | `3.824` | `6.9%` | `26.2` | `0.755` | `0.676` | `0.591` | `7.5` | `-1.92` | `+1.07` |
| (b) Disemvoweled English | `3.788` | `3.613` | `4.6%` | `15.9` | `0.735` | `0.662` | `0.583` | `5.7` | `-1.78` | `+2.36` |
| (c) Prefix-Trunc Eng + `(-E/-SE)` | `3.673` | `3.517` | `4.2%` | `1.7` | `0.715` | `0.658` | `0.598` | `2.4` | `-1.72` | `+7.93` |

*\*Crucial Mode Contrast: In RAW continuous mode, an Order-2 Markov chain trained directly on McCormick's own trigrams accidentally regenerates `NCBE` and `WLD` across space boundaries (`z_MDL* = -0.33`). Once real token boundaries are respected (Space-Delimited), Markov-2 collapses by **`-5.38σ` / `+9.45σ` (`MaxSub = 2.9` vs. `7`)**, proving McCormick's multi-character formulas are rigidly token-aligned rather than local trigram drift.*

### 1.3 Complete Lexicon-Free Induced Sub-Word Inventory (`k* = 21` Space-Delimited + Key Raw Merges)
Every optimal-MDL rule (`*` = reduces total MDL up to `k* = 21`) discovered purely from character compression:

| Step | Induced Unit | Freq | `ΔMDL` (bits) | Structural Identity (Independently Confirmed) |
| ---: | --- | ---: | ---: | --- |
| 1 | **`SE`** | 69 | `-126.5` | Primary habitual terminator suffix |
| 2 | **`CB`** | 25 | `-89.1` | Code-layer core (`nCBE`, `RCBRn(S)E`, `nCBRTSE`) |
| 3 | **`RSE`** | 19 | `-4.0` | Round 3 liquid-coda terminator (`-RSE`) |
| 4–5 | **`NCB` → `NCBE`** | 18 | `-87.6` | Primary clause-closing formula (4-char) |
| 6, 8 | **`LD` → `WLD`** | 13 | `-87.2` | Countable code-noun anchor (3-char) |
| 7, 9–11 | `NSE`, `RE`, `NE`, `TE` | 9–13 | `+6.7` | Secondary `-E`/`-SE` coda pairs |
| 12 | **`XL`** | 8 | `-14.2` | Productive bound/free sign-off tag |
| 13–14 | **`LSE`**, `TSE` | 7–8 | `+1.2` | Round 3 liquid-coda terminator (`-LSE`) |
| 15–16, 21 | **`RCB` → `RCBR` → `RCBRNSE`** | 5–6 | `-46.2` | **7-char** recurring code formula |
| 17 | **`PRSE`** | 6 | `-0.5` | P1 triad/header constant token |
| 18–20 | `KSE`, `LE`, **`BSE`** | 5–6 | `-25.1` | Round 3 labial-coda terminator (`-BSE`) + `KSE`/`LE` |
| *(Raw `k=14`)* | **`WLDNCBE`** | 7 | `-15.3` | **7-char** cross-token super-formula (`WLD` + `nCBE`) |

---

## 2. Targeted Structural Dissection of `AL-PRPPIT XLYPPIY` & `mUN-` Family

### 2.1 `AL-PRPPIT XLYPPIY` (P1 L04)
```
Token A:  A L - P R  [P P I]  T      (8 alpha chars; 2-L prefix AL- + 6-L stem PRPPIT)
Token B:  X L   Y    [P P I]  Y      (7 alpha chars; 2-L prefix XL  + 5-L stem YPPIY, palindromic!)
```
- **Exact Combined Anomaly Profile:**
  - `2/3` of all corpus `Y`s land inside 7-char `XLYPPIY` (**`p = 2.18 × 10⁻⁴`** for a fixed 7-char slot; `1.08 × 10⁻³` for a 15-char span).
  - `5` `P`s inside 15 chars (`33.3%` vs. corpus `P = 3.82%`: exact binomial **`p = 1.77 × 10⁻⁴`**).
  - The **ONLY `2` `PP`-bearing tokens** in the 181-token corpus sit directly adjacent (**`p = 1.11 × 10⁻²`**).
  - Parallel `-L` 2-letter prefixes (`AL-` vs. `XL`), aligned serifed `I`s in `PPI`, both non-`-E` before `nCBE`, and the **only** locally taller alpha pair on P1 (`23 vs 18 px, p = 0.0218`, `#57`) at fluent native pen width (`4.14 vs 4.11 px, p = 0.916`) and slant (`+4.6° vs +5.9°, p = 1.000`).
- **Testing 4 Concrete Generative Origins:**
  1. **(O2) Local `P`-substitution mini-cipher (`P → c`, all 26 letters):** **`0/26`** remaps produce ANY word in 85k `en-US.dic` from `PRPPIT`, `XLYPPIY`, `PRPIT`, or `XLYPIY`. **FALSIFIED.**
  2. **(O4) Simple consonant-duplication play (`PP → P`):** `PRPT` matches only `PARAPET` (1 word in 85k), while `LPRPT`, `XLYPY`, and `YPY` match **`0` words**. **FALSIFIED** as simple English word duplication.
  3. **(O3) Verbatim copied printed product/code pair:** Disfavored by `#57`'s fluent native-hand pen kinematics (`p = 0.916`) and `#52`/`#54`'s `0`-hit printed-artifact/OCR audits (at most a loose visual riff on an unknown printed word).
  4. **(O1) Visual-Rhythm / Motor-Echo Riffing — BEST-SUPPORTED:** Comparing character overlap across all 10 adjacent corpus echo pairs (`LRSE↔RLSE` Jaccard `1.00`, `LSPnSE↔nGSPSE` `0.67`, `mUNSAISTEN↔mUNARSE` `0.67` [`LCS=3`], `TFXLE↔TCXL` `0.50`, `AL-PRPPIT↔XLYPPIY` `0.38` [`LCS=3` = `PPI`]) shows `AL-PRPPIT XLYPPIY` shares the **longest non-affix substring (`3` chars)** of any non-identical adjacent pair in the corpus. Starting from `AL-PRPPIT` (possibly a garbled seed or deliberate nonce formula), the writer immediately riffed a symmetric rhythmic twin swapping `AL-` → `XL` and `PR-PPI-T` → palindromic `Y-PPI-Y`, scaling both slightly taller as a highlighted line-opening `AL ... nCBE` formula.

### 2.2 `mUN-` Family (`mUNSAISTEN` L19, `mU NARSE` L19, `1/2 mUNDDLSE` L30 — Exclusive to NOTES)
- **Page Distribution:** `3/99` on NOTES vs. `0/90` on P1 — Fisher two-sided **`p = 0.2477`** (NOT statistically significant by page count alone; `2/3` occur together in Box 2 L19 `(mUNSAISTEN mU NARSE)` directly at the origin of the upward `↑` insertion arrow). All 4 `N`s are **uppercase `N`** (`#9`), cleanly marking vowel-adjacent `-UN-`/`-EN`/`NA-` rather than pre-consonantal clitic `n-`.
- **Lexical & Compound Audit (`85k` `en-US.dic` + Calendar/Money Compounds):**
  - **Exact skeleton matches (`85k`):** **`0`** for all three (`MNSSTN`, `MNRS`, `MNDDL`). Nearest `sk_ED = 1` words are unrelated (`MENSURATION/MOONSTONE`; `AMNESIA/MANORS/MONROE`; `MANDALA/MIDDLE/MEDDLE`, `rawED = 2` `MUDDLE`).
  - **Calendar / Money Compounds:** All require heavy edits: `mUNSAISTEN` vs. *Mon-Sat-Sun* (`rawED = 5, skED = 3`), *money system* (`rawED = 7, skED = 4`), *maintenance* (`rawED = 8, skED = 5`); `mU NARSE` vs. *my nurse* (`rawED = 3, skED = 3`), *Monroe* (`rawED = 4, skED = 1`); `1/2 mUNDDLSE` vs. *1/2 Mondays* (`rawED = 5, skED = 3`), *1/2 month deals* (`rawED = 7, skED = 4`), *1/2 month dollars* (`rawED = 9, skED = 6`).
  - **Synthesis:** While `1/2 mUNDDLSE` sitting directly above `D-W-m-Y` remains a plausible *month/money* ear-spelling seed on L30, Box 2 L19 `(mUNSAISTEN mU NARSE)` behaves structurally as an **alliterative motor-echo doublet** (`Jaccard = 0.67`, `LCS = 3` [`MUN`]) parallel to `AL-PRPPIT XLYPPIY` and `LSPnSE nGSPSE`, reusing the writer's `mUN-` motif as a personal header/insertion tag.
