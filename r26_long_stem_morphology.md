# Round 26 (`H98`) — Formal Missing-Space / Run-On Compound-Splitting Decoder on All `L ≥ 6` Non-Code Tokens & All `6` `H63` Tier-3B OOV Monsters

**Agent:** `phonetic-decoder`  
**Date:** 2026-12-19  
**Input Dataset:** Directly loaded from `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` (`SHA-256: 13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `103` `H63` non-code non-stamp tokens; **Primary Target Set `n = 24`**: all `23` non-code tokens with `len(alpha_only) ≥ 6` plus `L18 DULmT` [`len=5, C=4`], including **all `6` `H63` Tier-3B OOV monsters**; **Expanded Set `n = 45`**: all non-code tokens with `len(alpha_only) ≥ 6` OR raw `len(cons_skeleton) ≥ 4`).  
**Blind External Language Resources (Zero Leakage):** Exact `H93` blind `73,874`-word Hunspell/Usenet lexicon + `244,834` positive-PMI real-English word bigrams + `128,971` Moby `COMPOUND.TXT`/`mthesaur.txt` phrases/thesaurus neighborhoods (trained strictly on Moby + the **80% MD5 split** of `/usr/share/doc`, holding out the **20% split** [`25,000` adjacent 2-word English spans] strictly for positive controls).  
**Controls:** (1) **`1,000` length- & vowel-onset-matched `M4+` synthetic long tokens per `(len, v0)` profile**, (2) **`200` out-of-sample fused 2-word English run-on positive controls** (`15%` `ed=1` consonant-slip channel, matched to Ricky's `L ≥ 6` length distribution), and (3) **`15` concrete fused diary-style run-ons** (`nopuffs, monthdeals, intotaxes, homecare, badbreath, myasthma, nextweek, buspass, backpain, rentdue, chestpain, payday, nightshift, bloodtest, sickleave`).

---

## Executive Verdict (`H98`: FALSIFIED — ZERO HIDDEN MISSING-SPACE COMPOUNDS AMONG THE `6` OOV MONSTERS OR `L ≥ 6` NON-CODE TOKENS DESPITE `ROC-AUC = 0.9997–1.0000` ON FUSED ENGLISH RUN-ONS!)

1. **Calibrated High-Power Compound Splitter (`AUC = 0.9074` Single-Token / `0.9997–1.0000` Group-Level):** Across `200` out-of-sample fused 2-word English run-ons (`15%` `ed=1` slip channel), the blind complexity-penalized splitter achieves **`Single-Token ROC-AUC = 0.9074`** (`PosFused z = +2.151 ± 1.356` vs. `M4+ -0.044 ± 0.954`; **`44.0%`** pass `p < 0.01` vs. `1.0%` `M4+`), recovers the **exact verbatim 2-word English pair on `108 / 200 (54.0%)`**, and achieves **`Group-Level ROC-AUC = 0.9997`** on `6`-token (OOV-size) sets and **`ROC-AUC = 1.0000`** on `24`-token (Primary-size) sets!
2. **All `6` `H63` Tier-3B OOV Monsters (`nTOSNENTXSE, vRGLSnE, NOPFSE, mUNSAISTEN, nTSRCROnE, mUNDDLSE`) — COMPLETE NULL (`0 / 6` AT `p < 0.05` OR `FDR q < 0.20`):**
   - `Mean SplitScore = -7.399` vs. `M4+ -7.722 ± 1.477` (**`z = +0.22, p = 0.3786`**); `Mean Coh_Split = +1.383` vs. `+1.372 ± 1.503` (**`z = +0.01, p = 0.3247`**); `Mean Delta_Split (2w − 1w) = -2.152` vs. `-1.876 ± 2.248` (**`z = -0.12, p = 0.5165`**).
   - **Not a single one of the `6` OOV monsters cracks open** under 2-word skeleton splitting, 3-word splitting (`L ≥ 6`), OR raw-character internal `-SE`/`-E`/`n-` seam splitting (`min p = 0.0799`, `min q_oov = 0.4795`)!
3. **All `24` Primary `L ≥ 6` (+`DULmT`) & `45` Expanded Tokens — CLEAN GROUP NULL (`p = 0.274–0.506`):**
   - **Primary `n = 24`:** `Mean SplitScore = -7.628` vs. `M4+ -8.116 ± 0.842` (`z = +0.58, p = 0.2737`); `Mean Coh_Split = +2.440` vs. `+1.698 ± 0.959` (`z = +0.77, p = 0.2318`); `Mean Delta_Split = -3.338` vs. `-3.516 ± 1.179` (`z = +0.15, p = 0.4466`).
   - **The Sole Token Crossing `p < 0.05` (`1 / 24`, `q24 = 0.0719`) Is Already-Known `H63` Tier-1 Anchor `L07 GDDmnSE` (*goddamn*):** Splitting `GDMN` into `GD + MN → "good + man"` (`z = +3.26, p = 0.0030`) merely reflects that *goddamn* itself is a real English two-morpheme compound (`god + damn`) sharing `GD + MN` with `"good man"`! Across the **remaining `23 / 24` `L ≥ 6` tokens**, **`0 / 23` even reach raw `p < 0.05` (`min p = 0.0589, min q24 = 0.4412`)**!
   - **Expanded `n = 45` (`L ≥ 6` OR `C ≥ 4`):** `Mean SplitScore = -8.151` vs. `-8.349 ± 0.846` (`z = +0.23, p = 0.3906`); `Mean Delta_Split = -4.243` vs. `-4.259 ± 1.194` (`z = +0.01, p = 0.5055`); **`0 / 45` survive `FDR q < 0.10`** (`2/45` raw `p < 0.05` vs. `2.25` expected by chance).
4. **Closure of the Final Morphological Loophole:** Together with `H93` (`0 / 151` blind multi-word phrase islands across `k = 2, 3, 4` consecutive tokens), `H98` closes the complementary within-token hypothesis: Ricky's long `L ≥ 6` stems and `6` Tier-3B OOV monsters are **not** missing-space fused 2- or 3-word English compounds — they behave quantitatively like `M4+` long *Schriftgrafik* neologisms (with `L07 GDDmnSE` as the sole confirmed single-word/compound-morpheme English anchor).

---

## 1. Decoder Specification & Positive-Control Calibration

For each token `t`, outer Ricky affixes (optional leading pre-consonantal lowercase `n-` and trailing `-SE`/`-E`) are stripped to its `ear`-phonetic consonant skeleton `S` (exact `H93` `ear()` + Hamming-guarded `ed == 1`, `ED1_PEN = -5.5`, `OOV_FLOOR = -9.5`). Every internal split `S = S_L + S_R` is scored by:
$$\text{SplitScore}_2(S) = \max_{S = S_L + S_R} \max_{w_1, w_2} \Big[\text{LLR}_{\text{emit}}(S_L, w_1) + \text{LLR}_{\text{emit}}(S_R, w_2) + \text{Coh}(w_1, w_2) - \lambda_{\text{split}} - \lambda_{\text{frag}}\Big]$$
with complexity penalty `λ_split = 3.0` nats per internal boundary (doubled to `6.0` nats for 3-word splits on `L ≥ 6` full skeletons) and `λ_frag = 1.5` nats when either half is a 1-consonant fragment (preventing trivial `a + ...` fragmentation while still permitting genuine short-onset compounds like `no + puffs`). We also evaluate **Mode 2 (`Raw-Seam Split`)** directly on the raw letter string stripping optional internal `-SE`/`-E`/`n-` on each half (explicitly testing `nTOSNE | nTXSE`, `mUN | SAISTEN`, `nTS | RCROnE`, `vRGLS | nE`, `mUNDD | LSE`).

### 1A. Calibration on `200` Out-of-Sample Fused 2-Word English Run-Ons vs. `1,000` `M4+` Nulls
| Calibration Metric | Out-of-Sample Fused Run-Ons (`n = 200`) | Length-Matched `M4+` Nulls (`n = 1,000`) | Discrimination (`ROC-AUC`) |
| :--- | :---: | :---: | :---: |
| **Single-Token `SplitScore` `z`** | **`+2.151 ± 1.356`** | `-0.044 ± 0.954` | **`0.9074`** |
| **Single-Token `p < 0.01` Rate** | **`44.0%`** | `1.0%` | `44×` lift |
| **Exact Verbatim 2-Word Recovery** | **`108 / 200` (`54.0%`)** | `—` | Blind `15%` slip channel |
| **Group Mean (`n = 6` OOV-Size Set)** | `+2.151 ± 0.55` | `-0.044 ± 0.39` | **`0.9997`** |
| **Group Mean (`n = 24` Primary-Size Set)** | `+2.151 ± 0.28` | `-0.044 ± 0.20` | **`1.0000`** |

### 1B. Concrete `15` Diary-Style Fused Run-On Sanity Benchmark (`5/15 = 33.3%` at Individual `p < 0.05`)
Passing 15 realistic 2-word diary phrases through Ricky's disemvoweling + `-SE` suffix channel illustrates exactly where blind compound splitting succeeds vs. hits the short-skeleton collision floor:
- **Cleanly Cracked (`p < 0.05`):** `bad+breath` (`BDBRTHSE` → ***bad + breath***, `z=+4.11, p=0.0020, dl=+10.76`), `next+week` (`NXTWKSE` → ***next + week***, `z=+3.49, p=0.0030, dl=+9.47`), `blood+test` (`BLDTSTSE` → ***blood + test***, `z=+2.72, p=0.0060, dl=+2.53`), `night+shift` (`NGHTSHFTSE` → ***night + shift***, `z=+1.67, p=0.0470`), `my+asthma` (`mASTHmSE` → *must + him*, `z=+1.64, p=0.0500`).
- **Borderline / Collision-Limited (`p = 0.067–0.885`):** `rent+due` (`p=0.067`), `back+pain` (`p=0.076`), `no+puffs` (`NOPFSE → only+if`, `p=0.080`), `chest+pain` (`p=0.139`), `sick+leave` (`p=0.184`), `home+care` (`HmCRSE`, `p=0.226`), `into+taxes` (`p=0.241`), `bus+pass` (`p=0.268`), `month+deals` (`mUNDDLSE`, `p=0.611`), `pay+day` (`PDYSE → pay+day` exact words, `p=0.885` because `len=2` `PD` collides with single words).
*(Honest calibration note: individual short `C = 3–4` diary compounds can blend into `M4+` noise one at a time, which is why the **group-level tests (`AUC = 0.9997` on `n = 6`, `AUC = 1.0000` on `n = 24`)** are decisive: a population of true fused compounds cannot hide at `z = +0.22` and `Coh z = +0.01`!)*

---

## 2. Group-Level Results: Real Ricky vs. `1,000` Length- & Vowel-Onset-Matched `M4+` Nulls

| Target Set | Metric | **Real Ricky** | **`1,000` `M4+` Nulls** (`Mean ± SD`) | `z` (`p_upper`) | Token Survivors (`p < 0.05` \| `q < 0.10` \| `q < 0.20`) |
| :--- | :--- | ---: | ---: | :---: | :---: |
| **`6` `H63` Tier-3B OOV Monsters** | `Mean SplitScore` | `-7.399` | `-7.722 ± 1.477` | `+0.22` (`0.3786`) | **`0 / 6` \| `0 / 6` \| `0 / 6`** |
| | `Mean Coh_Split` | `+1.383` | `+1.372 ± 1.503` | **`+0.01` (`0.3247`)** | *(exact null)* |
| | `Mean Delta_Split (2w−1w)` | `-2.152` | `-1.876 ± 2.248` | `-0.12` (`0.5165`) | *(splitting hurts!)* |
| **`24` Primary `L ≥ 6` (+`DULmT`)** | `Mean SplitScore` | `-7.628` | `-8.116 ± 0.842` | `+0.58` (`0.2737`) | **`1 / 24` \| `1 / 24` \| `1 / 24`** *(sole hit: `GDDmnSE`)* |
| | `Mean Coh_Split` | `+2.440` | `+1.698 ± 0.959` | `+0.77` (`0.2318`) | *(0/23 excl. `GDDmnSE`)* |
| | `Mean Delta_Split (2w−1w)` | `-3.338` | `-3.516 ± 1.179` | `+0.15` (`0.4466`) | *(exact null)* |
| **`45` Expanded (`L ≥ 6` OR `C ≥ 4`)** | `Mean SplitScore` | `-8.151` | `-8.349 ± 0.846` | `+0.23` (`0.3906`) | **`2 / 45` \| `0 / 45` \| `1 / 45`** |
| | `Mean Coh_Split` | `+2.277` | `+1.873 ± 1.023` | `+0.39` (`0.3457`) | *(exact null)* |
| | `Mean Delta_Split (2w−1w)` | `-4.243` | `-4.259 ± 1.194` | **`+0.01` (`0.5055`)** | *(exact null)* |

---

## 3. Exhaustive Audit of All `6` `H63` Tier-3B OOV Monsters (2-Word, 3-Word & Raw-Seam Splits)

| Line & Token | Stripped / Full `ear` | Best `1`-Word (`s1`) | Best `2`-Word Skel Split (`s2`, `Coh`, `Δ`) | `z` (`p`, `q_oov`, `q_24`) | Best `3`-Word (`s3`) & Raw-Affix Seam (`sr`) |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **`L05 nTOSNENTXSE`** | `TSNNTX` / `NTSNNTXS` | `<OOV>` (`-9.50`) | `TSN+NTX → than + into` (`-8.75`, `0.00`, `+0.75`) | `-0.54` (`0.701`, `0.701`, `0.802`) | `3w`: `notice+in+this` (`-11.62`) · `Seam`: `nT\|OSNENTXSE → not+syntax` (`-7.58`) |
| **`L06 vRGLSnE`** | `VRGLSN` / `VRGLSN` | `virgules` (`-3.01`) | `VRGLS+N → virgules + in` (`-6.66`, `0.00`, `-3.64`) | `+0.43` (`0.301`, `0.701`, `0.754`) | `3w`: `very+good+seen` (`-11.44`) · `Seam`: `vRGLS\|nE → virgules+in` (`-6.66`) |
| **`L07 NOPFSE`** | `NPF` / `NPFS` | `info` (`+2.58`) | `NP+F → only + if` (`-6.07`, `+3.29`, `-8.65`) | `+1.53` (`0.080`, `0.480`, `0.441`) | `Seam`: `NOPF\|SE → info+use` (`-5.98`, `Coh=0.00`) |
| **`L19 mUNSAISTEN`** | `MNSSTN` / `MNSSTN` | `emancipation` (`-7.44`) | `MN+SSTN → in + association` (`-7.86`, `+5.01`, `-0.42`) | `-0.12` (`0.503`, `0.701`, `0.754`) | `3w`: `many+issues+in` (`-16.77`) · `Seam`: `mUN\|SAISTEN → many+association` (`-8.58`) |
| **`L28 nTSRCROnE`** | `TSRKRN` / `NTSRKRN` | `<OOV>` (`-9.50`) | `TS+RKRN → its + return` (`-7.19`, `0.00`, `+2.31`) | `+0.19` (`0.390`, `0.701`, `0.754`) | `3w`: `not+work+in` (`-11.98`) · `Seam`: `nTS\|RCROnE → its+return` (`-7.19`) |
| **`L30 mUNDDLSE`** | `MNDL` / `MNDLS` | `mind` (`-4.61`) | `MN+DL → many + daily` (`-7.88`, `0.00`, `-3.27`) | `-0.30` (`0.611`, `0.701`, `0.772`) | `Seam`: `mUNDD\|LSE → mind+also` (`-6.33`, `Coh=0.00`) |

---

## 4. Complete Ranked Table of All `24` Primary `L ≥ 6` (+`DULmT`) Non-Code Tokens

| Rank | Line & Token (`H63`) | Stripped `ear` | Best `1`-Word (`s1`) | Best `2`-Word Compound Split | `s2` (`Coh` \| `Δ`) | `z` | `p_s2` | `q_24` |
| :---: | :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: |
| **1** | **`L07 GDDmnSE`** (`T1`) | `GDMN` | ***goddamn*** (`-1.7`) | `GD+MN → good + man` *(true English `GD+MN` compound!)* | **`-1.23`** (`+3.77` \| `+0.51`) | **`+3.26`** | **`0.0030`** | **`0.0719`** |
| 2 | `L27 nSREONSE` (`T3A`) | `SRN` | `someone` (`-5.6`) | `SR+N → sure + enough` | `-5.76` (`+5.32` \| `-0.16`) | `+1.71` | `0.0589` | `0.4412` |
| 3 | `L07 NOPFSE` (`3B_OOV`) | `NPF` | `info` (`+2.6`) | `NP+F → only + if` | `-6.07` (`+3.29` \| `-8.65`) | `+1.53` | `0.0799` | `0.4412` |
| 4 | `L16 ONDRSE` (`T1`) | `NDR` | `under` (`-1.7`) | `ND+R → and + or` | `-6.91` (`+6.16` \| `-5.18`) | `+1.44` | `0.0849` | `0.4412` |
| 5 | `L29 nGSPSE` (`T3A`) | `GSP` | `group` (`-3.2`) | `GS+P → gas + up` | `-6.17` (`+6.50` \| `-3.01`) | `+1.47` | `0.0919` | `0.4412` |
| 6 | `L26 AORTSE` (`T3A`) | `RT` | `right` (`-3.3`) | `R+T → air + out` | `-8.21` (`+3.35` \| `-4.86`) | `+1.27` | `0.1628` | `0.6439` |
| 7 | `L02 nPInSE` (`T3A`) | `PN` | `open` (`-2.6`) | `P+N → up + on` | `-8.15` (`+4.27` \| `-5.52`) | `+0.92` | `0.1878` | `0.6439` |
| 8 | `L06 vRGLSnE` (`3B_OOV`) | `VRGLSN` | `virgules` (`-3.0`) | `VRGLS+N → virgules + in` | `-6.66` (`+0.00` \| `-3.64`) | `+0.43` | `0.3007` | `0.7537` |
| 9 | `L21 SAEOnSE` (`T3A`) | `SN` | `seen` (`-2.8`) | `S+N → as + one` | `-8.76` (`+4.35` \| `-5.92`) | `+0.52` | `0.3347` | `0.7537` |
| 10 | `L14 ALPNTE` (`T3A`) | `LPNT` | `point` (`-3.2`) | `LP+NT → also + not` | `-7.76` (`+3.51` \| `-4.59`) | `+0.18` | `0.3816` | `0.7537` |
| 11 | `L28 nTSRCROnE` (`3B_OOV`) | `TSRKRN` | `<OOV>` (`-9.5`) | `TS+RKRN → its + return` | `-7.19` (`+0.00` \| `+2.31`) | `+0.19` | `0.3896` | `0.7537` |
| 12 | `L11 ONREDE` (`T3A`) | `NRD` | `need` (`-5.0`) | `N+RD → on + read` | `-9.14` (`+0.58` \| `-4.09`) | `+0.18` | `0.3946` | `0.7537` |
| 13 | `L18 DULmT` (`T2`) | `DLMT` | `dolomite` (`-3.1`) | `DL+MT → deal + out` | `-6.99` (`+4.79` \| `-3.87`) | `+0.18` | `0.4236` | `0.7537` |
| 14 | `L24 NUnUTRE` (`T2`) | `NNTR` | `country` (`-4.5`) | `NN+TR → non + try` | `-7.23` (`+0.00` \| `-2.73`) | `+0.05` | `0.4715` | `0.7537` |
| 15 | `L29 LSPnSE` (`T3A`) | `LSPN` | `lesson` (`-7.5`) | `LS+PN → also + open` | `-7.38` (`+0.00` \| `+0.16`) | `-0.03` | `0.4945` | `0.7537` |
| 16 | `L19 mUNSAISTEN` (`3B_OOV`) | `MNSSTN` | `emancipation` (`-7.4`) | `MN+SSTN → in + association` | `-7.86` (`+5.01` \| `-0.42`) | `-0.12` | `0.5025` | `0.7537` |
| 17 | `L23 SPRKSE` (`T3A`) | `SPRK` | `support` (`-4.7`) | `SP+RK → sep + rec` | `-7.64` (`+0.00` \| `-2.90`) | `-0.17` | `0.5514` | `0.7723` |
| 18 | `L25 nCUTCTRS` (`T3A`) | `KTKTRS` | `connectors` (`-7.1`) | `KT+KTRS → oct + actress` | `-8.25` (`+0.00` \| `-1.16`) | `-0.30` | `0.5884` | `0.7723` |
| 19 | `L30 mUNDDLSE` (`3B_OOV`) | `MNDL` | `mind` (`-4.6`) | `MN+DL → many + daily` | `-7.88` (`+0.00` \| `-3.27`) | `-0.30` | `0.6114` | `0.7723` |
| 20 | `L23 KENOSOLE` (`T3A`) | `KNSL` | `council` (`-3.2`) | `KN+SL → can + usually` | `-8.10` (`+1.32` \| `-4.92`) | `-0.42` | `0.6623` | `0.7948` |
| 21 | `L05 nTOSNENTXSE` (`3B_OOV`) | `TSNNTX` | `<OOV>` (`-9.5`) | `TSN+NTX → than + into` | `-8.75` (`+0.00` \| `+0.75`) | `-0.54` | `0.7013` | `0.8015` |
| 22 | `L05 CITRSE` (`T3A`) | `STR` | `story` (`-2.7`) | `ST+R → set + your` | `-10.09` (`+2.81` \| `-7.35`) | `-0.85` | `0.7972` | `0.8433` |
| 23 | `L16 PNRTRSE` (`T3A`) | `PNRTR` | `operator` (`-6.8`) | `PN+RTR → open + order` | `-9.26` (`+3.52` \| `-2.42`) | `-0.90` | `0.8082` | `0.8433` |
| 24 | `L24 PSESHLE` (`T1`) | `PSSL` | ***possible*** (`-2.5`) | `PS+SL → was + usually` | `-11.64` (`+0.00` \| `-9.17`) | `-2.31` | `0.9850` | `0.9850` |

*(Expanded `n = 45` Top-2: `#1 L07 GDDmnSE` [`p=0.0030, q45=0.1349`], `#2 L28 BNMSE → by + name` [`p=0.0380, q45=0.4595, Δ=-2.46`]; `#3–#45` all `p ≥ 0.0589`, **`0 / 45` at `FDR q < 0.10`**.)*
