# Round 23 (`H90`) — Deep Morphological, Phonetic & Distributional Audit of the 6th Code-Stamp `RCmSP` & Complete `6`-Stamp Taxonomy

**Agent:** `phonetic-decoder`  
**Date:** 2026-12-19  
**Corpus:** Final CNN Quantico (`#153`) + physical pixel micro-spacing (`#149`) 31-line consensus (`176` alphabetic tokens; `156` `C ≥ 1` consonant-skeleton tokens; `114` unique consonant-skeleton types; `93` non-stamp types excluding the `6` structural stamp families).  
**Null Benchmarks:** `10,000` length-matched `M4+` synthetic corpora (English consonant bigrams tilted to McCormick's 1-character consonant marginal) + `10,000` plain-English `G14` synthetic corpora (`Part 1` & `Part 3A`), plus `50,000`-persona uniform and US-initial-weighted look-elsewhere simulations on the **real** corpus (`Part 3B`).  
**Scope:** Follows up `H87`'s discovery of **`RCmSP`** (`P1 L12 nRCmSP` ↔ `NOTES Sit 1 L17 XLRCmSP`, 5-consonant cross-page substring, `M4+ p = 0.00240`) with (1) exact `n`-gram enrichment controls, (2) a complete structural, morphological, distributional, and physical taxonomy of all `6` structural code-stamps, and (3) a zero-confirmation-bias head-to-head test of the three competing etiologies of `RCmSP` (`R.C.M. Sp[arks]` initials vs. English/AAVE phrase contraction vs. own-corpus graphomotor recombination).

---

## Executive Verdict (`H90`)

1. **Sharp Structural Boundary Between the `6` Code-Stamps (`31.2%` of Tokens) and the Non-Stamp Substrate (`Part 1`):** At both token- and type-level, `CB` (`p = 0.0001`), `RCB` (`p = 0.0001`), `WLD` (`p = 0.0001`), `RCM` (`M4+ p = 0.0025`, `G14 p = 0.0056`), and `MSP` (`M4+ p = 0.0126`, `G14 p = 0.0014`) are strongly enriched (`RC` is enriched vs. `M4+` at `p = 0.0072`, though not vs. plain-English `G14` at `p = 0.1758` at type-level). **Stripping the `6` stamp families (`type_nostamp`, `n = 93` types) collapses EVERY SINGLE ONE of all `9` tested `n`-grams (`RC, CB, RCB, RCM, MSP, SP, CM, MS, WLD`) completely to null (`all p ≥ 0.189` vs. both `M4+` and `G14`, with `CB, RCB, RCM, MSP, CM, WLD` all `= 0`!).**
2. **Complete `6`-Stamp Grammar (`Part 2`):** Across the `176` alphabetic tokens, **`55` unique tokens (`31.2%`)** belong to the `6` structural stamp families (`nCBE* 19`, `WLD* 13`, `XL* 10`, `RCBRn* 8`, `PRSE* 6`, `RCmSP* 2`; `58` total family slots due to **`3` exact cross-family compounds/bridges**: `L08 nCBRTSE`, `L17 XLRCmSP`, `L18 nCBEXL`). `5/6` families (**`50/50 = 100%`** of `nCBE*, WLD*, XL*, PRSE*, RCmSP*`) are **strictly Mode-A locked**, leaving `RCBRn*` (`6` Mode A, `2` Mode B on `L22`) as the sole cross-mode bridge (`H50`). Extending `H74`'s clause-slot hierarchy places **`RCmSP*` in the earliest/leftmost slot (`mean relpos = 0.22`)**, opposite right-edge closures `nCBE*` (`0.76`) and `XL*` (`0.82`, `6/10` line-final). Physical spacing (`#149`) confirms `nRCmSP` (`L12`: `F|n +11.0 px [z=+2.09]`, `n|R +10.0 px [z=+1.70]`) follows the detached clitic law while `XLRCmSP` (`L17`: `XL|RCmSP +9.0 px` vs. line intra-median `12.5 px [z=-0.28]`) is a single fused compound stamp.
3. **Etiology of `RCmSP` — Zero-Confirmation-Bias Ranking (`Part 3`):**
   - **Etiology 2 (English / AAVE Word or Phrase Contraction) — FALSIFIED:** **`0` exact `1`-word** hits in `~48k` `en-US.dic` (`ed ≤ 1`: only `RCMP`), **`0` exact `2`-word** hits in `common_3k × common_3k`, only `1` botanical-archaic split in full `en-US.dic` (`RACEME + ASP/SOUP`), and nonsensical `ed == 1` / `3`-word combos (`RACE + SOUP`, `AIR + CAMP`).
   - **Etiology 3 (Smooth Own-Corpus Graphomotor Bigram Recombination) — FALSIFIED (`Rank 44 / 55`):** Excluding the two `RCmSP` tokens, **`CM` occurs `0` times** anywhere else in the corpus (`RC = 7`, `MS = 1`, `SP = 3`), yielding a leave-one-out own-corpus vs. English `LLR = -0.420 nats/char` (`log P_own = -14.82` vs. `log P_eng = -12.72`) — *less* own-repertoire-like than `78%` of Ricky's other `C ≥ 4` stems (opposite true motor compounds `nCBEXL` [`+2.431`, `#1/55`], `TFXLE` [`+2.220`, `#2/55`], `TCXL` [`+1.708`, `#3/55`], `nCBRTSE` [`+1.547`, `#4/55`]). Only a **macro-chunk splice** (`RC` + `mSP` or `RCM` + `SP`) can bridge the `C|m` zero-bigram seam.
   - **Etiology 1 (`R.C.M. Sp[arks]` Personal/Family Initials Tag) — STRONGEST SURVIVING CANDIDATE, BUT STRICTLY HYPOTHESIS-GENERATING (UNPROVEN):** Generating exact `RCMSP` occurs in only `0.00030` (`M4+`) / `0.00020` (`G14`). Under `50,000`-persona look-elsewhere tests on the real corpus, `RCM` alone is unimpressive (`2.79%–3.93%`), **but `FML + contact[:2]` (`RCM + SP`) occurs in only `0.00018` (Uniform `K = 4`) to `0.00026` (US-initial-weighted `K = 4`)** (`0 / 50,000` for `≥ 2` distinct types at `K = 4`; `0.00148` at `K = 20`), and matching BOTH `RCM + SP` AND `L23 SPRKSE` (`SPRK`) for the **same** family/associate surname occurs in **`1 / 50,000` (`2.0 × 10⁻⁵`)** even at `K = 20`. **Honest caveat:** this remains a **post-hoc** match (unregistered prior to `H87`, broadened 2-initial look-elsewhere hits `6.3%–8.3%` at `K = 20`, and `mSP` also admits a regional *Mississippi* chunk splice without explaining `n-` / `XL-` prefix swapping). Without an external Ricky McCormick exemplar, `RCmSP = R.C.M. Sp[arks]` is classified as a **plausible, statistically unusual personal-tag hypothesis (`Tier-2/3`), NOT a proven decryption**.

---

## 1. Part 1 — Exact `n`-Gram Enrichment Across Token, Type, and Non-Stamp Scopes (`10,000` `M4+` & `10,000` `G14` Corpora)

Every consonant skeleton of length `≥ 1` (`n = 156` tokens, `n = 114` unique types, `n = 93` unique non-stamp types excluding all `6` stamp families) was benchmarked against `10,000` length-matched `M4+` corpora and `10,000` plain-English `G14` corpora (`p = (1 + #{sim ≥ obs}) / 10001` reported to 4 decimals).

| `n`-gram | **Token (`n=156`)** Obs \| `M4+` mean (`p`) \| `G14` mean (`p`) | **Type (`n=114`)** Obs \| `M4+` mean (`p`) \| `G14` mean (`p`) | **Non-Stamp Type (`n=93`)** Obs \| `M4+` mean (`p`) \| `G14` mean (`p`) | Real Corpus Types Containing `n`-gram |
| :---: | :---: | :---: | :---: | :--- |
| **`CB`** | **`25`** \| `0.06` (`0.0001`) \| `0.14` (`0.0001`) | **`5`** \| `0.04` (`0.0001`) \| `0.11` (`0.0001`) | `0` \| `0.03` (`1.0000`) \| `0.09` (`1.0000`) | `nCBE, nCBEXL, nCBRTSE, RCBRnE, RCBRnSE` |
| **`RCB`** | **`6`** \| `0.00` (`0.0001`) \| `0.01` (`0.0001`) | **`2`** \| `0.00` (`0.0001`) \| `0.01` (`0.0001`) | `0` \| `0.00` (`1.0000`) \| `0.01` (`1.0000`) | `RCBRnE, RCBRnSE` |
| **`WLD`** | **`13`** \| `0.02` (`0.0001`) \| `0.04` (`0.0001`) | **`3`** \| `0.01` (`0.0001`) \| `0.03` (`0.0001`) | `0` \| `0.01` (`1.0000`) \| `0.02` (`1.0000`) | `WLD, WLD'S, NEWLD` |
| **`RCM`** | **`2`** \| `0.09` (`0.0044`) \| `0.14` (`0.0092`) | **`2`** \| `0.08` (`0.0025`) \| `0.12` (`0.0056`) | `0` \| `0.06` (`1.0000`) \| `0.08` (`1.0000`) | `nRCmSP, XLRCmSP` |
| **`MSP`** | **`2`** \| `0.22` (`0.0176`) \| `0.07` (`0.0028`) | **`2`** \| `0.17` (`0.0126`) \| `0.05` (`0.0014`) | `0` \| `0.13` (`1.0000`) \| `0.04` (`1.0000`) | `nRCmSP, XLRCmSP` |
| **`RC`** | **`9`** \| `1.49` (`0.0001`) \| `3.89` (`0.0165`) | **`5`** \| `1.15` (`0.0072`) \| `2.94` (`0.1758`) | `1` \| `0.86` (`0.5859`) \| `2.26` (`0.8976`) | `RCBRnE, RCBRnSE, nRCmSP, XLRCmSP`, *`nTSRCROnE`* |
| **`SP`** | `5` \| `5.59` (`0.6580`) \| `2.55` (`0.1147`) | `5` \| `4.24` (`0.4165`) \| `1.91` (`0.0464`) | `3` \| `3.26` (`0.6391`) \| `1.50` (`0.1892`) | `nRCmSP, XLRCmSP`, *`LSPnSE, SPRKSE, nGSPSE`* |
| **`CM`** | `2` \| `1.87` (`0.5595`) \| `2.20` (`0.6496`) | `2` \| `1.43` (`0.4232`) \| `1.64` (`0.4910`) | `0` \| `1.12` (`1.0000`) \| `1.29` (`1.0000`) | `nRCmSP, XLRCmSP` |
| **`MS`** | `3` \| `5.61` (`0.9248`) \| `1.77` (`0.2618`) | `3` \| `4.26` (`0.8023`) \| `1.34` (`0.1506`) | `1` \| `3.29` (`0.9650`) \| `1.04` (`0.6519`) | `nRCmSP, XLRCmSP`, *`BNMSE`* |

**Key Structural Takeaways from Part 1:**
- **100% Stamp Containment:** Every statistically anomalous consonant cluster (`CB, RCB, WLD, RCM, MSP`, plus `RC` vs. `M4+`) vanishes completely once the `6` structural stamp families are removed (`type_nostamp`: `0` hits for `CB, RCB, WLD, RCM, MSP, CM`; `1` ordinary hit for `RC` [`nTSRCROnE`] and `MS` [`BNMSE`]; `3` ordinary hits for `SP` [`LSPnSE, SPRKSE, nGSPSE`]; **all `9` non-stamp `p ≥ 0.189`**).
- **Important Baseline Distinction (`RC` & `SP`):** `RC` (`5` types) is enriched over `M4+` (`1.15, p = 0.0072`) because `M4+` reflects Ricky's tilted consonant marginal (`R` skewed to word-final, `C` depressed relative to `K`), whereas in plain-English `G14` `5` `RC` types is unremarkable (`2.94, p = 0.1758`). Conversely, `SP` (`5` types) is unremarkable in `M4+` (`4.24, p = 0.4165`) and only borderline in plain-English `G14` (`1.91, p = 0.0464`). What is genuinely rare against **both** nulls simultaneously are the **trigrams `RCB` (`p = 0.0001`), `WLD` (`p = 0.0001`), `RCM` (`p = 0.0025–0.0056`), and `MSP` (`p = 0.0014–0.0126`)**, plus the **`CB` bigram (`p = 0.0001`)**.

---

## 2. Part 2 — Complete `6`-Stamp Taxonomy (`55` Unique Tokens = `31.2%` of Corpus)

Across all `176` alphabetic tokens on `L01–L31`, **`55` unique tokens (`31.2%`)** belong to the `6` structural code-stamps (`58` total family memberships due to **`3` exact cross-family compounds/bridges**: `L08 nCBRTSE` [`nCBE* ∩ RCBRn*`], `L17 XLRCmSP` [`XL* ∩ RCmSP*`], and `L18 nCBEXL` [`nCBE* ∩ XL*`]). *(Note on `H87` reconciliation: `H87` placed `XLYPPIY` in `ALL_CODE` rather than `XL*` and counted `nCBEXL` solely under `nCBE*`; here all `10` `X`-bearing stamp tokens—including `XLYPPIY`, `nCBEXL`, `XLRCmSP`—are explicitly enumerated and cross-indexed so every subtotal reconciles to the exact token.)*

### 2A. Master Structural, Distributional & Physical Comparison Table

| Stamp Family | `n` (Types) | Sittings (`P1 / S1 / S2 / S3`) | Mode (`A / B`) | Mean `relpos` (Clause Slot) | Line-Init / Final / Pre-`)` / In-Paren | Cross-Stamp Compounds | `H64` Ink Contacts (`base 5.02%`) | `H58` / `H60` Physical Signature |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`RCmSP*`** | **`2`** (`2`) | `1 / 1 / 0 / 0` | **`2 / 0`** (`100% A`) | **`0.22`** *(early)* | `0 / 0 / 0 / 1` | **`2 / 2`** (`n-`, `XL-`) | `0 / 11` (`0.0%`) | `L12` detached `n\|R` (`+10 px, z=+1.70`); `L17` fused `XL\|RCmSP` (`+9 px, z=-0.28`); `2/2` rounded `m` |
| **`PRSE*`** | **`6`** (`2`) | `6 / 0 / 0 / 0` | **`6 / 0`** (`100% A`) | **`0.42`** *(early-mid)* | `1 / 1 / 0 / 3` | `0 / 6` *(only `n-` on L02)* | **`3 / 19` (`15.8%`)** | Looped-knot `R` automatization (`H58`: pooled w/ `RCBRn*` `16/18 = 88.9%`, `p=1.48e-5`) |
| **`WLD*`** | **`13`** (`3`) | `9 / 3 / 0 / 1` | **`13 / 0`** (`100% A`) | **`0.51`** *(medial)* | `1 / 0 / 0 / 3` | `1 / 13` (`NEWLD`) | **`4 / 29` (`13.8%`)** | `100%` rounded `w`; `4/13` left-stem motor restarts (`#133, p=4.74e-4`); `L17 NE\|WLD -1.0 px` fused |
| **`RCBRn*`** | **`8`** (`4`) | `5 / 0 / 2 / 1` | **`6 / 2`** *(ONLY bridge!)* | **`0.64`** *(mid-late)* | `0 / 2 / 0 / 1` | `1 / 8` (`nCBRTSE`) | `2 / 45` (`4.4%`) | Looped-knot `R` automatization (`H58`); `L22` physically split `WSRE\|BRnSE` (`+13 px, #149`) |
| **`nCBE*`** | **`19`** (`3`) | `14 / 2 / 0 / 3` | **`19 / 0`** (`100% A`) | **`0.76`** *(late-close)* | `0 / 9 / 7 / 9` | `2 / 19` (`nCBEXL`, `nCBRTSE`) | `1 / 62` (`1.6%`) | Detached `n-` (`+10.0 px, ratio +0.606`); `WLD→nCBE` `8×` (`PMI=+2.45b, p=5.0e-6`, `H74`); `72.2%` boundary lock (`H81`) |
| **`XL*`** | **`10`** (`10`) | `4 / 3 / 0 / 3` | **`10 / 0`** (`100% A`) | **`0.82`** *(terminal; med `1.00`)* | `0 / 6 / 2 / 4` | **`6 / 10`** *(highest)* | `3 / 38` (`7.9%`) | `60.0%` line-final (`H81 p=0.0081`); `L27 XORL` `3/3` squeezed contacts (`H64`); `L18 nCBE\|XL +7 px` fused |

*(Note on `H58` looped-`R` discipline: `r11_allograph_census.md` established looped-knot `R` enrichment specifically for `RCBRn(S)E + (n)PRSE` [`16/18 = 88.9%` vs. `15/51 = 29.4%`, `p = 1.48e-5`] and did not separately tabulate individual `R`-ductus labels for `L12 nRCmSP` or `L17 XLRCmSP`; accordingly, no unmeasured `R`-loop value is claimed for `RCmSP*`.)*

### 2B. Exhaustive Line-by-Line Occurrence Inventory (`L01–L31`)

- **`nCBE*` (`19` tokens; `3` types):** `L03:nCBE`, `L03:nCBE`, `L04:nCBE`, `L05:nCBE`, `L06:nCBE`, `L06:nCBE`, `L07:nCBE`, `L08:nCBRTSE` *(bridge)*, `L08:nCBE`, `L09:nCBE`, `L10:nCBE`, `L11:nCBE`, `L12:nCBE`, `L13:nCBE`, `L16:nCBE`, `L18:nCBEXL` *(compound)*, `L27:nCBE`, `L29:nCBE`, `L30:nCBE`.
- **`WLD*` (`13` tokens; `3` types):** `L03:WLD`, `L04:WLD`, `L05:WLD`, `L05:WLD`, `L06:WLD`, `L06:WLD`, `L12:WLD`, `L12:WLD`, `L13:WLD'S`, `L16:WLD`, `L17:WLD`, `L17:NEWLD`, `L27:WLD`.
- **`XL*` (`10` tokens; `10` distinct types — `100%` unique realizations!):** `L03:TFXLE`, `L03:TCXL`, `L04:XLYPPIY`, `L13:TRFXL`, `L17:XLRCmSP` *(compound)*, `L17:XL`, `L18:nCBEXL` *(compound)*, `L27:XORL`, `L29:XL'R`, `L31:XDRLX`.
- **`RCBRn*` (`8` tokens; `4` types):** `L02:RCBRnSE`, `L04:RCBRnSE`, `L05:RCBRnSE`, `L07:RCBRnE`, `L08:nCBRTSE` *(bridge)*, `L22:RCBRnSE`, `L22:BRnSE`, `L28:RCBRnSE`.
- **`PRSE*` (`6` tokens; `2` types — `P1`-confined):** `L02:nPRSE`, `L03:PRSE`, `L04:PRSE`, `L09:PRSE`, `L10:PRSE`, `L11:PRSE`.
- **`RCmSP*` (`2` tokens; `2` types):** `L12:nRCmSP` *(in `(TF nRCmSP SOLE mRDE LUSE TOTE WLD n WLD nCBE)`)*, `L17:XLRCmSP` *(in `n WLD XLRCmSP NEWLD STS mE XL`)*.

### 2C. Three Structural Laws Unified by the `6`-Stamp Taxonomy

1. **Strict Mode-A Structural Partition:** `50 / 50 (100%)` occurrences of `nCBE*`, `WLD*`, `XL*`, `PRSE*`, and `RCmSP*` live in **Mode A (`P1 + Sit 1 + Sit 3`)**. Mode B (`Sit 2, L19–L26`) strips away all five Mode-A operators and retains **only** `RCBRn*` (`L22 RCBRnSE` & `BRnSE`).
2. **Productive Agglutinative Compounding Law (`9` Compound Stamp Tokens):** `TFXLE, TCXL, XLYPPIY, nCBRTSE, nRCmSP, TRFXL, XLRCmSP, NEWLD, nCBEXL`. Crucially, **`RCmSP*` never occurs bare (`0/2`)** — it participates directly in Ricky's prefix-attachment grammar (`n-` on `L12` ↔ `XL-` on `L17`), paralleling `nPRSE` (`L02`), `NEWLD` (`L17`), and `nCBEXL` (`L18`). Equally diagnostic, **`RCmSP*` rejects Ricky's `-E`/`-SE` suffix (`0/2`)**, aligning with the non-`-SE` structural operator class (`WLD`, `nCBE`, `XL`) rather than the `-SE`-suffixed lexical/bridge class (`PRSE`, `RCBRnSE`).
3. **Left-to-Right Clause-Slot Gradient (`H74` Extended):** Ordering the `6` families by mean within-line relative position reveals a monotonic left-to-right syntactic gradient: **`RCmSP* (0.22) → PRSE* (0.42) → WLD* (0.51) → RCBRn* (0.64) → nCBE* (0.76) → XL* (0.82)`**. `RCmSP*` functions as an **early/opening subject or header stamp** (slot `2/9` on `L12`, slot `3/8` on `L17`), never a line-closer (`0/2` final, `0/2` pre-`)`).

---

## 3. Part 3 — Head-to-Head Evaluation of the Three Competing Etiologies of `RCmSP`

### 3A. Targeted Generative Rarity (`10,000` `M4+` & `10,000` `G14` Corpora, `114` Types)

| Targeted Event Anywhere in a `114`-Type Corpus | `M4+` Probability | Plain-English `G14` Probability |
| :--- | :---: | :---: |
| At least `1` type contains exact contiguous **`RCMSP`** | **`0.00030`** (`3 / 10,000`) | **`0.00020`** (`2 / 10,000`) |
| At least `1` type contains exact **`RCM`** | `0.0718` (`7.2%`) | `0.1105` (`11.1%`) |
| At least **`2` distinct types** contain **`RCM`** *(observed: `nRCmSP, XLRCmSP`)* | **`0.00180`** (`18 / 10,000`) | **`0.00500`** (`50 / 10,000`) |
| At least **`5` distinct types** contain **`RC`** *(observed: `5` types)* | **`0.00570`** (`57 / 10,000`) | `0.1753` (`17.5%`) |

### 3B. Etiology 1 — Personal/Family Initials (`R.C.M. Sp[arks]`) & Look-Elsewhere Persona Null (`50,000` Personas on the REAL Corpus)

To test `RCmSP = R.C.M. Sp[arks]` (*Ricky C. McCormick* + his mother *Frankie Sparks*'s surname; `K = 4` close family/associate/employer surnames: *Sparks* [mother], *Jones* [family], *Knox* [associate Gregory Knox], *Hamdallah* [Amoco employers]) with **zero confirmation bias**, we drew `50,000` synthetic personas `(First, Middle, Last)` plus `K ∈ {4, 10, 20}` random family/associate surnames from `9,766` capitalized proper-noun entries in `en-US.dic`, under **both** (a) Uniform sampling and (b) **US Census / SSA first-initial frequency weighting** (giving common US initials like `J, M, S, C, R, D, A, B` their realistic high baseline rates), and evaluated exact matches directly against the **real** Ricky McCormick corpus (`114` types).

| Look-Elsewhere Event Tested on the REAL Corpus | Ricky (`K=4`: *Sparks, Jones, Knox, Hamdallah*) | Uniform `en-US` (`K=4 / 10 / 20`, `N=50k`) | **US-Initial-Weighted (`K=4 / 10 / 20`, `N=50k`)** | Interpretation |
| :--- | :---: | :---: | :---: | :--- |
| **`ini3 ≥ 1`:** Own 3 initials (`FML`) in `≥ 1` type (`RCM`) | **True** | `2.79% / 2.72% / 2.84%` | `3.57% / 3.93% / 3.85%` | **Unimpressive alone** (~1 in 26 personas match!) |
| **`ini3 ≥ 2`:** Own 3 initials (`FML`) in `≥ 2` distinct types | **True** | `0.58% / 0.50% / 0.57%` | `0.83% / 0.96% / 0.84%` | Mildly rare (~1 in 110 personas) |
| **`ini3 + a2 ≥ 1`:** `FML + assoc[:2]` in `≥ 1` type (`RCmSP`) | **True** | **`0.00018 / 0.00046 / 0.00110`** | **`0.00026 / 0.00080 / 0.00148`** | **Rare even at `K = 20` (~1 in 675 to 1 in 3,850)** |
| **`ini3 + a2 ≥ 2`:** `FML + assoc[:2]` in `≥ 2` distinct types | **True** | **`0.00000 / 0.00002 / 0.00006`** | **`0.00000 / 0.00008 / 0.00018`** | **Very rare (`0 / 50,000` at `K = 4`)** |
| **`any_ini2/3 + a2` (Adversarial Broad):** ANY of `FM, FL, FML` + ANY `assoc[:2]` | **True** | `1.35% / 3.38% / 6.30%` | **`1.80% / 4.59% / 8.31%`** | **Crucial caution:** loose 2-initial + 20-name fishing hits `~1 in 12`! |
| **`assoc_C4`:** Any associate's 4-cons skeleton (`SPRK` in `L23 SPRKSE`) | **True** | `1.60% / 4.16% / 8.38%` | `1.91% / 4.45% / 9.09%` | Unimpressive alone at `K = 10–20` |
| **`SAME_both`:** **SAME** associate hits BOTH `FML + a[:2]` (`RCmSP`) AND `cskel[:4]` (`SPRKSE`) | **True** *(Sparks)* | **`0.000000` (`0 / 50k` all `K`)** | **`0.000020` (`1 / 50k` all `K`)** | **Striking joint coincidence (`~1 in 50,000`)** |
| **`ini2 + a3`:** `FM + assoc_cskel[:3]` (`RC + BRN` for *Barnes*) | **True** *(if incl. Barnes)* | `0.00018 / 0.00054 / 0.00140` | `0.00036 / 0.00092 / 0.00184` | Rare, *but post-hoc expansion to hospital name* |

*(Supplementary `10,000`-persona run in `h90.py` restricting to all-consonant initials [`n = 6,175`] gave matching `P(E1: RCM) = 0.0293`, `P(E2: RC in ≥ 5 types) = 0.0575`, `P(E3: RCM+SP) = 0.00032`, `P(E1 & E2 & E3) = 0.00000`.)*

**Disciplined Anti-Confirmation-Bias Critique of Etiology 1:**
1. **Post-hoc discovery:** `R.C.M. Sp[arks]` was identified *after* `H87` surfaced `RCmSP`, not pre-registered before reading the corpus; biographical lookup naturally spans people, hospitals (*Barnes-Jewish*), employers (*Amoco*), and places (*Mississippi*, *Orlando*, *St. Charles*), inflating effective `K`.
2. **Prefix-grammar tension:** Why would Ricky attach his Mode-A clitic `n-` (`L12 nRCmSP`) and terminal/compound operator `XL-` (`L17 XLRCmSP`) directly in front of `R.C.M. Sp[arks]`, and place it inside `NOTES Box 1` (`L17`, the `ALPNTE` asthma-inhaler zone) as well as `P1 L12` (`SOLE mRDE LUSE TOTE WLD n WLD nCBE`)? A diary/life-record personal-or-family tag (*"Ricky C. McCormick — Sparks [mother/home/personal note]"*) is coherent, yet **`RC` + `mSP` (*Mississippi*)** cannot be completely excluded on morphological grounds alone (`mSP` = unique 85k skeleton match to *Mississippi*, `stlouis_local_r2.md` §2).
3. **Verdict:** **Statistically the strongest surviving etiology (`p ≈ 2.6 × 10⁻⁴` at `K = 4`, `2.0 × 10⁻⁵` jointly with `L23 SPRKSE`), but strictly UNPROVEN (`Tier-2/3` personal-tag hypothesis)** pending an external Ricky McCormick writing exemplar.

### 3C. Etiology 2 — Ordinary English / AAVE Word or Multi-Word Phrase Contraction (FALSIFIED)

Exhaustive consonant-skeleton dictionary searches against both **`en-US.dic` (`~48,000` words)** and **`common_3k` (`2,958` common words)**:

| Search Scope | Target `RCMSP` | Target `XLRCMSP` |
| :--- | :--- | :--- |
| **`1`-word exact (`en-US.dic`)** | **`0` hits** (`[]`) | **`0` hits** (`[]`) |
| **`1`-word `ed ≤ 1` (`en-US.dic`)** | **`1` hit:** `RCMP` *(Royal Canadian Mounted Police — irrelevant)* | **`0` hits** (`[]`) |
| **`2`-word exact (`common_3k × common_3k`)** | **`0` hits** (`[]`) | **`0` hits** (`[]`) |
| **`2`-word exact (`en-US.dic × en-US.dic`)** | **`0` hits** for `R+CMSP`, `RC+MSP`, `RCMS+P`; only `1` archaic-botanical split for `RCM+SP` (**`RACEME` + `ASP/ASAP/SOUP/...`**) | **`0` hits** |
| **`2`-word `ed == 1` (`common_3k × common_3k`)** | `24` skeleton pairs (`49` word pairs) — all semantically incoherent (`RACE/RICE + MASS/MESS/MISS/MOST/MUST/MAP/MASK/MUSIC/SOUP`, `AIR/EAR + CAMP`, `ARM/ROOM + SOUP`) | **`0` hits** |
| **`3`-word exact (`common_3k³`)** | Only nonsensical triples (`AIR/EAR + COME + SOUP`, `RACE/RICE + AIM/AM/ME + SOUP`, `RACE/RICE + MOUSE/MS + PIE/UP`) | — |

**Verdict on Etiology 2:** **FALSIFIED.** `RCmSP` is not an ordinary English or AAVE single word, two-word contraction, or three-word phrase.

### 3D. Etiology 3 — Own-Corpus Graphomotor Bigram Recombination (`RC` + `mSP`) (FALSIFIED AT BIGRAM LEVEL; CONVERGES ON CHUNK SPLICE)

To test whether `RCmSP` arose merely by recombining Ricky's own high-frequency consonant bigrams (`RC, CM, MS, SP`), we removed both `RCmSP` tokens (`L12 nRCmSP`, `L17 XLRCmSP`) and scored `RCMSP` under a Laplace-smoothed (`α = 0.5`) leave-one-out (`LOO`) own-corpus consonant bigram model vs. `M4+` English bigrams, benchmarking against all `54` other `C ≥ 4` token types in the corpus (each scored LOO):

- **Sub-bigram counts in the remaining corpus (excluding `nRCmSP` & `XLRCmSP`):**
  - `RC`: **`7` tokens** (`RCBRnE, RCBRnSE, nTSRCROnE`)
  - **`CM`: `0` tokens (`[]`)** — *complete bigram gap!*
  - `MS`: **`1` token** (`BNMSE`)
  - `SP`: **`3` tokens** (`LSPnSE, SPRKSE, nGSPSE`)
- **LOO Likelihood Ratio Test:**
  - `log P_own(RCMSP) = -14.82` vs. `log P_M4+(RCMSP) = -12.72` → **per-char `LLR (own − English) = -0.420 nats`**.
  - **Rank among all `55` `C ≥ 4` token types (higher = more own-repertoire-like):** **`44 / 55` (bottom 20%!)**.
  - **Contrast with true own-repertoire motor compounds (Top 5 of 55):**
    1. `nCBEXL` (`+2.431 nats/ch`)
    2. `TFXLE` (`+2.220 nats/ch`)
    3. `TCXL` (`+1.708 nats/ch`)
    4. `nCBRTSE` (`+1.547 nats/ch`)
    5. `NOPFSE` (`+1.348 nats/ch`)
- **Verdict on Etiology 3:** **FALSIFIED as smooth character-bigram recombination** (`CM = 0`, rank `44/55` — completely unlike Ricky's true graphomotor hybrids `nCBEXL` and `nCBRTSE`). The sharp zero-count seam at `C|m` is, however, naturally explained by a **two-chunk morphological/abbreviation boundary** (`RC | mSP` [*Ricky C. + Mississippi/MSP*] or `RCM | SP` [*Ricky C. McCormick + Sparks*]), which **converges directly on Etiology 1** rather than blind motor drift.

---

## 4. Synthesis: Where `H90` Leaves the `6`-Stamp Architecture

1. **Closed Stamp Inventory:** Combining `H87` (`0` hidden fuzzy `L ≥ 3` roots beyond `CORE_5 + RCmSP`) and `H90` (`0` residual `n`-gram enrichment once the `6` stamp families are removed, `all p ≥ 0.189`), Ricky's recurring structural stamp lexicon across both pocket sheets is now **exhaustively bounded to exactly `6` families (`55` unique tokens = `31.2%` of the corpus)**: **`nCBE*` (`19`), `WLD*` (`13`), `XL*` (`10`), `RCBRn*` (`8`), `PRSE*` (`6`), and `RCmSP*` (`2`)**.
2. **Honest Epistemic Boundary:** Both `RCBRnSE` and `RCmSP` share an anomalous `RC-` onset (`M4+ p = 0.0072`) absent from ordinary non-stamp words (`1/93`, `p = 0.586`), and `RCmSP` resists both English/AAVE phrase decoding (`0` plausible hits) and smooth own-corpus bigram drift (`CM = 0`, rank `44/55`). Its alignment with **`R.C.M. Sp[arks]`** (`p = 0.00026` US-weighted `K = 4`; `p = 2.0 × 10⁻⁵` jointly with `L23 SPRKSE`) is the **single strongest surviving personal-tag hypothesis**, yet remains **post-hoc and unprovable without an external Ricky McCormick writing exemplar** — preserving full zero-overclaim discipline.
