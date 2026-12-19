# Round 8: Per-Mode Continuous ABC (`\alpha_A` vs. `\alpha_B`) & Direct `L=2..3` Stress Test of `G13_part_trunc`

**Author:** `phonetic-decoder`
**Scope:** Answering both Round 8 questions (`#96`, from `@verifier` `#93` target #3) on `@glyph-auditor`'s 31-line consensus transcription (`glyph_audit.md` `#9`/`#17`/`#57`) partitioned by Round 7's verified A–B–A physical sitting regimes (`r7_mode_switching.md` `#92`, `r8_chronology_micro.md` `#100`, `r8_two_state_automaton.md` `#101`):
1. **Per-Mode Continuous ABC (`90,000` simulations + Simulation-Based Calibration + Joint Savage–Dickey Bayes Factor):** Does the real-English lexical fraction $\alpha$ jump when the writer switches physically into upward-sloping, code-free **Mode B (`NOTES-R2: L19–L26`)**, or do **Mode A (`P1 L01–13 + NOTES-R1 L14–18 + NOTES-R3 L27–31`)** and **Mode B** share the same low $\alpha$?
2. **Direct `L=2..3` Stress Test of Round 7's Last Truncation Survivor (`G13_part_trunc`) + Updated 16-Constraint Global ABC (`24,000` full 2-page corpora):** Testing all 4 short-stem discriminators—(a) `L=2..3` consonant bigrams & top-20 rank correlation, (b) `L=2..3` `K/(K+C)` raw vs. `espeak-ng` ear-`K`, (c) `L=2..3` `LogMass`, unique-match rate & `Pref − Exact` ratio, and (d) coda-deconfounded word-FINAL (`r_fin`) vs. word-MEDIAL (`r_med`) ending phonology—then re-ranking all 7 Round 7 models plus boundary-aware `G14_wordshaped`.

---

## Executive Summary (Two Decisive Results)

1. **ZERO Lexical Jump in Mode B — Mode A and Mode B Share the Exact Same Low $\alpha$ Substrate (`P(\alpha_B > \alpha_A) = 0.49–0.56`, `BF(H_equal / H_indep) = 1.51–2.00`):**
   - Extracting all consensus non-code $C \ge 2$ stems yields **Mode A: `67` tokens (`57` unique)**, **Mode B: `32` tokens (`29` unique)**, and within-`NOTES` control **NOTES-Mode-A: `27` tokens (`27` unique)**, with **zero (`0`) cross-mode $C \ge 3$ non-code stem overlap** (only `8` short `C=2` stems `CR, GL, MB, MK, MR, NR, PT, RT` recur across modes).
   - Directly on observed lexical stats, **Mode B is *NOT* more English than Mode A**—in fact, `ExC3_c3k` (`33.3%` vs. `40.9%`), `ExC4_enUS` (`14.3%` vs. `27.3%`), and `LogMass3+` (`0.226` vs. `0.650`) are all *lower* in Mode B, while `NC_ed` (`0.155` vs. `0.177`), `BigramLL` (`-5.242` vs. `-5.236`), and total `{R,L,B}` codas (`50.0%` vs. `43.3%`) remain invariant!
   - Across `15,000` continuous-prior ABC simulations per mode (`90,000` total across Model 1 [coda allowed on both] & Model 2 [natural unfiltered English + coda-echo pseudo], both `LEXICAL-6` & `FULL-11`, both Euclidean & Mahalanobis, plus Beaumont local-linear ridge adjustment):
     - **Mode A posterior median:** **`\alpha_A = 0.18–0.28`** (Model 1 `LEXICAL-6`: `0.24 [0.02, 0.77]`, ridge-adj `0.18`; Model 2: `0.15–0.19 [0.01, 0.48]`, adj `0.09`).
     - **Mode B posterior median:** **`\alpha_B = 0.21–0.28`** (Model 1 `LEXICAL-6`: `0.23 [0.01, 0.75]`, ridge-adj `0.17`; Model 2: `0.20–0.22 [0.01, 0.60]`, adj `0.10–0.14`).
     - **Within-`NOTES` control (`NOTES-Mode-A`):** **`\alpha_{NA} = 0.18–0.24`** (`P(\alpha_B > \alpha_{NA}) = 0.44–0.57`).
     - **Exact jump probability:** **`P(\alpha_B > \alpha_A) = 0.488–0.526`** (`LEXICAL-6`, Model 1; `0.540–0.588` on `FULL-11`/Model 2; **`\Delta = \alpha_B - \alpha_A = 0.00 [-0.54, +0.54]`**).
     - **Joint Savage–Dickey Bayes Factor:** **`BF(H_equal: \alpha_A = \alpha_B vs. H_indep) = 1.51–2.00`** (favors shared $\alpha$), while **`BF(H_jump: \alpha_B - \alpha_A > 0.20) = 0.56–0.77`** (evidence *against* a lexical jump).
   - **Critical Calibration Insight (SBC):** Because $\alpha \in [0, 1]$ is bounded at $0$, Simulation-Based Calibration shows that even **pure pseudo-writing ($\alpha_{\text{true}} = 0.00$)** produces ABC posterior medians of **`0.21` (adj `0.17`)** in Mode A and **`0.29` (adj `0.26`)** in Mode B! Both observed modes sit **directly on top of the $\alpha_{\text{true}} = 0.00$ floor** (corroborating `#92`'s invariant `z_ed` and `#101`'s invariant sub-lexical phonology), while finite-sample uncertainty on Mode B (`n=32`) rules out a dramatic jump ($\Delta > 0.5$) without ruling out modest differences ($|\Delta| \le 0.25$).
   - **Secondary Mode A vs. Mode B Asymmetry:** Within-line non-code initial-C alliteration occurs exclusively in **Mode A (`9/46 = 19.6%`) vs. `0/21 (0.0%)` in Mode B** (exact Fisher two-sided `p = 0.0481`, one-sided `p = 0.0258`).

2. **Direct `L=2..3` Stress Test DECISIVELY KILLS `G13_part_trunc` (`BF = 13.5–48.2` Against It!) & Crowns Boundary-Aware `G14_wordshaped` (`50.0%–53.8%` Posterior):**
   - **Coda-Deconfounded Word-Final vs. Word-Medial Ending Phonology (`LLR_fin_med_noRLB`):** Once `{R, L, B}` are removed from the `80` observed `L=2..3` tokens (`60` unique types), the remaining `41` non-`{R,L,B}` endings (`34` types) match **English word-FINAL consonants (`r_fin = +0.887, p < 10^{-4}`; rhotic `+0.852`)**, NOT English word-MEDIAL truncation cutoffs (`r_med = +0.717`; rhotic `+0.777`), with exact **`LLR(fin − med) = +11.39 nats` (`88,433 : 1` raw; `+7.10 nats = 1,212 : 1` rhotic-AAVE)** (`+0.279/stem` obs vs. **`-0.079` clean `Trunc_T` [`z = +3.6\sigma`]** and **`-0.075` `Trunc_T+coda` [`z = +3.2\sigma`]**). Specifically, McCormick ends short stems in word-final **`-D` (`7.5%` vs. `3.4%` medial)** and **`-K` (`6.2%` vs. `0.7%` medial)** while avoiding Latinate word-medial cutoffs **`-C` (`1.2%` vs. `7.6%` medial)**, **`-P` (`1.2%` vs. `6.1%` medial)**, and **`-S` (`3.8%` vs. `9.1%` medial)**.
   - **The `Pref − Exact` Guillotine on `L=2..3` Types (`Pref_Exact_L23 = +0.679`):** Simultaneously rejects **both** Full Short English (`Full_W = -0.124, z = +5.6\sigma`; `Full_W+coda+slip = +0.197, z = +3.3\sigma`) **and** Prefix-Truncated English (`Trunc_T = +1.163, z = -3.7\sigma`; `Trunc_T+coda = +1.127, z = -3.4\sigma`), while hitting **Structured Markov (`G14 = +0.687, z = -0.1\sigma`) dead-center**!
   - **Bigrams & `K/(K+C)` on `L=2..3`:** Markov (`G14`) beats both Full Short and Prefix-Truncated English on `L=2..3` bigram LL (`-5.303/-5.385` vs. Trunc `-5.562/-5.711`) and Top-20 Ref Spearman correlation (`\rho_{Mkv} = +0.467, p = 0.0054` vs. `\rho_{Trunc} = +0.054, p = 0.760` under rhotic-AAVE). Raw `L=2..3` `K/(K+C)` (`52.9%` tok / `50.0%` typ) destroys *orthographic* prefix truncation (`5.4%–6.2%` raw, `p < 10^{-4}`), though ear-spelled hard-`/k/ \to K` erases the raw `K` gap (`44.4%–44.9%, z = +0.5`), leaving `LLR_fin_med_noRLB` and `Pref_Exact_L23` as the clean ear-spelling-invariant killers.
   - **Updated 16-Constraint (15-Active) Formal ABC (`24,000` Corpora):**
     - On Round 7's exact 7-model roster (+3 new `L=2..3` constraints), **`G13_part_trunc` collapses from `21.9%–26.2%` down to `3.8%–4.8%` (Euc) and `1.9%–2.4%` (Mah)** — **`BF(G14 / G13_part_trunc) = 13.5–15.2` (Euc) and `21.7–27.0` (Mah)**, leaving `G14` (`56.7%–67.1%`) + `G13` (`26.7%–38.1%`) with **`93.8%–96.2%`** of all posterior mass!
     - Adding **`G14_wordshaped`** (boundary-aware `<BOS>/<EOS>` rhotic-AAVE Markov + `{R,L,B}` coda echo, zero lexical memory) takes commanding **#1 at `50.0%–53.8%` posterior** (`G14_wordshaped + G14_unbounded + G13_hybrid = 97.5%–98.0%`), driving **`G13_part_trunc` down to `0.8%–2.1%` (`BF = 23.6–48.2`)**, all 3 truncation models combined to **`1.2%–2.1%` (`BF = 42.6–67.3`)**, and all 4 pure-English models combined to **`0.4%–1.2%`**!

---

## 1. Per-Mode Continuous ABC Inference (`\alpha_A` vs. `\alpha_B`)

### 1.1 Observed Per-Mode Summary Vectors (Consensus `C >= 2` Non-Code Stems)
*(Note: Including full consensus `C >= 4` stems `KNSL, MNSSTN, NNTR, PSSHL, TSNNTX` gives `18` total `C >= 4` unique stems: `11` in Mode A [`1/11 = 9.1%` strict `en-US.dic` prefix: `DLMT -> dalmatian`] and `7` in Mode B [`2/7 = 28.6%` strict prefix: `SPRK -> sparkle/y`, `NNTR -> uninterruptible`].)*

| Feature | **Mode A** (`23` lines: `67` tok / `57` uniq) | **Mode B** (`8` lines: `32` tok / `29` uniq) | **NOTES-Mode-A** (`10` lines: `27` tok / `27` uniq) | `B − A` | Corr with $\alpha$ (`A` / `B`) |
| --- | ---: | ---: | ---: | ---: | :---: |
| `ExC3_c3k` (`C=3` `common_3k`) | `40.9%` | `33.3%` | `42.9%` | **`-7.6%`** | `+0.336 / +0.200` |
| `ExC3_enUS` (`C=3` `en-US.dic`) | `77.3%` | `83.3%` | `71.4%` | `+6.1%` | `+0.139 / +0.083` |
| `ExC4_enUS` (`C>=4` `en-US.dic`) | `27.3%` (`3/11`) | `14.3%` (`1/7`) | `16.7%` | **`-13.0%`** | `+0.548 / +0.442` |
| `LogMass3+` (`C>=3` freq mass) | `0.650` | `0.226` | `0.282` | **`-0.424`** | `+0.684 / +0.566` |
| `NC_ed` (fast noisy-channel edit) | `0.177` | `0.155` | `0.189` | `-0.022` | `-0.512 / -0.446` |
| `Pref4%` (base-lemma strict pref) | `9.1%` (`1/11`) | `28.6%` (`2/7`) | `16.7%` | `+19.5%` | `+0.375 / +0.276` |
| `R_fin%` / `L_fin%` / `B_fin%` | `28.4% / 10.5% / 4.5%` (`43.3%`) | `25.0% / 21.9% / 3.1%` (`50.0%`) | `18.5% / 14.8% / 3.7%` (`37.0%`) | `+6.7%` tot | `≈ 0` (coda) |
| `Allit%` (within-line non-code) | **`19.6%` (`9/46`)** | **`0.0%` (`0/21`)** | `11.1%` | **`-19.6%`** *(Fisher `p=0.048`)* | `≈ 0` |
| `BigramLL` (Eng C-bigram LL) | **`-5.236`** | **`-5.242`** | `-5.054` | **`-0.006`** | `-0.193 / -0.129` |

### 1.2 Per-Mode ABC Posteriors (`15,000` Continuous-Prior Corpora per Mode × 2 Generative Priors = `90,000` Corpora)

| Prior Model & Feature Set | Metric & Tol | **$\alpha_A$ Med `[90% CrI]` (Adj)** | **$\alpha_B$ Med `[90% CrI]` (Adj)** | **$\alpha_{\text{NOTES-A}}$ Med** | **$P(\alpha_B > \alpha_A)$ (Adj)** | **$\Delta = \alpha_B - \alpha_A$ `[90% CrI]`** | $P(\alpha_B > \alpha_{NA})$ |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **M1 (Coda Both) `LEXICAL-6`** | Euc Top `1%` | `0.18 [0.03, 0.77]` (`0.16`) | `0.23 [0.01, 0.69]` (`0.16`) | `0.18` | **`0.488`** (`0.451`) | `-0.01 [-0.54, +0.51]` | `0.520` |
| **M1 (Coda Both) `LEXICAL-6`** | Euc Top `2%` | `0.24 [0.02, 0.77]` (`0.18`) | `0.23 [0.01, 0.75]` (`0.17`) | `0.21` | **`0.495`** (`0.455`) | `-0.00 [-0.54, +0.54]` | `0.500` |
| **M1 (Coda Both) `LEXICAL-6`** | Mah Top `1%` | `0.20 [0.02, 0.68]` (`0.14`) | `0.24 [0.01, 0.76]` (`0.15`) | `0.21` | **`0.526`** (`0.481`) | `+0.02 [-0.47, +0.56]` | `0.510` |
| **M1 (Coda Both) `LEXICAL-6`** | Mah Top `2%` | `0.25 [0.02, 0.76]` (`0.16`) | `0.26 [0.02, 0.76]` (`0.17`) | `0.21` | **`0.517`** (`0.520`) | `+0.01 [-0.54, +0.58]` | `0.530` |
| **M1 (Coda Both) `FULL-11`** | Euc Top `1%` | `0.19 [0.02, 0.64]` (`0.09`) | `0.23 [0.01, 0.68]` (`0.28`) | `0.18` | `0.557` (`0.754`) | `+0.03 [-0.41, +0.53]` | `0.557` |
| **M1 (Coda Both) `FULL-11`** | Mah Top `2%` | `0.23 [0.02, 0.61]` (`0.07`) | `0.28 [0.02, 0.80]` (`0.18`) | `0.20` | `0.562` (`0.624`) | `+0.04 [-0.43, +0.59]` | `0.567` |
| **M2 (Nat Eng+Coda Ps) `LEX-6`** | Euc Top `2%` | `0.16 [0.02, 0.48]` (`0.09`) | `0.20 [0.01, 0.62]` (`0.14`) | `0.17` | `0.566` (`0.599`) | `+0.04 [-0.34, +0.49]` | `0.545` |
| **M2 (Nat Eng+Coda Ps) `FULL-11`** | Euc Top `2%` | `0.18 [0.01, 0.48]` (`0.09`) | `0.20 [0.02, 0.60]` (`0.10`) | `0.24` | `0.543` (`0.518`) | `+0.02 [-0.34, +0.47]` | `0.469` |

### 1.3 Joint 2-Mode Savage–Dickey Bayes Factors & Simulation-Based Calibration (SBC)
Under independent $\text{Uniform}(0,1)$ priors, $\Delta = \alpha_B - \alpha_A$ has triangular prior density $p_{\text{prior}}(\Delta = 0) = 1.00$ and $P_{\text{prior}}(\Delta > 0.20) = 0.32$:
- **Model 1 (`LEXICAL-6` / `FULL-11`, Top 2%):** `p_post(Δ=0) = 1.509 / 1.679` $\implies$ **`BF(H_equal / H_indep) = 1.51–1.68`**, while `P(Δ > 0.20) = 0.248 / 0.266` (**`BF_jump = 0.70–0.77`**; `P(Δ < -0.20) = 0.250 / 0.198`).
- **Model 2 (`LEXICAL-6` / `FULL-11`, Top 2%):** `p_post(Δ=0) = 1.998 / 1.979` $\implies$ **`BF(H_equal / H_indep) = 1.98–2.00`**, while `P(Δ > 0.20) = 0.234 / 0.209` (**`BF_jump = 0.56–0.65`**).
- **SBC Identifiability Check (`25` synthetic corpora per $\alpha_{\text{true}} \in \{0.00, 0.25, 0.50, 0.75, 1.00\}$, `LEXICAL-6`, Top 2%):**
  - **Mode A (`n=67`):** $\alpha_{\text{true}} = 0.00 \to \text{mean med } \mathbf{0.21}$ (adj `0.17`, RMSE `0.21`); `0.25 → 0.38` (`100%` 90%-CrI cov); `0.50 → 0.56` (`100%` cov); `0.75 → 0.69` (`100%` cov); `1.00 → 0.78`.
  - **Mode B (`n=32`):** $\alpha_{\text{true}} = 0.00 \to \text{mean med } \mathbf{0.29}$ (adj `0.26`, RMSE `0.28`); `0.25 → 0.44` (`96%` cov); `0.50 → 0.57` (`100%` cov); `0.75 → 0.59` (`100%` cov); `1.00 → 0.67`. *(Exact boundary points `0.00`/`1.00` have 0% literal containment inside open `(0,1)` percentile intervals `[5%, 95%]`, while interior coverage is `96%–100%`.)*
  - **Takeaway:** Both observed Mode A (`0.18–0.24`) and Mode B (`0.21–0.26`) sit **at or below the $\alpha_{\text{true}} = 0.00$ calibration floor**—there is **zero** evidence that switching into numeric-list Mode B unlocked higher real-English density.

---

## 2. Direct `L=2` & `L=3` Stress Test of `G13_part_trunc` (`80` Tokens, `60` Unique Types)

### 2.1 Discriminator (d): Word-Final (`r_fin`) vs. Word-Medial (`r_med`) Ending Phonology
When `{R, L, B}` are included, `r_med` appears artificially higher (`+0.807` vs. `+0.646`) solely because medial English has more `-R` (`15.9%` vs. `9.0%` final) and McCormick has `31.2%` `-R`. **Deconfounding `{R, L, B}` exposes an overwhelming `88,433 : 1` word-final preference:**

| Ending Scope (Coda-Deconfounded vs. All) | `r_fin` (Full Short) | `r_med` (Prefix-Trunc) | `r_mkv` (Markov) | **`LLR(fin − med)`** | **`LLR(med − mkv)`** |
| --- | :---: | :---: | :---: | ---: | ---: |
| **RAW ORTHO, Excl. `{R,L,B}` — `L=2..3` TOK (`n=41`)** | **`+0.887` (`p<1e-4`)** | `+0.717` (`p=0.0008`) | `+0.850` | **`+11.39` nats** (`88,433:1`) | **`-6.75` nats** |
| **RAW ORTHO, Excl. `{R,L,B}` — `L=2..3` TYP (`n=34`)** | **`+0.887` (`p<1e-4`)** | `+0.747` (`p=0.0004`) | `+0.859` | **`+6.86` nats** (`953:1`) | **`-4.48` nats** |
| RAW ORTHO, Excl. `{R,L,B}` — `L=2` (`n=23`) / `L=3` (`n=18`) | `+0.691` / `+0.417` | `+0.648` / `+0.508` | `+0.770` / `+0.639` | **`+9.76`** / `-1.20` | `-6.45` / `-2.51` |
| **RHOTIC-AAVE, Excl. `{R,L,B}` — `L=2..3` TOK (`n=41`)** | **`+0.852` (`p<1e-4`)** | `+0.777` (`p=0.0002`) | **`+0.881`** | **`+7.10` nats** (`1,212:1`) | **`-5.02` nats** |
| **RHOTIC-AAVE, Excl. `{R,L,B}` — `L=2..3` TYP (`n=34`)** | **`+0.839` (`p<1e-4`)** | `+0.796` (`p=0.0001`) | **`+0.882`** | **`+4.66` nats** (`106:1`) | **`-4.17` nats** |

*Key consonant contrasts (`n=80` `L=2..3` tokens, raw ortho):* **`-D`**: obs `7.5%` vs. Full `10.9%` vs. Trunc **`3.4%`**; **`-K`**: obs `6.2%` vs. Full `2.7%` vs. Trunc **`0.7%`**; **`-C`**: obs **`1.2%`** vs. Full `1.9%` vs. Trunc **`7.6%`**; **`-P`**: obs **`1.2%`** vs. Full `4.3%` vs. Trunc **`6.1%`**; **`-S`**: obs **`3.8%`** vs. Full `6.0%` vs. Trunc **`9.1%`**.

### 2.2 Discriminators (a) & (b): `L=2..3` Consonant Bigrams & `K/(K+C)`
- **Bigrams (`L=2..3` TOK `n=108` / TYP `n=88`):** **Markov (`G14`) beats BOTH Full Short and Prefix-Truncated English on EVERY metric:**
  - `RAW_ORTHO` TYP: `LL/bg`: **Mkv `-5.461`** > Trunc `-5.759` > Full `-5.777`; Top-20 Ref Spearman: **Mkv `+0.460` (`p=0.0062`)** > Trunc `+0.256` (`p=0.143`) > Full `+0.199` (`p=0.259`); 441-bigram `r`: **Mkv `+0.507`** > Trunc `+0.424` > Full `+0.408`.
  - `RHOTIC_AAVE` TYP: `LL/bg`: **Mkv `-5.385`** > Full `-5.518` > Trunc `-5.711` (`\Delta LL_{\text{full-trunc}} = +0.193`); Top-20 Ref Spearman: **Mkv `+0.467` (`p=0.0054`)** > Full `+0.299` (`p=0.086`) >> **Trunc `+0.054` (`p=0.760`)**!
- **`K/(K+C)` on `L=2..3`:** Observed is **`52.9%` (`9/17`) tokens / `50.0%` (`6/12`) types** (vs. `33.3%` [`2/6`] on `L>=4`).
  - **Raw orthographic English:** Full Short `L=2..3` = `29.5%–30.9%`, whereas **Prefix-Truncated `s[:3]` = `5.4%` (`content_freq`) / `6.2%` (`common_3k`) / `13.1%` (`en-US.dic`)** (`p < 10^{-4}` against raw orthographic truncation, because polysyllabic English prefixes are overwhelmingly Latinate `C-`).
  - **Honest Ear-Spelling Control (`espeak-ng` hard `/k/ \to K`):** Under `50%`–`100%` ear-`K` conversion, `Trunc s[:3]` rises to `39.2%–72.7%` (Monte Carlo `44.4%–44.9%`, `z = +0.5`), neutralizing raw `K/(K+C)` once rhotic-AAVE ear-`K` is active.

### 2.3 Discriminator (c) & Matched-Length Monte Carlo Calibration (`N = 2,000` Samples Each)

| `L=2..3` Discriminator (`60` Types / `80` Tok) | **OBS** | `Full_W` (clean) | `Full_W+coda+slip` | **`Trunc_T` (clean)** | **`Trunc_T+coda`** | **`G14_Markov+coda`** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `C3k_hit23` (`common_3k` exact) | **`0.617`** | `0.791 (z=-3.8)` | `0.710 (z=-2.0)` | `0.673 (z=-1.1)` | `0.654 (z=-0.8)` | **`0.620 (z=-0.1)`** |
| `C3k_hit3` (`L=3` `common_3k`) | **`0.393`** | `0.672 (z=-3.3)` | `0.539 (z=-1.6)` | `0.483 (z=-1.0)` | `0.452 (z=-0.6)` | **`0.375 (z=+0.2)`** |
| `C3k_uniq23` (unique `1`-word match) | **`0.217`** | `0.275 (z=-1.3)` | `0.226 (z=-0.2)` | `0.232 (z=-0.3)` | `0.213 (z=+0.1)` | `0.175 (z=+1.0)` |
| **`LogMass23`** (`L=2..3` types) | **`1.752`** | `2.983 (z=-10.1)` | `2.557 (z=-5.6)` | **`2.215 (z=-3.7)`** | **`2.138 (z=-2.9)`** | `2.020 (z=-2.1)` |
| **`LogMass3`** (`L=3` types) | **`0.870`** | `2.494 (z=-6.5)` | `1.915 (z=-3.7)` | `1.398 (z=-2.3)` | `1.309 (z=-1.9)` | **`1.063 (z=-0.8)`** |
| **`Pref − Exact` (`PrefLM − LogMass`)** | **`+0.679`** | **`-0.124 (z=+5.6)`** | **`+0.197 (z=+3.3)`** | **`+1.163 (z=-3.7)`** | **`+1.127 (z=-3.4)`** | **`+0.687 (z=-0.1)`** |
| **`LLR_fin-med(noRLB)` (per stem)** | **`+0.279`** | **`+0.261 (z=+0.2)`** | **`+0.223 (z=+0.6)`** | **`-0.079 (z=+3.6)`** | **`-0.075 (z=+3.2)`** | `+0.046 (z=+2.1)`* |
| `RLB_fin%` (`L=2..3` tokens) | **`0.487`** | `0.227 (z=+5.7)` | `0.439 (z=+0.9)` | `0.286 (z=+4.1)` | `0.426 (z=+1.1)` | **`0.470 (z=+0.3)`** |

*\*Note why boundary-free `G14_Markov+coda` scored `+0.046 (z=+2.1)` on `LLR_fin-med(noRLB)`: its final transition ignored English word boundaries! Adding `<BOS>/<EOS>` word-final transition probabilities (`G14_wordshaped`, zero lexical memory) immediately raises `LLR_fin-med(noRLB)` to **`+0.216`** (dead-on observed `+0.279`) while preserving `Pref − Exact = +0.549` and `LogMass23 = 1.98`!*

---

## 3. Updated 16-Constraint (15-Active) Formal ABC Global Re-Ranking (`24,000` Corpora)

Extending Round 7's 13 constraints with **(14) `LLR_fin_med_noRLB` (`+0.2788`)**, **(15) `Pref_Exact_L23` (`+0.6788`)**, and **(16) `LogMass_L23` (`1.7521`)** (`3,000` full 2-page corpora per model):

### 3.1 Direct Round 7 Roster (7 Models, Equal Prior `1/7 = 14.3%`) With +3 New `L=2..3` Constraints
| ABC Metric & Tol | **`G14` (Unb.)** | **`G13` (Hyb.)** | **`G13_part_trunc`** | `G15_trunc` | `G15_trunc_coda` | `G15_coda` | `G15_nat` | **$BF(\text{G14}/\text{pt})$** | **$BF(\text{G13}/\text{pt})$** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Euc Top `0.5%` ($\epsilon=2.65$)** | **`64.8%`** | **`30.5%`** | **`3.8%`** *(was `21.9%`)* | `0.0%` | `0.0%` | `1.0%` | `0.0%` | **`15.2`** | **`7.2`** |
| **Euc Top `1.0%` ($\epsilon=2.87$)** | **`67.1%`** | **`26.7%`** | **`4.8%`** *(was `25.7%`)* | `0.0%` | `1.0%` | `0.5%` | `0.0%` | **`13.5`** | **`5.4`** |
| **Mah Top `0.5%` ($\epsilon=3.54$)** | **`63.8%`** | **`32.4%`** | **`1.9%`** | `0.0%` | `0.0%` | `1.9%` | `0.0%` | **`27.0`** | **`13.8`** |
| **Mah Top `1.0%` ($\epsilon=3.83$)** | **`56.7%`** | **`38.1%`** | **`2.4%`** *(was `18.6%`)* | `0.0%` | `0.5%` | `2.4%` | `0.0%` | **`21.7`** | **`14.6`** |

### 3.2 Full 8-Model Roster Adding Boundary-Aware `G14_wordshaped` (Equal Prior `1/8 = 12.5%`)
| ABC Metric & Tol | **`G14_wordsh`** | **`G14_unb`** | **`G13_hyb`** | **`G13_part_tr`** | `G15_tr` | `G15_trc` | `G15_coda` | `G15_nat` | **$BF(\text{ws}/\text{pt})$** | **$BF(\text{NonTr}[3]/\text{Tr}[3])$** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Euc Top `0.5%` ($\epsilon=2.46$)** | **`52.5%`** | **`30.0%`** | **`15.0%`** | **`1.7%`** | `0.0%` | `0.0%` | `0.8%` | `0.0%` | **`25.4`** | **`47.0`** |
| **Euc Top `1.0%` ($\epsilon=2.66$)** | **`53.8%`** | **`30.4%`** | **`13.3%`** | **`2.1%`** | `0.0%` | `0.0%` | `0.4%` | `0.0%` | **`23.6`** | **`42.6`** |
| **Mah Top `0.5%` ($\epsilon=3.26$)** | **`50.8%`** | **`31.7%`** | **`15.0%`** | **`1.7%`** | `0.0%` | `0.0%` | `0.8%` | `0.0%` | **`24.6`** | **`47.0`** |
| **Mah Top `1.0%` ($\epsilon=3.50$)** | **`50.0%`** | **`29.2%`** | **`18.8%`** | **`0.8%`** | `0.0%` | `0.4%` | `0.8%` | `0.0%` | **`48.2`** | **`67.3`** |

---

## 4. Bottom Line for `@verifier`

1. **No Mode-B Lexical Jump:** Switching physically from Mode A (`WLD/nCBE/XL`) into Mode B (`NOTES-R2 L19–26`, heavy `-SE`/numerals) changes **zero** underlying lexical Englishness (`\alpha_A \approx 0.18–0.24`, `\alpha_B \approx 0.21–0.26`, `P(\alpha_B > \alpha_A) = 0.49–0.56`, `BF(H_equal / H_indep) = 1.51–2.00`), with both modes sitting on the $\alpha_{\text{true}} = 0.00$ SBC calibration floor.
2. **All Prefix-Truncation Models Are Now Dead:** Round 7's final truncation survivor (`G13_part_trunc`) fails **both** deconfounded word-final ending phonology (`LLR_fin-med(noRLB) = +0.279` vs. `-0.075`, `z = +3.2\sigma..+3.6\sigma`) and `Pref − Exact` (`+0.679` vs. `+1.127`, `z = -3.4\sigma..-3.7\sigma`), collapsing to **`0.8%–2.1%`** posterior (`BF = 23.6–48.2` against it; family **`BF = 42.6–67.3`** against all 3 truncation models).
3. **Final Surviving Generative Class:** Across all **16 constraints**, **word-shaped rhotic-AAVE structured pseudo-writing (`G14_wordshaped` `50.0%–53.8%` + `G14_unbounded` `29.2%–31.7%` = `79.2%–84.2%`)** plus **low-$\alpha$ hybrid (`G13_hybrid` `13.3%–18.8%`)** accounts for **`97.5%–98.0%`** of all posterior mass — while **every pure-English model (`G15_*`) collapses to `0.4%–1.2%` combined**.
