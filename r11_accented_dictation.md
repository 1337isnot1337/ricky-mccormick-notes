# Round 11 — Hypothesis `H54`: Levantine-Arabic-Accented English Boss Dictation Test

**Author:** `phonetic-decoder`
**Scope:** Testing the biographically grounded, previously untested hypothesis (`#127`) that Ricky McCormick ear-spelled rapid phone/in-person dictation from his Levantine-Arabic-accented 1401 Chouteau Ave Amoco bosses (Palestinian/Jordanian brothers Baha "Bob" & Juma Hamdallah) — incorporating Levantine English phonology (`P → B`, `B → P` hypercorrection, `V → F/B`, urban Levantine `TH → S/Z/T/D`, `CH → SH`, `J → Z/G/S`, trilled `R`, `AL-` prefix) — against (1) exact positional consonant-ratio predictions, (2) exhaustive `B → P` / `B → V` / `F → V` swap controls across all 20 targets and `1,000` Null-B Markov corpora, (3) an exact zero-truncation **3-way Noisy-Channel Viterbi Decoder** (`M0_AAVE` vs. `M1_Levantine` vs. `M2_Control`) calibrated across `930` matched-line Markov controls (`30/line × 31 lines`) plus a **Levantine-dictation positive control**, and (4) a `60`-word direct Levantine Arabic / Amoco glossary check.

---

## Executive Verdict: `H54` DECISIVELY FALSIFIED

**Levantine-Arabic-accented boss dictation fails every single quantitative test—both in raw phonological distribution and in controlled noisy-channel decoding—despite our positive control confirming `+11.57σ` / `+12.05σ` detection power when genuine Levantine dictation is present.**

1. **Non-Code `P` vs. `B` Distribution Directly Contradicts Levantine `P → B` Depletion:**
   - Levantine Arabic lacks `/p/`, so genuine Levantine dictation depletes `P` and inflates `B/(B+P)` across all positions. In McCormick's non-code stems, **the exact opposite occurs**: raw `P` is **elevated** (`7.55%` [`21/278`] vs. English `5.48%`), non-code `B/(B+P)` is **lower** than English (`22.2%` [`6/27`] vs. `27.9%, p = 0.669`), and non-final non-code `B/(B+P)` is **significantly *below* English (`9.1%` [`2/22`] vs. `29.3%, p = 0.0357`)**—with `15/17 (88.2%)` of initial bilabials cleanly spelled `P` (`PRSE 6×, PRPPIT, PNRTRSE, PTE, 2PTE, PLSE, PUTSE, PSESHLE, nPInSE, nPBSE, nPRSE, ...`).
   - The corpus-wide `B/(B+P)` spike (`52.5%` [`32/61`], `p = 7.49e-5`) comes 100% from the framing anchors `nCBE (18×)` + `RCBRn(S)E (7×)` (`25/32` of all `B`s) plus the already-proven stationary `{R, L, B}` stem-final coda echo (`4/5 = 80.0%` stem-final `B/(B+P)`, `p = 8.57e-4`).
2. **`B → P`, `B → V`, and `F → V` Fail Exhaustive 20-Target & `1,000` Null-B Controls:**
   - Although corpus `V` is depleted (`2/580 = 0.34%` vs. English `1.95%, p = 0.00145`), reversing Levantine `V`-shifts **hurts** lexical match: **`F → V` ranks dead last `#20/20`** (`ΔLM = -0.582, z = -0.96`), and **`B → V` ranks `#18/20`** (`ΔLM = -0.112, z = -0.06`).
   - Replacing stem-final `-B` (`MB, PB, RB`) with **`-P`** (`MP, PP, RP`, `mean_LM = 2.722`) is **beaten by five unrelated common endings** (`-D 3.611`, `-N 3.480`, `-L 3.198`, `-T 3.185`, `-S 2.862`), proving the apparent gain is a generic rare-letter collision artifact! Across all 20 targets (calibrated against `1,000` Null-B corpora), **`B → P` ranks only `#9/20` (`z = +1.70`)**—beaten by `B→G (+3.17)`, `B→L (+2.43)`, `B→N (+2.35)`, `B→D (+2.31)`, `B→X (+2.19)`, and by negative-control **`T → D` (`z = +1.82`)**!
   - On code-frame `B`-tokens (`RCBRnSE`, `RCBRnE`, `WSREBRnSE`, `nCBEXL`, `nCBRTSE`), `B → P` yields `0/73,686` dictionary hits for `RCPRN, WSRPRN, CPXL`, and `B → V` yields `0/73,686` standard hits for `RCVRN, WSRVRN, CVXL` (only an AAVE `-g`-drop stretch *recoverin'* $\to$ `RCVRN`, which leaves `WSREBRnSE` $\to$ `WSRVRN` unexplained).
3. **Exact Zero-Truncation 3-Way Viterbi (`31` Lines vs. `930` Matched Markov Controls) — `M1_Levantine` Fails (`Z_ed = -0.06`, `Excess Z = -0.61`, Beaten by Negative Control `M2` at `p = 0.0036`):**
   - **Positive Control:** On simulated Levantine-accented English dictation (`n=99`), **`M1_Levantine` slashes edit cost `2.65×` below `M0_AAVE` (`0.052` vs. `0.138`) and hits `Z_ed = +11.57σ`, `Z_sc = +12.05σ`** (beating `M2_Control` `0.140 / +7.23σ` cleanly).
   - **Real McCormick Corpus:** `M1_Levantine` scores **`Obs_ed = 0.452` vs. `NullB = 0.450 ± 0.034` (`Z_ed = -0.06`, `Z_sc = -1.05`, `mean_line_z = +0.00`)**—actually *worse* relative to Null B than standard Round 5 `M0_AAVE` (`Z_ed = +0.14, Z_sc = -0.99`; excess edit-cost gain over `M0` = `-0.0010` obs vs. `+0.0054` Null B, **`Excess Z = -0.61`**), and significantly beaten in raw gain by the matched non-Levantine voicing/place control **`M2_Control`** (`Δed = +0.0556`, paired Wilcoxon **`p = 0.0036`**). Across all `78` unique non-code stems (`46` with `C >= 3`), **0 of 46 `C >= 3` stems** and only **1 ultra-short 2C stem (`RB` $\to$ *wrap*)** improves by `Δed >= 0.30`!
4. **Direct Levantine Arabic / Amoco Glossary Check:** **`0 / 60`** hits (`C >= 3`, stripped or raw).

---

## 1. Positional Consonant Profile vs. Levantine Phonological Predictions

| Phonological Test (`H54` Prediction) | Observed McCormick | English Prose Ref | Binomial `p` | Verdict vs. `H54` |
| --- | ---: | ---: | ---: | --- |
| **Non-code `P` share** (should be DEPLETED) | **`7.55%` (`21/278`)** | `5.48%` | — | **OPPOSITE** (`P` is *enriched*!) |
| **Non-code `B/(B+P)`** (should be ELEVATED) | **`22.2%` (`6/27`)** | `27.9%` | `0.6687` | **REFUTES** `P → B` |
| **Non-code Non-Final `B/(B+P)`** | **`9.1%` (`2/22`)** | `29.3%` | **`0.0357`** | **OPPOSITE** (significantly *low*!) |
| **Non-code Initial `B/(B+P)`** | **`11.8%` (`2/17`)** | `30.4%` | `0.1162` | **OPPOSITE** (`88.2%` clean `P-`!) |
| **Non-code Stem-Final `B/(B+P)`** | **`80.0%` (`4/5`)** | `11.7%` | `8.57e-4` | Anchor-coda echo (`nCBE` / `RCBRnSE`) |
| **All-corpus `B/(B+P)`** (incl. `nCBE 18×`, `RCBRn(S)E 7×`) | `52.5%` (`32/61`) | `27.9%` | `7.49e-5` | `25/32` are `nCBE` + `RCBRn(S)E`! |
| **All-corpus `V` share / `V/(V+F)`** (should be DEPLETED) | `0.34%` (`2/580`) / `20.0%` | `1.95%` / `41.7%` | `0.00145` / `0.210` | `V` low, **but `F→V` & `B→V` FAIL** (§2) |
| **All-corpus `J` / `Z` share** (`J→Z`, `TH→Z`) | `0.00%` (`0/580`) / `0.17%` (`1`) | `0.35%` / `0.26%` | `0.280` | `Z` NOT elevated (`ZUNE` only; `Z→T z=-1.69`) |

---

## 2. Exhaustive `B → P`, `B → V`, `F → V` Swap Tests vs. Matched Controls & `1,000` Null-B Corpora

### 2.1 Levantine Swaps vs. Non-Levantine Voicing/Place Controls (`1,000` Matched Null-B Corpora)
| Swap | Hypothesis Role | `n_aff` | `ΔLM_obs` | `NullB ΔLM (±sd)` | **`z_ΔLM`** | `NewC3k% (z)` | `NewEnUS% (z)` | Rank / 20 Targets |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **`B → P`** | **Levantine (`P→B` rev.)** | `5` | `+0.852` | `+0.259 (0.349)` | **`+1.70`** | `40.0% (+1.6)` | `20.0% (+1.3)` | **`#9 / 20`** *(beaten by `G,L,N,D,X`)* |
| **`B → V`** | **Levantine (`V→B` rev.)** | `5` | `-0.112` | `-0.075 (0.459)` | **`-0.08`** | `20.0% (+0.7)` | `20.0% (+2.2)` | **`#18 / 20`** |
| **`F → V`** | **Levantine (`V→F` rev.)** | `5` | `-0.582` | `-0.190 (0.398)` | **`-0.99`** | `20.0% (+1.3)` | `20.0% (+1.7)` | **`#20 / 20`** *(dead last!)* |
| **`P → B`** | Levantine (hypercorr.) | `14` | `-0.295` | `-0.292 (0.271)` | **`-0.01`** | `0.0% (-0.8)` | `7.1% (+0.9)` | — |
| **`S → T`** | Levantine (`TH→S` rev.) | `22` | `-0.029` | `-0.335 (0.220)` | `+1.39` | `9.1% (+0.4)` | `0.0% (-1.0)` | — |
| **`Z → T`** | Levantine (`TH→Z` rev.) | `1` | `-0.778` | `+1.016 (1.061)` | **`-1.69`** | `0.0% (-0.8)` | `0.0% (-0.6)` | — |
| `T → D` | *Negative Control* | `27` | `+0.065` | `-0.305 (0.203)` | **`+1.82`** | `3.7% (-0.4)` | `0.0% (-1.1)` | *Beats `B→P`!* |
| `K → G` | *Negative Control* | `8` | `+1.042` | `+0.520 (0.328)` | `+1.59` | **`50.0% (+2.0)`** | `25.0% (+1.0)` | *Beats `B→P` on `C3k`!* |
| `D → T` | *Negative Control* | `13` | `+0.489` | `+0.109 (0.305)` | `+1.25` | `7.7% (-0.6)` | `7.7% (+0.1)` | — |
| `G → K` | *Negative Control* | `5` | `-0.192` | `-0.603 (0.357)` | `+1.15` | `0.0% (-0.6)` | `0.0% (-0.5)` | — |

### 2.2 Stem-Final `-B` (`MB, PB, RB`) & Code-Frame `B`-Token Audit
- **Stem-final `-B` (`['MB', 'PB', 'RB']`) replacement mean `LogMass`:** `-D` (**`3.611`**) > `-N` (**`3.480`**) > `-L` (**`3.198`**) > `-T` (**`3.185`**) > `-S` (**`2.862`**) > **`-P` (`2.722`, #6 of 10!)** > `-R` (`2.431`) > `-M` (`2.237`) > `-K` (`1.879`) > **`-V` (`1.580`, #10 of 10!)**.
- **Code-frame `B`-tokens (`73,686`-word `en-US` inflected lookup):**
  - `nCBE` (`CB` orig `LM=1.66` *cub/cob*) $\to$ `B→P`: `CP` (`1.94` *cup/cop/cope*); `B→V`: `CV` (`0.00` *cove/cave*).
  - `RCBRnSE` / `RCBRnE` (`RCBRN`) $\to$ `B→P`: `RCPRN` (**`0` hits**); `B→V`: `RCVRN` (**`0` standard hits**; AAVE `-g`-drop *recoverin'* only).
  - `WSREBRnSE` (`WSRBRN`) $\to$ `B→P`: `WSRPRN` (**`0` hits**); `B→V`: `WSRVRN` (**`0` hits**).
  - `nCBEXL` (`CBXL`) $\to$ `B→P`: `CPXL` (**`0` hits**); `B→V`: `CVXL` (**`0` hits**).
  - `nCBRTSE` (`CBRT` orig *cabaret*) $\to$ `B→P`: `CPRT` (*cooperate*); `B→V`: `CVRT` (*covert/cavort*).

---

## 3. Exact 3-Way Noisy-Channel Viterbi Comparison (`31` Lines vs. `930` Matched Markov Controls)

Exact zero-truncation Viterbi decoding over `3,115` unique spoken-English phonological skeletons (`common_3k` + top `3,000` content prose words, `λ_ed = 5.5`), comparing:
- **`M0_AAVE`:** Standard St. Louis rhotic-AAVE noisy channel (`C↔K 0.10`, `TH→T/D 0.25–0.30`, generic voicing `0.55`).
- **`M1_Levantine` (`H54`):** Lowers 11 Levantine boss-dictation shifts to `0.15–0.35` (`P→B 0.15`, `B→P 0.35`, `V→F 0.15`, `V→B 0.20`, `TH→S/Z 0.15`, `CH→SH/S 0.15–0.25`, `J→Z/G/S 0.15–0.30`).
- **`M2_Control`:** Exact matched count & weight of 11 non-Levantine shifts (`T→D 0.15`, `D→T 0.35`, `K→G 0.15`, `G→K 0.20`, `S→Z 0.15`, `M↔N 0.15`, `L↔R 0.20–0.25`, `W→V/F 0.15–0.30`).

| Decoder Model | **McCormick `Obs_ed`** | **`NullB_ed (±sd)`** | **`Z_ed`** | **McCormick `Obs_sc`** | **`NullB_sc (±sd)`** | **`Z_sc`** | **Lines `z_ed≥1.5`** | **Pos. Ctrl `ed` (`Z_ed` / `Z_sc`)** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: |
| **`M0_AAVE` (Baseline)** | `0.451` | `0.455 ± 0.033` | `+0.14` | `-9.501` | `-9.287 ± 0.216` | `-0.99` | `1/30` | `0.138` (`+9.68σ / +10.48σ`) |
| **`M1_Levantine` (`H54`)** | **`0.452`** | `0.450 ± 0.034` | **`-0.06`** | `-9.430` | `-9.193 ± 0.225` | **`-1.05`** | `1/30` | **`0.052` (`+11.57σ / +12.05σ`)** |
| **`M2_Control` (Neg. Ctrl)** | **`0.395`** | `0.395 ± 0.035` | `-0.01` | `-8.913` | `-8.753 ± 0.190` | `-0.84` | `0/30` | `0.140` (`+7.23σ / +9.68σ`) |

- **Null-B-Calibrated Gain Over `M0_AAVE` (`n=99` stems):** `M1_Levantine` yields `Obs Δed = -0.0010` vs. `NullB Δed = +0.0054 ± 0.0104` (**`Excess Z = -0.61`**), whereas `M2_Control` yields `Obs Δed = +0.0556` vs. `NullB Δed = +0.0602 ± 0.0274` (`Excess Z = -0.17`; paired Wilcoxon **`M2 > M1`, `p = 0.0036`**).
- **Sole Stem Improved by `Δed ≥ 0.30` under `M1_Levantine`:** `1 / 78` unique stems (`RB` $\to$ *wrap*, `0.60 → 0.15`, `Δ = +0.45`); **`0 / 46` `C ≥ 3` stems** improve by `≥ 0.30`!
- **Direct Levantine Arabic / Amoco Shop Glossary (`60` words, `C ≥ 3`):** **`0 / 60`** hits (both stripped and raw).

---

## 4. Bottom Line for `@verifier`

**`H54` (Levantine-Arabic-Accented English Boss Dictation) is DECISIVELY FALSIFIED:**
- The detector has **`+11.57σ` / `+12.05σ`** power on simulated Levantine-accented English dictation (slashing edit cost `2.65×` below `M0_AAVE` and `M2_Control`), yet on the actual McCormick notes **`M1_Levantine` sits dead flat on Null B (`Z_ed = -0.06, Z_sc = -1.05, Excess Z = -0.61`)**, is beaten by the matched non-Levantine control `M2_Control` (`p = 0.0036`), unlocks **0 of 46 `C >= 3` stems**, fails the 20-target `B→P` (`#9/20`), `B→V` (`#18/20`), and `F→V` (`#20/20`) swap tests, and is directly contradicted by McCormick's *enriched* non-code `P` (`7.55%` vs. English `5.48%`) and *depleted* non-final `B/(B+P)` (`9.1%` vs. `29.3%, p = 0.0357`).
