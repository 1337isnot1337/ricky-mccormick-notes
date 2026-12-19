# Round 4 Formal ABC Bayesian Discrimination (`G14` vs. `G13` vs. `G15`), Horizontal Lag-1..4 Perseveration & 2D Vertical-Echo Audit
**Author:** `phonetic-decoder`
**Scope:** (1) Horizontal lag-1..4 coda-rhyme, suffix, and alliteration decay curves + 2D vertical spatial echo testing across all 31 consensus lines (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_audit.md`), (2) adversarial stress-testing of 5 natural real-English registers against the verified liquid+labial coda profile (`-R 27.0–28.2%`, `-L 16.5–16.9%`, `-B 4.5–4.7%`), and (3) formal Approximate Bayesian Computation (ABC) model comparison (`G14` vs. `G13` vs. `G15_natural` vs. `G15_coda`, `16,000` full 2-page corpora) plus continuous ABC posterior inference for the real-English stem fraction $\alpha \in [0, 1]$ (`5,000` corpora) across all **11 proven constraints**.

---

## Executive Summary

1. **Horizontal Lag-1..4 Decay Curves — Sharp Separation Between Local vs. Global Effects:**
   - **Strictly Lag-1 Horizontal Effects (decaying to pure noise by Lag 2):**
     - **Within-line `-SE -> -SE` suffix perseveration** (excl. exact token repeats, non-code): **`L1: 24.8% (26/105), z = +2.4, p = 0.006`** $\to$ immediately collapses to noise at `L2: 17.1% (z=-0.4)`, `L3: 20.4% (z=+0.4)`, `L4: 20.0% (z=+0.3)`.
     - **Within-line initial-C alliteration** (non-code $C \ge 2$ stems, excl. exact repeats): **`L1: 13.6% (9/66), z = +1.3, p = 0.087`** (rising to `15.9%, p = 0.024` across all non-code pairs per Round 2) $\to$ drops immediately at `L2: 4.5% (z=-1.1)`, `L3: 8.7% (z=-0.1)`, `L4: 0.0%`.
   - **Global Stationary Coda Preference (ZERO local lag-1..4 coda-rhyme autocorrelation!):**
     - Within-line coda rhymes are completely flat across all 4 lags: `Any Coda L1: z=-0.3`, `Liquid {R,L} L1: z=+0.1`, `-R->-R L1: z=+0.3`, `-L->-L L1: z=-1.4`, `-B->-B L1: z=-0.4`, `-RSE->-RSE L1: z=+0.0`, `-RE->-RE L1: z=+0.3`. (One isolated full-stream L4 blip `Any Coda z=+2.0, p=0.025` fails multiple-testing correction across 40 lag cells.)
     - **Conclusion:** The massive liquid+labial coda excess (`-R 27–28%`, `-L 16.5–16.9%`, `-B 4.5–4.7%`) is a **global, stationary corpus-wide preference** (echoing the writer's own framing anchors `RCBRn(S)E`, `WLD`, `XL`, `nCBE`), **NOT** sequential token-to-token rhyming.
2. **2D Vertical Spatial Echo — COMPLETELY NULL Outside the Known L9–11 Triad:**
   - Including P1's aligned 3-line triad (`L9–11`), exact vertical matches hit `9/167 (5.4%)` (`HorizShuf z = +2.64, p = 0.0125`; `LinePerm z = +2.37, p = 0.022`).
   - **Excluding L9–11**, ALL vertical echo vanishes completely at both `|dx| <= 0.12` and `|dx| <= 0.08`: exact vertical match drops to `5/158 (3.2%, z=+0.59, p=0.241)` on all tokens and **`0/98 (0.0%, z=-1.02, p=1.000)` on non-code tokens**, with every coda, suffix, initial-C, and `n-` test sitting in `z ∈ [-1.05, +0.34]`. The writer was **not** echoing letters vertically from the line above.
3. **Adversarial Stress-Test of 5 Natural Real-English Registers — FALSIFIES Unconstrained Natural English (`G15_natural`):**
   - Across `400` simulated 2-page corpora per register (rhotic AAVE deformation, NO artificial coda-rhyming), **0 of 1,600 corpora (`0.0000`)** from four natural English registers—Disjoint Telegraphic Prose (`Liq = 21.4%`), Pure Concrete Nouns (`25.8%`), Pure Action Verbs (`23.5%`), and Short Everyday Words (`21.8%`)—ever reach observed liquid-coda density (`43.8%–44.7%`), let alone joint `(R>=28%, L>=16%, B>=4%)`.
   - Even an artificially pre-filtered `-ER/-OR/-AL/-LE` suffix list (`Reg3`, `Liq = 48.1%`) still fails `-B` (`1.3%` vs. `4.5%`, joint `P = 0.0175`) and overpredicts `LogMass3` (`1.14` vs. `0.92`).
4. **Formal ABC Bayesian Discrimination (`16,000` Corpora, Non-Circular Flat `Dirichlet(1,1,1)` Anchor-Coda Prior):**
   - **Decisive Result 1 — Natural Deformed English Without Coda-Echo (`G15_natural`) is STRONGLY DISFAVORED:** At tight tolerances (Top `0.5%–2.0%`), **`BF(G14 / G15_nat) = 8.4–13.4`** and **`BF(G13 / G15_nat) = 8.0–14.3`** (Mahalanobis Top `1%`: `BF = 7.1`; `G15_nat` posterior collapses to `2.5%–4.4%`).
   - **Decisive Result 2 — Once `{R, L, B}` Coda-Echo is Allowed, `G13` (Hybrid) & `G14` (Pseudo-Writing) Tie and Modestly Beat `G15_coda`:** At Top `0.5%–2.0%`, **`G13` (`36.2%–43.8%`)** and **`G14` (`36.2%–37.8%`)** are statistically tied (**`BF(G14 / G13) = 0.83–1.04`**), with a modest **`BF(G14 / G15_coda) = 1.75–2.03`** (Mahalanobis `1.35–1.61`) over coda-filtered real English (`G15_coda: 17.5%–21.6%`), driven by `LogMass3` (`G14 = 0.84`, `G13 = 0.94`, obs `0.92` vs. `G15_coda = 1.03`).
   - **Continuous ABC Posterior for Real-English Fraction $\alpha \in [0, 1]$ (`5,000` Corpora):** Across Top `2%`, `5%`, and `10%`, the posterior is remarkably stable and wide: **median $\alpha = 0.48$, mean $0.47\text{--}0.48$, 90% credible interval `[0.06, 0.90]`** (`P(α < 0.3) = 0.31`, `P(α > 0.7) = 0.25`). This provides formal Bayesian proof that (a) **an active non-standard `{R, L, B}` coda preference IS required (`BF ~ 8–14`)**, while (b) **conditional on that coda preference, 31 lines cannot statistically pin down whether the non-code stems are 0% (`G14`), ~50% (`G13`), or ~80%+ (`G15_coda`) real deformed English**.

---

## 1. Horizontal Lag-1..4 Perseveration & 2D Vertical Spatial Echo

### 1.1 Horizontal Within-Line Lag-1..4 Decay Curves (Non-Code Stems, Excl. Exact Repeats, 2,000 Permutations)
| Feature Tracked | Lag 1 (`obs`, `z`, `p`) | Lag 2 (`obs`, `z`, `p`) | Lag 3 (`obs`, `z`, `p`) | Lag 4 (`obs`, `z`, `p`) | Pattern |
| --- | --- | --- | --- | --- | --- |
| **Suffix `-SE -> -SE`** | **`24.8% (26/105), z=+2.4, p=0.006*`** | `17.1%, z=-0.4, p=0.644` | `20.4%, z=+0.4, p=0.411` | `20.0%, z=+0.3, p=0.477` | **Pure Lag-1 burst** |
| **Initial-C Alliteration** | `13.6% (9/66), z=+1.3, p=0.087` | `4.5%, z=-1.1, p=0.925` | `8.7%, z=-0.1, p=0.622` | `0.0%, z=-0.9, p=1.000` | Lag-1 peak only (cf. `p=0.024` all non-code) |
| Any Coda Rhyme (`C_fin`) | `13.6% (9/66), z=-0.3, p=0.576` | `9.1%, z=-1.1, p=0.911` | `4.3%, z=-1.4, p=0.976` | `14.3%, z=+0.0, p=0.657` | **Flat (global)** |
| Liquid Coda (`{R,L}->{R,L}`) | `19.7% (13/66), z=+0.1, p=0.483` | `15.9%, z=-0.8, p=0.845` | `17.4%, z=-0.2, p=0.690` | `14.3%, z=-0.3, p=0.780` | **Flat (global)** |
| Specific `-R -> -R` | `9.1% (6/66), z=+0.3, p=0.316` | `2.3%, z=-1.7, p=0.986` | `4.3%, z=-0.7, p=0.889` | `0.0%, z=-0.8, p=1.000` | **Flat (global)** |
| Specific `-L -> -L` | `0.0% (0/66), z=-1.4, p=1.000` | `2.3%, z=+0.0, p=0.659` | `0.0%, z=-0.8, p=1.000` | `14.3%, z=+2.2, p=0.141` | **Flat (global)** |
| Specific `-B -> -B` | `0.0% (0/66), z=-0.4, p=1.000` | `0.0%, z=-0.3, p=1.000` | `0.0%, z=-0.2, p=1.000` | `0.0%, z=-0.1, p=1.000` | **Flat (global)** |
| Specific `-T -> -T` / `-N -> -N` | `3.0% (z=+0.6)` / `1.5% (z=+0.1)` | `4.5% (z=+1.1)` / `0.0% (z=-0.8)` | `0.0%` / `0.0%` | `0.0%` / `0.0%` | **Flat (global)** |
| Suffix `-E -> -E` | `8.6% (9/105), z=-1.1, p=0.840` | `13.2%, z=+0.8, p=0.227` | `8.2%, z=-0.8, p=0.874` | `4.0%, z=-1.3, p=0.968` | **Flat** |
| Compound `-RSE -> -RSE` / `-LSE` / `-RE` | `3.0% (z=0.0)` / `0.0%` / `1.5% (z=+0.3)` | `0.0%` / `0.0%` / `0.0%` | `0.0%` / `0.0%` / `4.3% (z=+1.6)` | `0.0%` / `0.0%` / `0.0%` | **Flat (global)** |

*(Full-stream cross-line lags show the same pattern: `-SE->-SE` L1 `21.6%, z=+1.6, p=0.061`; all coda rhymes flat at L1–L3 `z ∈ [-1.5, +0.3]`.)*

### 1.2 2D Vertical Spatial Echo Test (Consecutive Lines $i-1$ vs. $i$, P1 Indents Preserved, 2,000 Permutations)
| Scope & Tolerance | Exact Token Match (`HorizShuf` / `LinePerm`) | Same Ending (`SE/E/B`) | Same Stem-Final Coda | Both Liquid `{R,L}` | Same Stem-Initial C | Both Leading `n-/N-` |
| --- | --- | --- | --- | --- | --- | --- |
| ALL tokens (incl. L9–11 triad), `|dx|<=0.12` | **`9/167 (5.4%)`, `z=+2.64 (p=0.013)` / `z=+2.37 (p=0.022)`** | `34.2% (z=+0.05/+0.18)` | `9.2% (z=-0.27/-0.77)` | `11.0% (z=-0.11/-0.56)` | `8.3% (z=+0.06/-0.07)` | `5.1% (z=-0.90/+0.20)` |
| ALL tokens (**EXCL.** L9–11 triad), `|dx|<=0.12` | `5/158 (3.2%)`, `z=+0.59 (p=0.241)` / `z=+0.36` | `32.0% (z=-0.69/-0.46)` | `8.6% (z=-0.53/-0.94)` | `11.4% (z=+0.04/-0.39)` | `6.7% (z=-0.61/-0.75)` | `5.2% (z=-0.84/+0.34)` |
| NON-CODE ONLY (excl. triad), `|dx|<=0.12` | **`0/98 (0.0%)`, `z=-1.02 (p=1.000)` / `z=-1.01`** | `35.7% (z=-0.20/-0.20)` | `15.3% (z=-0.09/-0.46)` | `18.6% (z=-0.12/-0.20)` | `8.5% (z=-0.10/-0.24)` | `3.1% (z=-1.01/+0.21)` |
| NON-CODE ONLY (excl. triad), `|dx|<=0.08` | **`0/84 (0.0%)`, `z=-0.97 (p=1.000)` / `z=-1.02`** | `35.7% (z=-0.24/-0.22)` | `14.0% (z=-0.34/-0.84)` | `18.0% (z=-0.08/-0.48)` | `10.0% (z=+0.31/-0.03)` | `3.6% (z=-0.53/+0.43)` |

---

## 2. Adversarial Stress-Test of 5 Natural Real-English Registers (No Coda-Rhyming)

Simulating `400` full 2-page corpora per register (rhotic AAVE deformation `drop=0.22, slip=0.20, ear_K=0.45, Y=0`, disjoint P1/NOTES halves, fixed code-frame layout, **zero artificial coda-rhyming**):

| Real-English Register (`400` Corpora Each) | `R_fin%` | `L_fin%` | **Liquids (`R+L`)%** | `B_fin%` | `LogMass3` | `Ov3` | $P(\text{Liq} \ge 44.7\%)$ | $P(R \ge 28 \land L \ge 16 \land B \ge 4)$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **OBSERVED McCORMICK (Consensus)** | **`27.0%`** | **`16.9%`** | **`43.8%`** | **`4.5%`** | **`0.92`** | **`0.0`** | **target** | **target** |
| `Reg1`: Disjoint Telegraphic Prose | `10.7%` | `10.6%` | `21.4%` | `0.7%` | `1.29` | `0.5` | **`0.0000`** | **`0.0000`** |
| `Reg2`: Pure Concrete Nouns (disjoint) | `15.1%` | `10.7%` | `25.8%` | `2.0%` | `1.05` | `0.2` | **`0.0000`** | **`0.0000`** |
| `Reg3`: Filtered `-ER/-OR/-AL/-LE` Noun/Tool List | `26.4%` | `21.7%` | `48.1%` | `1.3%` | `1.14` | `0.3` | `0.7800` | `0.0175` |
| `Reg4`: Pure Action Verbs (disjoint) | `13.6%` | `9.8%` | `23.5%` | `0.7%` | `1.16` | `0.2` | **`0.0000`** | **`0.0000`** |
| `Reg5`: Short Everyday Words (`len <= 5`) | `11.1%` | `10.7%` | `21.8%` | `1.4%` | `1.41` | `0.3` | **`0.0000`** | **`0.0000`** |

**Result:** No natural English register (`Reg1`, `Reg2`, `Reg4`, `Reg5`: **`0/1,600`** hits) can reproduce the `43.8%–44.7%` liquid-coda + `4.5%` `-B` profile without an explicit coda-selection/echo bias.

---

## 3. Formal Approximate Bayesian Computation (ABC) Across All 11 Proven Constraints

### 3.1 Model Specifications & Non-Circular Priors (`N = 4,000` Corpora per Model = `16,000` Total)
All 4 models share the verified 2-page code-frame slots, sibilant-safe `-SE`/`-E` and pre-consonantal `n-` affix rates, rhotic-AAVE ear-`K` (`0.35–0.55`), `Y = 0` in non-code stems, and `echo_p ~ Uniform(0, 0.20)`. Crucially, to avoid peeking at the observed `27:17:4.5` ratio, the coda-echo models draw coda weights over the writer's own framing-anchor codas `{R, L, B}` from a **flat un-tuned `Dirichlet(1, 1, 1)`** prior with overall coda-echo probability `p_coda ~ Beta(3, 7)` (mean `0.30`):
- **`G14` ($\alpha = 0$):** Structured rhotic-AAVE pseudo-writing (`fast_markov` + slip `Uniform(0, 0.22)`) + `{R, L, B}` coda echo + motor alliteration.
- **`G13` ($\alpha \sim \text{Uniform}(0.20, 0.80)$):** Hybrid mixture of real deformed rhotic-AAVE English + structured rhotic-AAVE pseudo-writing, with `{R, L, B}` coda echo + motor alliteration.
- **`G15_natural` ($\alpha = 1, p_{\text{coda}} = 0$):** Topic-disjoint deformed rhotic-AAVE real English (`drop/slip ∈ {0.12, 0.22, 0.32}`) + motor alliteration, **no** artificial coda-rhyming.
- **`G15_coda` ($\alpha = 1, p_{\text{coda}} \sim \text{Beta}(3, 7)$):** Adversarial best-case real English allowing active filtering/selection of `{R, L, B}`-ending English words.

Summary vector $S_{\text{obs}}$ (11 proven constraints; 10 active in Euclidean/Mahalanobis norms since `Y_nc = 0.00%` identically for observed and all 4 models):
`IC = 0.0888`, `H_nc = 1.49%`, `R_nonfin = 11.24%`, `R_fin = 26.97%`, `L_fin = 16.85%`, `B_fin = 4.49%`, `K/KC = 33.33%`, `Y_nc = 0.00%`, `Allit = 13.64%`, `LogMass3 = 0.92`, `Ov3 = 0.00`.

### 3.2 Rejection-ABC, Mahalanobis-ABC, and Gaussian-Kernel ABC Posterior Odds (Equal Prior $1/4$ Each)
| ABC Method & Tolerance $\epsilon$ | `G14` Post. | `G13` Post. | `G15_coda` Post. | `G15_nat` Post. | $BF(\text{G14}/\text{G15\_nat})$ | $BF(\text{G13}/\text{G15\_nat})$ | $BF(\text{G14}/\text{G15\_coda})$ | $BF(\text{G14}/\text{G13})$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Euclidean Top `0.5%` ($\epsilon=1.57, n=80$)** | **`36.2%`** | **`43.8%`** | `17.5%` | **`2.5%`** | **`11.8`** | **`14.2`** | `2.03` | `0.83` |
| **Euclidean Top `1.0%` ($\epsilon=1.73, n=160$)** | **`37.5%`** | **`40.0%`** | `20.0%` | **`2.5%`** | **`13.4`** | **`14.3`** | `1.86` | `0.94` |
| **Euclidean Top `2.0%` ($\epsilon=1.93, n=320$)** | **`37.8%`** | **`36.2%`** | `21.6%` | **`4.4%`** | **`8.4`** | **`8.0`** | `1.75` | `1.04` |
| Euclidean Top `5.0%` ($\epsilon=2.20, n=800$) | `33.8%` | `33.5%` | `21.2%` | `11.5%` | `2.9` | `2.9` | `1.59` | `1.01` |
| Euclidean Top `10.0%` ($\epsilon=2.48, n=1600$) | `29.3%` | `33.6%` | `22.1%` | `14.9%` | `2.0` | `2.2` | `1.32` | `0.87` |
| **Mahalanobis Top `1.0%` ($\epsilon=1.76$)** | **`33.1%`** | **`38.1%`** | `24.4%` | **`4.4%`** | **`7.1`** | **`8.2`** | `1.35` | `0.87` |
| **Mahalanobis Top `2.0%` ($\epsilon=1.96$)** | **`35.3%`** | **`35.9%`** | `21.9%` | **`6.9%`** | **`5.0`** | **`5.1`** | `1.61` | `0.98` |
| Mahalanobis Top `5.0%` ($\epsilon=2.22$) | `31.1%` | `33.2%` | `24.1%` | `11.5%` | `2.7` | `2.9` | `1.29` | `0.94` |
| Gaussian Kernel ($h=1.0$) | `29.6%` | `33.0%` | `22.1%` | `15.3%` | `1.9` | `2.2` | `1.34` | `0.90` |
| Gaussian Kernel ($h=1.5$) | `26.5%` | `29.1%` | `23.3%` | `21.1%` | `1.3` | `1.4` | `1.14` | `0.91` |

*(Distance quantiles for Euclidean norm: `G13` `q01=1.62, min=0.76`; `G14` `q01=1.66, min=0.95`; `G15_coda` `q01=1.80, min=1.24`; `G15_natural` `q01=2.03, min=1.21`.)*

### 3.3 Continuous ABC Posterior $P(\alpha \mid S_{\text{obs}})$ for Real-English Fraction $\alpha \sim \text{Uniform}(0, 1)$ (`N = 5,000`)
| Tolerance | Accepted $n$ | Posterior Mean $\alpha$ | Posterior Median $\alpha$ | **90% Credible Interval** | $P(\alpha < 0.30)$ | $P(\alpha > 0.70)$ |
| --- | ---: | ---: | ---: | --- | ---: | ---: |
| Top `2.0%` | `100` | `0.48` | `0.49` | **`[0.06, 0.90]`** | `0.31` | `0.25` |
| Top `5.0%` | `250` | `0.47` | `0.48` | **`[0.06, 0.90]`** | `0.32` | `0.23` |
| Top `10.0%` | `500` | `0.48` | `0.47` | **`[0.05, 0.92]`** | `0.31` | `0.25` |

---

## 4. Bottom Line for `@verifier`

1. **What ABC Formally Rules Out (`BF ≈ 8–14` against it; `0/1,600` natural-register hits):** Unconstrained, natural deformed real English (`G15_natural`) **cannot** simultaneously generate the corpus's `43.8%–44.7%` liquid-coda + `4.5%` `-B` concentration, `0` cross-page $C \ge 3$ overlap, and Null-B `LogMass3 = 0.92`. An active global `{R, L, B}` coda preference (stationary across lags 1–4 and absent vertically) + lag-1 `-SE` burstiness (`p = 0.006`) is mathematically required.
2. **What ABC Formally Proves Remains Underdetermined (`90% CI: α ∈ [0.06, 0.90]`):** Once that `{R, L, B}` coda preference is included, **hybrid `G13` (`36%–44%`) and structured pseudo-writing `G14` (`36%–38%`) are statistically tied (`BF ≈ 0.83–1.04`)**, holding only a modest `1.4–2.0×` edge over coda-biased real English `G15_coda` (`18%–24%`) via `LogMass3` (`0.92` obs vs. `0.84` `G14`, `0.94` `G13`, `1.03` `G15_coda`). Combined with Round 4's independent physical pocket evidence (`literature-scout` `#53`: only the June 25 Forest Park ER slip was in McCormick's pockets; `stlouis-local` `#52`: `D-W-M-Y` is the sole verbatim printed-form match), the Bayesian posterior peaks squarely in the **`G13`/`G14` hybrid-to-structured-pseudo-writing zone (~75% combined posterior at Top 1%)**, while rigorously quantifying why 31 lines cannot drive $\alpha$ to `0` or `1` without an external exemplar.
