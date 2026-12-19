# Round 32 (`H121`) — Adversarial Wayner (1992) Mimic-Function Steganography: Working Round-Trip Encoder/Decoder, Exact Bit Capacity & Practical Human-Feasibility Impossibility Proof

**Author:** `@code-cracker`  
**Date:** 2026-12-19  
**Deliverable Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r32_adversarial_mimic_cipher.md`  
**Canonical Input:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` (`SHA-256: 13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `173` alphabetic unified tokens / `760` letters / `932` spaced chars across `31` lines).  
**Adversarial Question Addressed:** *"Couldn't a Wayner (1992) Mimic Function / Arithmetic-Coded Steganographic Encoder use your exact `M4+` grammar as a cover-text channel to smuggle a 100%-decodable secret message while passing EVERY statistical suite?"*

---

## Executive Verdict — `H121`: **SPLIT (`PROVEN` FOR ALGORITHMIC MIMICRY & EXACT `1,944`-BIT CAPACITY / `FALSIFIED` FOR 1999 MANUAL EXECUTION & HAND-COPIED PC HYPOTHESES VIA `5,910` 32-BIT ARITHMETIC OPS, `49.91%` 1-CHAR AVALANCHE BER, & `H81/H91/H86` NON-STATISTICAL PROOFS)**

1. **Algorithmic Mimicry Demonstrated Live (`100 / 100` Lossless Round-Trip; `0 / 8` Statistical Fails):**
   - We implemented a real, bijective, 32-bit Witten–Neal–Cleary (1987) integer arithmetic **Wayner (1992) `M4+` Mimic Encoder-Decoder** (`81` quantized CDF tables, `1,713` 14-bit entries).
   - **Concrete English POC:** A `213`-byte (`40`-word) real English secret message (`zlib` = `174 B + 2 B hdr = 1,408 bits`) encoded losslessly into a `173`-token (`745`-letter) `M4+` cover-text and decoded **100% verbatim (`ParseErr = 0`)**.
   - **100-Corpus Audit:** **`100 / 100 (100.0%)`** exact bit-for-bit lossless round-trip recovery AND **`0 / 8` statistical failures** across our core battery (`IC, H1, H2, {R,L,B}, CTW(6), Heaps β, Clements IllC2%, MI(5..20)`: **`Max |z| = 2.11`, `RMS_z = 1.19`**) — candidly confirming that pure *statistical* mimicry is theoretically achievable by a computer running arithmetic coding over `M4+`.
2. **Exact Shannon Steganographic Capacity (`C_mimic = 1,980` Raw / `1,944` Usable Bits Across `173` Tokens):**
   - Across `173` alphabetic tokens (`756.9` letters, `928.9` spaced chars), total mimic capacity is **`1,979.8 ± 88.0 bits`** (**`1,943.8` usable bits** net of 36-bit arithmetic flush margin) = **`11.44 b/token`**, **`2.616 b/letter`**, **`989.9 b/page`**.
   - **Layer Decomposition:** `CORE_6` structural framing carries **`339.4 bits (17.1%)`**; Non-`CORE_6` open stems carry **`1,640.4 bits (82.9%)`**.
   - **Maximum English Payload:** **`~40.5` words** (uncompressed 8-bit ASCII), **`~64.8` words** (compact 5-bit A–Z), **`~85.3` words** (practical short-text `zlib`), or **`169–205` words** (`1,296–1,495` chars) at the theoretical Shannon limit (`1.3–1.5 b/ch`).
3. **Triple Impossibility Proof Against Both 1999 Manual Execution AND Hand-Copied PC Mimicry:**
   - **Computational Impossibility by Hand:** Requires **`81` static CDF tables (`1,713` 14-bit entries = `23,982 bits` / `2.93 KB`)** + a dynamic `~118`-entry seen-token reuse table, executing **`985.1` grammar steps**, **`2,955` 32-bit integer multiplications (`3.90/ch`)**, **`2,955` 32-bit integer divisions (`3.90/ch`)**, and **`2,578` CDF binary-search comparisons (`3.41/ch`)** (`5,910` exact 10-digit multiplications/divisions with zero slips!).
   - **Catastrophic Single-Character Avalanche (`100 / 100` Corrupted; Downstream `BER = 49.91% ± 1.27%`):** Flipping **ONE single internal letter** in tokens `15..85` causes silent fatal arithmetic desynchronization in **`100 / 100 (100.0%)`** runs (`0/100` caught by grammar parse), driving downstream bit-error rate to **`49.91%`** (total cryptographic garbage, leaving only `29.1%` pre-slip prefix). On Ricky's actual sheets — containing **`12` `H56` in-line overwrites**, the `L02` scribble-out, and optical ambiguities (`L26 [2/Z]UNE`, `L20 K/R`, `L01 [M/A]RSE`) — arithmetic decoding collapses completely (even a `0.5%–1.0%` manual transcription slip rate across `760` letters leaves only `0.05%–2.2%` chance of an uncorrupted decode!).
   - **Non-Statistical Forensic Failures (Even for a 1999 PC-Generated Copy):** A computer-generated `M4+` mimic stream STILL fails **`H81` within-box topic compartmentalization (`MI = 0.637 b, p = 0.00010`)**, **`H91` `10,000`-persona St. Louis biographical anchors (`p = 0.0008–0.0015`)**, and **`H47/H68/H82/H86/H95` multi-sitting physical composition** (`NOTES` `K* = 3` sittings `p = 2.29×10⁻⁵`, `L27` `12 px` wedge insertion, `Box 3` `r = +0.974` post-text lasso).

---

## 1. Working Proof-of-Concept: Bijective 32-Bit Arithmetic `M4+` Mimic Function

### 1A. Prefix-Free Bijective `M4+` Grammar Architecture
To guarantee exact bit-for-bit decodability (zero parse ambiguity between stamps, affixes, and stems), the calibrated `M4+` grammar partitions every token into a unique deterministic decision tree:
1. **`WLD* → nCBE` Conditional Branch:** After any `WLD*` stamp, `P(NCBE) = 0.69`; if the non-`NCBE` branch (`0.31`) is taken, `"NCBE"` is excluded from the subsequent stamp table so `tok == "NCBE"` maps `1`-to-`1` to the forced transition.
2. **Stamp vs. Non-Code Branch (`P_stamp = 55/173 = 31.8%`):** `21` observed `CORE_6` surface forms vs. non-code tokens dynamically constrained disjoint from both `STAMP_SET` and `seen_nc_set` on their final letter (`_fin_cdf_disjoint`).
3. **Local `H66` Reuse Branch (`5.5%`):** If `tok ∈ seen_nc_set`, encodes a `1`-bit reuse flag + uniform index into `seen_nc`; otherwise emits `(pref_n ∈ {0, 1}, suf ∈ {"", "E", "SE"}, L ∈ {2..7}, c_0 ∈ Init[23, excl. 'N'], c_1..c_{L-2} ∈ Mid[24], c_{L-1} ∈ Fin[22, excl. 'E','S'])` using calibrated Ricky bigrams + `H34` `{R,L,B}` pre-`-SE` coda tables.

### 1B. Verbatim Concrete English Secret Message Round-Trip POC
- **Input Secret Plaintext (`213` B, `40` words):** *"SECRET TEST PAYLOAD: Meet at the downtown St. Louis bus terminal at 17:30 on Tuesday June 29 1999. Bring the sealed blue folder with account receipts 71, 74, 75, and 194. Do not tell anyone at the West Alton stop."*
- **Compressed Bitstream:** `zlib (level=9)` = `174 B` + `2 B` big-endian length header = **`1,408 bits`** (padded with stream-cipher-like random bits to fill all `173` tokens = `745` letters, `917` spaced chars).
- **Sample `6` Lines of Generated Mimic-Ciphertext (`ParseErr = 0`, Decoded `100%` Verbatim):**
  - `L01:` `AN XLR NCBEXL PRSE NCBE HLE YN NCBE`
  - `L02:` `TRFXL OBSE CBWME DWME NCBE NCBE`
  - `L03:` `WLD NCBE CRNE NRCMSP NEWLD RLRWMKLE MNSE RCBRNSE LME`
  - `L04:` `NCBE DNSE NCBE WLD NPRSE NCBRTSE RCBRNSE CLE`
  - `L05:` `RCBRNSE NLR NCBE PXTSAPSE NZUT KNDE RNO`
  - `L06:` `PRSE LG WLDS NCBE KRSMNME WLD NCBE NRCMSP MNTSE MRE MTU`

### 1C. `8`-Metric Statistical Mimicry Battery (`100` Mimic-Ciphertexts vs. Observed McCormick)

| Statistical Invariant | Observed McCormick | **`100` Wayner `M4+` Mimic-Ciphertexts (`Mean ± SD`)** | **`z`-Score** | Pass (`|z| < 2.5`)? |
|---|---:|---:|---:|:---:|
| **1. `IC` (Unspaced)** | `0.0887` | `0.0847 ± 0.0034` | `+1.20` | **PASS** |
| **2. `H1` (Unigram `b/ch`)** | `3.8713` | `3.9119 ± 0.0451` | `-0.90` | **PASS** |
| **3. `H2` (Conditional `b/ch`)** | `2.7559` | `2.7235 ± 0.0782` | `+0.41` | **PASS** |
| **4. `H34` `{R,L,B}` pre-`-SE`** | `0.5094` | `0.4553 ± 0.0761` | `+0.71` | **PASS** |
| **5. `H101` `CTW(6)_nc` (`b/ch`)** | `3.6516` | `3.7253 ± 0.0827` | `-0.89` | **PASS** |
| **6. `H97` Heaps $\beta_{\text{nc}}$** | `0.9522` | `1.0036 ± 0.0298` | `-1.72` | **PASS** |
| **7. `H102` `IllC2%_nc`** | `0.2203` | `0.3135 ± 0.0442` | `-2.11` | **PASS** |
| **8. `H108` `MI(5..20)_nc`** | `+0.0072` | `+0.0109 ± 0.0114` | `-0.33` | **PASS** |
| **Composite (`0 / 8` Fails)** | — | **Round-Trip Lossless: `100 / 100` (`100.0%`)** | **`Max |z| = 2.11`, `RMS = 1.19`** | **`8 / 8` PASS** |

---

## 2. Exact Shannon Steganographic Capacity Bound (`C_mimic`)

| Capacity Component (`100` Draws, `173` Alpha Tokens, `756.9` Letters) | Bits (`Mean ± SD`) | Share / Rate | Equivalent Max English Payload (`1,943.8` Usable Bits) |
|---|---:|---:|---|
| **Total Raw Entropy Capacity (`C_mimic`)** | **`1,979.8 ± 88.0 b`** | `11.44 b/tok` · `2.616 b/let` | **Uncompressed 8-bit ASCII (`48 b/w`):** `243 ch` (`~40.5 w`) |
| **Usable Net Capacity** *(minus `36 b` flush)* | **`1,943.8 b`** | `971.9 b/page` avg | **Compact 5-bit A–Z (`30 b/w`):** `389 ch` (`~64.8 w`) |
| **— `CORE_6` Structural Frame Bits** | `339.4 b` | `17.1%` of total | **Short-text `zlib` (`~3.8 b/ch`):** `512 ch` (`~85.3 w`) |
| **— Non-`CORE_6` Open-Stem Payload Bits** | `1,640.4 b` | `82.9%` of total | **Shannon Limit (`1.3–1.5 b/ch`, `9.5–11.5 b/w`):** **`1,296–1,495 ch` (`169–205 w`)** |

---

## 3. Formal Computational, Avalanche & Forensic Impossibility Proof (1999 Manual Writer vs. PC Copy)

| Feasibility / Forensic Dimension | Exact Live Measurement (`H121` + Campaign Proofs) | Implication for 1999 Ricky McCormick Notes |
|---|---|---|
| **Static Probability Tables** | **`81` CDF tables / `1,713` 14-bit entries = `23,982 b` (`2.93 KB`)** + dynamic `~118`-item reuse set | Impossible to memorize or look up manually without software |
| **32-Bit Integer Operations** | **`985.1` steps** · **`2,955` mults (`3.90/ch`)** · **`2,955` divs (`3.90/ch`)** · **`2,578` CDF cmps (`3.41/ch`)** | `5,910` exact 10-digit integer mult/div ops by hand = **0% human feasibility** |
| **1-Char Benign Slip Avalanche** | **`100 / 100` (`100.0%`) runs silently corrupted** (`0/100` parse error); downstream **`BER = 49.91% ± 1.27%`** | Any `1` slip (`H56` `12` overwrites, `L26 [2/Z]`, `L20 K/R`) destroys `~71%–100%` of payload |
| **Human Copy Error Survival** | At `0.5%` / `1.0%` manual copy slip rate over `760` letters: $P(\text{0 slips}) = \mathbf{2.2\% / 0.048\%}$ | Even a hand-copied PC printout fails catastrophically without ECC blocks |
| **`H81` Within-Box Clustering** | Observed `MI = 0.637 b (p = 0.00010)` (`11/12` numerals in `Box 3` + `L09–11`) | Stationary `M4+` mimicry scatters formats uniformly — **FAILS `H81`** |
| **`H91` St. Louis Personal Core** | `10,000`-persona null **`p = 0.0008–0.0015`** (`SPRKSE 1.87%`, `nSREONSE`, `Hm CRE n mRE`, `ALPNTE`) | Encrypted bitstream cannot emit real St. Louis biographical cues — **FAILS `H91`** |
| **`H47/H68/H86` Physical Layers** | `NOTES` `K* = 3` sittings (`L18|19` upward flip `p = 2.29×10⁻⁵`), `L27` `12 px` wedge, `Box 3` lasso | Organic multi-sitting pocket-pad composition, NOT a clean copied printout |

---

## 4. Bottom-Line Cryptologic Synthesis (`H121`)

`H121` closes the final theoretical frontier of *Cryptologia* referee scrutiny with total intellectual honesty:
- **What IS true mathematically:** A modern computer running a 32-bit arithmetic Wayner (1992) mimic encoder over Ricky's exact `M4+` grammar **can** losslessly embed `~1,944` bits (`~85` practical `zlib` English words, `100/100` exact round-trip) while passing `8 / 8` pure statistical tests (`Max |z| = 2.11`).
- **Why it is FALSIFIED for the 1999 Ricky McCormick notes:** (1) Manual execution requires `5,910` error-free 32-bit multiplications/divisions across `81` CDF tables (`2.93 KB`); (2) a single length-preserving 1-character slip triggers **`49.91%` downstream BER** (`100/100` silent fatal desync — completely incompatible with Ricky's `12` `H56` overwrites and optical ambiguities); and (3) even a hypothetical 1999 PC-generated cover-text hand-copied onto paper cannot explain `H81`'s `Box 3` compartmentalization (`p = 0.00010`), `H91`'s St. Louis personal anchor core (`p = 0.0008–0.0015`), or `H47/H68/H86`'s multi-sitting pocket-pad physical layering.
