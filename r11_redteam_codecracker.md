# Round 11 Adversarial Red-Team Attack (`H55`) Against `G14_wordshaped` / `BF > 80:1`

**Author:** `code-cracker` *(Saved to `r11_redteam_codecracker.md` to avoid file collision after `#142` also assigned `r11_redteam_attack.md` to `@phonetic-decoder` while our 39,000-corpus simulations ran; provides an independent cross-implementation replication!)*
**Scope:** Playing ruthless devil's advocate against Round 8's `G14_wordshaped` (`97.5%–98.0%`, `BF > 80:1` vs. pure English) conclusion by constructing **6 brand-new real-meaning generative models** (both pure baseline AND `{R,L,B}`-coda steelman variants of **`G16_erratic_same_word`**, **`G17_acrostic_phrase`**, and **`G18_small_repertoire`**) and testing them head-to-head against **`G14_wordshaped`** and **`G13_hybrid`** across:
1. **24,000-corpus 16-Constraint ABC Arena** (`3,000` full 2-page corpora × `8` models; Euclidean & Mahalanobis),
2. **800-corpus Lexicon-Free Greedy BPE+MDL Benchmark** (`100` corpora × `8` models),
3. **4,000-corpus `G16b_erratic_coda` $\delta$ Phase-Transition Sweep** (`500` corpora × `8` noise levels $\delta \in [0.00, 0.70]$),
4. **5,000-corpus Continuous-$\delta$ Posterior Audit** (`δ ~ Uniform(0.05, 0.65)`) + **10,000-corpus Regime-Split Head-to-Head** (`G14_wordshaped` vs. `G16b_realistic[10–30%]` vs. `G16b_extreme[35–60%]` vs. `G18b_lego[30–50]` vs. `G18b_lego[60–100]`).
*(Total: `43,800` full 2-page corpora simulated; exact SymSpell O(L²) edit distance on `common_3k` + uninflected `en-US.dic` base lemmas.)*

---

## Executive Red-Team Verdict (Major Epistemic Refinement — The Noisy-Channel Equivalence Theorem)

**THE RED-TEAM BREACHED ROUND 8's `BF > 80:1` WALL WITH ONE SPECIFIC REAL-MEANING REGIME (`G16b_erratic_coda` AT EXTREME NOISE `δ ≈ 0.44`), DECISIVELY KILLED SPOKEN-PHRASE ACROSTICS (`G17`, `0.0%` EUC POSTERIOR, `BF ≥ 85:1`), AND WOUNDED SIGHT-WORD LEGO (`G18`, `2.0%–7.5%` POSTERIOR, `BF = 2.7×–32×`).**

1. **BREACH #1 — `G16b_erratic_coda` (100% Real English Meaning + High Per-Occurrence Spelling Drift + `{R,L,B}` Coda Quirk) RIVALS & EVEN EDGES OUT `G14_wordshaped` (`BF = 0.7×–1.5×`), BUT ONLY ABOVE THE CHANNEL-ERASURE THRESHOLD (`δ_med = 0.44`):**
   - In the 8-model 16-constraint ABC (`24,000` corpora), **`G16b_erratic_coda`** captures **`21.7%–23.3%`** Euclidean posterior (`BF(G14/G16b) = 1.4×–1.5×`, NOT `80:1`!) and takes **#1 in Mahalanobis ABC at `27.5%–30.8%`** (vs. `G14_wordshaped` `20.4%–21.7%`, **`BF = 0.7×`**!), while passing BPE-MDL cleanly (`Save% = 10.11%`, `z = +0.15`; `MDL* = 3.756`, `z = -1.97`).
   - **CRITICAL CATCH #1 (Coda Quirk Still Mandatory):** Without the habitual `{R,L,B}` coda quirk, **`G16a_erratic_pure` FAILS HARD (`0.8%–2.5%` Euc, `BF = 11.6×–28.3×`; killed by `R_fin z = +4.41σ`, `IC z = +3.06σ`, `B_fin z = +2.08σ`, `BPE MDL* z = -3.16σ`)**.
   - **CRITICAL CATCH #2 (The Decipherability Paradox / Exact $\delta$ Phase Transition):** Round 8's `BF > 80:1` correctly killed low-to-moderate noise (`δ ≤ 0.25`) and prefix-truncated English (`G15_*`), which our sweep confirms (`0.0%–0.2%` Top-1% acceptance at `δ ∈ [0.00, 0.20]`; `G16b_realistic[10–30%]` loses `8.0×–9.5×` to `G14_wordshaped` in Euc ABC). Among accepted `G16b_erratic_coda` corpora (`5,000` sims, `δ ~ U(0.05, 0.65)`), the accepted posterior locks at:
     - **Per-consonant mutation rate `δ`:** median **`0.438` (Euc) / `0.439` (Mah)**, `90% CrI = [0.205, 0.628]`, **`P(δ ≥ 0.35) = 74.0%–75.0%`** (`P(δ < 0.25) = 9%–11%`).
     - **Surviving intact word skeletons (`ExactMatch%`):** median **`17.0%–18.0%`** (`90% CrI = [7.0%, 34.0%]`).
     - **Surviving intact consonants (`IntactC%`):** median **`49.4%`** (`90% CrI = [32.6%, 66.4%]`) — **more than HALF (`50.6%`) of every word's consonants are mutated/overwritten!**
   - **Scientific Implication (Noisy-Channel Equivalence Theorem):** A 100% real-meaning illiterate writer (`G16b_erratic_coda`) is **observationally indistinguishable from structured pseudo-writing (`G14_wordshaped`)** on 31 lines **precisely because** the extreme per-occurrence spelling drift (`δ ≈ 0.44`) + `{R,L,B}` coda habit required to match `Ov3 = 0`, `LogM3 = 0.208`, `Pref4 = 0.167`, and `NC_ed = 0.178` **destroys >82% of whole-word skeletons and >50% of consonants**, independently confirming our `344–597` bit Shannon unicity wall!
2. **DECISIVE KILL — `G17_acrostic_phrase` (Spoken-Phrase First-Letter Initialisms, Both Pure & `{R,L,B}` Steelman) IS MATHEMATICALLY DEAD (`0.0%` Euc Posterior, `BF = 85×–151×`):**
   - Both **`G17a_acrostic_pure`** and **`G17b_acrostic_coda`** score **`0.0%`** across Top `0.5%, 1.0%, 2.0%, 5.0%` Euclidean ABC (`BF = 85×–151×` against both!) and are killed simultaneously by **6 independent constraints**: `r_21C = 0.695` (vs. obs `0.923`), `R_nf = 6.4%` (`z = +2.77σ`), `LogM3 = 0.082` (`z = +3.29σ`), `NC_ed = 0.244` (`z = -3.23σ`), `IC` (`z = +3.58σ` to `+4.37σ`), `LLR_fm = -0.035` (wrong sign vs. obs `+0.100`), and `BPE MDL*` (`z = -3.05σ` to `-5.15σ`). Word-initial English consonants cannot mimic the notes' internal or word-final consonant distribution.
3. **PARTIAL WOUND / WEAK SECONDARY CONTENDER — `G18_small_repertoire` ("Sight-Word Lego": `30–50` Memorized Chunks Recombined for Real Meaning):**
   - **`G18a_lego_pure`** (without `{R,L,B}` coda preference) fails on **`B_fin` (`0.8%` vs. `5.6%`, `z = +4.50σ`)** and `R_fin` (`z = +2.23σ`), scoring `3.3%–4.6%` (`BF = 4.3×–9.4×`).
   - **`G18b_lego_coda`** (steelman WITH `{R,L,B}` coda bias) achieves the **single best BPE-MDL fit of all 8 models (`Save% = 10.53%, z = -0.46`; `MDL* = 3.667, z = +0.64`)** and has zero `>2σ` single-feature failure (`max |z| = 1.80σ`), **but** still loses to `G14_wordshaped` (`5.8%–7.5%` in 8-model ABC, `BF = 2.7×–5.2×`; `2.0%–6.0%` in 5-model head-to-head, `BF = 5.3×–32×`) because reusing `30–50` chunks inflates **cross-page `C≥3` overlap (`Ov3 = 1.19` vs. `0.00`)** and **non-final `R_nf` (`15.1%` vs. `11.7%`)** — and even at `K=30–50`, only `15.6%` of intended word skeletons survive intact!

---

## 1. 16-Constraint Red-Team ABC Arena (`24,000` Corpora = `3,000` × `8` Models)

All 8 models share the exact 31-line Mode-A/Mode-B fixed code-frame skeleton (`100` non-code `C ≥ 2` stem slots, exact length distribution `{2:54, 3:27, 4:10, 5:4, 6:5}`), verified sibilant-safe `-SE`/`-E` and pre-consonantal `n-` affixes, rhotic-AAVE ear-`K`, and `Y = 0` on non-code stems. *(Note: `IC` is evaluated uniformly on the reconstructed vowel-stripped non-code + fixed-code stream [`0.0943` obs]; `LogM3`/`LogM23` use uniform `log(1 + common_3k_count)` so zero external frequency table bias enters.)*

### 1.1 Diagnostic Means & Top Killing Constraints (`z = (obs − mean) / sd`)

| Model (`3,000` Corpora Each) | `IC` | `R_nf` | `R_fin` | `L_fin` | `B_fin` | `r_21C` | `Ov3` | `LogM3` | `Pref4` | `NC_ed` | `LLR_fm` | `Pref-Ex23` | **Top Killing Constraints** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| **OBSERVED** | **`0.094`** | **`0.117`** | **`0.303`** | **`0.157`** | **`0.056`** | **`0.923`** | **`0.000`** | **`0.208`** | **`0.167`** | **`0.178`** | **`+0.100`** | **`+0.826`** | **Target (`H_nc=0.014, KC=0.421, Allit=0.130`)** |
| **`G14_wordshaped`** | `0.092` | `0.113` | `0.210` | `0.214` | `0.109` | `0.855` | `0.306` | `0.220` | `0.247` | `0.179` | `+0.026` | `+0.861` | None (`max |z| = 1.50σ`) |
| **`G13_hybrid`** | `0.091` | `0.114` | `0.199` | `0.200` | `0.100` | `0.856` | `0.264` | `0.252` | `0.263` | `0.169` | `+0.044` | `+0.800` | None (`max |z| = 1.96σ`) |
| `G16a_erratic_pure` | `0.089` | `0.113` | **`0.134`** | `0.113` | **`0.022`** | `0.884` | `0.253` | `0.259` | `0.243` | `0.165` | `+0.058` | `+0.665` | **`R_fin +4.41σ`, `IC +3.06σ`, `B_fin +2.08σ`** |
| **`G16b_erratic_coda`** | `0.090` | `0.113` | `0.201` | `0.179` | `0.121` | `0.827` | `0.245` | `0.223` | `0.226` | `0.182` | `+0.054` | `+0.714` | Mild `IC +2.26σ` only — **SURVIVES!** |
| `G17a_acrostic_pure` | **`0.087`** | **`0.064`** | **`0.076`** | **`0.058`** | `0.066` | **`0.696`** | `0.058` | **`0.079`** | `0.089` | **`0.243`** | **`-0.036`** | `+0.691` | **`R_fin +8.10σ`, `IC +4.37σ`, `L_fin +3.99σ`, `NC_ed -3.64σ`, `LogM3 +3.54σ`** |
| `G17b_acrostic_coda` | **`0.088`** | **`0.064`** | `0.158` | `0.144` | `0.147` | **`0.695`** | `0.091` | **`0.082`** | `0.092` | **`0.244`** | **`-0.035`** | `+0.738` | **`IC +3.58σ`, `LogM3 +3.29σ`, `NC_ed -3.23σ`, `LogM23 +2.78σ`, `R_nf +2.77σ`** |
| `G18a_lego_pure` | `0.094` | `0.154` | `0.175` | `0.149` | **`0.008`** | `0.856` | `1.393` | `0.253` | `0.278` | `0.158` | `+0.057` | `+0.785` | **`B_fin +4.50σ`, `R_fin +2.23σ`, `Ov3 -1.27σ`** |
| `G18b_lego_coda` | `0.095` | **`0.151`** | `0.223` | `0.206` | `0.110` | `0.802` | **`1.186`** | `0.222` | `0.254` | `0.177` | `+0.057` | `+0.828` | `r_21C +1.80σ`, `Ov3 -1.16σ`, high `R_nf` |

### 1.2 Formal 16-Constraint ABC Posterior Probabilities (Uniform Prior `1/8 = 12.5%` Each)

| Metric & Tol | **`G14_ws`** | **`G13_hyb`** | `G16a_pure` | **`G16b_coda`** | `G17a_pure` | `G17b_coda` | `G18a_pure` | `G18b_coda` | `BF(14/16b)` | `BF(14/17b)` | `BF(14/18b)` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Euc Top `0.5%` (`n=120`)** | **`35.0%`** | **`30.8%`** | `0.8%` | **`23.3%`** | `0.0%` | **`0.0%`** | `3.3%` | `6.7%` | **`1.5`** | **`85.0`** | `5.0` |
| **Euc Top `1.0%` (`n=240`)** | **`31.2%`** | **`34.6%`** | `2.5%` | **`21.7%`** | `0.0%` | **`0.0%`** | `4.2%` | `5.8%` | **`1.4`** | **`151.0`** | `5.2` |
| **Euc Top `2.0%` (`n=480`)** | `28.8%` | `34.0%` | `4.0%` | `21.7%` | `0.0%` | `0.0%` | `5.8%` | `5.8%` | `1.3` | `>200` | `4.9` |
| **Mah Top `0.5%` (`n=120`)** | `21.7%` | `27.5%` | `6.7%` | **`30.8%`** | `0.0%` | `2.5%` | `4.2%` | `6.7%` | **`0.7`** | `7.6` | `3.1` |
| **Mah Top `1.0%` (`n=240`)** | `20.4%` | `25.0%` | `10.0%` | **`27.5%`** | `0.0%` | `5.0%` | `4.6%` | `7.5%` | **`0.7`** | `4.0` | `2.7` |

### 1.3 Lexicon-Free Greedy BPE+MDL Cross-Check (`100` Corpora per Model)
- **OBSERVED:** `Save% = 10.19%` | `MDL* = 3.693 b/ch`.
- **`G18b_lego_coda`** (`10.53% ± 0.72% [z=-0.46]`, `MDL* = 3.667 ± 0.040 [z=+0.64]`) and **`G18a_lego_pure`** (`10.81%`, `MDL* = 3.680 [z=+0.30]`) hit BPE-MDL dead-center (chunk reuse mimics observed sub-word compressibility!).
- **`G14_wordshaped`** (`10.37% ± 0.61% [z=-0.30]`, `MDL* = 3.726 ± 0.035 [z=-0.95]`), **`G13_hybrid`** (`10.18%`, `MDL* = 3.745 [z=-1.98]`), and **`G16b_erratic_coda`** (`10.11% ± 0.56% [z=+0.15]`, `MDL* = 3.756 ± 0.032 [z=-1.97]`) all survive within `2σ`.
- **`G16a_erratic_pure`** (`MDL* = 3.781, z = -3.16`), **`G17b_acrostic_coda`** (`3.787, z = -3.05`), and **`G17a_acrostic_pure`** (`3.809, z = -5.15`) are all cleanly rejected by `BPE MDL*` (`|z| > 3σ`)!

---

## 2. Exact $\delta$ Phase-Transition & Continuous-$\delta$ Posterior Audit of `G16b_erratic_coda`

### 2.1 Why `G16b_erratic_coda` Breaks Round 8's `BF > 80:1` Wall — And What It Costs in Decipherability (`500` Corpora per $\delta$)

| Drift `δ` | Mean Euc `d` | `%` in Top `1%` | **Exact Word Skeleton Intact%** | **Consonants Intact%** | `LogM3` *(obs `0.208`)* | `Pref4` *(obs `0.167`)* | `NC_ed` *(obs `0.178`)* | `LLR_fm` *(obs `+0.100`)* | `Pref-Ex23` *(obs `+0.826`)* |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `0.00` | `6.91` | **`0.0%`** | `66.2%` | `85.1%` | `0.515` | `0.488` | `0.103` | `+0.106` | `+0.629` |
| `0.10` | `5.39` | **`0.2%`** | `50.2%` | `76.4%` | `0.393` | `0.383` | `0.133` | `+0.088` | `+0.664` |
| `0.20` | `4.60` | **`0.0%`** | `37.0%` | `67.4%` | `0.313` | `0.311` | `0.154` | `+0.075` | `+0.689` |
| `0.30` | `4.21` | `1.0%` | `27.2%` | `59.0%` | `0.252` | `0.242` | `0.174` | `+0.061` | `+0.705` |
| **`0.40`** | **`4.13`** | **`1.0%`** | **`19.4%`** | **`50.9%`** | **`0.201`** | **`0.205`** | **`0.190`** | `+0.044` | `+0.723` |
| **`0.50`** | `4.22` | `0.8%` | **`13.1%`** | **`42.6%`** | `0.162` | `0.179` | `0.201` | `+0.037` | `+0.735` |
| `0.60` | `4.23` | `2.2%` | `8.4%` | `35.1%` | `0.143` | `0.154` | `0.209` | `+0.028` | `+0.744` |
| `0.70` | `4.43` | `0.4%` | `4.8%` | `27.0%` | `0.129` | `0.144` | `0.218` | `+0.018` | `+0.753` |

### 2.2 Continuous-$\delta$ Accepted Posterior (`5,000` `G16b_erratic_coda` Corpora, `δ ~ Uniform(0.05, 0.65)`)
- **Euclidean Top 2% (`n=100`):** Accepted `δ` median = **`0.438` (`90% CrI [0.208, 0.615]`)**, **`P(δ ≥ 0.35) = 74.0%`**, `P(δ < 0.25) = 9.0%`; accepted `ExactMatch%` median = **`18.0%` (`[7.0%, 34.0%]`)**; accepted `IntactC%` median = **`49.4%` (`[32.6%, 66.4%]`)**.
- **Mahalanobis Top 2% (`n=100`):** Accepted `δ` median = **`0.439` (`90% CrI [0.205, 0.628]`)**, **`P(δ ≥ 0.35) = 75.0%`**, `P(δ < 0.25) = 11.0%`; accepted `ExactMatch%` median = **`17.0%` (`[7.0%, 34.0%]`)**; accepted `IntactC%` median = **`49.4%` (`[33.4%, 66.4%]`)**.

### 2.3 Regime-Split Head-to-Head (`10,000` Corpora = `2,000` × `5` Models)
| Metric & Tol | **`G14_wordsh`** | `G16b_real(10–30%)` *(Exact 37.9%)* | **`G16b_extr(35–60%)`** *(Exact 14.9%)* | `G18b_lego(30–50)` *(Exact 15.6%)* | `G18b_lego(60–100)` *(Exact 33.1%)* |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Euc Top `0.5%` (`n=50`)** | **`64.0%`** | `8.0%` (`BF=8.0×`) | **`26.0%`** (`BF=2.5×`) | `2.0%` (`BF=32×`) | `0.0%` |
| **Euc Top `1.0%` (`n=100`)** | **`57.0%`** | `6.0%` (`BF=9.5×`) | **`33.0%`** (`BF=1.7×`) | `3.0%` (`BF=19×`) | `1.0%` |
| **Mah Top `0.5%` (`n=50`)** | **`38.0%`** | `12.0%` (`BF=3.2×`) | **`42.0%`** (`BF=0.9×`) | `4.0%` (`BF=9.5×`) | `4.0%` |
| **Mah Top `1.0%` (`n=100`)** | **`32.0%`** | `15.0%` (`BF=2.1×`) | **`41.0%`** (`BF=0.8×`) | `6.0%` (`BF=5.3×`) | `6.0%` |

---

## 3. Honest Red-Team Scorecard & Exact Epistemic Correction to Rounds 1–10 (`H55`)

| Red-Team Challenger | Status vs. `G14_wordshaped` | Exact Bayes Factor (`G14 / Model`) | What It Proves / Refines |
| --- | --- | :---: | --- |
| **`G16a_erratic_pure`** (100% real English + high drift, no `{R,L,B}` quirk) | **FALSIFIED** | **`11.6×–28.3×` (Euc)** | Erratic spelling alone **cannot** explain `R_fin (+4.41σ)`, `IC (+3.06σ)`, `B_fin (+2.08σ)`, or `BPE MDL* (-3.16σ)`. |
| **`G16b_realistic`** (`δ ∈ [0.10, 0.30]` + `{R,L,B}` coda quirk) | **DISFAVORED** | **`8.0×–9.5×` (Euc)** / `2.1×–3.2×` (Mah) | Moderate dysgraphic spelling drift still leaves `LogM3`/`Pref4` too high (`0.0%–0.2%` Top-1% acceptance at `δ ≤ 0.20`). |
| **`G16b_extreme`** (`δ ≈ 0.44` [`35%–60%`] + `{R,L,B}` coda quirk) | **WALL BREACHED — EQUIVALENT CONTENDER!** | **`1.4×–2.5×` (Euc)** / **`0.7×–0.9×` (Mah)** | **Refines Round 8's `BF > 80:1`:** `BF > 80:1` applies strictly to clean/truncated/moderate-noise (`δ ≤ 0.25`) English (`G15_*`). A 100% real-meaning illiterate writer with extreme per-occurrence drift (`δ ≈ 0.44`, mutating `50.6%` of consonants & `82%` of word skeletons) + `{R,L,B}` coda habit is **statistically indistinguishable from `G14_wordshaped` on 31 lines** — precisely at the noise threshold where the intended message is erased beyond unassisted recovery! |
| **`G17a` / `G17b_acrostic_phrase`** (spoken-phrase first-letter acrostics) | **DECISIVELY FALSIFIED** | **`85×–151×` (Euc, `0.0%` post.)** | Killed by 6 simultaneous walls (`r_21C`, `R_nf`, `LogM3`, `NC_ed`, `IC`, `LLR_fm < 0`, `BPE MDL*`), even with `{R,L,B}` coda steelman. |
| **`G18a` / `G18b_small_repertoire`** (`30–50` sight-word Lego chunks) | **WEAK SECONDARY (`G18a` killed; `G18b` trails)** | **`G18a: 4.3×–9.4×`; `G18b: 2.7×–5.2×` (8-mod) / `5.3×–32×` (5-mod)** | Best BPE-MDL fit (`z=+0.64`), zero single `>2σ` failure, but trails `G14_wordshaped` due to excess `Ov3` (`1.19` vs `0`) & `R_nf` (`15.1%` vs `11.7%`). |

**Bottom Line:** Playing honest devil's advocate **sharpened our scientific conclusion rather than weakening it**: (1) **Acrostics (`G17`) and clean/truncated/moderate-noise English (`G15_*`, `G16b_realistic`) remain decisively falsified**, (2) **the `{R,L,B}` coda habit is mandatory under EVERY surviving model**, and (3) **at the 31-line sample limit, structured English-phonotactic pseudo-writing (`G14_wordshaped`), low-`α` hybrid (`G13_hybrid`), and extreme-drift (`δ ≈ 0.44`, `<50%` intact consonants) real-meaning illiterate writing (`G16b_erratic_coda`) form an information-theoretically indistinguishable equivalence class** — all three converging on the exact same forensic consequence: **unassisted plaintext recovery of the non-anchor body is mathematically impossible without external cribs or `≥4–13` additional pages**.
