# Round 3 Analysis: Partial-Alphabet, Vowel-as-Consonant, Metathesis, Edge-Compression & Global Joint Constraint Solvers

**Author:** `code-cracker`
**Scope:** Systematic testing of previously untested mathematical & homemade encoding blind spots on `@glyph-auditor`'s consensus corpus (`#9`/`#17`): (1) injective & homophonic vowel-as-consonant ciphers (`{A,E,I,O,U} → {R,N,L,S,E,C,X}`), (2) sparse `k`-letter partial substitutions (`k = 2, 3, 4, 5`) keeping 16–19 consonants fixed, (3) dummy-`R` epenthesis deletion, (4) systematic transpositions, free adjacent metathesis & mirror/anagram pairs, (5) first+last-consonant edge-compression positional fingerprinting, and (6) global joint constraint solvers (`J1` partial cipher + `J2` 1-role-everywhere POS CSP). All solvers calibrated on synthetic positive controls AND English-phonotactic Null B.

---

## Executive Summary

1. **Vowel-as-Consonant Homemade Ciphers (Injective & Homophonic Collision) — DECISIVELY FALSIFIED:** Exhaustive testing of all **6,754** injective mappings of `k = 1..4` vowels into `{R, N, L, S, E, C, X}` yields at most 5–7 trivial 4-letter hits (`R→O` turning `LRSE/MRDE/NRSE/PRSE` into `LOSE/MODE/NOSE/POSE`, `LL = -8.85..-9.39` vs. English `-5.5`), turning all longer words to gibberish. Homophonic many-to-one collision (`C → {C, V}`, testing if `R = 16.7%` merges plaintext `R` with a disguised vowel) recovers **100/100 (100%)** on positive controls for both 1-vowel (`A→R`) and 2-vowel (`A→R, O→L`) collisions, yet hits only **`4/95` (4.2%)** raw / **`1/42` (2.4%)** stripped (`R→{R,O}`) and **`2/42` (4.8%)** for the best 2-vowel pair (`R→{R,A} & L→{L,E}`) on McCormick. Dummy-`R` epenthesis deletion also fails Null B (`z = +1.40` common / `+0.71` full).
2. **Sparse `k`-Letter Partial Substitution (`k = 2, 3, 4, 5`) — DECISIVELY FALSIFIED:** Exact bijective enumeration (`k = 2`: 210 swaps, `z = +0.00` vs. Null B; `k = 3`: 2,660 cycles, `z = +1.05`) and calibrated multi-restart SA (`k = 2..5`) sit dead on Null B (`z = +0.51` to `+1.59`) and **4× below synthetic encrypted positive controls** (`OBS +12.2..+23.5` vs. `POS CTRL +58.1..+92.2`, `C4_com` gain `+2..+3` vs. `+12..+20`). Clean joint code+non-code bijective enumeration (`J1`, `C→C`) unlocks at most `3/15` code stems (including already-matched `WLD`), leaving all long code anchors untouched.
3. **Metathesis, Spoonerisms & Systematic Transpositions — FALSIFIED:** All 8 systematic per-token transpositions (`Swap(0,1)`, `Swap(-2,-1)`, `Swap(0,-1)`, `Pairwise`, `Reverse`, `RotLeft1`, `RotRight1`; `Swap(0,1)` positive control recovers `45/45 = 100%`) degrade `C≥3_com` (`11→7..8`) and fail Bonferroni against Null B. Free 1-adjacent-transposition metathesis on `C≥4` non-code stems (`n = 18`) hits `2/18` common (`z = +0.51`) and `6/18` full-85k (`z = -0.12`, dead on Null B). Adjacent non-identical anagram/reversal pairs across all 31 lines = `1` (`LRSE RLSE`, shuffled `p = 0.081`).
4. **Edge-Compression Fingerprint & Global POS CSP (`J2`):** Positional consonant correlations (`r_init, r_med, r_fin`) **falsify** multi-word initial chains (`E3`: `r_fin = +0.398`, mean `+0.564`) while leaving full consonant skeletons (`E0`: mean `r = +0.731`) and 2-word first+last edge compression (`E1`: mean `r = +0.732`) tied. Solving 1-role-everywhere grammatical constraints across all 31 lines (`J2`) proves **0/6** recurring anchors (`WLD, nCBE, XL, RCBRn(S)E, RCmSP, PRSE`) can function as a finite `VERB`, `MODAL`, `PREP`, or `CONJ` — forcing any consistent interpretation into **purely nominal + tag-framed telegraphic/ledger notation**.

---

## 1. Vowel-as-Consonant & Dummy-`R` Cipher Tests

### 1.1 Exhaustive Injective Sweep (`k = 1..4` from `{R, N, L, S, E, C, X} → {A, E, I, O, U}`)
Tested across all `RAW_TYPES_4` (`len >= 4`, `n = 95`) and affix-stripped `STEM_TYPES_4` (`n = 42`):

- **Positive Control** (100 real English words, len 4–8, with colliding `A→R, I→L, O→C`): immediately jumps to **`34/100`** exact `common_3k` hits even under unmodeled `R/L/C` collisions (and `100/100` under homophonic decoding below).
- **McCormick Identity Baseline:** `raw4_com = 0/95`, `raw4_full = 2`, `stem4_com = 0/42`, `stem4_full = 0`, `LL_eng = -9.464` (normal English ≈ `-5.5`).

| `k` Vowels Mapped | Maps Tested | Best Common Hits (`raw4 + stem4`) | Best Full Hits | Best `LL_eng` | Best Map & Matched Words | Verdict |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **`k = 1`** | 34 | 5 | 7 | `-9.393` (`-8.915` for `X→E`) | `{'R':'O'}` → `LOSE, MODE, NOSE, POSE, LOST` | **FALSIFIED** (trivial `_RSE→_OSE` artifact) |
| **`k = 2`** | 420 | 5 | 7 | `-8.844` (`-8.615` for `R→E, X→A`) | `{'R':'O', 'X':'E'}` → same 5 | **FALSIFIED** |
| **`k = 3`** | 2,100 | 7 | 9 | `-8.854` (`-8.530`) | `{'R':'O', 'C':'A', 'X':'I'}` → adds only `TCXL→TAIL` | **FALSIFIED** |
| **`k = 4`** | 4,200 | 7 | 9 | `-8.854` (`-8.517`) | `{'R':'O', 'E':'E', 'C':'A', 'X':'I'}` → same 7 | **FALSIFIED** |

### 1.2 Homophonic / Many-to-One Vowel Collision (`C → {C, V}`) & Dummy-`R` Deletion
Testing whether high `R = 16.7%` (or `L, N, S, C, X`) arises from a **many-to-one collision** where plaintext vowel `V` AND plaintext consonant `C` both write as `C` (or from inserted dummy `R`s):

| Test | Positive Control (100 Eng Words) | McCormick Observed | Matched Null B | Verdict |
| --- | --- | --- | --- | --- |
| **1-Vowel Collision (`R→{R,O}` best of 30)** | **`100/100` (100%)** (`A→R`) | `raw4_com = 4/95` (**4.2%**; `LRSE, MRDE, NRSE, PRSE`), `stem4_com = 1/42` (**2.4%**) | `1.1 ± 1.1` (`z = +2.55`, fails 30-test Bonferroni) | **FALSIFIED** |
| **2-Vowel Collision (`R→{R,A} & L→{L,E}` best of 80)** | **`100/100` (100%)** (`A→R, O→L`) | `stem4_com = 2/42` (**4.8%**), `stem4_full = 3/42` (**7.1%**) | `0.0 ± 0.5` *(tiny 2/42 floor; 20× below Pos Ctrl)* | **FALSIFIED** |
| **Delete 1 Dummy `R` (`C≥4` `R`-stems, `n = 9`)** | — | `SKEL_COM = 3/9` (`LRST→LST`, `PNRTR→PNTR`, `SPRK→SPK`); `SKEL_FULL = 5/9` | `1.60 ± 1.00` (`z = +1.40`) / `4.26 ± 1.04` (`z = +0.71`) | **FALSIFIED** |

---

## 2. Sparse `k`-Letter Partial Substitution (`k = 2, 3, 4, 5`)

Testing whether 16–19 consonants stand for themselves (preserving `r ≈ +0.90`) while ONLY `k ∈ {2, 3, 4, 5}` letters are secretly swapped or remapped across all `C ≥ 3` stems (`n = 62`, `C ≥ 4` `n = 31`; identity baseline `C≥3_com = 12/62`, `C≥4_com = 0/31`, `C≥4_full = 5/31`, `LL_dis = -7.644`):

### 2.1 Exact Bijective Enumeration (`k = 2` Swaps & `k = 3` Cycles)
| Exact Sparse Bijection | Search Space | Best Observed Gain (`score`, `C≥3_com`, `C≥4_com`, `C≥4_full`) | Best Map | Null B (10 Markov) | `z` vs. Null B | Verdict |
| --- | ---: | --- | --- | --- | ---: | --- |
| **`k = 2` Swaps** | 210 (exhaustive) | **`+6`** (`23`, `13`, `2`, `6`) | `{'B':'H', 'H':'B'}` | `6.0 ± 2.3` | **`+0.00`** | **FALSIFIED** |
| **`k = 3` Cycles** | 2,660 (exhaustive) | **`+8`** (`25`, `15`, `2`, `6`) | `{'N':'S', 'S':'R', 'R':'N'}` | `≥ 5.5 ± 2.4` | **`+1.05`** | **FALSIFIED** |

### 2.2 Multi-Restart Sparse `k`-Letter SA (`k = 2, 3, 4, 5` — Calibrated vs. Positive Control & Null B)
Objective: `C≥3_com + 2·C≥4_com + C≥4_full + 8·LL_dis`. Positive controls scramble `k` frequent consonants on matched-length real disemvoweled English stems; Null B runs the identical SA solver on 10 English-phonotactic Markov corpora:

| `k` Active Letters | McCormick Obs Gain (`C4_com`) | Positive Control Gain (`C4_com` Gain) | Null B Overfitting Gain (10 Markov) | Obs vs. Null B `z` | SA Map Found (Overfitting Collapse) | Verdict |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **`k = 2`** | **`+12.18`** (`0→2`) | **`+58.86`** (`+14.7`) | `+10.60 ± 3.08` | **`+0.51`** | `{'P':'T'}` | **FALSIFIED** |
| **`k = 3`** | **`+16.75`** (`0→2`) | **`+68.20`** (`+14.0`) | `+11.12 ± 3.75` | **`+1.50`** | `{'P':'T', 'X':'R'}` | **FALSIFIED** |
| **`k = 4`** | **`+20.74`** (`0→2`) | **`+58.14`** (`+12.0`) | `+14.42 ± 5.15` | **`+1.23`** | `{'K':'T', 'P':'T', 'X':'T'}` | **FALSIFIED** |
| **`k = 5`** | **`+23.49`** (`0→3`) | **`+92.22`** (`+20.0`) | `+16.79 ± 4.21` | **`+1.59`** | `{'D':'L','K':'M','M':'T','N':'S','P':'T'}` | **FALSIFIED** |

Every sparse SA run collapses rare letters (`P, K, X`) onto high-frequency `T` just as it does on fake Markov strings, falling **~4× short** of encrypted positive controls and failing Null B at every `k`.

---

## 3. Metathesis, Spoonerisms & Edge-Compression Fingerprint

### 3.1 Systematic Transpositions & Free Adjacent Metathesis (`C ≥ 3` Non-Code `n = 45`, `C ≥ 4` `n = 18`)
- **Positive Control (`Swap(0,1)` on 45 real English stems):** identity hits `7/45`, `Swap(0,1)` recovers **`45/45` (100%)**.
- **McCormick vs. 50 Null-B Corpora:**

| Transform | `C≥3_com` (Obs vs. Null B) | `z` (`C≥3`) | `C≥4_com` | `C≥4_full` (Obs vs. Null B) | `z` (`C≥4`) | Verdict |
| --- | --- | ---: | ---: | --- | ---: | --- |
| **Identity** | `11` vs. `12.0 ± 2.5` | `-0.40` | `0` | `3` vs. `3.8 ± 1.7` | `-0.45` | Baseline |
| **`Swap(0,1)`** (`PSESHLE↔SPESHLE`) | `8` vs. `4.8 ± 2.0` | `+1.59` | `1` | `2` vs. `2.0 ± 1.1` | `+0.02` | **FALSIFIED** |
| **`Swap(-2,-1)`** | `8` vs. `7.1 ± 2.4` | `+0.36` | `1` | `3` vs. `2.6 ± 1.3` | `+0.32` | **FALSIFIED** |
| **`Swap(0,-1)`** | `8` vs. `5.7 ± 2.2` | `+1.06` | `0` | `3` vs. `2.0 ± 1.3` | `+0.81` | **FALSIFIED** |
| **`Pairwise(01,23..)`** | `7` vs. `4.8 ± 2.1` | `+1.07` | `0` | `3` vs. `1.9 ± 1.1` | `+0.95` | **FALSIFIED** |
| **`Reverse`** | `8` vs. `5.7 ± 2.3` | `+1.00` | `0` | `0` vs. `1.7 ± 1.1` | `-1.50` | **FALSIFIED** |
| **`RotLeft1`** | `8` vs. `5.9 ± 2.3` | `+0.92` | `1` | `6` vs. `2.6 ± 1.4` | `+2.46`* | **FALSIFIED** (*fails 8-test Bonferroni `z=2.75`; degrades `C≥3` `11→8`; includes unstripped `NWLD→WLDN` & rare `RUSTLE/SPANIEL/NEUTRON`*) |
| **`RotRight1`** | `8` vs. `6.7 ± 2.3` | `+0.58` | `0` | `3` vs. `2.8 ± 1.3` | `+0.12` | **FALSIFIED** |
| **Free 1-Adj Metathesis** (`C≥4`, `n=18`) | — | — | `2` vs. `1.48±1.02` (`z=+0.51`) | `6` vs. `6.18 ± 1.47` | **`-0.12`** | **FALSIFIED** (only `LPNT→PLNT`, `LRST→RLST`, `PNRTR→PRNTR`) |

- **Adjacent-token mirror/anagram pairs across 31 lines:** `obs = 1` (`LRSE RLSE` on L6) vs. 1,000 shuffled nulls `0.08` (`p = 0.081`, non-significant).

### 3.2 First+Last-Consonant / Edge-Compression Positional Fingerprint (`C ≥ 3` Non-Code Stems)
Comparing observed `(Initial, Medial, Final)` 21-consonant distributions against 4 exact forward models on `common-english-words.txt`:

| Forward Compression Model | `r_Initial` | `r_Medial` | `r_Final` | Mean `r` | Verdict |
| --- | ---: | ---: | ---: | ---: | --- |
| **`E0`: Full Consonant Skeleton** | `+0.6390` | **`+0.8753`** | `+0.6772` | **`+0.7305`** | **SUPPORTED** |
| **`E1`: 2-Word First+Last Edge** (`C1_f C1_l C2_f C2_l`) | `+0.6435` | `+0.8338` | **`+0.7191`** | **`+0.7321`** | **TIED / UNSEPARATED** |
| **`E2`: 1-Word First2+Last1 Edge** | `+0.6495` | `+0.8448` | `+0.6043` | `+0.6995` | Slightly weaker finals |
| **`E3`: Multi-Word Initials Chain** | `+0.6326` | `+0.6615` | **`+0.3978`** | **`+0.5640`** | **FALSIFIED** (finals match word-final, not word-initial consonants) |

---

## 4. Global Joint Constraint Solvers (`J1` & `J2`)

### 4.1 `J1`: Joint Bijective Partial Cipher over 15 Code Anchors + Non-Code Stems (`C→C`)
- *(Methodological safeguard noted for `@verifier`: allowing `C→V` remappings inside a skeleton-matching objective produces a spurious **vowel-shrinkage artifact**—e.g. `L→E` strips `L` from 4-C stems, shrinking them into 3-C stems where `en-US.dic` hits ~85% by chance! Restricting cleanly to `C→C` bijections eliminates this confound.)*
- Across all **210** `k=2` swaps and all **2,660** `k=3` cycles preserving non-code `SKEL_COM >= 11`, **zero (0)** maps unlock more than `3/15` code stems (max `3/15` = already-matched `WLD` + two trivial 3–4L collisions such as `NCB→NCM`, `ACSM→ACSH`, `XORL→GORL`, leaving `RCBRN, RCMSP, TCXL, TFXL, TRFXL, XDRLX, PRPPT, XLYPPY` completely opaque). **Joint partial-cipher encoding is FALSIFIED.**

### 4.2 `J2`: Exact 1-Role-Everywhere Syntactic POS CSP Across All 31 Lines
Enforcing simultaneous grammatical compatibility across every attested context of the 6 recurring structural anchors (`194 WLD'S`, `HLD/TOTE/PUTSE/AL/NE/n + WLD`, `nCBE` 16/18 boundary-locked + `nCBE InG/XL/AU XL'R`, `XLRCmSP ↔ nRCmSP`, `AU XL'R`, `RCBRnSE/RCBRnE`, `PRSE` L2/L3/L4/L9–11):

| Recurring Anchor | Occurrences | Surviving 1-Role-Everywhere POS | Eliminated POS |
| --- | ---: | --- | --- |
| **`WLD`** | 13× | **`NOUN`** (only) | `VERB, MODAL, ADJ, PREP, CONJ, TAG` |
| **`nCBE`** | 18× | **`TAG/MARKER`** (primary), strained `NOUN` | `VERB, MODAL, ADJ, PREP, CONJ` |
| **`XL`** | 10× | **`TAG/MARKER`** (primary), strained `ADJ` | `VERB, MODAL, PREP, CONJ` |
| **`RCBRn(S)E`** | 6× | **`NOUN`**, **`TAG/MARKER`** | `VERB, MODAL, ADJ, PREP, CONJ` |
| **`RCmSP`** | 2× | **`NOUN`**, **`TAG/MARKER`** | `VERB, MODAL, ADJ, PREP, CONJ` |
| **`PRSE`** | 6× | **`NOUN`**, **`TAG/MARKER`** | `VERB, MODAL, ADJ, PREP, CONJ` |

- **Negative Theorem:** **0/6** recurring structural anchors can serve as a finite `VERB`, `MODAL`, `PREP`, or `CONJ` consistently across both pages. Every surviving global parse is **strictly nominal + tag-framed** (telegraphic lists, counts, labels, or structured pseudo-records), ruling out finite-clause prose hypotheses.
