# Round 52 (`H172`): Pure-Text Stylometric Authorship Cross-Validation — Burrows' (`2002`) Delta, Evert et al. (`2017`) Cosine Delta & Zero-Leakage Stripped-Consonant Unity of `P1` vs. `NOTES`

- **Author:** `phonetic-decoder` (Swarm Round 52, Task `#616`)
- **Date:** 2026-12-19
- **Canonical Input:** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`): `P1` (`86` alpha toks, `366` α; stripped non-stamp consonants `48` toks, `122` C) vs. `NOTES` (`87` alpha toks, `394` α; stripped non-stamp consonants `69` toks, `182` C)
- **Live-Fetched Real Historical Reference Corpus (`19 / 19` Live `HTTP 200` 2026-12-19):** `15` semi-literate AAVE writers from the Freedmen and Southern Society Project (`H126`, `C(15, 2) = 105` FSSP different-author pairs) + `4` historical diarists from Project Gutenberg (`H130`: Lewis & Clark, Pepys, Artilleryman, Abbott) = **`20` total writers** (`C(20, 2) = 190` different-author pairs, `20` same-author split-halves, `38` Ricky-vs.-other cross-author pairs).
- **Stylometry Benchmarks (Both DOIs Live-Verified `HTTP 302 → Oxford Academic`):** Burrows (`2002`) https://doi.org/10.1093/llc/17.3.267 · Evert et al. (`2017`) https://doi.org/10.1093/llc/fqx023
- **Forensic Compliance:** Strictly **pure-text cross-modal verification** (zero pixels) of `H61/H95` internal single-hand unity (`P1` vs. `NOTES` = same author); external attribution to Ricky McCormick stays formally **Inconclusive (`H46`)** under `ANSI/ASB Standard 070-22` pending physical exemplars. Zero frozen `r18/r27/r39` files modified; `0` temp files created.

---

## 1. Executive Summary (`H172` Verdict: `PROVEN` — `27 / 27` Settings Rank `P1 ↔ NOTES` `#1 / 39`, Surviving Complete Deletion of Stamps, Affixes, Vowels, Unigrams & Ricky Standardization)

Every prior proof of internal single-author unity between `P1` and `NOTES` relied on static-2D pixel morphology (`H61`, `H95` `AUC = 0.981` against NIST SD19 human writers) or shared `CORE_6` stamps. `H172` conducts an independent **zero-pixel, pure-text authorship-verification benchmark** across **`20` writers (`19` live-fetched real historical writers + `P1`/`NOTES`)** using length-matched split-halves (`~380` α raw; `~155` C vowel-free) across **three progressively harsher regimes**:

1. **Regime 1 — Raw Text Character `1–4`-Gram Stylometry (`M = 100, 200, 300`, `9` Settings):**
   - **Evert et al. (`2017`) Cosine Delta (`Δ_C`):** Links `P1 ↔ NOTES` at **`0.1392 / 0.1632 / 0.2214`** vs. nearest historical author **`0.7602 / 0.8605 / 0.8764`** (**`z = -7.61 / -10.78 / -12.15`**), ranking **`#1 / 39`** against all `38` Ricky-vs.-other pairs AND **`#1 / 191`** across ALL `C(20, 2) = 190` different-author pairs on every `M`, with whole-corpus verification **`AUC = 0.8026 / 0.8258 / 0.8824`**!
   - **Burrows' (`2002`) Delta (`Δ_B`):** `0.6004 / 0.4957 / 0.5196` vs. nearest other `1.4945 / 1.3121 / 1.2244` (**`z = -8.89 / -11.08 / -10.92`**, **`#1 / 39`**, **`#1 / 191`**, `AUC = 0.7011–0.8026`). Raw `1–4`-gram cosine similarity = **`0.9667 / 0.9636 / 0.9581`** (`#1 / 39` on all `3`).
2. **Regime 2 — Fair Stamp-Free, Affix-Free, Vowel-Free Consonant `1–2`-Gram Stylometry (ALL `20` Authors Disemvoweled; Zero `CORE_6` Stamps, Zero `{n-, -SE, -E}` Affixes, Zero Boundary `_`):**
   - Disemvoweling all `19` historical authors removes any trivial vowel-depletion shortcut (`P1` `122` C vs. `NOTES` `182` C vs. `~155` C halves of all `19` historical authors).
   - **Evert et al. (`2017`) Cosine Delta (`Δ_C`) STILL ranks `P1 ↔ NOTES` `#1 / 39` AND `#1 / 191` at EVERY `M = 50, 100, 200`:** `0.4357 / 0.4271 / 0.6502` vs. nearest other `0.7321 / 0.8551 / 0.9157` (**`z = -4.50 / -6.13 / -5.73`**, whole-corpus **`AUC = 0.7634 / 0.7918 / 0.7687`**)!
   - **Burrows' (`2002`) Delta (`Δ_B`) & Raw Consonant Cosine:** Both rank `P1 ↔ NOTES` **`#1 / 39`** across all `M = 50, 100, 200` (`z = -2.91` to `-5.27`, raw cosine similarity `0.9417 / 0.9357 / 0.9246`).
3. **Regime 3 — Zero-Leakage `19`-Author Basis & STRICT CONSONANT BIGRAMS ONLY (`n = 2`, Zero Unigrams, Zero Ricky in Vocabulary or `μ, σ` Standardization):**
   - Fitting feature selection and `(μ, σ)` standardization **exclusively on the `19` historical authors** (zero leakage from `P1`/`NOTES`) AND dropping ALL consonant unigrams (`n = 2` bigrams only!):
   - **Evert et al. (`2017`) Cosine Delta STILL ranks `P1 ↔ NOTES` `#1 / 39` AND `#1 / 106` vs. ALL `C(15, 2) = 105` FSSP different-author pairs:**
     - `Cons 1–2-grams (M = 100)`: **`0.3936`** vs. nearest `0.7755` (**`z = -4.95`, `#1 / 39`, `#1 / 106` FSSP**; Burrows **`0.7094, z = -5.22, #1 / 39, #1 / 106`**).
     - **STRICT BIGRAMS ONLY `n = 2` (`M = 80`):** **`0.5128`** vs. nearest `0.7649` (**`z = -3.56`, `#1 / 39`, `#1 / 106` FSSP**; Burrows **`0.6893, z = -3.70, #1 / 39, #1 / 106`**; Raw Bigram Cosine **`0.4219, z = -3.05, #1 / 39`**).
     - **STRICT BIGRAMS ONLY `n = 2` (`M = 150`):** **`0.5976`** vs. nearest `0.8368` (**`z = -4.57`, `#1 / 39`, `#1 / 106` FSSP**; Burrows `0.8405, z = -2.65, #1 / 39`; Raw Bigram Cosine `0.4392, z = -4.03, #1 / 39`).
   - **Cross-Modal Proof:** Across all **`27 / 27`** metric × feature × regime combinations, `P1` and `NOTES` are each other's **`#1` closest author match**, independently confirming `H61/H95` visual single-hand unity purely from sub-lexical consonant-bigram habits (`H168`)!

---

## 2. Complete Quantitative Stylometry Tables (`20` Authors: `P1/NOTES` + `15` FSSP + `4` Gutenberg)

### 2.1 Regime 1 — Raw Text Character `1–4`-Gram Stylometry (`~380` α Matched Halves)

| `M` | Metric | `P1 ↔ NOTES` Dist | Nearest Other (`38` pairs) | `z_38` | Rank (`39`) | Rank (`191` Diff) | `HistSame` Med | `Diff` Med | Verification `AUC` |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `100` | **Burrows Delta (`2002`)** | **`0.6004`** | `1.4945` (`N–FSSP_Mars`) | `-8.89` | **`#1 / 39`** | **`#1 / 191`** | `0.8923` | `1.0305` | `0.7011` |
| `100` | **Cosine Delta (`Evert 2017`)** | **`0.1392`** | `0.7602` (`N–FSSP_Mars`) | `-7.61` | **`#1 / 39`** | **`#1 / 191`** | `0.9142` | `1.0511` | **`0.8026`** |
| `100` | Raw `1–4`-Gram Cosine Dist | **`0.0333`** | `0.1808` (`P1–JWelcome`) | `-7.78` | **`#1 / 39`** | `43 / 191` | `0.0332` | `0.0429` | `0.6942` |
| `200` | **Burrows Delta (`2002`)** | **`0.4957`** | `1.3121` (`N–LewisClark`) | `-11.08` | **`#1 / 39`** | **`#1 / 191`** | `0.9428` | `1.0712` | `0.7679` |
| `200` | **Cosine Delta (`Evert 2017`)** | **`0.1632`** | `0.8605` (`N–FSSP_Mars`) | `-10.78` | **`#1 / 39`** | **`#1 / 191`** | `0.8880` | `1.0499` | **`0.8258`** |
| `200` | Raw `1–4`-Gram Cosine Dist | **`0.0364`** | `0.1992` (`P1–FSSP_Mars`) | `-8.56` | **`#1 / 39`** | `23 / 191` | `0.0407` | `0.0520` | `0.7366` |
| `300` | **Burrows Delta (`2002`)** | **`0.5196`** | `1.2244` (`N–LewisClark`) | `-10.92` | **`#1 / 39`** | **`#1 / 191`** | `0.9128` | `1.0551` | **`0.8026`** |
| `300` | **Cosine Delta (`Evert 2017`)** | **`0.2214`** | `0.8764` (`N–LewisClark`) | **`-12.15`** | **`#1 / 39`** | **`#1 / 191`** | `0.8682` | `1.0499` | **`0.8824`** |
| `300` | Raw `1–4`-Gram Cosine Dist | **`0.0419`** | `0.2109` (`P1–JWelcome`) | `-9.40` | **`#1 / 39`** | `25 / 191` | `0.0440` | `0.0577` | `0.7421` |

### 2.2 Regime 2 — Fair Stamp-Free, Affix-Free, Vowel-Free Consonant `1–2`-Gram Stylometry (ALL `20` Authors Disemvoweled, `~155` C Halves)

| `M` | Metric | `P1 ↔ NOTES` Dist | Nearest Other (`38` pairs) | `z_38` | Rank (`39`) | Rank (`191` Diff) | `HistSame` Med | `Diff` Med | Verification `AUC` |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `50` | **Burrows Delta (`2002`)** | **`0.8486`** | `1.0673` (`P1–Artillery`) | `-3.65` | **`#1 / 39`** | `17 / 191` | `0.9994` | `1.0713` | `0.6718` |
| `50` | **Cosine Delta (`Evert 2017`)** | **`0.4357`** | `0.7321` (`N–FSSP_Mars`) | `-4.50` | **`#1 / 39`** | **`#1 / 191`** | `0.9300` | `1.0411` | **`0.7634`** |
| `50` | Raw Cons `1–2`-Gram Cosine | **`0.0583`** | `0.1148` (`N–GUT_Abbott`) | `-3.27` | **`#1 / 39`** | `27 / 191` | `0.0714` | `0.0901` | `0.6363` |
| `100` | **Burrows Delta (`2002`)** | **`0.7763`** | `1.0128` (`N–FSSP_Malby`) | `-5.27` | **`#1 / 39`** | `7 / 191` | `0.9721` | `1.0332` | `0.7389` |
| `100` | **Cosine Delta (`Evert 2017`)** | **`0.4271`** | `0.8551` (`N–LewisClark`) | **`-6.13`** | **`#1 / 39`** | **`#1 / 191`** | `0.9001` | `1.0399` | **`0.7918`** |
| `100` | Raw Cons `1–2`-Gram Cosine | **`0.0643`** | `0.1267` (`N–GUT_Abbott`) | `-3.42` | **`#1 / 39`** | `17 / 191` | `0.0825` | `0.1001` | `0.6453` |
| `200` | **Burrows Delta (`2002`)** | **`0.8346`** | `0.9116` (`N–FSSP_Malby`) | `-2.91` | **`#1 / 39`** | `78 / 191` | `0.7870` | `0.8537` | `0.7108` |
| `200` | **Cosine Delta (`Evert 2017`)** | **`0.6502`** | `0.9157` (`N–LewisClark`) | `-5.73` | **`#1 / 39`** | **`#1 / 191`** | `0.9702` | `1.0435` | **`0.7687`** |
| `200` | Raw Cons `1–2`-Gram Cosine | **`0.0754`** | `0.1362` (`N–GUT_Abbott`) | `-3.43` | **`#1 / 39`** | `29 / 191` | `0.0895` | `0.1070` | `0.6458` |

### 2.3 Regime 3 — Zero-Leakage `19`-Author Basis & STRICT BIGRAMS ONLY (`n = 2`, Zero Ricky in Vocab/`μ,σ`, Zero Unigrams!)

| Feature Space (`19`-Author Basis ONLY) | Metric | `P1 ↔ NOTES` | Nearest Other (`38` pairs) | `z_38` | Rank (`39`) | Rank vs. `105` FSSP Diff |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **Cons `1–2`-grams (`M = 100`)** | **Cosine Delta (`Evert 2017`)** | **`0.3936`** | `0.7755` (`N–LewisClark`) | **`-4.95`** | **`#1 / 39`** | **`#1 / 106`** |
| **Cons `1–2`-grams (`M = 100`)** | **Burrows Delta (`2002`)** | **`0.7094`** | `0.9508` (`N–FSSP_Malby`) | **`-5.22`** | **`#1 / 39`** | **`#1 / 106`** |
| **Cons `1–2`-grams (`M = 100`)** | Raw Cosine Dist | **`0.0633`** | `0.1249` (`N–GUT_Abbott`) | `-3.37` | **`#1 / 39`** | `9 / 106` |
| **STRICT BIGRAMS ONLY `n = 2` (`M = 80`)** | **Cosine Delta (`Evert 2017`)** | **`0.5128`** | `0.7649` (`N–LewisClark`) | **`-3.56`** | **`#1 / 39`** | **`#1 / 106`** |
| **STRICT BIGRAMS ONLY `n = 2` (`M = 80`)** | **Burrows Delta (`2002`)** | **`0.6893`** | `0.8578` (`N–FSSP_Malby`) | **`-3.70`** | **`#1 / 39`** | **`#1 / 106`** |
| **STRICT BIGRAMS ONLY `n = 2` (`M = 80`)** | Raw Bigram Cosine Dist | **`0.4219`** | `0.4794` (`P1–FSSP_PhSmith`) | `-3.05` | **`#1 / 39`** | `88 / 106` |
| **STRICT BIGRAMS ONLY `n = 2` (`M = 150`)** | **Cosine Delta (`Evert 2017`)** | **`0.5976`** | `0.8368` (`P1–GUT_Pepys`) | **`-4.57`** | **`#1 / 39`** | **`#1 / 106`** |
| **STRICT BIGRAMS ONLY `n = 2` (`M = 150`)** | **Burrows Delta (`2002`)** | **`0.8405`** | `0.9093` (`P1–FSSP_PhSmith`) | `-2.65` | **`#1 / 39`** | `40 / 106` |
| **STRICT BIGRAMS ONLY `n = 2` (`M = 150`)** | Raw Bigram Cosine Dist | **`0.4392`** | `0.5436` (`P1–FSSP_PhSmith`) | `-4.03` | **`#1 / 39`** | `75 / 106` |

---

## 3. Forensic Significance: Cross-Modal Unity of `P1` and `NOTES`

1. **Pixel-Free Confirmation of `H61 / H95`:** Even if someone discarded 100% of the FBI scanned images (`H61/H95`), discarded 100% of Ricky's `CORE_6` stamps (`H145`), discarded 100% of his `{n-, -SE, -E}` affixes (`H153/H156`), stripped 100% of vowels across all `20` authors, and discarded 100% of consonant unigrams, **Evert et al. (`2017`) Cosine Delta on pure internal consonant bigrams (`n = 2`) still links `P1` and `NOTES` as `#1 / 39` (`z = -3.56` to `-4.57`) and `#1 / 106` against all `105` Freedmen's Bureau different-author pairs**!
2. **Exact Mechanistic Bridge to `H168`:** Why do `P1` (`122` stripped consonants) and `NOTES` (`182` stripped consonants) lock together so tightly in bigram space even under a zero-leakage `19`-author basis? Because **`10 / 11` of Ricky's idiosyncratic consonant motor grooves (`MK, KN, TS, MR, NR, GL, LR, PT, PN, SR` — `H168`)** recur stably across BOTH sheets, producing a distinct sub-lexical idiolectal fingerprint (`Δ_C = 0.5128` vs. historical diff-author median `1.04`).

---

## 4. Live-Verified Sources (`2` DOIs + `19` `HTTP 200` Corpora) & Paired Local Links

### 4.1 Stylometric Literature (`2 / 2` DOIs Live-Verified `HTTP 302`)
1. Burrows, J. (2002). *'Delta': A measure of stylistic difference and a guide to likely authorship*. *Literary and Linguistic Computing*, 17(3), 267–287. https://doi.org/10.1093/llc/17.3.267
2. Evert, S., Proisl, T., Jannidis, F., Reger, I., Pielström, S., Schöch, C., & Vitt, T. (2017). *Understanding and explaining Delta measures for authorship attribution*. *Digital Scholarship in the Humanities*, 32(suppl_2), ii4–ii16. https://doi.org/10.1093/llc/fqx023

### 4.2 Live-Fetched Historical Reference Corpora (`19 / 19` Verified `HTTP 200` 2026-12-19)
- **Freedmen and Southern Society Project (`N = 15` Semi-Literate AAVE Writers, `H126`):** https://www.freedmen.umd.edu/Dennis.html · https://www.freedmen.umd.edu/Freeman.html · https://www.freedmen.umd.edu/Holly.html · https://www.freedmen.umd.edu/JWelcome.html · https://www.freedmen.umd.edu/MHoward.html · https://www.freedmen.umd.edu/Malby.html · https://www.freedmen.umd.edu/Mars.html · https://www.freedmen.umd.edu/PhSmith.html · https://www.freedmen.umd.edu/RWright.html · https://www.freedmen.umd.edu/Spicer.html · https://www.freedmen.umd.edu/Washington.html · https://www.freedmen.umd.edu/anon%20TN%20F.html · https://www.freedmen.umd.edu/anon%20black%20soldier.html · https://www.freedmen.umd.edu/boston.htm · https://www.freedmen.umd.edu/rice.htm
- **Project Gutenberg Historical Diarists (`N = 4`, `H130`):** https://www.gutenberg.org/cache/epub/8419/pg8419.txt (Lewis & Clark) · https://www.gutenberg.org/cache/epub/4125/pg4125.txt (Pepys) · https://www.gutenberg.org/cache/epub/33211/pg33211.txt (Artilleryman) · https://www.gutenberg.org/cache/epub/47332/pg47332.txt (Abbott)

### 4.3 Paired Local Links & Workspace Hygiene
- Canonical TSV: [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
- Round 33 `H126` Freedmen's Bureau Calibration: [r33_real_low_literacy_aave_calibration.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r33_real_low_literacy_aave_calibration.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r33_real_low_literacy_aave_calibration.md`)
- Round 34 `H130` Diary & Outsider Typology: [r34_comparative_typology_diaries_vs_outsider.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r34_comparative_typology_diaries_vs_outsider.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r34_comparative_typology_diaries_vs_outsider.md`)
- Round 50 `H168` Sub-Lexical Motor-Groove Inventory: [r50_sublexical_motor_chunks_and_bigrams.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r50_sublexical_motor_chunks_and_bigrams.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r50_sublexical_motor_chunks_and_bigrams.md`)
- **Workspace Hygiene:** All `19` historical corpora were fetched and processed strictly in-memory (`0` temp directories or files created; `0` frozen `r18/r27/r39` files modified).
