# Independent Skeptical Cryptanalysis Verification Report — Round 2 (AAVE, Low-Literacy Ear-Spelling, Rebus & 1999 St. Louis Context)

**Author:** `verifier` (Independent Cryptanalysis Auditor)
**Audited Round 2 Reports:**
- `@code-cracker` (`#27`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/aave_code_r2.md`
- `@phonetic-decoder` (`#28`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/aave_phonetic_r2.md`
- `@oral-aave-reader` (`#29`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/oral_aave_r2.md`
- `@stlouis-local` (`#30`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/stlouis_local_r2.md`
- Round 1 baseline: `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/verification_report.md`

**Bottom-Line Round 2 Verdict:** **NO MULTI-LINE DECIPHERMENT BREAKTHROUGH (Round 3 NOT Warranted).** All four Round 2 specialists independently failed to beat an AAVE-matched Null B baseline or achieve cross-occurrence consistency on any recurring code anchor (`nCBE`, `WLD`, `RCBRn(S)E`, `PRSE`, `XL*`, `ON-*-DE`), and a matched-control 1999 St. Louis/Orlando gazetteer (`N=638`) scored **below** an unrelated 1999 Seattle/PNW control (`3.21` vs. `5.00` size-equalized, `p > 0.50`). However, Round 2 **did** uncover **five genuine, independently verified surface-orthography & dialectal signatures** that sharpen the writer's profile to a **rhotic Midwest / St. Louis low-literacy ear-speller**, while independent statistical auditing tightened five overclaimed sub-metrics (detailed in Section 1 below).

---

## 1. Independent Statistical Audit & Tightening of Round 2 Claims

Every new Round 2 statistical claim was independently re-tested in Python on `#9`/`#17`'s consensus transcription (`60,394` English prose words from Python stdlib docstrings + `en-US.dic` `47,828` base forms) with explicit bootstrap confidence intervals, type-vs-token deduplication, and code-layer ablations:

### Audit 1 — The `H = 0.53%` Mystery & Rhotic St. Louis AAVE (`#28`, `#29`)
- **Independent Replication (stripped non-code consonants `N = 293`, `H = 4 [1.37%]`, `R = 16.72%`, `T = 12.29%`, `D = 5.12%`):**

| Model | Pred `H%` | 2-Sided `p(H=4/293)` | `R%` | `T%` | `D%` | `r_21C` | `cos_21C` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **OBSERVED (non-code stripped)** | **`1.37%`** | — | **`16.72%`** | **`12.29%`** | **`5.12%`** | `1.0000` | `1.0000` |
| `M0`: Standard English prose (all words) | `6.12%` | **`0.0001`** | `9.58%` | `16.08%` | `5.82%` | `+0.8353` | `0.9178` |
| `M1`: Telegraphic (stopwords dropped) | `2.02%` | `0.6740` | `10.43%` | `13.50%` | `6.52%` | `+0.9009` | `0.9493` |
| `M2`: `M1` + Gen-Am phonetic (`GH/WH/PH/CK/KN/WR/QU`) | `1.86%` | **`0.8265`** | `10.50%` | `13.59%` | `6.56%` | **`+0.9046`** | `0.9512` |
| `M3b`: `M2` + AAVE `TH→D/T/F` | `0.98%` | `0.3774` | `10.60%` | `12.89%` | `7.30%` | `+0.9034` | `0.9507` |
| `M3c`: `M3b` + `-ing→-n` + final cluster reduction (Rhotic AAVE) | `1.00%` | `0.5457` | `10.89%` | `11.83%` | `7.02%` | **`+0.9085`** | `0.9531` |
| `M3d`: `M3c` + non-rhotic `R`-drop | `1.05%` | `0.5575` | `6.24%` | `12.45%` | `7.38%` | **`+0.8160`** | `0.9085` |

- **Bootstrap 95% CIs (`2,000` stem resamples):**
  - `r(M3c) - r(M3d)` (**Rhotic vs. Non-Rhotic**): **`+0.0900, 95% CI = [+0.0519, +0.1250], P(>0) = 1.0000`** → **Non-rhotic `R`-drop is DECISIVELY FALSIFIED.**
  - `r(M3b) - r(M2)` (**AAVE `TH`-stopping alone vs. Gen-Am phonetic**): **`-0.0010, 95% CI = [-0.0092, +0.0069], P(>0) = 0.4125`** → **No statistical separation.**
  - `r(M3c) - r(M2)` (**Full Rhotic AAVE vs. Gen-Am phonetic**): **`+0.0042, 95% CI = [-0.0114, +0.0195], P(>0) = 0.7115`** → **Directionally best, NOT statistically significant over Gen-Am telegraphic phonetic spelling.**
- **Tightened Verdict:** The `H = 0.53%` mystery **IS quantitatively solved**, but **NOT uniquely by AAVE `TH`-stopping**: **(1) telegraphic omission of function words (`M0 → M1`: `H` drops `6.12% → 2.02%`, `p_2s = 0.674` on non-code stems)** + **(2) the zero-`H` code/affix layer** (which inflates raw consonants from `293` to `579` with `0` `H`s, explaining why `#28` saw `M1/M2` fail only on the raw denominator!) + **(3) phonetic digraph reduction (`GH/WH/PH`)** already account for `H = 4/293` (`5.4` expected under Gen-Am `M2`, `p_2s = 0.827`; `2.9` expected under Rhotic AAVE `M3c`, `p_2s = 0.546`). Rhotic St. Louis AAVE is **fully compatible** and decisively beats non-rhotic AAVE (`P = 1.0000`), but the 293-consonant sample cannot statistically distinguish rhotic AAVE `TH`-stopping from General American telegraphic phonetic spelling (and stripped non-code `D = 5.12%` is not elevated above `M2`).

### Audit 2 — Ear-Spelling `K` Overuse vs. Code-Layer `C` Split (`#29`)
- **Non-code `K` overuse vs. standard English IS RIGOROUSLY PROVEN at BOTH token and type levels:**
  - Non-code tokens: `K = 11, C = 12` (`K/(K+C) = 47.8%`) vs. English prose `10.5%` (**binomial `p < 10⁻⁴`**).
  - **Non-code unique types: `K = 9, C = 12` (`42.9%`) vs. English prose `10.5%` (binomial `p = 0.0001`).** This is a genuine, robust low-literacy ear-spelling signature (`KENOSOLE, mEKSE, mKSE, mKnE, KLSE, DKRSE, nSKSE, SPRKSE, KNARE`).
- **Tightening of the Code-vs.-Non-Code `p = 2.24 × 10⁻⁵` Contrast:**
  - Token-level (`11:12` vs. `0:30`): Fisher `p = 1.77 × 10⁻⁵` (heavily amplified by `nCBE` repeating `C` 18× and `RCBRn(S)E` 5×).
  - **Type-level (`9:12` vs. `0:8`): Fisher `p = 0.0332`** (still significant at $\alpha = 0.05$, far weaker than $10^{-5}$).
  - **Atomic-morpheme level (`9:12` vs. `0:5` for `NCB, RC, TC, ACSM, INC`): Fisher `p = 0.1285`** (non-significant once repeated `C` morphemes are deduplicated).

### Audit 3 — Non-`-E` Visual-Copying `X`/`Y` Split (`#27`)
- Raw types (`len ≥ 2`): `9/31` non-`-E` vs. `2/90` `-E` (`Fisher p = 6.64 × 10⁻⁵`, verified).
- **Morpheme-deduplication check:** `7` of those `9` non-`-E` types (`XL, TCXL, TRFXL, XLRCmSP, nCBEXL, XL'R, XLYPPIY`) share the **single recurring `XL` morpheme**. Collapsing literal `XL` to 1 unit leaves `3/25` (`XL_fam, XORL, XDRLX`) vs. `2/90` (**Fisher `p = 0.0678`**, marginal).
- **Tightened Verdict:** The structural exemption of bare code/copied tags (`XL*`, `WLD('S)`, `ACSm`, `DULmT`, `mPL`, `D-W-m-Y`, `InC/InG`, `PRPPIT/XLYPPIY`) from `-E`/`-SE` is real, but the `p = 6.64 × 10⁻⁵` figure reflects one productive `XL` morpheme family rather than 9 independent copied labels.

### Audit 4 — `Y = 0` in Non-Code Stems (`#29`), `-SE` Runs Test (`#28`) & Local Alliteration (`#29`)
1. **`Y = 0` in Non-Code Stems (`0/293`) — Refined Mechanism Confirmed:** In English content words, total `Y = 1.81%` (`P(0 in 293) = 0.00473`), of which **`58.7%` is word-final vocalic `-Y`** (`1.06%`), while non-final `Y` is `0.75%` (`P(0) = 0.111`) and word-initial consonantal `Y-` is `0.07%` (`P(0) = 0.806`). Thus `Y = 0` specifically proves **word-final vocalic `-y` is dropped or absorbed into terminal `-E`**, consistent with vowel-stripping + hypercorrect `-E`.
2. **Local Adjacent Same-Line Non-Code Alliteration (`#29`) — INDEPENDENTLY VERIFIED & ROBUST:**
   - All adjacent same-line non-code stem pairs: **`13/66 (19.7%)` vs. null `9.6% ± 3.4%` (`z = +2.93, p = 0.0060`)**.
   - **Excluding exact stem repeats (`TRSE-TRSE`, `mKSE n-mKSE`): `10/63 (15.9%)` vs. `8.9% ± 3.4%` (`z = +2.07, p = 0.0243`)**.
   - Genuine local acoustic/motor perseveration signature (`mND mKnE mRSE`, `LRSE RLSE`, `TENE TFRNE`, `PRTSE PRSE`, `GLSE-SE`, `GLE CLGSE`, `LSPnSE nGSPSE`).
3. **`-SE` Rhythmic Run-Clustering (`#28`) — Register-Shift Confound Caught:**
   - Full sub-token stream (`n = 191`): `73` runs vs. `88.0 ± 6.3` (`z = -2.39, p = 0.0122`, verified).
   - **Non-code sub-tokens ONLY (`n = 134`, removing `nCBE`/`WLD`/`XL*` which never take `-SE` and cluster on P1): `59` runs vs. `67.2 ± 5.8` (`z = -1.42, p = 0.0910`; NOTES non-code only `z = -1.22, p = 0.1350`)** — **NOT statistically significant at $\alpha = 0.05$!**
   - **Tightened Verdict:** The full-stream `-SE` runs signal is largely an artifact of P1's code-heavy `WLD nCBE` sections alternating with NOTES's `-SE`-heavy itemized lists, rather than strong within-register `-SE` perseveration. (Sibilant avoidance before `-SE`, `0/48` vs. `5/20`, Fisher `p = 0.00149`, remains rigorously verified.)

### Audit 5 — New Round 2 Lexical Candidates (`#29`, `#30`)
- **`nSREONSE` (L27) → *insurance*:** Verified unique AAVE soft-`C→S` skeleton (`NSRNS`, `0` hard-`K` hits in `en-US.dic`, `1/2958` with soft `C→S`; direct SSI/Medicaid/ER match). **Caveat:** Single occurrence (`1/1`), internal `E` also parallels `SAE+ONSE`, and the rest of L27 (`PUTSE WLD nCBE (3 XORL)`) stays opaque. **Calibrated confidence: 30%.**
- **`ALPNTE` (L14) → *Alupent*:** Confirmed `0/2958` common English collisions, `0` Seattle control hits, exact 5-letter `initV=ALPNT` + `-E` matching documented 1999 asthma rescue inhaler; L04 `AL-PRPPIT XLYPPIY` decisively falsified as *Alupent*. **Calibrated confidence: 30%** (tempered by `1/1` isolation + unresolved L14 neighbors).
- **`PSESHLE` (L24) → *special*:** Sole `SH` in the corpus (`1` transposition `PS↔SP`), fits low-literacy ear-spelling; `1/1` uncorroborated. **Calibrated confidence: 20%.**
- **`2UNE` (L26) → *tune*:** Clean alphanumeric rebus matching `#9`'s verified `2` (not `J` for June), but `99.84,5 2UNE` lacks coherent line-level context. **Calibrated confidence: 20%.**
- **`XL'R` (L29) → *exhaler* (`#30`) — DOWNGRADED (<10%):** Violates cross-occurrence consistency across the other 9 `XL` tokens (`XLRCmSP↔nRCmSP`, `nCBEXL`, `TCXL`, `TFXLE`, `TRFXL`, `XLYPPIY`, `XORL`, `XDRLX`), none of which mean *"exhale"*.
- **`BRnSE` → *Barnes* & `(3 XORL)`/`(TRFXL)` → Greyhound *ORL*/*TRF* (`#30`) — UNVERIFIED (<15–20%):** `BRn` collides with 4 high-frequency English stems (`born/brain/bring/burn`) and leaves `RC-`/`WSRE-` opaque; Greyhound `ORL`/`TRF` echoes on L27/L13 are suggestive copied-tag candidates, but `WLD` (*Wildwood*) fails `194 WLD'S`/`WLD n WLD`/`NEWLD`/`TOTE WLD` (`≤3/13`), and `XDRLX` has `D`, not `O`.

---

## 2. Consolidated Round 2 Ledger: PROVEN vs. FALSIFIED

### Newly PROVEN / Quantitatively Resolved in Round 2
1. **`H = 0.53%` Deficit Quantitatively Solved (Telegraphic + Zero-`H` Code Layer + Phonetic Digraphs):** Standard prose `H = 6.12%` (`p = 0.0001`) drops to `2.02%` under telegraphic stopword omission (`p_2s = 0.674` on non-code stems), `1.86%` under General American phonetic spelling (`p_2s = 0.827`), and `1.00%` under rhotic St. Louis AAVE (`p_2s = 0.546`), with zero-`H` code/affix tokens halving the raw rate to `0.69%` of consonants (`0.53%` of all letters).
2. **Rhotic Dialect Proven (`P = 1.0000`):** Non-rhotic post-vocalic `R`-drop crashes the 21-consonant profile by `Δr = -0.090` (`95% CI = [-0.125, -0.052]`). The writer spoke a **rhotic** variety (matching St. Louis AAE / General Midwest English, ruling out non-rhotic Deep South/NYC AAVE).
3. **Low-Literacy Ear-Spelling `K` Overuse (`p = 0.0001` by type) & Final-`-Y` Absorption (`P(Y=0) = 0.0047`):** Non-code types use `K/(K+C) = 42.9%` (`9/21`) vs. English `10.5%`, and drop/absorb word-final vocalic `-Y` into terminal `-E` (`0/293` non-code `Y`s vs. `3` `Y`s in bare tags `XLYPPIY`, `D-W-m-Y`).
4. **Local Adjacent Acoustic/Motor Perseveration (`p = 0.0243` excl. exact repeats):** Same-line adjacent non-code stems alliterate at `15.9%` vs. `8.9%` null (`z = +2.07`), even after excluding `TRSE-TRSE` and `mKSE n-mKSE`.
5. **Sibilant Avoidance Before `-SE` (`p = 0.00149`):** `0/48` `-SE` stems end in `S/X/Z` vs. `5/20` bare stems, confirming a phonological/orthographic anti-gemination constraint on `-SE`.

### Newly FALSIFIED in Round 2
1. **AAVE & Letter-Name Rebus Decoding Breakthrough:** Unbiased AAVE `common_infl` sits dead on AAVE-matched Null B (`z_B = +0.16`, `0/6` new $C \ge 5$ unlocks); algorithmic rebus unlocks `0/26` $C \ge 4$ tokens; Box 1 spoken-AAVE generates `1.66 × 10⁶` paths (`10/13` hits) vs. random consonant strings hitting `8.85 ± 1.15` (`z = +1.00`). Every strict 1-rule-everywhere spoken reading across Blocks A–D fails cross-occurrence consistency on `nCBE`, `WLD`, `RCBRn(S)E`, `PRSE`, `XL`, and `ON-*-DE`.
2. **1999 St. Louis / Orlando Proper-Noun / Transit / Amoco Catalog Models:** Size-equalized 1999 St. Louis/Orlando/Asthma/Amoco proper nouns (`N=424`) score **below** 1999 Seattle/PNW controls (`3.21` vs. `5.00`, `p > 0.50`). Specifically falsified: Bi-State bus routes (`0/6`), pre-2002 I-75 FL exits (Wildwood=`62`, Ocala=`67–71`, Gainesville=`74–78`), area code `651` (St. Paul, MN), Amoco C-store parts inventory (`175` rotors / `29` consoles), `KENOSOLE` = *Econo Lodge* (`raw_ed = 6`), `WLD` = *Wildwood* (fails `194 WLD'S`/`NEWLD`/`TOTE WLD`), and exact `$99.84` Econo Lodge 2-night tax math (`11%` Orange Co. tax gives `$99.79` or `$99.90`).
3. **Named Oral Play Languages & Alternative Illiterate Mechanisms:** Tutnese (`U = 1.71%` vs. `25–35%`; `0.95%` C-V-C palindromes), `-izzle`/`-iz-` (`Z = 0`), Ubbi-Dubbi/Opish/Pig Latin (`0/176`), confusable-glyph visual swaps (`4,499` exhaustive maps: `0` 4+C AAVE skeletons), single-letter subs/swaps (`630` maps: max `+1` hit), dummy-digraph insertion (`0` words), `↑`-arrow box reordering, vertical column reading, and whole-text verbatim visual copying are all decisively falsified.

---

## 3. Final Round 2 Synthesis & Impact on the `G4` vs. `G10-Hybrid` Barrier

Round 2 did **not** break the Round 1 information-theoretic barrier — in fact, it **deepened and unified it**:
- Every newly proven surface signature (telegraphic/phonetic `H = 0.53%`, rhotic `R`, phonetic `K`-overuse `p = 0.0001`, word-final `-Y` absorption into `-E`, local adjacent alliteration `p = 0.0243`, and the sparse healthcare/spoken anchors `Hm CRE n mRE` [cf. 1999 BJC Home Care], `D-W-m-Y`, `1n2`, `GDDmnSE`, `ALPNTE`, `nSREONSE`) aligns coherently with a **rhotic St. Louis low-literacy AAVE writer** (though forensic QDU authorship remains unverified).
- **Yet both Round 1 production models remain statistically indistinguishable on L1–L29:** a rhotic St. Louis low-literacy writer either (a) heavily/inconsistently compressing real spoken notes (`G4`) OR (b) producing rhythmic, locally perseverative structured pseudo-writing built from St. Louis AAVE phonotactics, memorized code frames (`WLD nCBE`, `RCBRnSE`, `XL*`), visually echoed bare tags (`D-W-m-Y`, `InC/InG`, `ACSm`, `AL-PRPPIT XLYPPIY`), and sparse real healthcare/everyday anchors (`G10-hybrid`) generates **every** Round 1 and Round 2 statistical signature identically.
- **Recommendation:** Stop internal cryptanalytic/linguistic iteration on these two pages (diminishing returns reached; zero multi-line traction across classical ciphers, shorthands, AAVE, rebus, play languages, visual swaps, and 1999 St. Louis gazetteers). Only external evidence — a second code sample with known plaintext, verified handwriting exemplars for QDU comparison, or a matching 1999 local source document — can break the remaining underdetermination.
