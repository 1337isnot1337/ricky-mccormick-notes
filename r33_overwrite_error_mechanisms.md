# Round 33 (`H125`): Overwrite & Self-Correction Mechanism Forensics — Five Pre-Registered `10,000`-Permutation Tests on Static 2D Ink Morphology (`Q = 6.67`)

**Agent:** `glyph-auditor` · **Date:** 2026-12-19 · **Target Hypothesis:** `H125` (Testing the physical, visual, structural, and cognitive mechanisms driving all `18` `H56` overwritten letter tokens [`19` overwritten letters + `1` overwritten digit = `20` overwritten glyph sites, plus `3` structural/marginal marks: `P1 L02` blot, `P1 L01 -m-`, `P1 L01 ((ACSm)))`] across `P1` and `NOTES` via `5` pre-registered `10,000`-permutation tests).

> **Forensic Photocopy Standard (`#320` / `H92` / `ANSI/ASB Standard 070-22`):** All physical measurements below evaluate strictly **static 2D ink geometry** (bounding box `(x0, y0, x1, y1)`, ink pixel area, dark-core `min` / `p05` gray intensity, distance-transform stroke-width proxy `sw85`, and `H119` `24 × 24` `S_ANI` / `S_ISO` template NCC) on the March 29, 2011 raw FBI master scans (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg` and `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg`). Zero stroke-direction, crossing-order, or return-pass timing claims are made.

---

## 1. Executive Verdict (`H125` — PROVEN GRAPHOMOTOR ONSET & VISUAL-NEIGHBORHOOD DISAMBIGUATION [`3 / 5` TESTS PASS `BH-FDR q ≤ 0.018`]; ZERO LEXICAL-ENTROPY, STAMP, MODE, OR SITTING BIAS)

Auditing all **`20` overwritten glyph sites** (`19` overwritten letters across the `18` `H56` `YES_LETTER_*` tokens [`L06 WLD` overwrites both `L` and `D`] plus `1` overwritten digit `L23 [3/8]6`, alongside `3` structural/marginal marks; note `L25 nCUTCTRS` shows `0` overwrites—the `nBSE` overwrite sits on `L26` [`OW19`]):

1. **Quantitative Static 2D Ink Verification (`n = 19` DP-Aligned Overwrite Sites vs. Same-Line Non-Overwritten Median):**
   - Overwritten glyphs exhibit **`2.12×` larger static ink area (`med 348 px²` vs. `164 px²`, paired Wilcoxon `p = 3.81 × 10⁻⁶`)**, **`1.34×` wider dark ink core (`sw85 = 6.00 px` vs. `4.47 px`, paired Wilcoxon `p = 0.0002`)**, and darker `p05` gray intensity (`0.0` vs. `2.0`, `p = 0.0461`), objectively validating `H56`'s visual census without invoking stroke order.
2. **Summary of All `5` Pre-Registered `10,000`-Permutation Tests (`BH-FDR` Across `5` Test Families):**
   - **Test 1 — Optical-Twin Disambiguation (`H119` `S_ANI` / `S_ISO`): PROVEN (`perm p = 0.0039`, `q_BH = 0.0098`)** — Overwritten target letters (`n = 19`) sit in significantly more optically crowded `H119` neighborhoods (`top3_S_ANI = 0.8375 vs 0.8089, d = +0.61, p = 0.0039`; `mean_S_ANI = 0.6596 vs 0.6149, d = +0.59, p = 0.0043`; `max_S_ISO = 0.8772 vs 0.8565, d = +0.54, p = 0.0091`), and the `36` plausible visual rival pairs across overwrite sites have extreme optical similarity (`S_ANI med = 0.831 vs all-276 0.616, MW p = 1.00 × 10⁻¹¹`). *Honest caveat:* Removing `D` (`rank 4/24`) and `W` (`rank 9/24`) leaves `9` non-`D/W` targets trending positive (`d = +0.32..+0.44`, `max_ISO p = 0.0894`), showing optical-twin disambiguation operates **jointly with** `H56`'s `D+W` motor-reinforcement habit (`10/19 = 52.6%`), not independently of it.
   - **Test 2 — Local Entropy & Mode (`H63` / `H49`): NULL ON LEXICAL ENTROPY & MODE (`p = 0.778` / `p = 0.795`)** — Overwritten tokens do **not** have higher `H63` lexical entropy (`3.806 b vs 4.077 b, d = -0.24, 1-sided perm p = 0.7775`) and do **not** differ between Mode A (`16/593 = 2.70%`) and Mode B (`4/202 = 1.98%, Fisher p = 0.7953`). Raw local character bigram surprisal is elevated (`4.182 b vs 3.132 b, d = +0.75, perm p = 0.0008`), **but unigram-vs.-PMI deconfounding shows `62%` (`+0.653 b, p = 0.0250`) is simply target-letter unigram rarity (`D, W, B`), leaving only a marginal non-significant `-PMI` transition residual (`+0.397 b, d = +0.31, p = 0.0780`)**.
   - **Test 3 — Structural Position: PROVEN STRONG TOKEN-INITIAL ONSET ENRICHMENT (`perm p = 0.0021`, `q_BH = 0.0098`; strict per-token `n = 19` independent `MC p = 0.0014`), EXACT `CORE_6` NULL (`p = 1.000`)** — Overwrites concentrate strongly at **token starts (`11/20 = 55.0%` vs. `24.0%`, `2.29×, perm p = 0.0021`; collapsing `OW08+OW09` [`L06 W[LD]`] into `19` strictly independent overwritten tokens strengthens this to `11/19 = 57.9%` vs. exact within-OW-token uniform null `24.1%`, `20k-MC p = 0.0014`)**, while showing **ZERO difference between `CORE_6` stamps (`6/20 = 30.0%` vs `30.4%` chars, `0.99×, p = 1.000`; `5/19 = 26.3%` vs `29.4%` tokens, `p = 0.801`) and novel stems**. *(`E40/H141` independence clarification on `T3b` line-start `#1`: while `4/20 = 20.0%` vs `31/795 = 3.9%` characters yields `5.13×, p = 0.0049` at the character level, this is **not independent of token-initial onset**—at the token level `4/19 = 21.1%` vs `31/187 = 16.6%` tokens is null [`1-sided Fisher p = 0.3885`], and conditioned on the `11` token-initial overwrites `4/11 = 36.4%` vs `16.6%` is `p = 0.0878` NS; clause-onset `5/20 = 25.0% vs 6.5%` similarly nests inside token-initial onset.)*
   - **Test 4 — Motor / Visual Perseveration (`H66` Lag `t−1` vs. `t−2`): PROVEN SKIP-1 (`t−2`) VISUAL INTERFERENCE (`target-stratified p = 0.0017`, `unconditioned p = 0.0110`, `q_BH = 0.0183`), NULL AT `t−1` (`p = 0.740`)** — Adjacent lag `t−1` shows zero identity or optical perseveration (`0/16` repeats `p = 1.000`; `S_ANI = 0.6059 vs 0.6318, p = 0.740`). In sharp contrast, **skip-1 lag `t−2`** exhibits a strong optical-similarity spike (`S_ANI(c_t, c_{t-2}) = 0.7518 vs 0.6604, d = +0.56, perm p = 0.0110`) that becomes **even sharper (`10,000`-perm `p = 0.0017`) under target-letter-stratified permutation** (controlling completely for `D/W/B/R` letter frequencies!), driven by `N-E-[N]` (`1.000`), `L-W-[L]` (`1.000`), `O-N-[D]` (`0.880`), `I-T-[R]` (`0.841`), `P-N-[R]` (`0.831`), and `E-n-[B]` (`0.803`).
   - **Test 5 — Sitting & Physical Density Coupling (`H86`): CLEAN NULL (`4`-Sitting `p = 0.404`, `P1 vs NOTES p = 0.505`, `31`-Line Dispersion `p = 0.289`)** — Overwrite rates across `P1 (2.93%)`, `Sit 1 (4.17%)`, `Sit 2 (1.98%)`, and `Sit 3 (0.82%)` are homogeneous (`χ² = 3.001, perm p = 0.4043`), Poisson-dispersed across the `31` lines (`χ² = 32.47, p = 0.2890`), and show only a marginal non-significant horizontal line-density trend (`3.639 vs 3.432 chars/100 px, 2-sided p = 0.0520`).
3. **Mechanistic Synthesis:** Overwrites on the Ricky McCormick notes behave like **graphomotor initiation and visual-disambiguation repairs** (token-initial positional concentration + optical crowding around `D/W/B/R` + skip-1 `t−2` visual interference, uniform across both `CORE_6` stamps and novel stems and across all `4` sittings), **contradicting** a cipher-encoding error hypothesis (which predicts enrichment on novel high-entropy non-stamp stems rather than equally on memorized `WLD` stamps).

---

## 2. Complete `23`-Site Forensic Table (`20` Overwritten Glyphs + `3` Structural/Marginal Marks, `Q = 6.67`)

*(Exact pixel boxes `(x0, y0, x1, y1)` on `fbi_2011_raw_p1_1225x1584.jpg` [`L01–L13`] and `fbi_2011_raw_notes_1224x1584.jpg` [`L14–L31`]. `Area` = ink pixels [`diff ≥ 44`]; `sw85` = `2 × P85` Euclidean distance transform; `L-Med` = same-line non-overwritten median. `OW08 L06 W[L]D` touches `D` and is reported on its tight merged `W[LD]` box.)*

| ID | Line / Sit / Mode | Token (`UID`) & Target | Exact Pixel Box `(x0,y0,x1,y1)` | Area (`L-Med`) | `p05` Gray | `sw85` (`L-Med`) | Struct. Pos / `CORE_6` | `H119` `top3_ANI` / `Lag t−2` (`S_ANI`) | Plausible Static Visual Rivals (`H56`) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `OW01` | `L01` / `P1` / `A` | `[M/A]RSE` (`U003`) `M` | `(434,209,461,232)` | `379` (`147`) | `0.0` | `4.47` (`4.00`) | Tok-Init / No | `0.737` / `N` (`0.567`) | `A` (`m↔A` superimposed) |
| `OW02` | `L03` / `P1` / `A` | `[D]PRE` (`U017`) `D` | `(387,310,404,334)` | `297` (`148`) | `0.8` | `6.32` (`4.00`) | Tok-Init / No | `0.866` / `S` (`0.738`) | `B, P, O` (`D`-init reinforcement) |
| `OW03` | `L04` / `P1` / `A` | `AL-[P]RPPIT` (`U025`) `P` | `(202,354,221,385)` | `378` (`152`) | `0.0` | `10.00` (`4.47`) | **Tok+Clause** / No | `0.810` / `A` (`0.734`) | `R, B` (post-hyphen heavy `P`) |
| `OW04` | `L04` / `P1` / `A` | `[W]LD` (`U029`) `W` | `(783,372,807,389)` | `198` (`152`) | `1.0` | `4.47` (`4.47`) | Tok-Init / **YES** | `0.822` / `S` (`0.656`) | `I, N` (`W` left-stem restart 1/4) |
| `OW05` | `L05` / `P1` / `A` | `[W]LD` (`U032`) `W` | `(133,407,164,436)` | `318` (`138`) | `0.0` | `4.47` (`4.28`) | **Line#1+Clause** / **YES** | `0.822` / — | `I, N` (`W` left-stem restart 2/4) |
| `OW06` | `L05` / `P1` / `A` | `nTOSNE[N/O]T` (`U034`) `N` | `(541,418,561,434)` | `190` (`138`) | `3.0` | `6.32` (`4.28`) | Medial / No | `0.797` / **`N` (`1.000`)** | `O` (`N-E-[N]` exact lag-2 echo) |
| `OW07` | `L05` / `P1` / `A` | `CIT[R]SE` (`U036`) `R` | `(800,418,839,444)` | `353` (`138`) | `0.0` | `4.47` (`4.28`) | Medial / No | `0.889` / **`I` (`0.841`)** | `P, K` (heavy upper-loop `R`) |
| `OW08` | `L06` / `P1` / `A` | `W[L]D` (`U040`) `L` | `(187,455,255,484)`* | `397`* (`164`) | `4.6`* | `4.00`* (`4.00`) | Medial / **YES** | `0.736` / **`L` (`1.000`)** | `I` (`L-W-[L]` exact lag-2; merged w/`D`) |
| `OW09` | `L06` / `P1` / `A` | `WL[D]` (`U040`) `D` | `(218,465,245,484)` | `196` (`164`) | `5.8` | `4.00` (`4.00`) | Final / **YES** | `0.866` / `W` (`0.656`) | `O` (`D` spine+bowl reinforcement) |
| `OW10` | `L10` / `P1` / `A` | `ONS[D]E` (`U069`) `D` | `(671,673,696,700)` | `393` (`159`) | `0.0` | `8.00` (`4.24`) | Medial / No | `0.866` / `N` (`0.708`) | `B, O, S` (triad template `D`) |
| `OW11` | `L12` / `P1` / `A` | `n [W]LD` (`U085`) `W` | `(833,783,861,800)` | `242` (`119`) | `7.1` | `5.66` (`4.00`) | Tok-Init / **YES** | `0.822` / `D` (`0.656`) | `I, N` (`W` left-stem restart 3/4) |
| `OW12` | `L16` / `Sit1` / `A` | `PN[R]TRSE` (`U100`) `R` | `(259,231,285,258)` | `336` (`190`) | `0.0` | `6.32` (`4.47`) | Medial / No | `0.889` / **`P` (`0.831`)** | `T, K` (loop/bar heavy `R`) |
| `OW13` | `L16` / `Sit1` / `A` | `ON[D/P]RSE` (`U101`) `D` | `(492,245,511,267)` | `244` (`190`) | `0.0` | `6.00` (`4.47`) | Medial / No | `0.866` / **`O` (`0.880`)** | `P` (`O-N-[D]` #4 optical twin!) |
| `OW14` | `L16` / `Sit1` / `A` | `[W]LD` (`U102`) `W` | `(606,253,637,280)` | `487` (`190`) | `0.0` | `7.21` (`4.47`) | Tok-Init / **YES** | `0.822` / `S` (`0.656`) | `I, N` (`W` left-stem restart 4/4) |
| `OW15` | `L18` / `Sit1` / `A` | `[D]ULmT` (`U111`) `D` | `(319,338,345,371)` | `472` (`187`) | `0.0` | `6.00` (`4.00`) | **Line#1+Clause** / No | `0.866` / — | `B, P` (`D`-init reinforcement) |
| `OW16` | `L23` / `Sit2` / `B` | `[3/8]6` (`U133`) `3` | `(150,690,171,718)` | `295` (`165`) | `0.0` | `7.21` (`4.47`) | **Line#1+Clause** / No | *(digit)* / — | `8` (lower-loop heavy digit) |
| `OW17` | `L23` / `Sit2` / `B` | `KENO[S]OLE` (`U138`) `S` | `(692,676,716,708)` | `348` (`165`) | `0.0` | `4.47` (`4.47`) | Medial / No | `0.826` / `N` (`0.570`) | `5, 6, G` (doubled lower `S` loop) |
| `OW18` | `L24` / `Sit2` / `B` | `[D]KRSE` (`U145`) `D` | `(658,732,683,759)` | `356` (`195`) | `0.0` | `5.91` (`4.47`) | Tok-Init / No | `0.866` / `R` (`0.732`) | `O, B` (`D`-init reinforcement) |
| `OW19` | `L26` / `Sit2` / `B` | `n[B]SE` (`U158`) `B` | `(1006,831,1035,863)` | `539` (`195`) | `0.0` | `8.25` (`4.47`) | Medial / No | `0.872` / **`E` (`0.803`)** | `D, R, P` (heavy extra-loop `B`) |
| `OW20` | `L28` / `Sit3` / `A` | `[B]NMSE` (`U165`) `B` | `(185,917,218,938)` | `434` (`186`) | `0.0` | `11.66` (`4.47`) | **Line#1+Clause** / No | `0.872` / — | `P, E, D` (saturated block) |
| `MK01` | `L02` / `P1` / `A` | Left-margin `[blot]` | `(139,252,170,285)` | `552` | `0.0` | `8.25` | **Line#1 margin** | *(non-letter)* | Saturated oval scribble (`(`/`O`?) |
| `MK02` | `L01` / `P1` / `A` | `-n-S-[m]-` (`U006`) | `(581,220,642,240)` | `481` | `0.0` | `4.47` | Post-hyphen | *(struck `m`)* | Continuous horizontal hyphen-through `m` |
| `MK03` | `L01` / `P1` / `A` | `((ACSm)))` (`U008`) | `(975,211,1110,242)` | `1313` | `1.0` | `7.21` | Line-end frame | *(paren re-trace)* | Concentric `(( ... )))` framing arcs |

*\*`OW08` box reports the merged `W[LD]` component `(187,455,255,484)` because `L` and `D` touch physically on `P1 L06`. Note on `L25`: visual/TSV re-audit confirms `0` overwrites on `L25` (`651 MTCSE HTLSE nCUTCTRS nMRE`); the heavy `nBSE` overwrite sits on `L26` (`OW19`).*

---

## 3. Complete `5`-Family Pre-Registered `10,000`-Permutation Statistical Battery

| Family & Pre-Registered Test | Scope (`n_OW` / `N`) | Observed `OW` vs. `non-OW` | Effect Size | Exact `10,000`-Perm `p` | `BH-FDR q` (`×5` Primary) | Verdict |
| :--- | :---: | :---: | :---: | ---: | ---: | :---: |
| **T1 (Primary): `H119` `top3_S_ANI`** | `19 / 760` letters | **`0.8375` vs. `0.8089`** | `d = +0.61` | **`0.0039`** (`MW 0.0034`) | **`0.0098`** | **PROVEN** |
| T1b: `H119` `mean_S_ANI` / `max_S_ISO` | `19 / 760` letters | `0.6596 vs 0.6149` / `0.8772 vs 0.8565` | `d = +0.59 / +0.54` | `0.0043` / `0.0091` | — | Corroborates T1 |
| T1c: Leave-`D/W`-Out `top3_ANI` / `max_ISO` | `9 / 714` letters | `0.8253 vs 0.8067` / `0.8718 vs 0.8550` | `d = +0.40 / +0.44` | `0.1133` / `0.0894` | — | Joint w/`D+W` habit |
| T1d: Plausible Visual Rival Pairs (`36` pairs) | `36` vs. `276` pairs | `S_ANI med 0.831 vs 0.616` | `Δ = +0.215` | `MW 1.00×10⁻¹¹` | — | Strong optical match |
| **T2 (Primary): `H63` Token Entropy** | `11 / 102` tokens | `3.806 b` vs. `4.077 b` | `d = -0.24` | **`0.7775`** (`2-s 0.4495`) | **`0.7775`** | **NULL** |
| T2b: Mode A vs. Mode B (`20` OW / `19` alpha) | `20 / 795` chars | `2.70%` (`16/593`) vs. `1.98%` (`4/202`) | `1.36×` | `Fisher 0.7953` | — | **NULL** |
| T2c: Bigram Surprisal → Unigram vs. `-PMI` | `20 / 795` chars | Raw `4.18 vs 3.13 b` (`-PMI -0.55 vs -0.95`) | `d = +0.75` (`+0.31`) | `0.0008` (`-PMI 0.0780`) | — | `62%` target rarity (`p=0.025`) |
| **T3 (Primary): Token-Initial (`pos 1`)** | `20 / 795` chars (`19` ind. toks) | **`55.0%` (`11/20`) vs. `24.0%`** (`11/19 = 57.9%` vs `24.1%`) | **`2.29×`** (`2.40×`) | **`0.0021`** (*tok MC* **`0.0014`**) | **`0.0098`** | **PROVEN** |
| T3b: Line-Char-1 *(nested in T3; `E40`)* | `20 / 795` chars (`19` toks) | `20.0%` (`4/20`) vs. `3.9%` *(tok: `4/19 = 21.1% vs 16.6%`)* | `5.13×` *(tok `1.27×`)* | `0.0049` *(tok `0.3885`; cond `0.0878`)* | — | **Nested in T3** *(not indep.)* |
| T3c: Clause-Onset (`start / ( / -`, *nested*) | `20 / 795` chars | `25.0%` (`5/20`) vs. `6.5%` | `3.82×` | `0.0067` (`Fish 0.0072`) | — | Nested in T3 |
| T3d: `CORE_6` Stamps vs. Novel Stems | `20 / 795` (`19/187` tok) | `30.0% vs 30.4%` (`26.3% vs 29.4%`) | `0.99×` (`0.89×`) | `1.0000` (`0.8012`) | — | **EXACT NULL** |
| **T4 (Primary): Lag `t−2` `S_ANI(c_t, c_{t-2})`** | `16 / 700` alpha | **`0.7518` vs. `0.6604`** | **`d = +0.56`** | **`0.0110`** (*strat* **`0.0017`**) | **`0.0183`** (*`0.0065`*) | **PROVEN** |
| T4b: Lag `t−1` `S_ANI` / Exact Repeat | `16 / 730` alpha | `0.6059 vs 0.6318` / `0/16` vs `0.8%` | `d = -0.16` | `0.7397` / `1.0000` | — | **NULL** |
| T4c: Lag `t−2` Exact Identity Repeats | `16 / 700` alpha | `2/16` (`12.5%`) vs. `4.2%` | `2.98×` | `0.1346` (*strat* `0.0472`) | — | Driven by `N-E-N`, `L-W-L` |
| **T5 (Primary): `4`-Sitting Homogeneity** | `20 / 795` chars | `P1 2.93%, S1 4.17%, S2 1.98%, S3 0.82%` | `χ² = 3.001` | **`0.4043`** | **`0.5054`** | **NULL** |
| T5b: `P1` vs. `NOTES` / `31`-Line Dispersion | `20 / 795` chars | `2.93% vs 2.14%` / `χ² = 32.47` | `1.37×` | `0.5045` / `0.2890` | — | **NULL** |
| T5c: Horizontal Line Density (`chars/100 px`) | `20 / 795` chars | `3.639` vs. `3.432` | `d = +0.44` | `0.0520` *(2-sided)* | — | Marginal NS |

---

## 4. Forensic Interpretation & Workspace Hygiene

1. **Why Overwrites Falsify Cipher-Encoding Slip Hypotheses and Support Spontaneous Graphomotor Writing (`M_E`):**
   - If Ricky were encoding a secret cipher out of a codebook or lookup table, self-corrections should enrich on **novel high-entropy non-stamp stems** (`T2` + `T3d`) and avoid memorized structural frames like `WLD`. The exact opposite holds: `CORE_6` stamps (`0.99×, p = 1.000`) and high-entropy `H63` stems (`d = -0.24, p = 0.778`) show **zero enrichment**, while `WLD` alone accounts for **`5 / 20 (25%)`** of all overwritten glyphs (`4×` `[W]LD` left-stem restarts + `L06 W[LD]`).
   - Instead, all three `BH-FDR`-surviving predictors—**token-initial positional concentration (`T3`, `11/19 = 57.9%` independent tokens, `MC p = 0.0014`)**, **optically crowded letter neighborhoods (`T1`, `R #1, B #3, D #4, S #8, W #9` of `24`)**, and **skip-1 (`t−2`) visual/graphomotor interference (`T4`, target-stratified `p = 0.0017`, surviving `OW08` exclusion)**—describe a writer experiencing brief motor initiation repairs and visual-shape disambiguation across all `4` sittings (`T5`, `p = 0.404`).
2. **Workspace Cleanup:** All temporary scripts under `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_r33/` were deleted and verified absent (`test ! -e`) prior to reporting completion.
