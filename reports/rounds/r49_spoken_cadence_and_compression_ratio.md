# Round 49 (`H165`): Empirical Anchor-Compression Law & Bayesian Spoken-Lexicon Length Deconvolution of Opaque `Tier 4 + Tier 5` Stems

- **Author:** `phonetic-decoder` (Swarm Round 49, Task `#597`)
- **Date:** 2026-12-19
- **Canonical Inputs:** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`) & `E50` `5`-tier atlas [r40_187_token_epistemic_classification.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r40_187_token_epistemic_classification.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r40_187_token_epistemic_classification.md`)
- **English Reference Corpora:** `/usr/share/calibre/common-english-words.txt` (`2,994` words: `2,835` `L ≥ 3` content, `147` closed-class function, `1,056` short `L = 3..5` content) & `/usr/share/calibre/dictionaries/en-US/en-US.dic` (`21,766` lowercase `L ≥ 8` technical/Latinate words)
- **Simulation Protocol:** Deterministic `SEED = 20261219`, `50,000` Monte Carlo draws per `(Register × Channel)` cell for distribution estimation + `10,000` Monte Carlo goodness-of-fit draws (`KS`, `W_1`, `TV`, exact log-likelihood & Bayesian posterior).
- **Forensic Compliance:** Strict `ANSI/ASB 070-22` discipline; zero frozen `r18/r27/r39` files modified; `0` temp files created.

---

## 1. Executive Summary (`H165` Verdict: `PROVEN` Short Oral / Truncated-Stub Cadence; Technical / Latinate Prose Crushed by `> 600` Nats)

Building directly on `H162` (which proved that even Ricky McCormick's `91` completely opaque `E50` `Tier 5` stems launch from English word-initial consonant onsets and funnel into English medial/final coronals `{R, N, L, T}` before `-SE/-E`), `H165` calibrates Ricky's exact **anchor compression law** on verified words and deconvolves the latent source-word length of all **`104` `Tier 4 + Tier 5` opaque stems (`13` `T4` + `91` `T5`)**:

1. **Empirical Anchor-Compression Law (`§2`, `n = 9` Verified `Tier 1 + Tier 2` Multi-Letter Lexical Anchors):**
   - **Consonant Preservation `C_st / C_eng` = `28 / 28 = 1.0000`** (`27 / 27 = 1.0000` across the `8` content anchors excluding `AS`): Ricky preserves virtually `100%` of target consonants on verified anchors (`GDDMN/GODDAMN`, `ONDR/UNDER`, `ALPNT/ALUPENT`, `HM/HOME`, `CR/CARE`, `MR/MORE`; phonetic `SH` in `PSESHL/SPECIAL` offsets plural `-S` absorbed into `-SE` in `SPRK/SPARKS`).
   - **Vowel Retention `V_st / V_eng` = `4 / 18 = 22.2%`** (`3 / 17 = 17.6%` on `8` content anchors — exclusively initial/salient vowels `ALPNT`, `ONDR`, `PSESHL`).
   - **Stripped-Stem Compression `L_st / L_eng` = `32 / 46 = 0.6957`** (`30 / 44 = 0.6818` on `8` content anchors; `17 / 32 = 0.5312` on `5` longer secondary `H91-B/T4` cues).
   - **Surface Length Conservation Discovery (`L_raw / L_eng` = `90.9%` primary, `90.6%` secondary!):** Although vowel deletion shrinks stems to `53–68%` of English word length, attaching Ricky's `-SE/-E/n-` affix shell restores surface token length right back to **`~91%` of standard English word length** (`40/44 = 0.9091` primary; `29/32 = 0.9062` secondary) — explaining why the notes visually mimic normal-length English words on the page!
2. **Stripped-Stem Length Profile of All `104` `Tier 4 + Tier 5` Stems (`§3`) — Short Bulk (`76.0%` `L ≤ 3`) + Heavy OOV Right Tail (`8.7%` `L = 6..10`):**
   - **`T4 + T5` (`N = 104`):** `mean L_st = 3.048 ± 1.571` (`med = 3`), `mean C_st = 2.558 ± 1.223` (`med = 2`); `L = 2` (`36`) and `L = 3` (`35`) alone comprise **`71 / 104 (68.3%)`**, and `L ≤ 3` comprises **`79 / 104 (76.0%)`**, while `9 / 104 (8.7%)` stretch to `L = 6..10` (`SD = 1.57`, nearly `2×` wider than a narrow short-word band).
   - **`T5` Only (`N = 91`):** Virtually identical (`mean L_st = 3.077 ± 1.652`, `mean C_st = 2.604 ± 1.266`, `73.6%` `L ≤ 3`).
3. **Bayesian / Monte Carlo Spoken-Lexicon Length Deconvolution (`§4`, `10,000` Trials × `5` Registers × `3` Channels):**
   - **Long Technical / Latinate Prose (`R5: en-US L ≥ 8`, mean `9.95 ch`) — DECISIVELY FALSIFIED (`Post = 0.00%` everywhere):** Under the calibrated anchor channel (`anchor_cal`), `R5` predicts `mean = 6.79` vs. observed `3.05` (`KS = 0.828, W_1 = 3.743, p = 0.0001`, **`LL = -805.31`** vs. best `-182.15` → **`ΔLL = -623.2` nats, `BF < 10⁻²⁷⁰`**; under `disemv` `ΔLL = -703.4` nats; even with geometric truncation `anchor_trunc` `ΔLL = -396.7` nats). Completely eliminates technical, legal, military, aviation, or pharmaceutical-prose plaintext models!
   - **Pure Unweighted Dictionary Content Words (`R1: 3K L ≥ 3`, mean `6.55 ch`) — REJECTED (`Post = 0.00%` everywhere):** Predicts `mean = 4.46` (`anchor_cal`) / `4.03` (`disemv`) vs. `3.05 / 2.56` (`KS = 0.444–0.449, p = 0.0001`, `LL = -226.22 / -233.45`).
   - **Short Everyday Spoken Register (`R2` Function + `R3` `50/50` Spoken Mix) Dominates `100.0%` of Posterior Mass:** `R3` (`50/50` Spoken Mix) wins **`100.00%` posterior** under both `disemv` (`LL = -173.02`, `T5 = -152.76`) and `anchor_trunc` (`LL = -195.05`), while `R2` (`87.62%`, `KS = 0.082 p = 0.1387`) + `R3` (`12.38%`, `#1` on `T5` alone at `-164.93`) hold `100.0%` under `anchor_cal` (`disemv` `R2` matches bulk CDF cleanly at `KS = 0.045, p = 0.5860, W_1 = 0.164, p = 0.2585`).
   - **Free-Parameter MLE Mixture & Latent Word-Length Deconvolution (`§5`):** Both `anchor_cal` (`LL = -176.91, KS = 0.058, W_1 = 0.212`) and `disemv` (`LL = -163.01, KS = 0.082, W_1 = 0.207`) converge independently to **`85%` ultra-short (`4.0 ch`) + `15%` content (`6.55 ch`)**, yielding an implied latent English length of **`4.16–4.47 ch`** (`T4+T5 all`) / **`4.49–4.81 ch`** (`T5 multi L ≥ 2`) — matching everyday conversational speech (`~4.3–4.5 ch`) **PLUS** showing an excess of `L = 2..3` stubs (`85%` vs. `~45–50%` natural spoken function-word share) consistent with `H162` right-edge truncation and `H155` copy-mutate *Schriftgrafik* stubs!

---

## 2. Part 1: Exact Empirical Anchor-Compression & Consonant-Preservation Ratios

| Anchor Cohort & Token (`UID`, `Line`) | Stripped `st` | Verified Target `eng` | `L_st / L_eng` | `C_st / C_eng` | `V_st / V_eng` | Surface `L_raw / L_eng` | Tier |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `U046 L06` `AS` | `AS` | `AS` | `2/2` (`1.000`) | `1/1` (`1.000`) | `1/1` | `1.000` | `Tier 1` |
| `U054 L07` `GDDmnSE` | `GDDMN` | `GODDAMN` | `5/7` (`0.714`) | `5/5` (`1.000`) | `0/2` | `1.000` | `Tier 1` |
| `U101 L16` `ONDRSE` | `ONDR` | `UNDER` | `4/5` (`0.800`) | `3/3` (`1.000`) | `1/2` | `1.200` | `Tier 1` |
| `U146 L24` `PSESHLE` | `PSESHL` | `SPECIAL` | `6/7` (`0.857`) | `5/4` (`1.250`) | `1/3` | `1.000` | `Tier 1` |
| `U091 L14` `ALPNTE` | `ALPNT` | `ALUPENT` | `5/7` (`0.714`) | `4/4` (`1.000`) | `1/3` | `0.857` | `Tier 2 (H91-A)` |
| `U136 L23` `SPRKSE` | `SPRK` | `SPARKS` | `4/6` (`0.667`) | `4/5` (`0.800`) | `0/1` | `1.000` | `Tier 2 (H91-A)` |
| `U178 L30` `Hm` | `HM` | `HOME` | `2/4` (`0.500`) | `2/2` (`1.000`) | `0/2` | `0.500` | `Tier 2 (H91-B)` |
| `U179 L30` `CRE` | `CR` | `CARE` | `2/4` (`0.500`) | `2/2` (`1.000`) | `0/2` | `0.750` | `Tier 2 (H91-B)` |
| `U181 L30` `mRE` | `MR` | `MORE` | `2/4` (`0.500`) | `2/2` (`1.000`) | `0/2` | `0.750` | `Tier 2 (H91-B)` |
| **POOLED PRIMARY (`n = 9`, All `T1+T2`)** | — | — | **`32/46` (`0.6957`)** | **`28/28` (`1.0000`)** | **`4/18` (`0.2222`)** | **`42/46` (`0.9130`)** | — |
| **POOLED CONTENT (`n = 8`, excl. `AS`)** | — | — | **`30/44` (`0.6818`)** | **`27/27` (`1.0000`)** | **`3/17` (`0.1765`)** | **`40/44` (`0.9091`)** | *Calibrated Channel* |
| *Secondary (`n = 5`: `BRnSE, HTLSE, DKRSE, nSREONSE, nGSPSE`)* | — | — | `17/32` (`0.5312`) | `15/21` (`0.7143`) | `2/11` (`0.1818`) | **`29/32` (`0.9062`)** | *`H91-B` / `E50 T4`* |

---

## 3. Part 2: Exact Stripped-Stem Length Profile of Ricky's `104` `Tier 4 + Tier 5` Stems

| Opaque Subset (`E50`) | `N` | Mean ± SD | Med | Exact Length Histogram `{Length: Count}` | Share `L ≤ 3` | Tail `L ≥ 6` |
| :--- | ---: | :---: | :-: | :--- | :---: | :---: |
| **`T4 + T5` All (`L_st`)** | `104` | `3.048 ± 1.571` | `3` | `{1:8, 2:36, 3:35, 4:11, 5:5, 6:4, 7:3, 8:1, 10:1}` | **`76.0%`** (`79/104`) | **`8.7%`** (`9/104`) |
| **`T4 + T5` All (`C_st`)** | `104` | `2.558 ± 1.223` | `2` | `{0:1, 1:15, 2:42, 3:30, 4:8, 5:3, 6:5}` | **`84.6%`** (`88/104`) | `4.8%` (`5/104`) |
| **`T5` Only (`L_st`)** | `91` | `3.077 ± 1.652` | `3` | `{1:8, 2:32, 3:27, 4:11, 5:4, 6:4, 7:3, 8:1, 10:1}` | **`73.6%`** (`67/91`) | **`9.9%`** (`9/91`) |
| **`T5` Only (`C_st`)** | `91` | `2.604 ± 1.266` | `2` | `{0:1, 1:12, 2:38, 3:24, 4:8, 5:3, 6:5}` | **`82.4%`** (`75/91`) | `5.5%` (`5/91`) |
| **`T4 + T5` Multi (`L_st ≥ 2`)** | `96` | `3.219 ± 1.515` | `3` | `{2:36, 3:35, 4:11, 5:5, 6:4, 7:3, 8:1, 10:1}` | `74.0%` (`71/96`) | `9.4%` (`9/96`) |
| **`T5` Only Multi (`L_st ≥ 2`)** | `83` | `3.277 ± 1.593` | `3` | `{2:32, 3:27, 4:11, 5:4, 6:4, 7:3, 8:1, 10:1}` | `71.1%` (`59/83`) | `10.8%` (`9/83`) |

---

## 4. Part 3: Bayesian / Monte Carlo Spoken-Lexicon Length Deconvolution (`10,000` Trials × `5` Registers × `3` Channels)

| Compression Channel & Register | Model Mean ± SD (`Obs`) | `KS` (`10k p`) | `W_1` (`10k p`) | `TV` | `LL` (`T4+T5`) | `LL` (`T5`) | Equal-Prior Posterior |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`anchor_cal` (`C=1.00, V=0.1765`, `obs=3.05`)** | | | | | | | |
| `R1`: Spoken Content (`3K L ≥ 3`, `6.55 ch`) | `4.46 ± 1.71` | `0.444` (`0.0001`) | `1.423` (`0.0001`) | `0.449` | `-226.22` | `-202.81` | `0.00%` |
| **`R2`: Spoken Function Words (`3K`, `4.00 ch`)** | `2.74 ± 1.25` | **`0.082` (`0.1387`)** | `0.306` (`0.0178`) | **`0.135`** | **`-182.15`** | `-165.24` | **`87.62%`** |
| **`R3`: Spoken `50/50` Mix (`5.27 ch`)** | `3.60 ± 1.72` | `0.216` (`0.0001`) | `0.578` (`0.0009`) | `0.228` | `-184.11` | **`-164.93`** | **`12.38%`** |
| `R4`: Short Oral Core (`3K L = 3..5`, `4.30 ch`) | `2.98 ± 0.82` | `0.140` (`0.0034`) | `0.492` (`0.0001`) | `0.246` | `-244.64` | `-229.58` | `0.00%` |
| `R5`: Long Technical / Latinate (`en-US ≥ 8`, `9.95 ch`) | `6.79 ± 1.57` | `0.828` (`0.0001`) | `3.743` (`0.0001`) | `0.828` | **`-805.31`** | `-702.97` | **`0.00%`** |
| **`disemv` (Pure Consonants, `obs=2.56`)** | | | | | | | |
| `R1`: Spoken Content (`3K L ≥ 3`) | `4.03 ± 1.48` | `0.449` (`0.0001`) | `1.468` (`0.0001`) | `0.449` | `-233.45` | `-203.26` | `0.00%` |
| `R2`: Spoken Function Words (`3K`) | `2.45 ± 1.12` | **`0.045` (`0.5860`)** | **`0.164` (`0.2585`)** | **`0.115`** | `-195.24` | `-179.05` | `0.00%` |
| **`R3`: Spoken `50/50` Mix** | `3.24 ± 1.53` | `0.218` (`0.0001`) | `0.681` (`0.0001`) | `0.218` | **`-173.02`** | **`-152.76`** | **`100.00%`** |
| `R4`: Short Oral Core (`3K L = 3..5`) | `2.70 ± 0.71` | `0.170` (`0.0004`) | `0.468` (`0.0001`) | `0.247` | `-238.86` | `-219.73` | `0.00%` |
| `R5`: Long Technical / Latinate (`en-US ≥ 8`) | `6.11 ± 1.34` | `0.844` (`0.0001`) | `3.557` (`0.0001`) | `0.844` | **`-876.39`** | `-760.04` | **`0.00%`** |
| **`anchor_trunc` (`anchor_cal` + `H162` Right Trunc., `obs=3.05`)** | | | | | | | |
| `R1`: Spoken Content (`3K L ≥ 3`) | `3.32 ± 0.87` | `0.319` (`0.0001`) | `0.649` (`0.0001`) | `0.383` | `-223.63` | `-207.31` | `0.00%` |
| `R2`: Spoken Function Words (`3K`) | `2.51 ± 0.93` | `0.137` (`0.0049`) | `0.539` (`0.0001`) | `0.189` | `-208.11` | `-192.51` | `0.00%` |
| **`R3`: Spoken `50/50` Mix** | `2.91 ± 0.98` | `0.144` (`0.0016`) | `0.426` (`0.0001`) | `0.233` | **`-195.05`** | **`-180.02`** | **`100.00%`** |
| `R4`: Short Oral Core (`3K L = 3..5`) | `2.82 ± 0.66` | `0.141` (`0.0017`) | `0.630` (`0.0001`) | `0.270` | `-252.03` | `-237.51` | `0.00%` |
| `R5`: Long Technical / Latinate (`en-US ≥ 8`) | `3.75 ± 1.02` | `0.423` (`0.0001`) | `0.844` (`0.0001`) | `0.451` | **`-591.73`** | `-538.75` | **`0.00%`** |

---

## 5. Part 4: Free-Parameter MLE Spoken Mixture & Latent Word-Length Deconvolution

1. **Free-Parameter MLE Mixture (`π_short · R2 + (1 − π_short) · R1`):** Both compression channels converge independently to **`π_short = 0.85` / `content = 0.15`**:
   - **`anchor_cal`:** **`LL = -176.91`**, **`KS = 0.058`**, **`W_1 = 0.212`** (`+5.2` nats over pure `R2`, `+49.3` nats over pure `R1`, **`+628.4` nats over `R5`**).
   - **`disemv`:** **`LL = -163.01`**, **`KS = 0.082`**, **`W_1 = 0.207`** (`+10.0` nats over `50/50` `R3`, `+70.4` nats over pure `R1`, **`+713.4` nats over `R5`**).
2. **Direct Inversion of Ricky's Calibrated Compression Law (`L_st / L_eng = 0.6818`, `C_st / C_eng = 1.0000`, `common_3k` consonant fraction `0.625`):**
   - `T4 + T5` All (`N = 104`): `L_st = 3.05` → **implied `L_eng = 4.47 ch`**; `C_st = 2.56` → **implied `L_eng = 4.16 ch`**.
   - `T4 + T5` Multi `L ≥ 2` (`N = 96`): `L_st = 3.22` → **implied `L_eng = 4.72 ch`**; `C_st = 2.69` → **implied `L_eng = 4.37 ch`**.
   - `T5` Only All (`N = 91`): `L_st = 3.08` → **implied `L_eng = 4.51 ch`**; `C_st = 2.60` → **implied `L_eng = 4.24 ch`**.
   - `T5` Only Multi `L ≥ 2` (`N = 83`): `L_st = 3.28` → **implied `L_eng = 4.81 ch`**; `C_st = 2.76` → **implied `L_eng = 4.49 ch`**.
3. **Diagnostic Synthesis for `M_E`:** The deconvolved latent word length (`4.2–4.8 ch`) rules out technical/formal/jargon plaintext by **`> 600` nats (`BF < 10⁻²⁷⁰`)** and sits squarely in everyday oral English (`4.0–5.3 ch`). Crucially, the **`85%` ultra-short weight** (far above natural English's `~45–50%` function-word share) paired with the **`8.7%` `L = 6..10` OOV right tail (`SD = 1.57`, `1.9×` wider than `R4`)** exposes the exact dual structure of `M_E`: **`76.0%` short `1–3`-letter truncated oral stubs & copy-mutate *Schriftgrafik* stems (`H155`, `H162`)**, wrapped in a `-SE/-E` shell that restores surface length to **`~91%` of ordinary English words**, plus a sporadic tail of `6–10`-letter run-on / OOV neologisms (`nTOSNENTXSE, mUNSAISTEN, nTSRCROnE`).

---

## 6. Paired Local Links & Workspace Hygiene

- Canonical TSV: [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
- Round 40/42 `H150/E50` `187`-Token Atlas: [r40_187_token_epistemic_classification.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r40_187_token_epistemic_classification.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r40_187_token_epistemic_classification.md`)
- Round 43 `H155` Copy-and-Mutate Engine: [r43_parallel_triads_and_motif_anatomy.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_parallel_triads_and_motif_anatomy.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_parallel_triads_and_motif_anatomy.md`)
- Round 48 `H162` Initial-Salience & Truncation Funnel: [r48_initial_salience_and_truncation_profile.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r48_initial_salience_and_truncation_profile.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r48_initial_salience_and_truncation_profile.md`)
- **Workspace Hygiene:** All `H165` Monte Carlo deconvolution scripts ran strictly in-memory (`0` temp directories or files created; `0` frozen `r18/r27/r39` files modified).
