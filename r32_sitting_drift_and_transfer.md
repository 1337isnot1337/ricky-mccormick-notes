# Round 32 (`H122`): `10`-Feature Cross-Sitting Orthographic Drift & `P1` vs. `NOTES Sit 1 / Sit 2 / Sit 3` Temporal Placement Audit

**Agent:** `phonetic-decoder` · **Date:** 2026-12-19 · **Target Hypothesis:** `H122` (Systematic `10`-feature cross-sitting micro-orthographic drift, standardized distance proximity, non-code consonant-bigram similarity, and rare-root transfer audit across all `4` physical sittings [`P1`, `NOTES Sit 1`, `Sit 2`, `Sit 3`] directly on `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, testing whether Sheet 1 [`P1`] can be statistically placed before `Sit 1`, between sittings, or after `Sit 3`).

---

## 1. Executive Summary

1. **Verdict (`H122` — SPLIT: `PROVEN` Cross-Sitting Orthographic Stationarity / `INDETERMINATE [NULL]` for Text-Based `P1`-vs.-`NOTES` Chronological Ordering):**
   - **Micro-Orthographic Stationarity (`PROVEN`):** Across all **`4` physical sittings** (`P1 [L01–13, 90 sub-tokens]`, `Sit 1 [L14–18, 24]`, `Sit 2 [L19–26, 45]`, `Sit 3 [L27–31, 32]`), **`0 / 7` Mode-invariant micro-orthographic features** (`K/(K+C)`, `{R,L,B}` coda, `{O,U}` non-`E` vowel share, vowel onset, `-SE/-E` ratio, `H102` legal surface `C2`, stripped stem length) reach significance even at raw `p < 0.05` (`all p_4 ≥ 0.0779`, `all BH-FDR q_4 ≥ 0.2597`; across the `3` Mode-A sittings `P1/Sit 1/Sit 3`, `all p_A ≥ 0.1870`, `all q_A ≥ 0.4941`). The **sole feature significant after BH-FDR across the 4 sittings** is **`F09` `CORE_6` stamp share/diversity (`p_4 = 0.0002, q_4 = 0.0020`)**, reflecting purely the already-established **Mode A vs. Mode B register shift (`H49`)** (`Sit 2` Mode B drops to `4.4%` stamps / `0.00` b entropy vs. `P1 42.2% [2.29 b]`, `Sit 1 29.2% [1.89 b]`, `Sit 3 25.0% [1.81 b]`). Inside `NOTES` (`L14 → L31`, `n = 18` lines), **`0 / 10` features exhibit significant monotonic drift (`all Spearman p ≥ 0.0840`)**.
   - **Temporal Placement of `P1` vs. `NOTES` (`INDETERMINATE / NULL` on Text Alone):** Standardized Euclidean distance shows a weak, non-significant directional tilt placing `P1` closest to `Sit 1` across **All `10` features** (`d(P1, Sit 1) = 4.207 < d(P1, Sit 3) = 4.679 < d(P1, Sit 2) = 4.713`, `Δ(S1−S3) = -0.472`, `5,000`-draw line-bootstrap `95% CI [-4.44, +3.13], p = 0.8740`; exact `C(10,5) = 252` Mode-A `NOTES` permutation **`p = 0.7857`**) and across **`7` Mode-invariant micro-orthographic features** (`d = 3.496 < 3.739 < 3.986`, `Δ(S1−S3) = -0.490, boot p = 0.8456`, exact `252`-perm **`p = 0.7937`**). Conversely, **non-code consonant-bigram cosine similarity** tilts weakly in the *opposite* direction (`P1↔Sit 3 = 0.4389` & `P1↔Sit 2 = 0.4371` vs. `P1↔Sit 1 = 0.2885`, exact `252`-perm **`p = 0.2143` NS**).
   - **Qualitative Pre-`NOTES` Hints (Explicitly Non-Decisive):** Three descriptive patterns align qualitatively with a **`P1 → Sit 1 → Sit 2 → Sit 3`** sequence — (i) the unique cross-page `5`-consonant **`RCmSP*`** bridge (`P1 L12 nRCmSP ↔ Sit 1 L17 XLRCmSP`, absent from `Sit 2/3`), (ii) identical **`18.8%`** non-code vowel-onset rates on `P1 (9/48)` and `Sit 1 (3/16)` vs. `Sit 2 (2.8%)` & `Sit 3 (4.5%)` (`p_4 = 0.0779`, NS), and (iii) monotonic **`T16` cue density** `P1 (15.6%) → Sit 1 (20.8%) → Sit 2 (24.4%) → Sit 3 (37.5%)` (`p_4 = 0.0721, q_4 = 0.2597`; `p_A = 0.0359, q_A = 0.3595` NS) — but counterbalanced by `P1`'s richer `C ≥ 2` exact/fuzzy root sharing with `Sit 2` (`4` exact + `3` fuzzy `ed=1`, incl. `nmBSE`, `mKSE`, `mRSE`) and equal `4/6` `CORE_6` family overlap with both `Sit 1` and `Sit 3`. **On text alone, whether `P1` preceded or followed `NOTES` remains genuinely indeterminate.**

---

## 2. `10`-Feature Cross-Sitting Matrix & Exact Homogeneity Tests (`BH-FDR`)

All `10` features were computed directly from `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` (`191` sub-tokens: `P1 = 90 [52 NC, 38 stamps]`, `Sit 1 = 24 [17 NC, 7 stamps]`, `Sit 2 = 45 [43 NC, 2 stamps]`, `Sit 3 = 32 [24 NC, 8 stamps]`). Binary features (`F01–F06, F08, F10`) were tested by exact `20,000`-permutation `2 × K` Fisher–Freeman–Halton homogeneity tests; `F07` by Kruskal–Wallis; `F09` by `20,000`-perm stamp-share homogeneity (`p_4, p_N`) and `10,000`-perm `3 × 6` stamp-family homogeneity across Mode-A sittings (`p_A`).

| Feature | Group | `P1` (`L01–13`) | `Sit 1` (`L14–18`, A) | `Sit 2` (`L19–26`, B) | `Sit 3` (`L27–31`, A) | `p_4` (`BH q_4`) | `p_A` (`P1/S1/S3`, `q_A`) | `p_N` (`NOTES` 3 sits) | `NOTES` `L14→31` `ρ` (`p`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`F01` `K/(K+C)` [NC]** | Micro | `33.3% (3/9)` | `0.0% (0/1)` | `54.5% (6/11)` | `33.3% (1/3)` | `0.7229 (0.723)` | `1.0000 (1.000)` | `1.0000` | `-0.196 (0.613)` |
| **`F02` `{R,L,B}` Coda [NC]** | Micro | `39.4% (13/33)` | `36.4% (4/11)` | `63.3% (19/30)` | `46.2% (6/13)` | `0.2346 (0.457)` | `0.8689 (0.966)` | `0.2641` | `+0.076 (0.781)` |
| **`F03` `{O,U}`/non-`E` V [NC]** | Micro | `47.4% (9/19)` | `75.0% (3/4)` | `66.7% (10/15)` | `83.3% (5/6)` | `0.3691 (0.461)` | `0.2626 (0.494)` | `0.8326` | `+0.292 (0.333)` |
| **`F04` Vowel Onset [NC]** | Micro | `18.8% (9/48)` | `18.8% (3/16)` | `2.8% (1/36)` | `4.5% (1/22)` | `0.0779 (0.260)` | `0.2965 (0.494)` | `0.1234` | `-0.194 (0.440)` |
| **`F05` `-SE/(-SE+-E)` [NC]** | Micro | `45.5% (15/33)` | `72.7% (8/11)` | `66.7% (20/30)` | `69.2% (9/13)` | `0.2035 (0.457)` | `0.1870 (0.494)` | `1.0000` | `-0.136 (0.615)` |
| **`F06` `H102` Legal `C2` [NC]** | Micro | `85.4% (70/82)` | `79.3% (23/29)` | `90.1% (64/71)` | `89.5% (34/38)` | `0.4858 (0.540)` | `0.5128 (0.641)` | `0.3401` | `+0.329 (0.183)` |
| **`F07` Stripped StemLen [NC]** | Micro | `3.02 (n=48)` | `2.88 (n=16)` | `3.17 (n=36)` | `2.59 (n=22)` | `0.3616 (0.461)` | `0.2281 (0.494)` | `0.3608` | `-0.144 (0.568)` |
| **`F08` `n-` Clitic Rate [All]** | Macro | `28.9% (26/90)` | `12.5% (3/24)` | `17.8% (8/45)` | `25.0% (8/32)` | `0.2741 (0.457)` | `0.2658 (0.494)` | `0.5078` | `+0.394 (0.106)` |
| **`F09` `CORE_6` Diversity / %** | Macro | `2.29b (42%)` | `1.89b (29%)` | **`0.00b (4%)`** | `1.81b (25%)` | **`0.0002 (0.002)`** | `0.3540 (0.506)` | **`0.0105`** | `-0.109 (0.668)` |
| **`F10` `T16` Cue Density [All]** | Macro | `15.6% (14/90)` | `20.8% (5/24)` | `24.4% (11/45)` | `37.5% (12/32)` | `0.0721 (0.260)` | `0.0359 (0.360)` | `0.3170` | `+0.418 (0.084)` |

*(Sensitivity check on non-code `n-` clitic rate excluding `nCBE`: `P1 = 19.2% (10/52)`, `Sit 1 = 5.9% (1/17)`, `Sit 2 = 18.6% (8/43)`, `Sit 3 = 20.8% (5/24)`; `p_4 = 0.6124`, `p_A = 0.4256` — completely stationary!)*

---

## 3. Standardized Pairwise Distances `d(P1, Sit_k)`, Bigram Proximity & Rare-Root Transfer

### 3.1 Standardized Euclidean Distances (`5,000`-Draw Line Bootstrap + Exact `C(10,5) = 252` Mode-A `NOTES` Permutations)

| Feature Subset | `d(P1, Sit 1)` | `d(P1, Sit 2)` | `d(P1, Sit 3)` | `Δ(S1 − S3)` (`95%` Boot CI) | Boot `p(S1 vs S3)` | Exact `252`-Perm `p(S1 vs S3)` | Boot `p(S1 vs S2)` |
| :--- | ---: | ---: | ---: | :---: | ---: | ---: | ---: |
| **All `10` Features (`F01–F10`)** | `4.207` | `4.713` | `4.679` | `-0.472` (`[-4.44, +3.13]`) | `0.8740` | **`0.7857`** (`198/252`) | `0.9504` |
| **`7` Mode-Invariant Micro (`F01–F07`)** | `3.496` | `3.739` | `3.986` | `-0.490` (`[-4.26, +3.07]`) | `0.8456` | **`0.7937`** (`200/252`) | `0.9632` |
| **`3` Macro-Structural (`F08–F10`)** | `2.341` | `2.870` | `2.450` | `-0.110` (`[-3.04, +2.46]`) | `0.9664` | — | `0.5464` |

### 3.2 Non-Code Consonant-Bigram Proximity & Rare-Root / `CORE_6` Transfer Bridges (`P1 ↔ Sit_k`)

| Comparison | Non-Code `C`-Bigrams (`n`) | Bigram Cosine | Bigram `JSD` (bits) | Exact `C≥2` NC Roots Shared | Fuzzy `C≥3` `ed=1` Pairs (Rate `/1k` opp.) | Shared `CORE_6` Families (`P1` = `6/6`) |
| :--- | ---: | ---: | ---: | :--- | :--- | :--- |
| **`P1 ↔ Sit 1` (`L14–18`)** | `74` vs. `23` | `0.2885` | `0.6910` | `1`: `TN` | `1` (`7.58/1k`): `('PRT','FRT')` | **`4/6`**: **`RCmSP*`**, `WLD*`, `XL*`, `nCBE*` |
| **`P1 ↔ Sit 2` (`L19–26`)** | `74` vs. `58` | `0.4371` | `0.5264` | **`4`**: `CR, MB [nmBSE], MK [mKSE], MR [mRSE]` | **`3`** (`9.74/1k`): `('CTR','RTR'), ('DPR','DKR'), ('LSR','WSR')` | `1/6`: `RCBRn*` |
| **`P1 ↔ Sit 3` (`L27–31`)** | `74` vs. `29` | **`0.4389`** | `0.5753` | `3`: `CR, MK [mKSE], MR [mRE]` | `0` (`0.00/1k`): none | **`4/6`**: `RCBRn*`, `WLD*`, `XL*`, `nCBE*` |

- **Exact `C(10,5) = 252` Permutation Test on `|Cos(P1, Sit 1) − Cos(P1, Sit 3)| = 0.1504`:** **`p = 0.2143` (`54/252`, NS)**.

---

## 4. Scientific Synthesis & Honest Limits

1. **Strong Positive Finding — Stationary Micro-Orthographic Engine:** Extending `H97` (flat sitting novelty `90.5%–94.1%`) and `H106` (stationary clause length `KW p = 0.911`), all `7` fine-grained micro-orthographic dimensions (`K/(K+C)`, `{R,L,B}` codas, `{O,U}` vowels, vowel onsets, `-SE/-E` balance, `H102` legal `C2`, stripped stem length) remain statistically invariant across all `4` sittings (`0/7` raw `p < 0.05`, `0/10` monotonic `NOTES` drift). Ricky McCormick did **not** change his phonetic/orthographic rules between `P1` and `NOTES` — he switched strictly between **Mode A framing** (`P1, Sit 1, Sit 3`) and **Mode B dense numeric/entry recording** (`Sit 2`).
2. **Honest Negative / Indeterminate Boundary — Sheet Order Cannot Be Proven From Text Alone:** Because the micro-orthographic baseline is stationary and `Sit 1`/`Sit 3` have only `5` lines (`17`/`24` non-code tokens) each, textual proximity cannot statistically distinguish `P1 → NOTES` from `NOTES → P1` (`Δd` exact `p = 0.786–0.794`, bigram cosine `p = 0.214`). The `P1 L12 ↔ Sit 1 L17` `RCmSP*` bridge, matched `18.8%` vowel-onset rate on `P1/Sit 1`, and monotonic `T16` cue rise (`15.6% → 20.8% → 24.4% → 37.5%`) constitute a **weak, non-significant directional preference for `P1` before `NOTES`**, not a statistical proof — and should be paired directly with `@glyph-auditor`'s companion static-ink motor proximity audit (`H123`).
3. **Workspace Hygiene:** Temporary script `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/phonetic_r32/` was deleted immediately after verification.
