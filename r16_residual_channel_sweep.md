# Round 16 (`H71`): Exhaustive Orthogonal Residual, Steganographic & Numeral-Sequence Channel Sweep

**Author:** `@code-cracker`  
**Date:** 2026-12-19  
**Corpus:** Final `#153`/`#149` 31-line consensus (`191` sub-tokens, `174` alpha-bearing tokens, `35` printed digits across `20` integer components / `18` parsed numeric values, `91` `n`/`N` glyphs, `18` audited overwrites, `70` `R` allographs, `29` ballistic physical ink contacts).  
**Null Calibration:** Every single channel is tested against **`10,000` exact permutation / scale-matched Monte Carlo nulls** (`1,000` shuffles for 10-combo `phase × polarity` 5-bit Baconian/Baudot sweeps and `500` shuffles for dictionary-substring scans), with explicit multiple-testing control and mechanistic de-confounding of any raw nominal signal.

---

## Executive Verdict — `H71`: **CLEAN NULL (ZERO HIDDEN ORTHOGONAL CODE)**

**Across all three orthogonal channel families — (A) 12 positional letter/acrostic/skip extracts, (B) deep numeral-sequence arithmetic/modular/encoding sweeps, and (C) 10 binary physical/allographic steganographic channels — ZERO hidden English plaintext, Caesar/Atbash cipher, Baconian/Baudot bit-stream, or modular-numeric cipher exists.**

Every single apparent nominal fluctuation (`p < 0.05` raw) dissolves cleanly upon mechanistic de-confounding against already-proven structural layers (`H32` `n-` bursts, `H38` `WLD nCBE` stamps, `H58` formulaic `R`-loops, and small-integer scale):

| Channel Family | Sub-Channels Tested | Raw Nominal Hits (`p < 0.05`) | After De-Confounding & Multiple-Testing Control | Final Verdict |
| :--- | :---: | :---: | :--- | :---: |
| **A. Positional Letter Extracts** | `12` streams (`L-init`, `L-fin`, `Tok-init`, `Stem-fin`, rev, skip-2) | `P1` Tok-Init (`p=0.0006`), `L-init` 1× `WANT` (`p=0.020`) | Removing `WLD nCBE` + consecutive `n-`/triad repeats drops `P1` to `BG_LL=-6.73` (`Bonf-12 p=0.149`, **`Dict4=0`**, `NOTES p=0.838`); `WANT` is a 4-letter chance hit across `12` streams (`Bonf=0.240`). **Zero English plaintext (`-6.7` to `-8.6` vs. Plain Eng `-5.47`).** | **CLEAN NULL** |
| **B. Numeral Sequence Deep Structure** | `20` ints / `18` vals / `35` digits (`diffs, ratios, runs, mod 2..26, Benford, A1Z26, ASCII, ZIP/area`) | `0`-digit absence (`0/35, p=0.025`), raw uniform `mod 24` (`Bonf-25=0.010`) | Raw `mod 24` is a **small-integer scale artifact** (`1,2,3,5,6` pile on residues `1–6`): vs. scale-matched null `Bonf-25=0.090` (NS), and unique multi-digit `≥10` (`n=11`) gives **`Bonf-25=1.000`** for ALL `25` moduli! Runs `p=0.802`, Benford `p=0.246`, A1Z26 `p=0.163`, STL `314/636/631/633` `0/4`. | **CLEAN NULL** *(save modest `0`-digit avoidance `p=0.025`)* |
| **C. Binary Physical & Allographic Stego** | `10` channels (`n/N`, resid `n/N`, overwrites, looped-`R`, touches, parens, hyphens, nums) × Runs, Autocorr, 5-bit **Baconian26 & Baudot/ITA2** | Formulaic `Looped-R` runs (`H58` clustering); zero Baconian/Baudot passes Bonf | Every binary channel is **100% NULL on Baconian26 & Baudot** (`min p = 0.045` raw across `20` tests → **`Bonf-20 = 0.900`**; all decoded strings are gibberish). Residual `n/N` (`runs p=0.774`), overwrites (`p=0.940`), and ballistic touches (`p=0.590`) are pure memoryless noise. | **CLEAN NULL** |

---

## 1. Part A — Positional Letter Extracts & Acrostic / Skip-Cipher Sweep (`10,000` Permutations Each)

Calibration reference: Plain English (`N = 176` concatenated common words) scores **`BG_LL = -5.471 nats/bg`**, `IC = 0.0829`.

| Extracted Positional Stream | `N` | `IC` | `BG_LL` | Shuffle `z` (`10k p`) | Best Caesar (`+k`, `p`) | Atbash `p` | `Dict≥4` (`null`, `p`) | Max Periodic Lag |
| :--- | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: |
| **Line-Initial (`31L`)** | `31` | `0.0495` | `-8.335` | `-0.02` (`0.5114`) | `+18` `-7.794` (`0.991`) | `0.749` | `1` [`WANT`] (`0.0`, `0.020`) | Lag 8 (`0.130`) |
| **Line-Initial REVERSED (`31L`)** | `31` | `0.0495` | `-8.624` | `-1.09` (`0.8598`) | `+15` `-7.328` (`0.208`) | `0.809` | `0` (`0.0`, `1.000`) | Lag 8 (`0.130`) |
| **Line-Final Raw (`31L`)** | `31` | `0.5097`* | `-5.401`* | `+0.95` (`0.1862`) | `+00` `-5.401` (`0.169`) | `1.000` | `0` (`0.0`, `1.000`) | Lag 5 (`0.615`*) |
| **Line-Final Affix-Stripped (`31L`)** | `31` | `0.1699` | `-8.382` | `-0.76` (`0.7776`) | `+17` `-6.252` (`0.254`) | `0.170` | `0` (`0.0`, `1.000`) | Lag 6 (`0.360`) |
| **Token-Initial All (`174a`)** | `174` | `0.1197` | `-7.749` | `+1.59` (`0.0541`) | `+17` `-7.093` (`0.577`) | `1.000` | `0` (`0.2`, `1.000`) | Lag 4 (`0.159`) |
| **Token-Initial REVERSED** | `174` | `0.1197` | `-7.758` | `+1.54` (`0.0634`) | `+17` `-6.849` (`0.015`) | `1.000` | `1` [`PANT`] (`0.2`, `0.168`) | Lag 4 (`0.159`) |
| **Token-Initial `P1` Only** | `86` | `0.1324` | `-7.153` | **`+2.97` (`0.0006`)**† | `+17` `-7.062` (`0.765`) | `1.000` | **`0`** (`0.1`, `1.000`) | Lag 4 (`0.195`) |
| **Token-Initial `NOTES` Only** | `88` | `0.1071` | `-8.362` | `-0.99` (`0.8377`) | `+17` `-7.085` (`0.327`) | `0.351` | `0` (`0.0`, `1.000`) | Lag 7 (`0.136`) |
| **Non-Code Stem-Final (`119t`)** | `119` | `0.1275` | `-7.405` | `-0.06` (`0.5216`) | `+01` `-6.998` (`0.925`) | `0.797` | `0` (`0.1`, `1.000`) | Lag 6 (`0.204`) |
| **Non-Code Cons-Final (`118t`)** | `118` | `0.1340` | `-7.611` | `+0.12` (`0.4460`) | `+01` `-6.864` (`0.960`) | `0.032` | `0` (`0.0`, `1.000`) | Lag 6 (`0.214`) |
| **Token-Initial Skip-2 Even** | `87` | `0.1403` | `-8.402` | `-2.20` (`0.9865`) | `+17` `-6.886` (`0.118`) | `1.000` | `0` (`0.1`, `1.000`) | Lag 6 (`0.185`) |
| **Token-Initial Skip-2 Odd** | `87` | `0.1018` | `-7.766` | `+0.13` (`0.4521`) | `+17` `-7.063` (`0.417`) | `0.988` | `0` (`0.1`, `1.000`) | Lag 2 (`0.153`) |

*(Raw strings for `31L` extracts: Line-Initial = `MTPAWANTFCPTWAVPNDMKSNMGMZNBLHD`; Line-Final Raw = `MCEEEEEGEEEELEEELLEEEEEEEELEREX` [\*high `IC=0.51` trivially reflects `22/31` lines ending in `-E`]; Line-Final Stripped = `MCBRBBNGBBBBLTTBLLRRBNRLRBLNRLX`.)*

**†Forensic De-Confounding of `Token-Initial P1 Only` (`p = 0.0006` raw):**
1. On `P1`, the already-proven Mode-A bigrams **`WLD nCBE` (`W→N` `9×`)**, **`WLD RCBRnSE` (`W→R` `2×`)**, and **`PRSE ON*` (`P→O` `3×`)** directly inject common English consonant bigrams (`WN, WR, PO`) into the token-initial string.
2. Stripping Mode-A stamps (`WLD, nCBE, PRSE, RCBRnSE`) leaves `N = 54` (`MMMNSMKATNNINDHTTAPXMNCCATLRVANNNNGNTTIFOCOPOTNSMLTNWT`), which STILL contains zero English words (`Dict4 = 0`) and sits `1.25 nats/bg` below English (`BG_LL = -6.716`), driven by consecutive identical-initial runs (`MMM`, `NN`, `TT`, `CC`, `NNNN`, `TT`) from `H32` `n-` clitic bursts and `H66` Mode-A slot repetition. Collapsing consecutive identical-initial repeats (`N = 45`) drops the signal to `BG_LL = -6.732` (`z = +2.20`, raw `p = 0.0124`, **`Bonf-12 p = 0.149` — non-significant**), while `NOTES` alone is strictly below chance (`z = -0.99, p = 0.838`). **Verdict: zero acrostic message.**

---

## 2. Part B — Numeral Sequence Deep Structure (`10,000` Matched Nulls)

- **Parsed Integer Stream (`n = 20`):** `[71, 74, 75, 194, 6, 2, 36, 74, 29, 175, 35, 651, 99, 84, 5, 3, 1, 2, 1, 2]` (total sum `= 1,619`; parsed value sum with `99.84` and `1/2 = 0.5` is `1,533.34`; Box 3 `L23–26` sum `= 1,104.84`).
- **Raw Printed Digit Stream (`N = 35`, consensus `#153` with `175` & `ZUNE`):** `71747519462367429175356519984531212`
  - **Digit frequencies `0..9`:** `0: 0, 1: 6, 2: 4, 3: 3, 4: 4, 5: 5, 6: 3, 7: 5, 8: 1, 9: 4`.
  - **Zero-Digit Absence (`0 / 35`):** Exact binomial probability under uniform `10%` is **`0.9^{35} = 0.0250`** (modest avoidance of `0`, already noted in `H58` and consistent with skipping `0` in handwritten/mental number generation; non-significant once Bonferroni-corrected across the 10-digit battery `10 × 0.025 = 0.250`).
  - **Leading-Digit Benford Test (`n = 20`):** `{1:4, 2:4, 3:3, 4:0, 5:1, 6:2, 7:4, 8:1, 9:1}` — indistinguishable from BOTH Benford's Law (`χ² = 10.29, p = 0.2455`) and Uniform `1..9` (`χ² = 8.80, p = 0.3594`).
- **Arithmetic Progression, Differences, Ratios & Monotone Runs:**
  - Adjacent differences: `[+3, +1, +119, -188, -4, +34, +38, -45, +146, -140, +616, -552, -15, -79, -2, -2, +1, -1, +1]` — zero constant step or geometric ratio outside the `P1 L09–11` triad (`71, 74, 75`). Only `74` (`2×`), `2` (`3×`), and `1` (`2×`) repeat.
  - **Wald–Wolfowitz Up/Down Monotone Runs (`10k` perms):** Integer stream `runs = 11` (exp `10.47, z = +0.25, p = 0.8015`); value stream `runs = 10` (exp `9.47, z = +0.27, p = 0.8118`) — **pure random ordering**.
- **Modular Residue Sweep (`mod 2..26`, `10,000` Monte Carlo Nulls, `Bonf-25`):**
  - **Raw scale-blind uniform test:** `mod 24` initially appeared significant (`χ² = 61.60, raw p = 0.0004, Bonf-25 = 0.0100`) because **9 of the 20 integers are tiny single-digit counts/fractions (`1, 1, 2, 2, 2, 3, 5, 6`)** that pile trivially onto residues `1–6` (alongside `74 ≡ 194 ≡ 2 mod 24` and `75 ≡ 99 ≡ 651 ≡ 3 mod 24`).
  - **De-Confounded Controls (Kill `mod 24` Completely):**
    1. **Scale-matched null (`9` draws from `[1..9]` + `11` draws from `[10..699]`):** `mod 24` drops to `raw p = 0.0036`, **`Bonf-25 = 0.0900` (NS)**.
    2. **Unique multi-digit integers `≥ 10` (`n = 11`: `71, 74, 75, 194, 36, 29, 175, 35, 651, 99, 84`):** Best of all 25 moduli is `mod 7` (`raw p = 0.0539`, **`Bonf-25 = 1.000`**); `mod 24` is `raw p = 0.0709`, **`Bonf-25 = 1.000`**!
- **Direct Encoding & St. Louis Geographic/Telecom Checks:**
  - **A1Z26 (`mod 26`):** `SVWLFBJVCSIAUFECABAB` — `BG_LL = -7.540` (`10k perm p = 0.1631`, best Caesar `-7.498`, zero English).
  - **ASCII printable subset (`65–122`):** `[(71,'G'), (74,'J'), (75,'K'), (74,'J'), (99,'c'), (84,'T')]` — random `GJKJcT`.
  - **St. Louis Phone / ZIP / Lat-Lon (`314`, `636`, `631`, `633`, `38.6°N / 90.2°W`):** `0 / 4` area/ZIP prefixes present in the 35-digit stream; zero `38`/`90` coordinate pairs.

---

## 3. Part C — Binary Physical & Allographic Steganographic Channels (`10,000` Shuffles Each)

Every binary physical/orthographic sequence was evaluated for: (i) **Wald–Wolfowitz runs**, (ii) **lag `1..5` autocorrelation**, and (iii) **5-bit Baconian26 (`A=00000..Z=11001`)** & **5-bit Baudot/ITA2** English decoding across all `10` (`2` polarities × `5` bit-phase offsets) alignments vs. `1,000` shuffled bit-streams.

| Binary Channel | `N` (`1`s) | Runs (`Exp`, `10k p`) | Lag-1 `ac1` (`10k p`) | `ac2..ac5` | Best 5-Bit Baconian26 (`1k p`, decoded) | Best 5-Bit Baudot/ITA2 (`1k p`, decoded) | Mechanistic Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`n`/`N` Case Stream (all)** | `91` (`27`) | `33` (`39.0`, `0.177`) | `+0.135` (`0.222`) | `[-0.14,-0.09,+0.08,+0.10]` | `-6.329` (`0.058`, `TTHNPRSHOOT`) | `-6.042` (`0.257`, `TETAREBQIST`) | **NULL** (`H32` vocalic rule, zero stego) |
| **`n`/`N` Residual Exceptions** | `91` (`14`) | `24` (`24.7`, `0.774`) | `-0.002` (`1.000`) | `[0.00,-0.09,-0.01,-0.09]` | `-7.270` (`0.719`, `RIQAAACIADAAUCADBA`) | `-5.239` (`0.479`, `HEETREETT`) | **PURE NOISE** (uncorrelated slips) |
| **Overwrite Stream (`188` tok)** | `188` (`18`) | `33` (`33.6`, `0.940`) | `+0.016` (`1.000`) | `[+0.08,+0.02,+0.08,-0.04]` | `-7.623` (`0.516`, `XNLXPRPP`) | `-5.589` (`0.835`, `LEDRTU`) | **PURE NOISE** (`H56` `D+W` motor restarts) |
| **Overwrite Lines (`31L`)** | `31` (`12`) | `16` (`15.7`, `1.000`) | `-0.056` (`0.850`) | `[+0.21,-0.19,-0.16,-0.12]` | `-6.081` (`0.335`, `PCRINA`) | `-6.901` (`0.761`, `OHRA`) | **PURE NOISE** |
| **Ballistic Touch Lines (`31L`)** | `31` (`14`) | `18` (`16.4`, `0.590`) | `-0.144` (`0.481`) | — | `-8.469` (`0.994`, `YVVE`) | — | **PURE NOISE** (`H64` lifted-pen print) |
| **Looped-Knot `R` (all `70` `R`s)** | `70` (`31`) | Clustered (`H58` stamps)* | Positive (`H58`)* | Positive (`H58`)* | `-6.979` (`0.365`, `IACCACVH`) | `-6.217` (`0.045`†, `HEEERKW`) | **ZERO STEGO** (`H58` motor automatization) |
| **Parenthesis Lines (`31L`)** | `31` (`12`) | `12` (`15.7`, `0.176`) | `+0.226` (`0.250`) | `[+0.35,-0.04,-0.07,-0.20]` | `-6.466` (`0.515`, `DAUC`) | `-6.448` (`0.581`, `ZTRE`) | **NULL** |
| **Hyphen Lines (`31L`)** | `31` (`7`) | `9` (`11.8`, `0.212`) | `+0.167` (`0.300`) | `[-0.26,-0.06,-0.03,+0.02]` | `-5.201` (`0.087`, `MAMEA`) | `-5.237` (`0.173`, `TETT`) | **NULL** |
| **Numeral Lines (`31L`)** | `31` (`13`) | `11` (`16.1`, `0.060`) | `+0.321` (`0.080`) | `[+0.37,+0.06,+0.11,0.00]` | `-6.026` (`0.295`, `ADUEP`) | `-7.720` (`0.950`, `EGUV`) | **NULL** (`L09–11` + `Box 3` blocks) |

*\*Note on Looped-`R` stratification (verified verbatim against `r11_allograph_census.md` §3.2): formulaic `RCBRn(S)E` + `(n)PRSE` loops (`16/19 = 84.2%`, concentrated on `P1` `13/14`) drive macro-clustering (`H58`, `p = 7.80e-5`), whereas non-formulaic `R` loops show no significant page bias (`P1 7/20 = 35.0%` vs. `NOTES 8/31 = 25.8%`, Fisher `p = 0.54`). †The single lowest 5-bit score across all `18` Baconian/Baudot sweeps (`p = 0.0450` raw → `HEEERKW`) yields `Bonf-18 = 0.810` and is literal gibberish.*

---

## 4. Conclusion (`H71`)

Combined with `@phonetic-decoder`'s `H70` MDL closure, this exhaustive sweep closes the very last theoretical escape hatch for hidden sub-surface encoding in the Ricky McCormick notes: **there is no acrostic, no positional skip-cipher, no hidden modular or A1Z26 numeral cipher, and no Baconian/Baudot physical-allograph steganography anywhere in the corpus.** Every statistically real pattern in the notes belongs exclusively to our verified macro-structural, psycholinguistic, and physical layers (`H32, H34, H35, H38, H45, H47–H50, H52–H68`).
