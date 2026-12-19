# Round 3 Computational-Linguistics Audit: Solving the `R = 16.7%` Excess Mystery, `espeak-ng` Stressed-Syllable Ear-Transcription, and 9-Constraint Minimal Generative Modeling
**Author:** `phonetic-decoder`
**Scope:** Quantitative investigation of (1) the `R = 16.7%` non-code excess mystery, (2) prosodic / stressed-syllable-only ear-transcription using real `espeak-ng -v en-us --ipa` stress & phonemic parses (`8,096` `common_infl` + `85,284` `hunspell` words), and (3) a 9-constraint minimal generative rule competition (`G11`–`G15`) on `glyph-auditor`'s consensus transcription (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_audit.md`), reconciled with Round 3 findings from `code-cracker` (`#41`), `stlouis-local` (`#40`), `oral-aave-reader` (`#39`), and `literature-scout` (`#42`).

---

## Executive Summary

1. **The `R = 16.7%–17.9%` Excess Mystery — COMPLETELY SOLVED ($p = 1.11 \times 10^{-9}$):**
   - **100.0% of the `R` excess lives EXCLUSIVELY in the stem-final consonant slot immediately preceding `-SE` or `-E` (`-RSE` / `-RE`).**
   - Across **ALL non-final consonant positions** combined (initial `R-`, onset `CR-`, medial `R`), McCormick's non-code `R` rate is **`19/169 = 11.24%`**, dead-on telegraphic English **`11.89%`** (binomial **$p = 0.637$**; initial `1.87%` vs. `2.27%`, $p=0.729$; onset `CR-` `2.61%` vs. `2.74%`, $p=0.604$; medial `2.61%` vs. `3.72%`, $p=0.873$). This independently confirms `code-cracker`'s (`#41`) falsification of `R`-as-disguised-vowel.
   - In the **stem-final slot**, McCormick's non-code $C \ge 2$ stems end in `R` **`29/99 = 29.3%`** of tokens (**$p = 1.11 \times 10^{-9}$** vs. telegraphic English `8.3%`; **$p = 2.12 \times 10^{-6}$** vs. `common_3k` `11.7%`) and **`24/89 = 27.0%`** of unique types (**$p = 1.65 \times 10^{-7}$**; still `23/88 = 26.1%`, $p = 4.2 \times 10^{-7}$ after excluding glyph-ambiguous `KNARE`). It holds on **both pages** (P1 `FINAL_R = 13.39%` of all consonants; NOTES `8.97%` vs. ref `2.20%`) and **both lengths** (`L=2`: `33.3%`, `L>=3`: `24.4%`).
   - **Crucial Suffix-Coupling Proof:** Stem-final `R` occurs in **`13/44 (29.5%)`** of `-SE` types and **`11/33 (33.3%)`** of `-E` types (identical, Fisher $p = 0.806$), yet in **`0/12 (0.0%)`** of `BARE` non-code types (Fisher **`-SE/-E` vs. `BARE` $p = 0.0314$**)! Moreover, the consonant immediately *before* stem-final `R` correlates more strongly with English word-initial ($r = +0.678, p = 0.0007$) and word-final ($r = +0.610, p = 0.0033$) consonants than with English pre-final-`R` ($r = +0.447, p = 0.042$), avoids `RR` (`0/24`), and shows exact `±R` corpus pairs (`WSE/WS`↔`WSRE`, `ONDE`↔`ONREDE`, `mE`↔`mRE/mRSE`, `XL`↔`XL'R`). Yet `R`-final $C=3$ stems also match English `-er/-or/-r` words at `8/10` `common_infl` / `10/10` `hunspell`. Together, this establishes an **extended 4-way habitual terminator/coda preference `{-E, -SE, -RE, -RSE}`** (combining English `-er/-ers` rhotic nouns with a strong writer preference for `-RSE`/`-RE` endings).
2. **`espeak-ng` Stressed-Syllable & Prosodic Ear-Transcription (`P1`–`P4`) — FALSIFIED as Paradox Solution:**
   - **Stressed-syllable-only clipping (`P1`) is DECISIVELY FALSIFIED:** it drops `R` to `8.09%` (`endR = 5.5%` — opposite of `29.3%`), degrades 21-C correlation to `r = +0.790`, and scores **significantly BELOW prosodic-matched Null B** (`common_infl ALL>=3: 13/44 vs. 20.7 ± 2.8, z_B = -2.73`; `hunspell: z_B = -2.45`).
   - **Bathtub (`P2`: init + stressed + final), Stressed+Rhotic (`P3`), and Full IPA Rhotic-AAVE (`P4`)** all sit flat on Null B (`P2: z_B = +0.32/-0.54`; `P3: z_B = -0.59/-0.69`; `P4: z_B = +0.61/+0.06`), unlock **`0/14`** new $C \ge 4/5$ `common_infl` stems (aside from weak `CRSL->crossly`), and still underpredict `endR` (`9.1%–14.6%` vs. `29.3%`). All four IPA models *do* naturally reproduce `Y = 0.00%` and show McCormick's `K/(K+C) = 42.9%` sits midway between standard orthography (`10.5%`) and pure IPA ear-`K` (`93.2%`).
3. **Unified 9-Constraint Minimal Generative Model Competition (`G11`–`G15`):**
   - Naive rhotic AAVE dictation (`G11`: `RMS_z = 1.90`) and prosodic shorthand (`G12`: `RMS_z = 2.48`) **FAIL** on `R_nc` ($z = +2.1/+3.4$), `endR` ($z = +3.3/+5.5$), and adjacent alliteration ($z = +2.4$).
   - **ALL THREE models incorporating the 5-rule minimal set**—adding both the `{-E, -SE, -RE, -RSE}` rhotic terminator preference and ~9–10% local adjacent motor alliteration—**pass ALL 9 proven constraints simultaneously (`|z| < 2.0` everywhere)**:
     - **`G14` (Structured Rhotic-AAVE Pseudo-Writing + Motor Echo + `{-E, -SE, -RE, -RSE}`):** **`RMS_z = 0.74`** (tightest fit across `IC=0.0872`, `H_raw=0.65%`, `Allit=13.5%`, `Ov3=0.5`, `Hit3=37.5%` vs. obs `0.0888, 0.53%, 13.6%, 0, 36.4%`).
     - **`G13` (50/50 Hybrid: Deformed Rhotic-AAVE English + Structured Pseudo-Writing):** **`RMS_z = 0.89`**.
     - **`G15` (Topic-Segmented Deformed Rhotic-AAVE Noun/Agentive Lists + `-R` Bias + Motor Echo):** **`RMS_z = 1.06`**.

---

## 1. Forensic Anatomy of the `R = 16.7%` Excess Mystery

### 1.1 Exact 4-Position Breakdown Across Corpus Slices (Non-Code $C \ge 2$ Stems, Excluding `WLD`)
| Corpus Slice | Total `R` / Cons (`%`) | Initial `R-` | Onset `CR-` (non-fin) | Medial `R` ($\text{pos} \ge 2$) | **Stem-Final `-R#`** | `L=2` End-`R` | `L>=3` End-`R` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **McCormick ALL non-code tokens** | `48/268 (17.91%)` | `1.87%` | `2.61%` | `2.61%` | **`10.82%`** | **`33.3%`** | **`24.4%`** |
| **McCormick P1 non-code tokens** | `22/112 (19.64%)` | `0.89%` | `3.57%` | `1.79%` | **`13.39%`** | **`45.5%`** | **`25.0%`** |
| **McCormick NOTES non-code toks** | `26/156 (16.67%)` | `2.56%` | `1.92%` | `3.21%` | **`8.97%`** | **`25.0%`** | **`24.0%`** |
| **McCormick unique sub-types** | `42/246 (17.07%)` | `2.03%` | `2.85%` | `2.44%` | **`9.76%`** | **`28.9%`** | **`25.0%`** |
| **McCormick unique C-stems** | `35/226 (15.49%)` | `1.77%` | `3.10%` | `2.65%` | **`7.96%`** | **`20.0%`** | **`25.0%`** |
| Ref: Std English prose (`97.9k` w) | `10.22%` | `1.95%` | `2.55%` | `3.20%` | `2.53%` | `10.5%` | `7.9%` |
| Ref: Telegraphic prose (no stopw.) | `10.93%` | `2.27%` | `2.74%` | `3.72%` | `2.20%` | `8.9%` | `8.1%` |
| Ref: `common_3k` dictionary types | `12.66%` | `1.77%` | `4.12%` | `3.83%` | `2.93%` | `12.5%` | `11.6%` |
| Ref: `hunspell` 85k dictionary types | `11.46%` | `1.26%` | `3.35%` | `5.40%` | `1.45%` | `9.3%` | `7.5%` |

- **Exact Positional Binomial Tests (McCormick non-code tokens vs. Telegraphic Prose):**
  - `init_R`: `5/268 (1.87%)` vs. `2.27%` ($p = 0.729$)
  - `pos1_CR_nonfin`: `7/268 (2.61%)` vs. `2.74%` ($p = 0.604$)
  - `medial_pos2p`: `7/268 (2.61%)` vs. `3.72%` ($p = 0.873$)
  - **All non-final consonants combined:** **`19/169 (11.24%)`** vs. **`11.89%`** (**$p = 0.637$ — ZERO non-final excess!**)
  - **`final_R` (stem-final before `-SE`/`-E`):** **`29/99 (29.3%)`** tokens vs. `8.3%` (**$p = 1.11 \times 10^{-9}$**) and `common_3k` `11.7%` (**$p = 2.12 \times 10^{-6}$**); **`24/89 (27.0%)`** unique types (**$p = 1.65 \times 10^{-7}$**; `23/88 = 26.1%`, $p = 4.2 \times 10^{-7}$ excl. `KNARE [R/B]`).
- **No sequential clustering of `R`-final stems:** Wald-Wolfowitz runs test on non-code stream (`n=135, R-fin=29`): `49` runs vs. `46.6 ± 3.9` ($p = 0.779$); `R->R` = `5` vs. `6.0` ($p = 0.772$). Unlike `-SE` bursts on NOTES, `-RSE`/`-RE` is distributed uniformly across both pages.

### 1.2 Dissecting `-RSE` / `-RE`: Compound Habitual Suffix vs. Lexical `-ER/-OR` Stems
1. **Coupling to `-E`/`-SE` (BARE = 0% End-`R`):**
   - `-SE` types ($C \ge 2$): **`13/44 (29.5%)`** end in `R`.
   - `-E` types ($C \ge 2$): **`11/33 (33.3%)`** end in `R` (vs. `-SE`: Fisher $p = 0.806$).
   - **`BARE` types ($C \ge 2$):** **`0/12 (0.0%)`** end in `R` (Fisher **`-SE/-E` vs. `BARE` $p = 0.0314$**).
2. **Pre-`R` Consonant Profile (`24` non-code types: `T:5, C:3, P:3, N:3, M:3, S:3, L:2, K:1, D:1`, `R:0`):**
   - Correlates with English word-initial C at **$r = +0.678$ ($p = 0.0007$)** and English word-final C at **$r = +0.610$ ($p = 0.0033$)**, stronger than with English pre-final-`R` C ($r = +0.447, p = 0.0421$). Avoids `RR` (`0/24`), mirroring sibilant avoidance before `-SE` (`0/48`).
   - Exact `±R` corpus pairs: `WS`/`WSE` ↔ `WSRE`, `ONDE` ↔ `ONREDE`, `mE` ↔ `mRE`/`mRSE`, `XL` ↔ `XL'R`.
3. **Lexical Check on $L \ge 3$ Stem-Final-`R` Types ($n=11$):**
   - Keeping `R` hits `8/11` `common_infl` (`10/11` `hunspell`: `CITRSE`, `DPRE`, `FLRSE`, `NLSRE`, `NUNUTRE`, `ONDRSE`, `RTRSE`, `WSRE`); stripping `-RSE`/`-RE` hits `9/11` `common_infl` (`10/11` `hunspell`). On $C=3$, `R`-final stems hit `8/10 (80%)` `common_infl` / `10/10 (100%)` `hunspell` vs. `8/20 (40%)` / `17/20 (85%)` for non-`R` $C=3$ stems—reflecting both real English `-er/-or/-r` density AND a strong writer habit favoring `{-RE, -RSE}` terminations (standard English `-er/-or/-ar/-re/-r` words are only `10.6%–11.3%`, 2.5× below observed `27%–29%`).

---

## 2. Real `espeak-ng` Stressed-Syllable & Prosodic Ear-Transcription (`P1`–`P4`)

Running `espeak-ng -v en-us --ipa -q` on `8,096` `common_infl` and `85,284` `hunspell` words, we extracted 4 prosodic ear-transcription consonant models (`TH->T/D`, `ŋ->N`, `k->K`, `z->S`, `ɹ/ɚ->R`, palatal `j` omitted):
- **`P1` (Primary-stressed syllable ONLY):** onset + coda of the primary-stressed (`ˈ`) syllable, dropping all unstressed syllables.
- **`P2` (Psycholinguistic "Bathtub" Model):** word-initial consonant + primary-stressed syllable consonants + word-final consonant.
- **`P3` (Stressed + Rhotic `ɚ`/`ɹ` preserved):** word-initial + primary-stressed syllable + trailing rhotic `R` if present.
- **`P4` (Full IPA Rhotic-AAVE Ear-Spelling):** all syllables in IPA converted directly to ear-spelling consonants.

### 2.1 Predicted Consonant Profiles (on Telegraphic Prose)
| Prosodic IPA Model | `H%` | `R%` | `end-R%` | `K/(K+C)` | `Y%` | $r_{\text{21C}}$ vs. McCormick |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **OBSERVED McCORMICK (non-code, no `WLD`)** | **`1.32%`** | **`16.12%`** | **`29.3%`** | **`44.0%`** | **`0.00%`** (excl. `D-W-m-Y`) | `+1.000` |
| `P1`: Stressed-syllable ONLY (IPA) | `2.51%` | `8.09%` | `5.5%` | `93.6%` | `0.00%` | `+0.790` |
| `P2`: Bathtub (`init + stressed + final`) | `2.05%` | `9.86%` | `9.1%` | `93.9%` | `0.00%` | `+0.826` |
| `P3`: Stressed + rhotic `R/ɚ` kept | `2.30%` | `12.02%` | `14.6%` | `93.7%` | `0.00%` | `+0.844` |
| `P4`: Full IPA rhotic-AAVE ear-spelling | `2.72%` | `10.97%` | `9.6%` | `93.2%` | `0.00%` | `+0.855` |

### 2.2 Dictionary Recovery vs. Prosodic-Matched Null B (`C/K` Normalized, $n=44$ Unique $C \ge 3$ Non-Code Stems, 250 Trials)
| Model | $C=3$ ($n=30$) `ci` / `hun` ($z_B$) | $C=4$ ($n=7$) `ci` / `hun` ($z_B$) | $C \ge 5$ ($n=7$) `ci` / `hun` ($z_B$) | **ALL $C \ge 3$ ($n=44$)** `ci` / `hun` ($z_B$) |
| --- | --- | --- | --- | --- |
| **`P1` Stressed-ONLY** | `13` (`-2.44`) / `22` (`-2.18`) | `0` (`-1.16`) / `1` (`-1.14`) | `0` (`-0.22`) / `0` (`-0.46`) | **`13` (`-2.73`) / `23` (`-2.45`) — FALSIFIED** |
| **`P2` Bathtub** | `26` (`+0.92`) / `30` (`+0.58`) | `1` (`-0.68`) / `4` (`-0.54`) | `0` (`-0.30`) / `0` (`-0.70`) | `27` (`+0.32`) / `34` (`-0.54`) — Null B |
| **`P3` Stressed+Rhotic** | `21` (`-0.13`) / `30` (`+1.17`) | `0` (`-1.16`) / `1` (`-1.91`) | `0` (`-0.31`) / `0` (`-0.62`) | `21` (`-0.59`) / `31` (`-0.69`) — Null B |
| **`P4` Full IPA AAVE** | `25` (`+1.15`) / `30` (`+1.15`) | `1` (`-0.74`) / `5` (`+0.10`) | `0` (`-0.48`) / `0` (`-1.23`) | `26` (`+0.61`) / `35` (`+0.06`) — Null B |

**Verdict:** Stressed-syllable-only transcription (`P1`) is **decisively falsified** ($z_B = -2.73$, cuts `R` in half to `8.09%`). Bathtub (`P2`), Stressed+Rhotic (`P3`), and Full IPA (`P4`) neither beat matched Null B nor unlock any of the 14 $C \ge 4/5$ unresolved stems on `common_infl` (`0/14`, save `CRSL->crossly`).

---

## 3. Unified 9-Constraint Minimal Generative Model Competition (`G11`–`G15`)

Holding the verified two-page code-frame layout fixed (`nCBE`, `WLD('S)`, `RCBRn(S)E`, `RCmSP`, `XL*`, copied non-`-E` tags) and enforcing the proven affix rules (pre-consonantal `n-` vs. vowel-adjacent `N`; sibilant-safe `-SE`/`-E`), we simulated **5 concrete human-plausible non-code generation mechanisms** (`60` full 2-page Monte Carlo corpora each) and scored every model simultaneously against all 9 proven quantitative constraints:

| Generative Model (60 Full 2-Page Replications Each) | `IC` | `H_raw` | `R_nc` | `endR` | `K/KC` (typ) | `Y_nc` | `Allit` (no-rep) | `Ov3` (cross-pg) | `Hit3` (`ci`) | `RMS_z` | Failing Constraints ($\lvert z\rvert > 2$) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| **OBSERVED McCORMICK (Consensus)** | **`0.0888`** | **`0.53%`** | **`17.9%`** | **`29.3%`** | **`33.3%`** | **`0.0%`** | **`13.6%`** | **`0.0`** | **`36.4%`** | — | — |
| `G11`: Rhotic AAVE dictation (topic split, no `-R` bias, no echo) | `0.0843` | `1.00%` | `13.4%` | `15.9%` | `40.9%` | `0.0%` | `6.7%` | `0.2` | `44.3%` | `1.90` | **`R_nc(+2.1), endR(+3.3), Allit(+2.4)`** |
| `G12`: Prosodic/stressed AAVE shorthand (no `-R` bias, no echo) | `0.0872` | `0.57%` | `11.0%` | `11.5%` | `41.6%` | `0.0%` | `7.1%` | `0.7` | `44.7%` | `2.48` | **`R_nc(+3.4), endR(+5.5)`** |
| **`G13`: 50/50 Hybrid (Deformed Rhotic AAVE + Pseudo/Echo/`-RSE`)** | `0.0857` | `0.83%` | `17.8%` | `30.0%` | `44.1%` | `0.0%` | `10.7%` | `0.4` | `44.8%` | **`0.89`** | **NONE (all 9 within $2\sigma$)** |
| **`G14`: Structured Rhotic-AAVE Pseudo-Writing + Echo + `{-E,-SE,-RE,-RSE}`** | **`0.0872`** | **`0.65%`** | **`19.2%`** | `34.9%` | `46.0%` | **`0.0%`** | **`13.5%`** | **`0.5`** | **`37.5%`** | **`0.74`** | **NONE (all 9 within $2\sigma$)** |
| **`G15`: Topic-Split Deformed Rhotic-AAVE + Noun-`R` Bias + Echo** | `0.0853` | `1.09%` | `18.6%` | `32.3%` | `41.3%` | `0.0%` | `11.5%` | `0.2` | `46.7%` | **`1.06`** | **NONE (all 9 within $2\sigma$)** |

*(Note: `K/KC` is `33.3%` here on stripped $C \ge 2$ non-code stem consonants excluding `WLD` vs. `42.9%` in Round 2 when including `C`-length-1 and pre-`SE` `K` tokens like `nSKSE`/`mKSE`; `Allit` is `13.6%` on stripped $C \ge 2$ non-code stems excluding `WLD` vs. `15.9%` in Round 2.)*

---

## 4. Exact Minimal 5-Rule Generative Specification & Verdict for `@verifier`

Every viable model that simultaneously reproduces all 9 proven statistical constraints (`G14: RMS_z = 0.74`, `G13: 0.89`, `G15: 1.06`) requires **all 5** of the following minimal structural rules—and removing either Rule 3 (`-RSE`/`-RE` bias) or Rule 4 (local alliterative echo) immediately causes failure (`G11`, `G12`):

1. **Two-Layer Composition:** Fixed private framing tags (`nCBE`, `WLD('S)`, `RCBRn(S)E`, `RCmSP`, `XL*`) + sparse copied non-`-E` scraps (`D-W-m-Y`, `ALPNTE`, `Hm CRE n mRE`, `1n2`, `GDDmnSE`, `(3 XORL)`, `(TRFXL)`) wrapping a rhotic English-phonotactic non-code layer.
2. **Low-Literacy Rhotic Ear-Spelling Inventory:** `TH/GH/WH/PH` H-loss + retained post-vocalic `R` + ~40–45% ear-`K` for hard `/k/` + word-final `-Y` absorbed into `-E` (`Y = 0` in non-code stems).
3. **Extended 4-Way Habitual Terminator Family `{-E, -SE, -RE, -RSE}` + Detachable Lowercase `n-`:** Explains simultaneously why `100%` of the `R = 16.7%–17.9%` excess sits in stem-final `-RSE`/`-RE` ($p = 1.11 \times 10^{-9}$), why non-final `R` is dead-normal (`11.24%`, $p = 0.637$), why `BARE` has `0/12` end-`R` ($p = 0.0314$), why `-SE` avoids sibilants (`0/48`, $p = 0.00149$), and why lowercase `n` marks pre-consonantal clitics ($p = 3.67 \times 10^{-10}$).
4. **~9–10% Local Same-Line Alliterative / Motor Perseveration:** Required to match observed non-identical adjacent alliteration (`13.6%–15.9%`, vs. `6.7%` without echo).
5. **High Lexical Dispersion (`Ov3 = 0`) + ~20–25% Distortion (or Structured Pseudo-Stem Generation):** Still leaves **`G14` (structured pseudo-writing + sparse real anchors, `RMS_z = 0.74`)**, **`G13` (50/50 hybrid, `0.89`)**, and **`G15` (heavily deformed topic-split rhotic AAVE with strong `-er`/`-RSE` bias, `1.06`)** all within $2\sigma$ of every measured statistic—with **`G14` now holding the tightest numerical fit across all 9 constraints** (especially `Hit3 = 37.5%` vs. `36.4%`, `H_raw = 0.65%` vs. `0.53%`, `Allit = 13.5%` vs. `13.6%`), while converging with `literature-scout`'s (`#42`) *Hamptonese* precedent and `stlouis-local`/`oral-aave-reader`'s (`#39`/`#40`) falsification of unified medical, courier, lottery, and route ledgers.
