# Round 4 Analysis: Formal Shannon Unicity / Identifiability Bound & 2D Spatial / Margin-Compression Forensics

**Author:** `code-cracker`
**Scope:** (1) Formal information-theoretic channel model, empirical unigram + exact Forward-Backward Bigram HMM conditional entropy $H(M \mid C)$, external-information thresholds for $>50\%$ and $>90\%$ plaintext recovery, and exact multi-page sample-size threshold ($N$ pages for Bayes Factor $BF > 100$) separating `G14` (structured pseudo-writing) from `G15` (heavily deformed real English); (2) 2D vertical column alignment / line-to-line visual echo and right-margin edge-of-page compression forensics across P1 and NOTES.

---

## Executive Summary

1. **Irreducible Posterior Plaintext Entropy $H(M \mid C) \approx 344\text{–}597$ Bits Across the 2 Pages:** Under an empirical local English LM (`85,358` running tokens, `10,626` sentences, held-out `H1 = 9.191`, `H2 = 8.812 bits/word`), exact Forward-Backward Bigram HMM evaluation on McCormick's `101` non-code `C≥2` tokens yields **`429.4 bits`** (`4.25 bits/tok`, `40/101` unmatched) under clean disemvoweling ($\delta = 0.00$) and **`218.1 bits`** (`2.16 bits/tok`; unigram `358.6 bits`) under the verified noisy channel ($\delta = 0.25$). Adding the **14 atomic zero-context code morphemes** (`31.1%` of characters: **`125.5 bits`** at `|D|=500` to **`167.5 bits`** at `|D|=4,000`) yields a total irreducible plaintext uncertainty of **`344–597 bits`** — mathematically locking the two pages below the Shannon unicity threshold.
2. **External Information Required for $>50\%$ and $>90\%$ Recovery (Exact HMM Positive Control):** On real held-out telegraphic English clauses (`60` clauses, `333` content words), clean disemvoweling ($\delta = 0.00$) is **easily deciphered** unassisted (**`93.3%`** Top-1 accuracy, `H_bi = 0.25 bits/word`). At McCormick's verified noise regime ($\delta = 0.25$), unassisted Top-1 accuracy collapses to **`40.5%`** (`H_bi = 1.70 bits/word`), and random word cribbing (`25%–50%` of words revealed) barely moves non-cribbed accuracy (`41.0%–44.8%`) because telegraphic lists lack tight bigram constraints. Reaching **`>50%`** accuracy requires narrowing the unknown domain lexicon to **`|V| \le 500` words (`~4.6 bits/word` = `~465 bits` external prior → `64.6%`)**, and reaching **`>90%`** requires **`|V| < 100` words (`>6.9 bits/word` = `>700 bits` prior; even `|V|=100` caps at `85.6%`)**, **plus `126–168 bits`** of external key/crib information for the 14 opaque code morphemes.
3. **Exact Sample-Size Threshold to Separate `G14` vs. `G15` at $BF > 100$ (`4–13` Additional Pages):** Using an unbiased 8,000-word everyday Zipfian lexicon (avoiding docstring repetition bias) across `23` `C≥3` non-code tokens/page, McCormick's observed 2-page vector `(logmass=1.03, cross_half_ov=0.000, rep_rate=0.019)` leans toward `G14` across all tested noise levels (`BF_{14/15} = 1,480×` at $\delta=0.25$, `20×` at $\delta=0.30$, `4.7×` at $\delta=0.35$). However, at realistic heavy deformation ($\delta = 0.30\text{–}0.35$), a 2-page sample has only **`8.5%–33.0%` statistical power** to reach $BF > 100$. Achieving **`\ge 90\%` power for $BF > 100$** requires **`N = 4` total pages** at $\delta = 0.25$ (`+2` pages), **`N = 6–10` pages** at $\delta = 0.30$ (`+4–8` pages), and **`N = 10–15` pages** at $\delta = 0.35$ (`+8–13` pages).
4. **2D Spatial Echo & Right-Margin Compression — BOTH FALSIFIED as Mechanical Artifacts:** Excluding the deliberate P1 L9–11 indented triad, consecutive lines show **zero vertical column echo** across all 6 tested features (`n = 136` vertically aligned pairs within `4.5` chars, `2,000` within-line shuffles: `same_tok z=-0.64 p=0.83`, `same_aff z=-0.68 p=0.78`, `same_fin z=-1.11 p=0.90`, `same_ini z=-1.14 p=0.90`, `Jaccard z=-0.30 p=0.61`), proving local motor/acoustic perseveration is **strictly 1D linear/temporal**. Similarly, there is **no right-margin squeezing** (`len vs rel_x` `r=+0.028 p=0.72`; `vowel% vs rel_x` `r=+0.098 p=0.21`; `fused tokens` `MW p=0.186`); right-edge `BARE (no -E)` enrichment (`39.3%` vs. `9.3%` mid-line) is **100% syntactic sign-off tagging** (`9/9` line-final non-`nCBE` bare tokens are `ACSm, InC, InG, TRFXL, XL, nCBEXL, XORL, XL'R, XDRLX`).

---

## 1. Formal Information-Theoretic Unicity & Identifiability Proof

### 1.1 Empirical Language Model & 4-Stage Channel Definition
- **Local Empirical English LM:** Extracted from Python 3 stdlib English docstrings filtered strictly to `en-US.dic` alphabetic words (`\ge 85\%` valid words/sentence) + `/usr/share/calibre/common-english-words.txt` Zipf floor: **`85,358` running tokens**, **`10,626` sentences**, **`|V| = 4,287` active / `12,000` top vocabulary**; held-out (`500` sentences) **`H_1(W) = 9.191` bits/word**, **`H_2(W) = 8.812` bits/word**.
- **Explicit 4-Stage Verified McCormick Channel $\mathcal{E}(W \to Y)$:**
  1. **Vowel + `H`/`Y` loss:** ~85% non-final vowel deletion, rhotic AAVE `TH→D/T/F` & `H` reduction (`1.37%` residual), final `-Y→-E` absorption.
  2. **Per-consonant deformation noise $\delta \in [0, 0.35]$:** medial consonant drop + phonetic slip (`\delta \approx 0.25` calibrated to Round 1–3 `G4`/`G15`).
  3. **Non-semantic affix masking:** habitual `-E`/`-SE` terminator (`68%`) + detachable `n-` clitic (`29%`).
  4. **Zero-context opaque code layer:** `52` code tokens (`31.1%` of chars) generated from **14 atomic private morphemes** (`nCBE, WLD, RC, BRn, mSP, XL, TF, TC, TRF, ACSm, DULmT, mPL, PRPPIT, YPPIY`) with zero external lexicon prior.

### 1.2 Exact Conditional Entropy $H(M \mid C)$ Across McCormick's 31 Lines
Computed via exact unigram posteriors AND **exact Forward-Backward sum-product HMM entropy** $H(W_{1:T} \mid Y_{1:T}) = (\ln Z - \mathbb{E}_P[\ln P_{\text{unnorm}}(W, Y)]) / \ln 2$ across all 31 lines (`101` non-code `C \ge 2` tokens):

| Length Bin | `n` Tokens | Clean Channel ($\delta = 0.00$) Unigram $H(W \mid Y)$ | Noisy Channel ($\delta = 0.25$) Unigram $H(W \mid Y)$ |
| --- | ---: | ---: | ---: |
| **`L = 2`** | 55 | `2.27` bits/tok | `3.58` bits/tok |
| **`L = 3`** | 27 | `5.26` bits/tok | `4.14` bits/tok |
| **`L = 4`** | 10 | `9.19` bits/tok *(unmatched fallback)* | `3.74` bits/tok |
| **`L \ge 5`** | 9 | `9.19` bits/tok *(unmatched fallback)* | `1.40` bits/tok *(sparse $d \le 2$ neighbors)* |
| **Non-Code Total (Unigram)** | **101** | **`441.5` bits** (`4.37` b/tok; `40/101` unmatched) | **`358.6` bits** (`3.55` b/tok; `0/101` unmatched) |
| **Non-Code Total (Exact Bigram HMM)** | **101** | **`429.4` bits** (`4.25` b/tok) | **`218.1` bits** (`2.16` b/tok) |
| **Code Layer (`14` atomic morphemes)** | **52** (`14` types) | **`125.5–167.5` bits** (`|D|=500..4,000`) | **`125.5–167.5` bits** (`|D|=500..4,000`) |
| **Grand Total $H(M \mid C)$** | **153** | **`554.9–596.9` bits** | **`343.6–385.6` bits** |

### 1.3 External Information Needed for $>50\%$ and $>90\%$ Plaintext Recovery (Positive Control)
Running the identical exact Bigram HMM Viterbi decoder on `60` held-out real telegraphic English content-word clauses (`333` content words, stopwords dropped to match McCormick's telegraphic register):

| Channel Noise $\delta$ | Active Domain Vocab `|V|` | Random Cribbed Words | Top-1 Non-Cribbed Accuracy | Residual $H_{\text{bi}}$ (b/w) | External Prior Needed (Non-Code) |
| --- | ---: | ---: | ---: | ---: | --- |
| **`0.00` (Clean)** | `12,000` | `0%` | **`93.3%`** | `0.25` | `~0.0` b/w *(clean disemvoweling is easily solved!)* |
| **`0.00` (Clean)** | `3,000` | `0%` | **`95.9%`** | `0.17` | `~2.0` b/w |
| **`0.15` (Light)** | `12,000` | `0%` | **`56.9%`** | `1.31` | `~0.0` b/w |
| **`0.15` (Light)** | `500` | `0%` | **`80.0%`** | `0.56` | `~4.6` b/w (`~465` bits) |
| **`0.15` (Light)** | `100` | `0%` | **`93.3%`** | `0.15` | `~6.9` b/w (`~700` bits) |
| **`0.25` (McCormick)** | `12,000` | `0%` | **`40.5%`** | `1.70` | `~0.0` b/w *(below 50% recovery threshold)* |
| **`0.25` (McCormick)** | `12,000` | `25%` / `50%` | **`44.8%`** / **`41.0%`** | `1.42` / `1.80` | Random word cribs fail on telegraphic lists |
| **`0.25` (McCormick)** | `3,000` | `0%` | **`39.5%`** | `1.51` | `~2.0` b/w (`~200` bits — still `< 50%`) |
| **`0.25` (McCormick)** | **`500`** | `0%` | **`64.6%`** (`>50%`!) | `0.83` | **`~4.6` b/w (`~465` bits)** + `126–168` bits code key |
| **`0.25` (McCormick)** | **`100`** | `0%` | **`85.6%`** (approaching `90%`) | `0.28` | **`>6.9` b/w (`>700` bits)** + `126–168` bits code key |

**Formal Unicity Conclusion:** Even if the entire notes were real deformed English (`G15`, $\delta = 0.25$), breaking `50%` accuracy requires shrinking the unknown domain vocabulary by **`24×`** (`12,000 → 500` words, **`~465 bits`** external context) plus **`126–168 bits`** of external key/cribs for the 14 opaque code morphemes (**`~590–635 bits`** total external information). Breaking `90%` accuracy requires **`>830–870 bits`** (effectively knowing the specific underlying source document or a parallel bilingual crib).

### 1.4 Exact Sample-Size Threshold ($N$ Pages) to Separate `G14` vs. `G15` at $BF > 100$
To avoid docstring repetition bias (where same-topic stdlib docs repeat `return/value/object` at `rep_rate = 0.186`), we evaluated an **unbiased adversarial benchmark**: `G14` (`92%` English-phonotactic Markov `C \ge 3` stems + `8%` fixed sparse anchors) vs. `G15-Zipf-Everyday` (`8,000`-word everyday Zipf content lexicon, topic-disjoint page draws at `23` `C \ge 3` non-code tokens/page, half consistent idiolect + half live slip at total deformation $\delta \in \{0.25, 0.30, 0.35\}$). Using a 3-feature held-out Gaussian likelihood ratio (`logmass`, `cross_half_overlap`, `rep_rate`; `140` train / `100` test trials per model per `N`):

- **Observed McCormick (`N = 2` pages, `52` `C \ge 3` non-code tokens):** `logmass = 1.03`, `cross_half_ov = 0.000`, `rep_rate = 0.019`.

| Total Pages `N` (`+Add'l`) | $\delta = 0.25$: Med $\log_{10} BF$ / $P(BF>100)$ | $\delta = 0.30$: Med $\log_{10} BF$ / $P(BF>100)$ | $\delta = 0.35$: Med $\log_{10} BF$ / $P(BF>100)$ |
| --- | ---: | ---: | ---: |
| **`N = 2p` (`+0p`, current)** | `+2.49` / **`66.0%`** *(Obs `BF_14/15 = 1,480×`)* | `+1.37` / **`33.0%`** *(Obs `BF_14/15 = 20×`)* | `+0.52` / **`8.5%`** *(Obs `BF_14/15 = 4.7×`)* |
| **`N = 4p` (`+2p`)** | **`+5.01` / `92.5%`** | `+2.64` / `65.0%` | `+1.68` / `39.5%` |
| **`N = 6p` (`+4p`)** | `+6.01` / `98.0%` | **`+4.38` / `89.0%`** | `+2.50` / `61.0%` |
| **`N = 10p` (`+8p`)** | `+11.19` / `100.0%` | **`+6.61` / `98.0%`** | **`+4.80` / `89.5%`** |
| **`N = 15p` (`+13p`)** | `+12.84` / `100.0%` | `+8.91` / `99.0%` | **`+5.27` / `94.5%`** |
| **`N = 20p` (`+18p`)** | `+16.51` / `100.0%` | `+10.56` / `100.0%` | `+5.85` / `97.5%` |
| **`N = 30p` (`+28p`)** | `+18.89` / `100.0%` | `+15.34` / `100.0%` | `+9.31` / `99.5%` |

**Identifiability Verdict:** At realistic heavy deformation ($\delta = 0.30\text{–}0.35$), **2 pages are mathematically underpowered (`8.5%–33.0%` chance of $BF > 100$)**. Decisively separating `G14` from `G15` at $BF > 100$ (`\ge 90\%` power) requires **`4–13` additional pages** (`6–15` total pages, or `~140–350` `C \ge 3` non-code stems) of the same writer.

---

## 2. 2D Spatial-Echo, Vertical Alignment & Right-Margin Compression Forensics

### 2.1 Vertical Column Alignment & Line-to-Line Visual Echo (`2,000` Within-Line Shuffles)
Mapping every token on P1 (incorporating `@glyph-auditor`'s exact pixel-measured indents: L1 `4.5ch`, L2–7 flush, L8 `5.8ch`, L9–11 `11.0ch`, L12 flush, L13 `18.2ch`) and NOTES (L14–31) to `(line, x_center)` and matching each token to its horizontally closest neighbor on line $i-1$ within $|\Delta x| \le 4.5$ chars:

| Region Tested | Aligned Pairs `n` | Same Token (`z`, `p`) | Same Affix (`z`, `p`) | Same Stem-Final Coda (`z`, `p`) | Same Stem-Initial (`z`, `p`) | Consonant Jaccard (`z`, `p`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **P1 ALL (incl. L9–11 triad)** | 72 | `0.083` (`+1.40, 0.135`) | `0.389` (`+1.23, 0.138`) | `0.139` (`+0.41, 0.408`) | `0.125` (`-0.11, 0.608`) | `0.180` (`+0.42, 0.334`) |
| **P1 Excl. L9–11 triad** | 64 | `0.031` (`-0.42, 0.770`) | `0.312` (`+0.09, 0.518`) | `0.062` (`-1.30, 0.949`) | `0.047` (`-1.77, 0.985`) | `0.121` (`-1.24, 0.895`) |
| **NOTES ALL (L14–31)** | 72 | `0.000` (`-0.66, 1.000`) | `0.306` (`-1.06, 0.889`) | `0.111` (`-0.24, 0.662`) | `0.069` (`+0.34, 0.464`) | `0.152` (`+1.27, 0.100`) |
| **BOTH PAGES (Excl. L9–11)** | **136** | **`0.015` (`-0.64, 0.828`)** | **`0.309` (`-0.68, 0.778`)** | **`0.088` (`-1.11, 0.897`)** | **`0.059` (`-1.14, 0.902`)** | **`0.138` (`-0.30, 0.609`)** |

- **Finding:** Outside the deliberate P1 L9–11 sub-table (and `WLD`/`nCBE` at the end of L5→L6), **2D vertical visual echo is completely absent (`z \in [-1.14, -0.30]`)**. All observed local perseveration (adjacent non-code alliteration `p = 0.024`) operates strictly **1D linearly/temporally along the writing stream**, not by visually copying from the line directly above.

### 2.2 Right-Margin Edge-of-Page Compression & Space-Drop Test
Across all `166` alpha tokens on multi-token lines (`\ge 4` tokens):
- **Token length vs. horizontal `rel_x`:** Spearman `r = +0.0283` (`p = 0.717`) — **no shortening** near the right edge.
- **Vowel fraction vs. horizontal `rel_x`:** Spearman `r = +0.0982` (`p = 0.208`) — **no vowel truncation** near the right edge.
- **Physically fused / run-together tokens (`n = 14`):** `mean rel_x = 0.569` vs. spaced tokens (`n = 152`) `mean rel_x = 0.492` (Mann-Whitney one-sided **`p = 0.186`**, non-significant — space drops occur mid-line as well as right-side).

| Horizontal Zone | `N` | Mean Len | Fused % | `BARE` (no `-E`) % | `-SE` % | `nCBE` % | `XL*` % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Left Third (`< 0.33`)** | 56 | `4.27` | `7.1%` | `26.8%` | `39.3%` | `1.8%` | `3.6%` |
| **Middle Third (`0.33–0.67`)** | 54 | `4.63` | `7.4%` | **`9.3%`** | **`50.0%`** | `11.1%` | `0.0%` |
| **Right Third (`> 0.67`)** | 56 | `4.18` | `10.7%` | **`39.3%`** | `23.2%` | **`17.9%`** | **`14.3%`** |

- **Syntactic U-Shape Proven (Not Edge Squeezing):** Bare non-`-E` tokens dip sharply in the middle of lines (`9.3%`, where `-SE` peaks at `50.0%`) and surge at the right edge (`39.3%`), where **9/9 (100%) of line-final non-`nCBE` bare tokens** are explicit **sign-off/code tags** (`L1 ACSm`, `L2 InC`, `L8 InG`, `L13 TRFXL`, `L17 XL`, `L18 nCBEXL`, `L27 XORL`, `L29 XL'R`, `L31 XDRLX`) — confirming deliberate **syntactic clause framing**, not mechanical right-margin compression.
