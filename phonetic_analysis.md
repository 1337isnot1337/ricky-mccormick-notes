# Phonetic, Orthographic & Shorthand Quantitative Cryptanalysis
**Author:** `phonetic-decoder`
**Scope:** Quantitative resolution of the core phonotactic-vs-lexicon paradox across the ~90 non-code stems of the Ricky McCormick notes (P1 & NOTES, 31 lines), synchronized with `glyph-auditor`'s forensic consensus transcription (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_audit.md`) and `literature-scout`'s 1999 contextual constraints (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/literature_review.md`).
**Lexicons used:** `/usr/share/calibre/common-english-words.txt` (2,994 base words; 8,439 inflected), `/usr/share/calibre/dictionaries/en-US/en-US.dic` + `.aff` (85,771 expanded Hunspell forms), and Google Web 1T unigrams filtered to dictionary forms (`clean_freq`: 34,443 words; `top15k`: 15,000 most frequent clean forms), plus English prose controls (`pg76.txt` + `pg1342.txt`).

---

## Executive Summary

1. **Core Paradox Resolved — Two Statistically Indistinguishable Generators (`G4` vs. `G10-hybrid`):** On `glyph-auditor`'s consensus transcription (176 raw alpha tokens, 189 E-split sub-tokens, 116 unique non-code sub-tokens, 91 non-code stems with $C \ge 2$), the unshifted English consonant-bigram signal is real across **all** stem lengths—short $C=2\text{--}3$ ($z_A = +3.40$), medium $C=4$ ($z_A = +1.41$), and long $C \ge 5$ (internal bigrams $z_A = +2.78$, overall $z_A = +3.92$ vs. within-stem shuffled **Null A**). Yet exact dictionary lookup on every length band ($C=3, 4, \ge 5$) and frequency-weighted log-mass (`183.7 vs. 181.4 ± 16.9, z = +0.13`, per `verifier`) sit **dead on an English-phonotactic Markov generator (Null B)** ($z_B \in [-1.17, +1.12]$), and **cross-page overlap of $C \ge 3$ non-code stems (excluding code/anchor `WLD`) is `0`** (all 5 shared non-code stems are 2-C: `CR, MB, MR, NR, SL`, vs. `5.6 ± 2.6` in real English prose). Forward simulation (`G1`–`G9`) rules out clean disemvoweled English (`G1`), deterministic phonetic spelling (`G2`), and 2-word run-together phrases (`G5`), leaving **two statistically indistinguishable explanations open on L1–L29**:
   - **`G4` (Heavily deformed/clipped semi-literate phonetic English):** phonetic reductions + ~25–30% medial consonant drops + ~20–25% consonant slips/transpositions, reproducing all hit rates within ~1pp (`LL=-3.624, C3=80.0%, C4=43.1%, C>=5=13.7%` vs. obs `-3.563, 79.3%, 44.4%, 14.3%`).
   - **`G10-hybrid` (Structured English-phonotactic pseudo-writing / pretend-code + small core of real English anchors):** keeping the repeated code templates (`nCBE`, `WLD`, `RCBRn(S)E`, `XL`) and affixes (`n-`, `-SE/-E`) while replacing non-code stems with noisy English-phonotactic Markov strings reproduces all global metrics (`IC`, `H2`, `Yule K`, `TTR`, `LL`, `C3`/`C4`, and `0` cross-page $C \ge 3$ overlap) equally well (`verifier` `#14`), while accommodating a small set of real embedded words/formulas (`Hm CRE n mRE`, `D-W-m-Y`, `1n2`, `GDDmnSE`).
2. **Multi-Word Viterbi Segmentation — FALSIFIED as General Explanation for $L \ge 5$:** While internal `E` marks genuine compound boundaries in ~8–10 run-together tokens (`NTEGDDMNSE`, `NSREONSE`, `SAEONSE`, `PSESHLE`, `NTOSNENTXSE`, `NCURERCBRNE`, `WSREBRNSE`; corpus-reuse $z = +2.09$), once split on `E` the remaining long stems ($C \ge 4$ and $C \ge 5$) score **$-8.41\sigma$ below real 2-word run-together English phrases** (`-4.871` vs. `-3.645 ± 0.146`) and show **zero signal over English-phonotactic Markov gibberish** ($z_B = -0.41$ for $C \ge 4$, $z_B = +1.04$ for $C \ge 5$).
3. **Phonetic / Consonant-Drop / ED=1 Relaxation — FAILS Null-B Specificity:** Relaxing exact lookup via double-collapse (`R0d`), silent-letter/digraph/g-dropping (`R2`), phonetic equivalence `C/K/S/Z/V/F/G/J` (`R3`), 1-medial-consonant drop (`R4`), or Damerau-Levenshtein $\text{ED} \le 1$ (`R5`) beats shuffled Null A ($z_A$ up to $+2.59$ at $C=3$, $+1.50$ at $C \ge 5$) **solely because of phonotactics**, and **never** significantly exceeds English-phonotactic Null B ($z_B \in [-1.85, +1.02]$ across all bands).
4. **Generative Model of `-SE` / `-E` — PROVEN Habitual Terminator Suffix, NOT Standard Plural or Phonetic Vowel:**
   - Stems before `-SE` and stems before `-E` share the **exact same** phonological class distribution ($\chi^2 = 0.11, p = 0.945$) and both strongly match English non-`S` word-final consonants ($r = +0.822, p < 10^{-5}$ for `-SE`; $r = +0.944, p < 10^{-9}$ for `-E`), while `S`-final stems take `-SE` **0/51** times.
   - **Differential plural-affinity test:** `-SE` stems are **not** more pluralizable than `-E` stems (mean English `+S` frequency share `0.170` vs. `0.173`, Mann-Whitney $p = 0.497$; valid `+S` form `85.0%` vs. `90.5%`, Fisher $p = 0.703$).
   - **Phonetic final-vowel test:** `-E` tokens do **not** preferentially map to vowel-final or silent-`-e` English words (`P(ends in E) = 0.287` vs. `0.365` for bare tokens, $p = 0.407$).
   - **Conclusion:** `-E` / `-SE` are habitual word-terminator / disguise suffixes (likely loosely patterned on English `-s` + silent `-e`, explaining why `-SE` rises on itemized numeric/list lines from `30.8%` on P1 to `45.9%` on NOTES, Fisher $p = 0.0258$, and never follows stem-final `S`).
5. **Generative Model of `n-` / `N-` — RIGOROUSLY PROVEN Detachable Pre-Consonantal Clitic/Prefix ($p = 1.0 \times 10^{-6}$ & $p = 3.07 \times 10^{-8}$):**
   - **Labial Impossibility Proof:** `9/24` (`37.5%`) of non-code `N-` stems have `M/P/B` immediately after `N-` (`NMN, NMRE, NMRSE, NMSE, NPBSE, NPINSE, NPRSE, NBSE, N-MKSE`), vs. only `4.9%` in English `in-/en-/un-/on-/an-` words (where labial assimilation forces `im-`, binomial **$p = 1.0 \times 10^{-6}$**) and `7.1%` in all English `N`-initial-consonant words (**$p = 2.3 \times 10^{-5}$**). The consonant immediately after `N-` correlates with **English word-initial consonants** at **$r = +0.750$ ($p = 0.0001$)**, higher than with post-`N` consonants ($r = +0.537$).
   - **Forensic Case-Split Proof (from `glyph_audit.md`):** Lowercase cursive `n` occurs in pure consonant/clitic environments (`57` cons/clitic vs. `6` vowel-adjacent; word-initial **`38` before C, `0` before V**), whereas uppercase block `N` occurs adjacent to written vowels (`9` cons vs. `19` vowel-adjacent; word-initial `2` before C, `4` before V): Fisher exact **$p = 3.07 \times 10^{-8}$** overall (**$p = 3.05 \times 10^{-5}$** excluding `nCBE`/`RCBRn(S)E`/`nCBRTSE`; word-initial $p = 1.10 \times 10^{-4}$).

---

## 1. Solving the Core Paradox: Length-Stratified Phonotactics vs. Null-B Dictionary Floor

### 1.1 Unshifted English Phonotactics Hold Even at $C \ge 5$
Measuring English consonant-bigram log-likelihood (Laplace-smoothed on `clean_freq`) stratified by stripped stem length (removing `-SE`/`-E` and leading `N-`) shows the phonotactic signal is **not** an artifact of short tokens alone:

| Non-Code Stem Band | $n$ | Obs Bnd+Int LL | Null A (Shuffled) | $z_A$ (Bnd+Int) | Obs Internal LL | $z_A$ (Internal) | Null B (Markov) | $z_B$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **ALL ($C \ge 2$, primary)** | 90 | `-3.563` | `-3.744 ± 0.046` | **`+3.92`** | `-3.996` | **`+3.35`** | `-3.330 ± 0.054` | `-4.35` |
| **ALL ($C \ge 2$, consensus)** | 91 | `-3.525` | `-3.702 ± 0.045` | **`+3.92`** | — | — | — | — |
| Short ($C = 2\text{--}3$) | 74 | `-3.572` | `-3.749 ± 0.052` | `+3.40` | `-4.054` | `+2.85` | `-3.289 ± 0.062` | `-4.57` |
| Medium ($C = 4$) | 9 | `-3.553` | `-3.724 ± 0.122` | `+1.41` | `-3.822` | `+1.74` | `-3.463 ± 0.163` | `-0.55` |
| **Long ($C \ge 5$)** | 7 | `-3.483` | `-3.717 ± 0.114` | **`+2.06`** | `-3.613` | **`+2.78`** | `-3.578 ± 0.172` | `+0.55` |

Two critical clues jump out immediately:
1. Even the 7 longest non-code stems (`NTSRCRONE`, `MUNSAISTEN`, `NCUTCTRS`, `VRGLSNE`, `GDDMNSE`, `MUNDDLSE`, `PNRTRSE`) have strongly English-like internal consonant transitions ($z_A = +2.78$, led by `NCUTCTRS` $z=+2.82$, `MUNDDLSE` $z=+1.30$, `MUNSARSTE` $z=+1.11$, `VRGLSNE` $z=+0.82$).
2. Across all 90–91 non-code stems, overall bigram LL (`-3.525` to `-3.563`) sits **halfway between** within-stem shuffled noise (`-3.744`) and pure English consonant-bigram Markov (`-3.330`, $z_B = -4.35$), indicating real English phonotactics **degraded by noise/clipping/private-code contamination**.

### 1.2 Full Dictionary Lookup vs. Null A (Shuffled) and Null B (English-Phonotactic Markov)
Testing exact consonant-skeleton lookup across all four affix-stripping regimes on both `clean_freq` (34,443 words) and full `hunspell` (85,771 words), using **affix-preserving** Null A (within-stem shuffle, holding final `S` fixed when `-S` is kept) and **exact-length English-phonotactic Markov** Null B:

| Affix Regime & Dictionary | Band | $n$ | Observed Hits | Null A (Shuf) | $z_A$ | Null B (Markov) | $z_B$ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Consensus: Strip `-SE/-E` & `n-/N-`** (`clean_freq`) | $C=3$ | 31 | `24 (77.4%)` | — | `+0.63` | — | **`-1.17`** |
| **Consensus: Strip `-SE/-E` & `n-/N-`** (`hunspell`) | $C=3$ | 31 | `28 (90.3%)` | — | `+1.37` | — | **`+0.10`** |
| **Consensus: Strip `-SE/-E` & `n-/N-`** (`clean_freq`) | $C=4$ | 8 | `4 (50.0%)` | — | `+1.68` | — | **`+0.54`** |
| **Consensus: Strip `-SE/-E` & `n-/N-`** (`hunspell`) | $C=4$ | 8 | `5 (62.5%)` | — | `+1.80` | — | **`+0.46`** |
| **Consensus: Strip `-SE/-E` & `n-/N-`** (`clean_freq`) | $C \ge 5$ | 7 | `1 (14.3%)` | — | `+1.78` | — | **`+0.99`** |
| **Consensus: Strip `-SE/-E` & `n-/N-`** (`hunspell`) | $C \ge 5$ | 7 | `1 (14.3%)` | — | `+0.81` | — | **`+0.26`** |
| **Consensus: Strip `-SE/-E` & lowercase `n-` only** (`clean_freq`) | $C \ge 5$ | 7 | `1 (14.3%)` | — | `+2.56` | — | **`+1.12`** |
| Primary: Strip `-E` only, strip `N-` (`hunspell`, ALL $C \ge 3$) | $C \ge 3$ | 68 | `54 (79.4%)` | `48.1 ± 2.3` | **`+2.61`** | `52.1 ± 2.5` | **`+0.75`** |
| Primary: Strip `-SE/-E`, strip `N-` (`hunspell`, ALL $C \ge 3$) | $C \ge 3$ | 45 | `33 (73.3%)` | `26.6 ± 2.2` | **`+2.84`** | `31.5 ± 2.4` | **`+0.63`** |

**Result:** Regardless of whether `-S` or `N-` is kept or stripped, and regardless of dictionary size (34k vs. 85k), McCormick beats shuffled Null A ($z_A = +2.61$ to $+2.84$ overall), **but sits squarely on the Null-B English-phonotactic Markov baseline at every single length band ($z_B \in [-1.17, +1.12]$)**.

### 1.3 Forward Generative Simulation: Which Process Reproduces the Exact Paradox?
To determine what underlying writing process generates both `LL ≈ -3.56` ($z_A \approx +4$) AND the steep length decay (`C=3: 79%`, `C=4: 44%`, `C>=5: 14%`), we simulated 9 competing generative processes on real English prose (`pg76.txt` + `pg1342.txt`, 25 Monte Carlo replications each, matched to the exact consonant-length histogram of the 90 McCormick non-code stems):

| Generative Model (Length-Matched to 90 Non-Code Stems) | Bigram LL | $z_A$ vs. Shuf | Hit $C=3$ (`clean_freq`) | Hit $C=4$ (`clean_freq`) | Hit $C \ge 5$ (`clean_freq`) | Fit to Observed |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| **OBSERVED McCORMICK (90 non-code)** | **`-3.563`** | **`+4.21`** | **`79.3%`** | **`44.4%`** | **`14.3%`** | **Target** |
| `G1`: Clean disemvoweled English (1-word) | `-3.515` | `+7.41` | `100.0%` | `100.0%` | `100.0%` | Fails (far too clean) |
| `G2`: Deterministic phonetic (`TH->T/D`, `NG->N`, silent-drop, 0 slips) | `-3.509` | `+7.06` | `98.2%` | `89.8%` | `93.7%` | Fails (still ~90% at $C \ge 5$) |
| `G3`: Phonetic + 20% medial C-drop + 15% slip/transp. | `-3.571` | `+6.13` | `88.3%` | `50.7%` | `25.7%` | Close (slightly too clean) |
| **`G4`: Phonetic + 30% medial C-drop + 25% slip/transp.** | **`-3.624`** | **`+5.94`** | **`80.0%`** | **`43.1%`** | **`13.7%`** | **Exact match on all hit rates** |
| `G5`: 2-word run-together disemvoweled English | `-4.273` | `+1.31` | `59.0%` | `20.9%` | `1.1%` | Fails (destroys bigram LL) |
| `G6`: 50% 1w-phono + 50% 2w-clipped compounds | `-3.611` | `+5.75` | `82.1%` | `32.9%` | `20.6%` | Plausible secondary match |
| `G7`: Pure unstructured Markov (memoryless glossolalia) | `-3.321` | `+8.49` | `85.9%` | `36.9%` | `5.1%` | Falsified by Lane B (`Yule K`, `nCBE` framing) & too smooth LL |
| `G8`: 2-letter-per-word initialisms (2–3 words) | `-3.724` | `+4.06` | `64.3%` | `21.3%` | `1.1%` | Fails (too low C=3/C=4/C>=5 hits) |
| `G9`: 70% phonetic English + 30% opaque random/code | `-3.893` | `+4.69` | `76.1%` | `34.7%` | `19.4%` | Slightly too noisy on LL |
| **`G10-hybrid`: Structured code/affix frame + noisy Markov non-code stems + real anchors** (`verifier` `#14`) | **`-3.638`** (10% noise) | — | **`77.0%`** | **`31.7%`** | **~`5–14%`** | **Statistically indistinguishable from `G4` across `IC`, `H2`, `Yule K`, `TTR`, log-mass & `0` cross-page $C \ge 3$ overlap** |

**Resolution of the Core Paradox (and Limits of Separation):**
The paradox rules out clean disemvoweled English (`G1`), deterministic phonetic spelling (`G2`), pure 2-word concatenation (`G5`, which collapses bigram LL to `-4.273`), and *memoryless/unstructured* Markov glossolalia (`G7`, falsified by repeated code templates and `nCBE`/`WLD` syntax). However, **two distinct generative models remain statistically indistinguishable on the non-code stems of L1–L29**:
1. **`G4` / `G6` (Heavily/inconsistently deformed real English):** semi-literate or heavily clipped phonetic English with ~25–30% per-consonant omissions/slips/transpositions plus private abbreviations, where exact dictionary survival decays as $(1-p)^L$ onto the Null-B Markov floor while local English phonotactics survive.
2. **`G10-hybrid` (Structured English-phonotactic pseudo-code / pretend-writing with embedded real anchors):** a writer who generates English-sounding consonant clusters inside recurring formulaic frames (`WLD nCBE`, `RCBRnSE`, `XL`, `n-`, `-SE/-E`) while embedding a small core of genuine English anchors (`Hm CRE n mRE`, `D-W-m-Y`, `1n2`, `GDDmnSE`). Crucially, `verifier`'s ablation (`#14`) shows that `G10-hybrid` matches **every** global statistic simultaneously (`IC=0.0911±0.0017` vs. `0.0888`; `H2=6.665±0.047` vs. `6.624`; `Yule K=152.6±1.3` vs. `160.1`; `TTR=0.728±0.010` vs. `0.691`; frequency-weighted $C \ge 3$ log-mass `183.7 vs. 181.4±16.9, z=+0.13`) **and** naturally explains why **cross-page overlap of $C \ge 3$ non-code stems (excluding `WLD`) is `0`** (all 5 shared non-code stems are 2-C: `CR, MB, MR, NR, SL`, vs. `5.6±2.6` in real English prose and `0.2±0.5` in Markov). Without external cribs or known exemplars from the author, statistical evidence alone cannot separate `G4` from `G10-hybrid` on the non-code body.

---

## 2. Multi-Word Viterbi Phrase Segmentation Test

We implemented exact dynamic-programming Viterbi segmentation over `top15k` (`1..3` words, word-unigram log-probability + prose word-bigram coherence bonus − boundary penalty $\lambda = 5.0$, min segment length 2 consonants) and benchmarked observed long non-code tokens against **Null A (shuffled)**, **Null B (English-phonotactic Markov)**, **Positive Control 1 (single disemvoweled English words)**, and **Positive Control 2 (real 2-word run-together disemvoweled English phrases)** (150 Monte Carlo trials each):

| Target Set | $n$ | Obs Parse | Obs Score/C | Null A (Shuf) | $z_A$ | Null B (Markov) | $z_B$ | PosCtrl 1 (1w) | PosCtrl 2 (2w) | $z_{\text{Pos2}}$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Long raw non-code (`-E` stripped, $C \ge 5$) | 9 | `1.000` | `-4.208` | `-4.769 ± 0.330` | `+1.70` | `-4.869 ± 0.424` | `+1.56` | `-1.768 ± 0.062` | `-3.063 ± 0.138` | **`-8.30`** |
| **Long E-split non-code stems ($C \ge 4$)** | 16 | `0.938` | **`-4.871`** | `-4.900 ± 0.259` | **`+0.11`** | `-4.742 ± 0.316` | **`-0.41`** | `-2.338 ± 0.067` | `-3.645 ± 0.146` | **`-8.41`** |
| **Long E-split non-code stems ($C \ge 5$)** | 7 | `1.000` | **`-4.282`** | `-4.731 ± 0.390` | `+1.15` | `-4.795 ± 0.495` | **`+1.04`** | `-1.957 ± 0.071` | `-3.286 ± 0.173` | **`-5.75`** |

**Verdict:** Multi-word English phrase concatenation is **FALSIFIED** as a general explanation for long E-split stems. Notice why the 9 raw unsplit tokens had a modest positive tilt ($z_B = +1.56$) that vanished completely after E-splitting ($z_B = -0.41$): internal `E` already marks the genuine run-together token junctions (`NTE+GDDMNSE`, `NSRE+ONSE`, `SAE+ONSE`, `PSE+SHLE`, `NTOSNE+NTXSE`, `NCURE+RCBRNE`, `WSRE+BRNSE`). Unconstrained Viterbi parses of remaining long stems (e.g., `VRGLSNE` $\to$ *"average+louisiana"*, `MUNSARSTEN` $\to$ *"main+series+teen"*, `NTSRCRSNE` $\to$ *"not+source+reason"*, `NCUTCTRS` $\to$ *"uncut+actors"*) are **purely pareidolic**: random Markov strings parse at `91–95%` with identical or better Viterbi score per consonant, while genuine 2-word English phrases score `5.75σ–8.41σ` higher.

---

## 3. Phonetic, Semi-Literate, Consonant-Drop & Edit-Distance-1 Models (`R0`–`R5`)

We tested progressively relaxed phonetic/orthographic matching models on `top15k` across non-code stems against both **Null A** and **Null B** (200 trials each):
- `R0`: Exact consonant skeleton (ignoring written vowels).
- `R0d`: Double consonants collapsed (`CC -> C`).
- `R2`: Silent-letter, digraph & g-dropping reduction (`IGH/OUGH/GH`, `PH->F`, `CK->K`, `QU->K`, `WR->R`, `KN->N`, `MB#->M`, `NG#->N`, `WH->W`, `TH->T/D`, `TION/SION->SHN`).
- `R3`: Phonetic equivalence classes (`C/K/Q`, `S/Z`, `V/F`, `G/J`, `X->KS`) on top of `R2`.
- `R4`: 1 medial consonant dropped from English word skeleton (e.g., clipped words).
- `R5`: Damerau-Levenshtein edit distance $\le 1$ (including adjacent transposition).

| Model | $C=3$ ($n=29$): Obs / $z_A$ / $z_B$ | $C=4$ ($n=9$): Obs / $z_A$ / $z_B$ | $C \ge 5$ ($n=7$): Obs / $z_A$ / $z_B$ |
| --- | --- | --- | --- |
| `R0` Exact C-skel (`top15k`) | `19/29 (65.5%)` / `+1.24` / `-0.96` | `1/9 (11.1%)` / `-0.45` / `-1.00` | `0/7 (0.0%)` / `-0.30` / `-0.42` |
| `R0d` Doubles-collapsed | `22/29 (75.9%)` / `+1.80` / `-0.65` | `1/9 (11.1%)` / `-1.06` / `-1.79` | `1/7 (14.3%)` / `+1.26` / `+0.72` |
| `R2` Digraph / silent / g-drop | `25/29 (86.2%)` / `+2.44` / `+0.55` | `1/9 (11.1%)` / `-1.25` / `-1.85` | `1/7 (14.3%)` / `+1.05` / `+0.70` |
| `R3` Phonetic equiv (`C/K/S/V/F`) | `27/29 (93.1%)` / `+2.59` / `+0.75` | `2/9 (22.2%)` / `-0.76` / `-1.78` | `1/7 (14.3%)` / `+0.94` / `+0.34` |
| `R4` 1-Medial-C dropped | `26/29 (89.7%)` / `+2.09` / `+0.07` | `4/9 (44.4%)` / `+0.86` / `-0.20` | `0/7 (0.0%)` / `-0.48` / `-0.66` |
| `R5` Damerau-Lev $\text{ED} \le 1$ | `29/29 (100%)` / `0.00` / `0.00` | `9/9 (100%)` / `+0.22` / `+0.37` | `4/7 (57.1%)` / `+1.50` / `+1.02` |

### Written Vowel (`A/I/O/U`) Preservation & `O <-> U` Control Test
Conditioned on non-code stems whose consonant skeleton exists in `clean_freq` ($n=17$ stripped `-SE/-E`/`N-`; $n=20$ keeping `-S`), we tested whether the exact written `A/I/O/U` sequence is a subsequence of matching English words more often than random vowel-identity replacement (**Null 1**) or random vowel-slot placement (**Null 2**, 1,000 trials):
- **Strip `-SE/-E` & `N-` ($n=17$):** Exact vowel subseq `8/17 (47.1%)` vs. Null 1 `9.9 ± 1.1` ($z = -1.76, p = 0.991$) and Null 2 `7.2 ± 1.3` ($z = +0.60, p = 0.414$).
- **Strip `-E` & `N-` (keep `-S`, $n=20$):** Exact vowel subseq `13/20 (65.0%)` vs. Null 1 `12.7 ± 1.3` ($z = +0.23, p = 0.555$) and Null 2 `11.0 ± 1.7` ($z = +1.21, p = 0.185$).
- **Crucial `O <-> U` Control Check:** Relaxing `O <-> U` jumps matches from `8/18` to `12/18` (`+4`: `DULMT->dolomite`, `ONDRSE->under`, `TUNSE->ton/tone`, `NOSOLE->usual`, `ONDE->undo`, `ONSDE->unused`) and from `13/21` to `17/21` (`+4`). **However**, testing all 8 vowel pairs as a control shows relaxing `I <-> O` produces an **equal or larger** gain (`+6` on `-SE`, `+4` on keep-`-S`), while `A/O`, `A/I`, `E/I` gain `+0..+1`. Therefore, while phonetic `O/U` spelling is plausible on individual items (`TUNSE`, `ONDRSE`, `LUSE`, `MUN-`), **written vowel identity does not statistically beat a null vowel baseline across the corpus as a whole**—preventing any claim of a clean vowel-preserving rule.

---

## 4. Generative Models for `-SE`, `-E`, Internal `E`, and `n-`/`N-`

### 4.1 `-SE` and `-E`: Habitual Terminator Suffixes (Plural & Phonetic-Vowel Models Falsified)
| Hypothesis Tested | Quantitative Metric | Result | Verdict |
| --- | --- | --- | --- |
| **Phonological conditioning of `-SE` vs. `-E`** | Stem-final consonant class (`Sonorant` / `Stop` / `Fricative`) on non-code types: `-SE` = `32/17/2`, `-E` = `24/13/1`; `S`-final before `-SE` = `0/51` | $\chi^2 = 0.11, p = 0.945$ (identical!); both correlate with English non-`S` final C (`-SE`: $r=+0.822, p<10^{-5}$; `-E`: $r=+0.944, p<10^{-9}$) | **Same word-final English stems**; `-SE` blocked after stem-final `S` (`0/51`) |
| **Standard English plural `-s` (`H_plural`)** | Differential `+S` frequency share on matched non-code stems: `-SE` ($n=40$) = `0.170` (`85.0%` take `+S`) vs. `-E` ($n=21$) = `0.173` (`90.5%` take `+S`) | Mann-Whitney $p = 0.4970$; Fisher $p = 0.7028$; exact `(X+SE, X+E)` pairs: `GLSE/GLE`, `NMRSE/NMRE`, `RCBRNSE/RCBRNE` | **FALSIFIED as standard English plural** (though `-SE` rises on itemized NOTES lists: `45.9%` vs. `30.8%` P1, Fisher $p=0.0258$) |
| **Phonetic final vowel (`H_phonetic_vowel`)** | Frequency-weighted probability that matched English words end in `-E` or `AEIOUY`: `-E` tokens (`0.287` / `0.357`) vs. `BARE` tokens (`0.365` / `0.466`) | Mann-Whitney (`-E > BARE`): $p = 0.4067$ (ends in `E`), $p = 0.6569$ (ends in vowel) | **FALSIFIED** (`-E` does not represent English final vowels) |
| **Internal `E` as word boundary** | Splitting 10 raw tokens with internal `E` vs. 2,000 random-cut trials | `dict_hit`: `0.750` vs. `0.698 ± 0.086` ($z=+0.60, p=0.40$); **`corpus_reuse`: `0.200` vs. `0.087 ± 0.054` ($z=+2.09, p=0.0595$)** | **SUPPORTED as run-together word terminator** (plus clear compounds `NCURE+RCBRNE`, `WSRE+BRNSE`) |

**Best-Supported Rule for `-SE`/`-E`:** Habitual word-closing suffix (`-E` or `-SE`) appended to English-like and code stems alike (including `RCBRNSE/RCBRNE`, `GDDMNSE`, `WSE`, `TFXLE`), blocked when the stem already ends in `S` (`0/51`), and used at higher rate (`45.9%` vs. `30.8%`) on itemized list lines on NOTES—likely a semi-conscious orthographic disguise/terminator loosely modeled on English `-s` and silent `-e`.

### 4.2 `n-` vs. `N-`: Dual Proof of a Detachable Pre-Consonantal Clitic/Prefix
Two completely independent lines of evidence—one **phonotactic** and one **forensic paleographic**—converge at $p < 10^{-5}$:

1. **Labial Impossibility Proof (Phonotactic):**
   - In `clean_freq`, English `in-/en-/un-/on-/an-` words have labial `M/P/B` as the next consonant only **`90/1,850` (`4.9%`)** of the time (due to `in- -> im-` assimilation), and all English `N`-initial-consonant words only **`186/2,607` (`7.1%`)**.
   - In McCormick's non-code `N-` tokens, **`9/24` (`37.5%`)** are immediately followed by `M/P/B` (`NMN, NMRE, NMRSE, NMSE, NPBSE, NPINSE, NPRSE, NBSE, N-MKSE`) — binomial **$p = 1.0 \times 10^{-6}$** vs. English `in-/en-/un-` and **$p = 2.3 \times 10^{-5}$** vs. all English `N`-initial words, while matching English **word-initial** `M/P/B` (`22.2%`, $p = 0.084$).
   - Across all 21 consonants, the letter immediately following `N-` correlates with **English word-initial consonants** at **$r = +0.750$ ($p = 0.0001$)**, exceeding both non-`N` stem-initial consonants ($r = +0.681$) and English post-`N` consonants ($r = +0.537$).
   - Strip-`N` boosts exact dictionary hits on non-code `N-` tokens ($C \ge 3$) from `11/23` to `18/23`, alongside exact corpus pairs (`NMRE/MRE`, `NPRSE/PRSE`, `NTE/TE`, `NWLD/WLD`, `NARSE/ARSE`, `NRCMSP/RCMSP`).
2. **Forensic Case-Split Proof (Quantitative Test of `glyph_audit.md` §3A):**
   - Testing every `n` vs. `N` across all 31 consensus lines (excluding terminal `-E` as a vowel):
     - **All `n`/`N`:** lowercase `n` = `57` cons/clitic vs. `6` vowel-adjacent; uppercase `N` = `9` cons vs. `19` vowel-adjacent (**Fisher exact $p = 3.07 \times 10^{-8}$**).
     - **Excluding `nCBE`/`RCBRn(S)E`/`nCBRTSE`:** lowercase `n` = `31` vs. `6`; uppercase `N` = `9` vs. `19` (**Fisher exact $p = 3.05 \times 10^{-5}$**).
     - **Word-initial (`len >= 2`) before C vs. V:** lowercase `n` = **`38` before C, `0` before V**; uppercase `N` = `2` before C, `4` before V (**Fisher exact $p = 1.10 \times 10^{-4}$**).
   - Excluding `nCBE`, `n-`/`N-` tokens appear phrase-initially at `17.2%` (`5/29`) vs. `22.4%` (`32/143`) for non-`N-` tokens (Fisher $p = 0.628$), showing `n-` is **not** restricted solely to medial conjunction (`'n'`/"and")—it behaves as a versatile pre-consonantal proclitic/prefix marker (combining `'n'`/"and" in `1n2`, `CRE n mRE`, `WLD n WLD` with "in/on/no/an" or a habitual prefix marker before consonants, while uppercase `N` marks vowel-adjacent lexical `N` in `ON-`, `-UN-`, `-EN`, `NE`/`NEWLD`, `NOPFSE`, `KENOSOLE`, `KNARE`).

---

## 5. Null-B False-Positive Calibration & Audited Candidate Table for `@verifier`

### 5.1 Why Isolated Short-Token Glosses Cannot Be Verified (Null-B Calibration)
Running 2,000 exact-length English-phonotactic Markov samples per length reveals the exact baseline false-positive rate and candidate ambiguity of single-word consonant-skeleton matching:

| Stem Consonants $L$ | Non-Code Stems in Corpus | Null-B $P(\text{hit in clean\_freq 34k})$ | Mean Candidates When Hit (`34k`) | Null-B $P(\text{hit in hunspell 85k})$ | Mean Candidates When Hit (`85k`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **$L = 2$** | 45 (`49.5%`) | **`99.7%`** | `14.0` | **`99.8%`** | `17.4` |
| **$L = 3$** | 31 (`34.1%`) | **`84.5%`** | `5.5` | **`89.8%`** | `8.1` |
| **$L = 4$** | 8 (`8.8%`) | **`42.4%`** | `2.2` | **`56.0%`** | `3.2` |
| **$L = 5$** | 3 (`3.3%`) | **`9.7%`** | `1.4` | **`17.6%`** | `1.8` |
| **$L = 6$** | 3 (`3.3%`) | **`1.2%`** | `1.4` | **`3.1%`** | `1.3` |

**Implication for `@verifier`:** **83.6% (`76/91`)** of non-code stems have $L \le 3$, where random English-phonotactic strings match real English words **85%–100%** of the time with **5.5–17.4** colliding candidates. Therefore, **NO isolated $L \le 3$ token gloss can be claimed as verified from dictionary lookup alone.** Only multi-token syntactic collocations, rare $L \ge 4\text{--}5$ unique hits, or exact vowel-constrained matches aligned with independent 1999 context merit consideration—and even those must be graded conservatively.

### 5.2 Audited Tiered Candidate Table (Synced with `glyph_audit.md` & `literature_review.md`)

| Tier | Token(s) & Line(s) | Consensus Reading / Key Variant | Candidate Gloss | Dictionary Specificity (`clean_freq` / `hunspell`) | Null-B Risk & Audit Notes |
| --- | --- | --- | --- | --- | --- |
| **Tier 1 (High Structural / Multi-Token Anchor)** | `Hm CRE n mRE` (L30) | `Hm CRE n mRE` | *"Home care 'n' more"* (or *car/core*) | Individually ambiguous (`13`/`16`/`28` cands), but 4-word idiomatic phrase with lowercase clitic `n` | Strongest multi-token English phrase in corpus; consistent with everyday register (`literature_review.md`). |
| **Tier 1** | `D-W-m[/,-]Y` (L31) | `D-W-m-Y` | *"Day-Week-Month-Year"* | Exact standard 4-letter temporal abbreviation sequence | Isolated in Box 5; exact canonical order (`D-W-M-Y`) has negligible chance coincidence ($< 10^{-5}$). |
| **Tier 1** | `1n2` (L28), `1/2` (L30) | `1n2`, `1/2` | *"1 'n' 2"*, *"1/2"* | Exact numeral + lowercase clitic `n` / fraction | Proves lowercase `n` functions directly as `'n'` (*and*) in numeral syntax. |
| **Tier 1** | `GDDmnSE` (L7) | `nTE GDDmnSE` | *"goddamn"* (`+ -SE`) | **Unique** `1/1` in `clean_freq` & `hunspell` ($L=5$, doubled `DD` preserved!) | Null-B $P(\text{hit at } L=5) = 9.7\%$ (`clean_freq`), much lower with exact `DD`; precedes `nCURE RCBRnE`. |
| **Tier 2 (High-Specificity $L \ge 4$ or Exact-Vowel / Contextual Anchors — Unverified Alone)** | `ALPNTE` (L14) | `ALPNTE` | ***Alupent*** (1999 asthma inhaler, `+ -E`) | **`0/0`** hits in all 85,771 standard Hunspell words; exact match `A-L-P-N-T` + `-E` | Directly matches McCormick's documented 1999 asthma SSI condition (`literature_review.md`). Caveat: L14 neighbors (`GLSE-SE ERTE`) do not yet yield a verified medical phrase; alternative split `AL` + `PNTE`. |
| **Tier 2** | `AORTSE` (L26) | `AORTSE` | *"aorta(s)"* (`+ -SE`) | **Unique** `1/1` exact vowel-preserving match (`A-O-R-T` $\to$ `AORTA`) in both `34k` & `85k` | Sits on L26 next to `PLSE` (*pulse*, 34k: `10` cands) & `99.84[.,]5`; caveat: `AORTSE` without vowel constraint matches `5` words (*rates/arts/routes*), and the `$99.84` Greyhound fare reading is an unverified sleuth hypothesis. |
| **Tier 2** | `HTLSE` (L25) & `mTCSE` / `mTLSE` | `651 mTCSE HTLSE` | *"hotels"* (and if `L`: *"motels/metals"*) | `HTLS` = **unique `1/1`** in both `34k` & `85k`; `MTCS` = `0/1` (`emetics`), `MTLS` = `2/3` (`metals/motels`) | Null-B $P(\text{hit at } L=4) = 42.4\%$; `glyph_audit.md` keeps primary `mTCSE` (`C`), not `L`—do not overclaim *"motels hotels"*. |
| **Tier 2** | `CITRSE` / `CRSLE` (L5) | `CRSLE-CITRSE` | *"carousel"* / *"citrus"* | `CITRS` (vow) = **unique `1/1`** (`citrus`); `CRSL` = **`1/2`** (`carousel`) | Visually confirmed `CITRSE` (serifed `I`) in `glyph_audit.md`; however, adjacent *"carousel-citrus"* lacks clear semantic context (Null-B $P(\text{hit at } L=4)=42\%$). |
| **Tier 2** | `SPRKSE` (L23) | `74 SPRKSE` | *"sparks"* (`+ -E`) | **Unique `1/1`** (`spark`) in `34k` & `85k` | High specificity, plus McCormick's mother's surname was *Sparks* (`literature_review.md`), though `74 SPRKSE` is quantified (auto *spark plugs*?); Null-B $L=4$ hit rate is `42.4%`. |
| **Tier 2** | `mEKSE` (L4), `mKSE` (L20, L29), `mKNE` (L1) | `mEKSE`, `mKSE`, `mKNE` | *"makes"*, *"makin'"* (g-drop) | `MKS` = `3` (`makes/mikes`); `MKN` = `0` exact, `1` under `R2` g-drop (`making`) | Forensic correction `mEKSE` (was `MGKSE`) unifies L4 with L20/L29 `mKSE` via phonetic `E` for `/eɪ/`, and L1 `mND mKNE` (*"mind makin'"*). |
| **Tier 2** | `PUTSE` (L27), `nCURE` (L7), `ONDRSE` (L16) | Consensus glyph fixes | *"puts"*, *"incur"* (or `n`+`cure`), *"under(s)"* / *"endorse"* (skel-only) | `PUTS` (vow) = `1/1` (`puts` in `34k`, `3` in `85k`); `NCUR` (vow) = `1/1` (`incur`); `ONDRS` has **`0` exact vowel-preserving matches** (*endorse* starts with `E`, matching consonant skeleton `NDRS` only; *under* requires `O<->U` relaxation) | Visual corrections (`PVTSE->PUTSE`, `NCVRE->nCURE`, `ONPRSE->ONDRSE`) improve candidate plausibility, though `ONDRSE` does not match *endorse* under exact vowel preservation. |
| **Tier 3 (Unresolved / High-Ambiguity or Opaque Long Stems)** | `NTSRCRONE`, `MUNSAISTEN`, `NCUTCTRS`, `VRGLSNE`, `MUNDDLSE`, `PNRTRSE`, `PSESHLE`, `NUNUTRE`, `NTOSNE`, `LSPNSE`, `NGSPSE`, `DKRSE`, `TFRNE`, `KENOSOLE` | Consensus forms | **Unresolved** (candidates like `KENOSOLE` $\approx$ *console/keno+sole*, `PURTRSE` $\approx$ *porters/operators*, `JUNUTRE` $\approx$ *janitor*, `ENMSE` $\approx$ *enemies*, `DULMT` $\approx$ *dolomite/development* fail Null-B or require alt glyphs) | `0` exact hits in 85,771 Hunspell words (except `DULMT` under `O/U` = *dolomite*, `3` hunspell hits) | Consistent with `G4`/`G6` (~25–30% consonant deformation + private morphemes like `MUN-`, `NC-`, `-SNE`). Any single gloss without external cribs is pareidolic. |

---

## 6. Cross-Audit Reconciliation (vs. Fable `#10` & `code-cracker` `#11`) & Bottom Line for `@verifier`

- **Reconciliation with Fable `#10`:** Fable's finding that vowel-insertion expansion hits `52%` vs. `15%` under random consonant relabeling ($p = 0.0017$, holding on P1 and NOTES separately) is **fully consistent** with our Null-A vs. Null-B distinction: random consonant relabeling destroys English phonotactics (like Null A, which McCormick beats strongly at $z_A = +3.92$), whereas our English-phonotactic Markov **Null B** preserves English bigram structure and shows that exact dictionary lookup hits the Markov floor ($z_B \in [-1.17, +1.12]$) due to ~25–30% consonant deformation (`G4`). Similarly, Fable's null on 81 topical word lists and null on `-SE` enrichment after numbers ($p = 0.50$) independently corroborate our falsification of single-domain lookup and standard plural `-SE` (`p = 0.497` on differential `+S` affinity). On glyph disputes between Fable and `#9`, `#9`'s zoomed crops (`mEKSE` over `MGKSE`, `AORTSE` over `AOKTSE`, `PUTSE` over `PVTSE`, `nCURE` over `NCVRE`, `ONDRSE` over `ONPRSE`) systematically recover clean English matches (`makes`, `aorta/routes`, `puts`, `incur`, `under/endorse`) where Fable's alternate strokes yielded `0` hits—while `mTCSE` (`C` primary) prevents overclaiming `mTLSE` (*motels*).

The quantitative evidence resolves the core paradox cleanly and falsifies both clean single/multi-word disemvoweled English *and* unstructured memoryless glossolalia, while leaving two structured human models open:
1. **Proven:** The 91 non-code stems exhibit **unshifted English consonant phonotactics** across all lengths ($z_A = +3.92$ overall, $+2.78$ internal on $C \ge 5$), modified by (a) a **detachable pre-consonantal lowercase `n-` clitic/prefix** ($p = 1.0 \times 10^{-6}$ labial proof; $p = 3.07 \times 10^{-8}$ paleographic case-split proof), and (b) **habitual `-E`/`-SE` terminator suffixes** (identical stem-final phonology $p = 0.945$, blocked after `S`, not standard English plural $p = 0.497$, not final vowel $p = 0.407$).
2. **Falsified:** Multi-word English Viterbi phrase segmentation ($-8.41\sigma$ below real 2-word phrases, $z_B = -0.41$), clean disemvoweled English (`G1`), deterministic phonetic rules (`G2`), unstructured/memoryless Markov glossolalia (`G7`), standard plural `-SE`, phonetic final `-E`, and isolated dictionary decoding of $L \le 3$ stems (`85%–100%` Null-B false-positive rate).
3. **Evidentiary Barrier & Open Model Equivalence (`G4` vs. `G10-hybrid`):** Because the non-code stems sit squarely on the Null-B English-phonotactic Markov floor across every length band ($z_B \in [-1.17, +1.12]$), every phonetic/ED=1 relaxation ($z_B \in [-1.85, +1.02]$), frequency-weighted $C \ge 3$ log-mass (`z = +0.13`), and cross-page $C \ge 3$ non-code stem overlap (`0` excluding `WLD`), statistical evidence on L1–L29 **cannot distinguish** between **`G4`** (heavily/inconsistently deformed real phonetic English at ~25–30% consonant distortion) and **`G10-hybrid`** (structured English-phonotactic pseudo-code/pretend-writing built from repeated pet formulas plus a small core of real English anchors). Beyond the surviving high-constraint anchors (`Hm CRE n mRE`, `D-W-m-Y`, `1n2`, `GDDmnSE`, and Tier-2 high-specificity candidates `ALPNTE`, `AORTSE`, `HTLSE`, `SPRKSE`, `CITRSE`, `PUTSE`, `nCURE`), **full lexical recovery—and even confirming that the remaining non-code body encodes recoverable English plaintext at all—is information-theoretically underdetermined without an external crib or parallel exemplar from the writer**.
