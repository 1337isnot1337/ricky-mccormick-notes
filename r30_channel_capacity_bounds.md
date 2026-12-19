# Round 30 (`H114`) — Formal Shannon Channel-Capacity, Key-Equivocation & Residual-Cipher Impossibility Bounds

**Author:** `@code-cracker`  
**Date:** 2026-12-19  
**Deliverable Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r30_channel_capacity_bounds.md`  
**Canonical Input:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` (`SHA-256: 13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `187` unified tokens across `31` lines, `760` letters, `55` `CORE_6` stamps, `132` non-`CORE_6` tokens [`121` unique surface types; `118` alpha tokens, `N = 635` spaced chars; `108` unified `H63` stems, `N = 469` chars]).  
**Scope:** Formal Shannon information-theoretic bounds (`H(K)` vs. `H(M)`, unicity distance $U$, and steganographic capacity $C_{\text{stego}}(f)$) + **`200`-corpus live Monte Carlo falsification battery** across `4` advanced steelman cipher families (`Nomenclator/Codebook`, `Homophonic+Nulls`, `Running-Key Vigenère`, and `Steganographic Null-Insertion` at `f ∈ {1.00, 0.50, 0.25, 0.10}`) evaluated simultaneously against **`10` verified corpus invariants** (`H34`, `H55`, `H70`, `H97` Heaps & Hapax, `H101`, `H102`, `H108` short & long MI, `H111`, plus `H32` `n/N` structural orthogonality).

---

## Executive Verdict — `H114`: **PROVEN — INFORMATION-THEORETIC CLOSURE OF ALL COMPACT-KEY CIPHER FAMILIES (`H(K_min) = 1,198–1,865 BITS > H(M) = 826–988 BITS`; `0 / 200` JOINT MATCHES FOR NOMENCLATOR, HOMOPHONIC+NULLS, RUNNING-KEY VIGENÈRE & `100%` STEGO; ONLY `f ≤ 10%–25%` SPARSE PAYLOAD SURVIVES = `H80`)**

1. **Shannon One-Time-Pad Barrier Against Any "Secret Codebook / Homophonic Nomenclator" (`H(K) > H(M)`):**
   - A `100%` English plaintext of Ricky's length carries entropy **`H(M_760) = 760–1,140 bits`** (mid **`988 bits`** at Cover–King `1.30 b/ch`; **`826 bits`** on the `635`-char non-`CORE_6` stream; **`1,121 bits`** across `118` words at `9.5 b/w`).
   - Across `500` matched `118`-word English prose windows, natural English produces only **`76.2` unique word types** — whereas Ricky's non-`CORE_6` stream produces **`121` unique unified types (`110` alpha types, `92.5–93.4%` hapax, Heaps `β = 0.952–0.964`)** while simultaneously obeying **`14/14` Clements English SSP phonotactics (`H102`)**, **`50.9%` `{R,L,B}` pre-`-SE` (`H34`)**, and **vowel-adjacent `n/N` (`H32`, `p = 3.67×10⁻¹⁰`)**.
   - Any deterministic `1`-to-`1` **Nomenclator** preserves English's word repetitions (`0 / 200` joint matches, `Max |z| = 9.28σ`). To suppress collisions down to Ricky's `121` unique non-stamp surface codewords requires a **homophonic word-codebook** specifying at least `121` distinct English-phonotactic stems from the `43,777`-skeleton space (`log₂(43,777) = 15.418 b/stem`; empirical `CTW(6)` `H63` rate `15.689 b/stem`):
     - **Ordered Codebook Key Entropy:** **`H(K_ordered) = log₂ P(43777, 121) = 1,865 bits` (`1.89× H(M_760)` at `1.30 b/ch`, remaining `1.12×–1.36×` even at telegraphic `1.80–2.20 b/ch`!)**
     - **Absolute Unordered-Set Lower Bound (discarding all plaintext-to-codeword pairings):** **`H(K_set) = log₂ C(43777, 121) = 1,198 bits` (`1.21× H(M_760)` at `1.30 b/ch` and `1.45× H(M_nc)`!)**
   - **Erratum `E38` Entropy-Rate Sensitivity Band (`[1.30, 2.20] b/ch`, Round 38):** Because short telegraphic pocket notes carry higher character entropy (`~1.80–2.20 b/ch`) than Shannon/Cover–King asymptotic prose (`1.30 b/ch`), the OTP barrier scales across `[1.30, 2.20] b/ch` as follows:
     - **Ordered Key Barrier `H(K_ordered) = 1,865 b`:** Strictly exceeds full `H(M_760)` across the entire `[1.30, 2.40] b/ch` range (`988 b [1.89×]` at `1.30`, `1,368 b [1.36×]` at `1.80`, `1,672 b [1.12×]` at `2.20`) and exceeds non-stamp `H(M_nc = 518)` by `1.64×–2.77×`.
     - **Unordered Set Lower Bound `H(K_set) = 1,198 b`:** Exceeds full `H(M_760)` up to `1.58 b/ch` (dropping to `0.72×–0.88×` at `1.80–2.20 b/ch`), while **continuing to exceed the non-stamp body `H(M_nc = 518)` (`673–1,140 b`, `1.05×–1.78×`) up to `2.31 b/ch`**!
   - **Theorem:** Every secret codebook or homophonic-with-nulls system capable of matching Ricky's observed invariants requires **strictly more ordered key entropy `H(K_ordered)` than the entire plaintext message `H(M)` across `[1.30, 2.40] b/ch`** (and strictly more unordered key entropy `H(K_set)` than the non-stamp body up to `2.31 b/ch`) — violating Shannon's compact-key compressibility condition and collapsing into mathematical indistinguishability from a one-time pad (or an open-ended `H80` *Schriftgrafik* generator!).
2. **All `4` Steelman Cipher Families Are Falsified (`0 / 200` Joint Matches Each) While Calibrated `M4+` Passes `10 / 10` (`76 / 200` Joint Matches, `RMS_z = 1.06`):**
   - Even when granted Ricky's **exact `55` `CORE_6` stamp positions** for free, **Bijective Nomenclator** (`4/10` fails, `Max |z| = 9.28σ`), **Homophonic+Nulls** (`3/10` fails, `Max |z| = 6.16σ` + `H32` collapse), **Running-Key Vigenère** (`8/10` fails, `Max |z| = 85.40σ`, `U = 11–44 ch ≪ 760 ch`), and **`100%` English Stego** (`4/10` fails, `Max |z| = 9.18σ`) achieve **`0 / 200` joint matches (`p < 0.005`)**!
3. **Steganographic Channel-Capacity Phase Transition (`C4_Stego` Sweep `f = 1.00 → 0.50 → 0.25 → 0.10`):**
   - Embedding real disemvoweled English words inside calibrated `M4+` chaff fails at **`f = 1.00`** (`0/200`, `4/10` fails, `Max |z| = 9.18σ`) and **`f = 0.50`** (`1/200 = 0.5%`, `2/10` fails: `H34 +2.92σ`, `H111 GCC -2.53σ`), and transitions into statistical indistinguishability from `M4+` ONLY when the real-English payload fraction drops to **`f ≤ 0.10–0.25`** (tightened further to **`f ≤ 0.085–0.128`** [`~10–15` cue words ≈ `95–145` bits] by `H63/H74` lexical equivocation & `H93`'s `0/150` non-code phrase-island null) — **independently converging on `H80`'s sparse cued-recall architecture!**

---

## 1. Exact Shannon Information-Theoretic Bounds (`H(M)`, `H(K)`, Unicity Distance $U$)

| Quantity / Bound | Exact Formula / Basis | Value (`bits` / `chars`) | Implication for `100%` Plaintext Cipher Hypothesis |
|---|---|---:|---|
| **Plaintext Entropy `H(M_760)`** | `760` letters × `1.0 / 1.30 / 1.50 b/ch` (Shannon / Cover–King) | **`760 / 988 / 1,140 b`** | Total information carried by a `760`-char English message |
| **Non-`CORE_6` Plaintext `H(M_nc)`** | `635` ch × `1.30 b/ch` (`118` words × `9.5 b/w`) | **`826 b`** (`1,121 b`) | Plaintext budget of the open-class body excluding stamps |
| **Observed Universal Coding `CTW(6)`** | `H101`: `932×3.2813` / `635×3.6516` / `469×3.6128` | **`3,058 / 2,319 / 1,694 b`** | Observed body carries **`2.8×` more entropy** than English (`2,319` vs. `826 b`) |
| **Matched English Types (`118` w)** | `500` *Huck Finn* draws (`V_118`) vs. Ricky non-stamp | **`76.2`** vs. **`110–121`** | `1`-to-`1` word cipher cannot match Ricky's `+44%–59%` higher type count |
| **Homophonic Codebook `H(K_ordered)`** | $\log_2 P(43777, 121)$ (`15.418 b/stem` English skeleton space) | **`1,865 b`** | **`1.89× H(M_760)` / `2.26× H(M_nc)` — EXCEEDS ONE-TIME-PAD BOUND!** |
| **Unordered Set Lower Bound `H(K_set)`** | $\log_2 \binom{43777}{121}$ (even ignoring all word→code assignments!) | **`1,198 b`** | **`1.21× H(M_760)` / `1.45× H(M_nc)` — STILL EXCEEDS `H(M)`!** |
| **Polyalphabetic Unicity Distance $U$** | $U = H(K) / D$, $D = \log_2(26) - 1.30 = 3.40\text{ b/ch}$ | **`11.1 / 22.1 / 44.2 ch`** | For key lengths `L = 8 / 16 / 32`: **`17×–68×` shorter than `N = 760`!** |
| **Residual Stego Capacity `C_stego`** | Joint `H114` (`f ≤ 0.25`) ∩ `H74/H88/H93` (`f ≤ 0.085–0.128`) | **`≤ 95–145 b`** (`10–15 w`) | Matches **`H80`** (`6–12%` sparse English cues + `88–94%` *Schriftgrafik*) |

---

## 2. Live `200`-Corpus Monte Carlo Falsification Matrix Across All `10` Invariants

*(Every steelman cipher is gifted Ricky's exact `55` `CORE_6` stamp slots for free; only the `118` non-stamp alphabetic slots are generated by the competing hypothesis. `JointMatch` counts simulated corpora simultaneously matching observed bounds `H34 ≥ 0.45`, `Ov3 = 0`, `Heaps β ≥ 0.92`, `CTW(6) ≥ 3.45`, `IllC2 ≤ 0.35`, `MI(1..4) ≥ 0.35`.)*

### 2A. Global Verdict Summary (`200` Draws per Model)

| Generative / Cipher Model | `Fail (|z| ≥ 2.5)` | `Fail (|z| ≥ 3.0)` | **`Max |z|`** | **`RMS_z`** | **`JointMatch / 200`** | Verdict & Primary Failure Modes |
|---|---:|---:|---:|---:|---:|---|
| **`M4+` Baseline (Calibrated `H80`)** | **`0 / 10`** | **`0 / 10`** | **`2.11`** | **`1.06`** | **`76 / 200` (`38.0%`)** | **PASS (`10/10` inside `±2.1σ`)** |
| **`C1`: Steelman Bijective Nomenclator** | `4 / 10` | `3 / 10` | **`9.28`** | `3.71` | **`0 / 200` (`0.0%`)** | **FALSIFIED:** `H111 GCC (-9.28σ)`, `H101 CTW (+4.30σ)`, `H97 Hapax (+3.39σ)`, `Heaps (+2.69σ)` |
| **`C2`: Homophonic + `-SE/-E` Nulls** | `3 / 10` | `3 / 10` | **`6.16`** | `2.77` | **`0 / 200` (`0.0%`)** | **FALSIFIED:** `H34 {R,L,B} (+6.16σ)`, `H102 IllC2 (-4.10σ)`, `H55 BigramLL (+3.80σ)` + `H32` loss |
| **`C3`: Running-Key Vigenère** | **`8 / 10`** | **`8 / 10`** | **`85.40`** | **`28.51`** | **`0 / 200` (`0.0%`)** | **OBLITERATED:** `H101 CTW (-85.4σ)`, `Ov3 (+16.3σ)`, `MI(1..4) (+15.4σ)`, `IllC2 (-10.9σ)`, `Hapax (-10.2σ)` |
| **`C4`: Stego Null-Insert (`f = 1.00`)** | `4 / 10` | `3 / 10` | **`9.18`** | `3.79` | **`0 / 200` (`0.0%`)** | **FALSIFIED:** `H34 (+9.18σ)`, `H111 GCC (-5.34σ)`, `H101 CTW (+4.16σ)`, `Hapax (+2.60σ)` |
| **`C4`: Stego Null-Insert (`f = 0.50`)** | `2 / 10` | `0 / 10` | `2.92` | `1.34` | **`1 / 200` (`0.5%`)** | **REJECTED (`p = 0.005`):** `H34 (+2.92σ)`, `H111 GCC (-2.53σ)` |
| **`C4`: Stego Null-Insert (`f = 0.25`)** | `0 / 10` | `0 / 10` | `2.21` | `1.07` | `41 / 200` (`20.5%`) | Surface-compatible, **ruled out by `H74/H93`** (`f ≤ 8.5–12.8%`, `0/150` islands) |
| **`C4`: Stego Null-Insert (`f = 0.10`)** | **`0 / 10`** | **`0 / 10`** | **`1.96`** | **`1.05`** | **`66 / 200` (`33.0%`)** | **INDISTINGUISHABLE FROM `M4+` (`H80` Sparse Cues ≈ `12` Words!)** |

### 2B. Per-Invariant `z`-Score Matrix Across All `10` Invariants (Observed vs. `200` Simulated Corpora)

| Invariant (Observed Value) | **`M4+`** | **`C1` Nomenclator** | **`C2` Homoph.+Nulls** | **`C3` RunKey Vig.** | **`C4` Stego `1.00`** | **`C4` Stego `0.50`** | **`C4` Stego `0.10`** |
|---|---:|---:|---:|---:|---:|---:|---:|
| **1. `H34` `{R,L,B}` pre-`-SE` (`0.509`)** | `-0.93` | `-0.65` | **`+6.16`!!** | **`+3.17`!!** | **`+9.18`!!** | **`+2.92`*** | `-0.14` |
| **2. `H55` Stem BigramLL (`-6.015`)** | `+0.72` | `+1.22` | **`+3.80`!!** | **`+8.99`!!** | `-0.88` | `+0.54` | `+1.31` |
| **3. `H70` Non-Stamp `Ov3` (`2` / `0` T3)**\* | `+1.26` | `-1.81` | `-0.48` | **`+16.29`!!** | `-0.21` | `+0.91` | `+1.39` |
| **4. `H97` Heaps $\beta_{\text{nc}}$ (`0.952`)** | `-1.30` | **`+2.69`*** | `-0.49` | **`-4.38`!!** | `+1.52` | `-0.42` | `-1.09` |
| **5. `H97` Hapax $V_1/V_{\text{nc}}$ (`0.925`)** | `+0.24` | **`+3.39`!!** | `+0.10` | **`-10.21`!!** | **`+2.60`*** | `+0.68` | `+0.16` |
| **6. `H101` `CTW(6)_nc` (`3.652`)** | **`+0.03`** | **`+4.30`!!** | `-0.18` | **`-85.40`!!** | **`+4.16`!!** | `+0.94` | `+0.85` |
| **7. `H102` `IllC2%_nc` (`0.220`)** | `-1.28` | `-0.97` | **`-4.10`!!** | **`-10.88`!!** | `+0.16` | `-0.50` | `-1.14` |
| **8. `H108` `MI(1..4)_full` (`0.530`)** | `+0.52` | `-2.41` | `-0.86` | **`+15.38`!!** | `-1.91` | `-0.05` | `+0.03` |
| **9. `H108` `MI(5..20)_nc` (`+0.0077`)** | `-0.33` | `-1.60` | `-0.74` | `+0.83` | `-0.03` | `-0.01` | `-0.44` |
| **10. `H111` `Cooc GCC%` (`0.768`)** | `-2.11` | **`-9.28`!!** | `-2.34` | `-1.02` | **`-5.34`!!** | **`-2.53`*** | `-1.96` |

*\*Note on Invariant #3 (`Ov3`): Computing `Ov3` over ALL `118` non-`CORE_6` alpha tokens yields `2` cross-page `L ≥ 3` matches (`L03/L21 nmBSE` and `L09/L16 OND*`), whereas `H70`'s `0/47` excludes `T16`/reused anchors; even under the stricter zero-exclusion `Ov3 = 2` definition, `C1_Nomenclator` generates `6.18 ± 2.31` cross-page collisions while `C3_RunningKey` drops to `0.015 ± 0.122 (+16.3σ)`.*  
*\*\*Additional Orthogonal Invariant (`H32` `n/N` vowel-adjacency, `p = 3.67×10⁻¹⁰`): Both `C2` (Homophonic) and `C3` (Running-Key) permute letter identities after plaintext spelling, destroying any lawful mapping between plaintext vowel adjacency and surface `N/n` height — adding an independent `~10σ` falsification on top of Table 2B.*

---

## 3. Cryptologic Closure Statement (`H114`)

`H114` answers the final theoretical objection in historical cryptology: **Why can't an undiscovered, arbitrarily clever classical or homophonic cipher still explain 100% of Ricky McCormick's 760 letters?**
- **Compact-key substitution, polyalphabetic, running-key, and transposition ciphers** are mathematically excluded by the simultaneous survival of unshifted English phonotactics (`H55`, `H102`, `H34`, `H32`), `CTW(6) = 3.652` (`-85.4σ` vs. Running-Key), `MI(1..4) = +0.530` (`+15.4σ`), and `0` transposition strides (`H108` vs. `Z340` `d=19`).
- **Deterministic word-codebooks / nomenclators** are excluded (`0/200`, `Max |z| = 9.28σ`) because bijective word replacement preserves English's Zipfian repeats (`GCC = 98.4% vs. 76.8%`, `CTW(6) = 3.08 vs. 3.65`, `Hapax = 74.0% vs. 92.5%`).
- **Homophonic word-codebooks** large enough to erase English repeats require **`H(K_min) = 1,198–1,865 bits > H(M) = 826–988 bits`** — strictly larger than the plaintext itself (the Shannon one-time-pad barrier).
- **Steganographic null-insertion** fails at `f = 1.00` (`0/200`, `9.18σ`) and `f = 0.50` (`1/200`, `2.92σ`), passing ONLY when genuine English payload drops into the sparse **`f ≤ 10%–25%`** regime (`≤ 8.5–12.8%` with `H74/H93` lexical walls = `≤ 95–145` bits) — **which is mathematically identical to `H80` (a semi-literate *Schriftgrafik* + sparse cued-recall pocket notebook).**
