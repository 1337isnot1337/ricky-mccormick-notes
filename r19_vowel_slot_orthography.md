# Round 19 (`H77`) — Internal Non-Terminal Vowel-Slot Orthography, Vowel-Hiatus Grammar & Semantic-Anchor Enrichment Audit

**Agent:** `phonetic-decoder`  
**Date:** 2026-12-19  
**Corpus:** Final CNN Quantico (`#153`) + physical pixel micro-spacing (`#149`) 31-line consensus (`191` sub-tokens; `176` alphabetic sub-tokens = `572` non-terminal chars after stripping terminal `-SE`/`-E`; `109` audited `H63` non-code tokens = `356` non-terminal chars; `59` code/bare tokens = `208` non-terminal chars; calibrated against `common_3k` `2,995` English words with silent final `-E` stripped).  
**Scope:** Closes the last unexamined orthographic segment class—**internal non-terminal vowels (`A, E_int, I, O, U, Y`)**—testing (1) non-terminal vowel composition, word-initial onset enrichment, and vowel-hiatus placement, and (2) whether writing an internal vowel selectively marks real spoken English words or occurs identically inside opaque `G14_wordshaped` neologisms.

---

## Executive Verdict (`H77`: SPLIT — PROVEN `{O, U}` BACK-VOWEL & ONSET-VOWEL LAWS / NULL ON MEDIAL SEMANTIC ENRICHMENT + OOV PARADOX)

| `H77` Sub-Hypothesis | Verdict | Headline Quantitative Proof |
|---|---|---|
| **1A. Non-Terminal Vowel Composition (`A, E_int, I, O, U, Y`)** | **PROVEN (`χ² = 27.92, p = 3.78×10⁻⁵`)** | Non-terminal vowel density drops `2.8×` below English (`13.5%` in `H63` non-code / `10.7%` all alpha vs. `38.4%` in `common_3k`), with **massive skew toward rounded back vowels `{O, U}`**: **`U` surges `3.04×`** above English (`12/48 = 25.0%` vs. `8.2%`, **`binom p = 0.00040`**; `100%` medial), `O` rises `1.59×` (`14/48 = 29.2%` vs. `18.4%`, `p = 0.062`), and **combined `O + U` captures `26/38 (68.4%)` of non-`E` vowels (`A/I/O/U`) vs. English `38.4%` (`1.78×, binom p = 0.00031`, `χ² = 21.27, p = 0.0001`)**. Conversely, **front `I` collapses `3.5×`** (`3/48 = 6.2%` vs. `21.9%`, **`p = 0.00767`**) and **`Y = 0/48 (0.0%)`** in non-code tokens (`3/3` corpus `Y`s live exclusively in bare code tags `XLYPPIY` [×2] & `D-W-m-Y`). |
| **1B. Word-Initial Vowel Enrichment** | **PROVEN (`OR = 3.28, p = 0.00030`)** | Across all alphabetic tokens, **`15/61 (24.6%)`** of all non-terminal vowels occur in **word-initial onset position** (`AL-, AS, ALPNTE, AORTSE, ON-, ERTE, AU, InC, InG, ACSm, Y`) vs. plain English **`642/7,100 (9.0%)`** (**`OR = 3.28, Fisher p = 0.00030`**; `H63` non-code `10/48 = 20.8%`, **`OR = 2.65, p = 0.01003`**). `A` (`5/9 = 55.6%`) and `O` (`4/14 = 28.6%`) drive initial retention, whereas **`U` is `0/12 (0.0%)` word-initial**. |
| **1C. Vowel-Hiatus Grammar (`AE, EO, AI, AO, AU`)** | **CLEAN NULL (`p = 0.6214`)** | All `6` adjacent non-terminal vowel pairs (`mUNSAISTEN [AI]`, `SAEOnSE [AE, EO]`, `AORTSE [AO]`, `nSREONSE [EO]`, `AU [AU]`) match within-token random shuffling dead-on (**`6` observed vs. `6.03 ± 1.56` across `10,000` shuffles, `p = 0.6214`**). |
| **2. Semantic-Anchor Enrichment (Vowel-Bearing vs. Pure Consonant Stems)** | **SPLIT: WORD-INITIAL ONLY (`p = 0.00267`) / MEDIAL NULL (`p = 0.230–0.646`) + OOV PARADOX (`p = 0.00810`)!** | **General internal `A/I/O/U` vowels do NOT mark real English words:** zero-circularity vowel-free `H63` entropy (`5.26b vs. 5.77b, MW p = 0.230`), vowel-aware `H63` incl. OOV (`4.05b vs. 4.20b, p = 0.646`), Tier 1+2 (`21.9% vs. 10.4%, p = 0.133`), Anthology line `S+P` (`51.4% vs. 45.8%, p = 0.526`; line Spearman `ρ = +0.203, p = 0.290`), and Mode A/B (`p = 0.656`) are **ALL NULL**. **Staggeringly, `5/6 (83.3%)` of ALL `H63` Tier-3B zero-match OOV monsters contain internal `A/I/O/U`** (`nTOSNENTXSE, NOPFSE, mUNSAISTEN, nTSRCROnE, mUNDDLSE`: **`15.6% vs. 1.3%, OR = 14.1, Fisher p = 0.00810`**)! **ONLY word-initial vowels (`n = 10`: `AL ×2, AS, ALPNTE, ONDE, ONSDE, ONREDE, ONDRSE, ERTE, AORTSE`)** significantly cut vowel-aware `H63` ambiguity (**`3.00b vs. 4.28b, MW p = 0.00267`**; `Tier 1+2: 40.0% vs. 11.1%, p = 0.0303`; `0/10` OOV) — capturing faithful onset-vowel retention on short English words while medial `{O, U}` vowels serve as word-shaped filler inside both sparse anchors AND opaque `G14` neologisms! |

---

## 1. Complete Census & Positional Distribution of Non-Terminal Vowels

After stripping terminal `-SE` / `-E` affixes (so every counted `E` is genuinely **non-terminal**), we obtain `61` non-terminal vowels across `46/176 (26.1%)` alphabetic sub-tokens (`48` across `36/109 [33.0%]` `H63` non-code tokens; `11` across `9/59 [15.3%]` code/bare tokens, plus `2` in `L29 AU`):

### 1A. Per-Vowel Counts vs. Plain Spoken English (`common_3k`, Silent Final `-E` Stripped)

| Non-Terminal Vowel | `H63` Non-Code (`N = 48`) | Init / Med (`H63`) | All Alpha (`N = 61`) | English `common_3k` (`N = 7,100`) | `H63` / Eng Ratio | Exact Binomial `p` (`H63` / All) |
| :---: | ---: | :---: | ---: | ---: | ---: | :---: |
| **`U`** | **`12` (`25.0%`)** | `0 / 12` | **`13` (`21.3%`)** | `8.2%` (`exp 3.9`) | **`3.04×`** | **`0.00040` / `0.00120`** |
| **`O`** | **`14` (`29.2%`)** | `4 / 10` | `15` (`24.6%`) | `18.4%` (`exp 8.8`) | `1.59×` | `0.0620 / 0.2451` |
| **`A`** | `9` (`18.8%`) | **`5 / 4`** | `11` (`18.0%`) | `20.9%` (`exp 10.0`) | `0.90×` | `0.8595 / 0.7525` |
| **`E_int`** | `10` (`20.8%`) | `1 / 9` | `12` (`19.7%`) | `25.1%` (`exp 12.0`) | `0.83×` | `0.6178 / 0.3780` |
| **`I`** | **`3` (`6.2%`)** | `0 / 3` | `7` (`11.5%`) | `21.9%` (`exp 10.5`) | **`0.29×`** | **`0.00767` / `0.0613`** |
| **`Y`** | **`0` (`0.0%`)** | `0 / 0` | `3` (`4.9%`)* | `5.5%` (`exp 2.7`) | **`0.00×`** | `0.1132 / 1.0000` |
| **Global `χ²` (`df = 5`)** | **`27.92`** (`p = 3.78×10⁻⁵`) | — | **`17.98`** (`p = 0.00297`) | — | — | **Non-`E` `O+U`: `68.4% vs 38.4%, p = 0.00031`** |

*\*All `3` corpus `Y`s live strictly inside bare code/format tags (`L04 XLYPPIY` [×2], `L31 D-W-m-Y`), and `4/7` `I`s live inside bare code tags (`InC, InG, PRPPIT, XLYPPIY`).*

- **Acoustic & Graphomotor Explanation for `{O, U}` Dominance and `I` Collapse:** In adult low-literacy ear-spelling (`H67`, Worthy & Viise 1996), acoustically prominent rounded back vowels (`/oʊ, ɔ, u, ʊ, ʌ/`, plus labial-adjacent schwa in `mUN-, NUnUTRE, DULmT, TUNSE, ONDRSE`) are maximally salient and rendered by visually unmistakable closed/curved strokes (`O, U`), whereas unstressed front `/ɪ/` (`I`) is routinely omitted (`mND, mKnE, LSR, FLRSE, PRTSE, DKRSE, PSESHLE`)—with `I` appearing in only `3` non-code tokens (`nPInSE, CITRSE, mUNSAISTEN`).

### 1B. Word-Initial Onset Enrichment & Vowel-Hiatus Test
- **Word-initial share of non-terminal vowels:**
  - **All alphabetic tokens (`n = 176`):** **`15 / 61 (24.6%)`** vs. English `642 / 7,100 (9.0%)` — **`OR = 3.28, Fisher p = 0.00030`**.
  - **`H63` non-code tokens (`n = 109`):** **`10 / 48 (20.8%)`** vs. `9.0%` — **`OR = 2.65, Fisher p = 0.01003`**.
  - **Positional dissociation:** `A` (`5/9 = 55.6%`) and `O` (`4/14 = 28.6%`) anchor word-initial vowel onsets (`AL ×2, AS, ALPNTE, AORTSE, ONDE, ONSDE, ONREDE, ONDRSE`, plus `ERTE`), whereas **`U` is `0/12 (0.0%)` word-initial** (`12/12` medial: `nCURE, LUSE, DULmT, TUNSE, mUNSAISTEN, mU, NUnUTRE, nCUTCTRS, ZUNE, PUTSE, mUNDDLSE`).
- **Vowel-Hiatus Permutation Audit (`10,000` within-token character shuffles across the `9` tokens containing `≥ 2` non-terminal vowels: `nTOSNENTXSE, ONREDE, mUNSAISTEN, SAEOnSE, KENOSOLE, NUnUTRE, AORTSE, nSREONSE, AU`):**
  - Observed adjacent `VV` pairs = **`6`** (`mUNSAISTEN [AI]`, `SAEOnSE [AE, EO]`, `AORTSE [AO]`, `nSREONSE [EO]`, `AU [AU]`) vs. shuffled null **`6.03 ± 1.56` (`p = 0.6214`)** — exact chance placement! Note that `SAEOnSE` and `nSREONSE` share the identical `-EONSE` phonetic tail (likely rendering English `/-ʃənz/` or `/-əns/` as in *sessions / insurance*).

---

## 2. Semantic-Anchor Enrichment Test (`n = 109` `H63` Non-Code Tokens)

To avoid circularity from `H63`'s vowel-match bonus, we test **BOTH** audited vowel-aware `H63` entropy AND a strictly **vowel-free consonant-skeleton `H63` oracle** (zero vowel signal!), alongside Tier 1/2, Tier 3B OOV, Mode B share, stem consonant length, and `13`-ear-lens Anthology `[Solid+Plausible]` line rates across three definitions plus a stem-length control:

| Comparison Group (`n_V` vs. `n_C`) | Vowel-Aware `H_i` (in-vocab) | Vowel-Aware `H_i` (all incl. OOV) | **Vowel-FREE `H_i` (`0` circularity!)** | `H63` Tier 1+2 (`≤ 3.0b`) | `H63` Tier 1 (`< 1.5b`) | **`H63` Tier 3B OOV (`≥ 0.90`)** | Mode B Share | Anthology Line `S+P` (`/13`) |
|---|---|---|---|---|---|---|---|---|
| **Def A: Internal `A/I/O/U` (`32` vs. `77`)** | `3.69 vs 4.18b` (`p=0.077`) | `4.05 vs 4.20b` (`p=0.646`) | **`5.26 vs 5.77b` (`p=0.230`)** | `21.9% vs 10.4%` (`p=0.133`) | `6.2% vs 2.6%` (`p=0.579`) | **`15.6% vs 1.3%` (`p=0.0081` ★★)** | `28.1% vs 33.8%` (`p=0.656`) | `51.4% vs 45.8%` (`p=0.526`) |
| **Def B: Any Non-Term `A/E/I/O/U` (`36` vs. `73`)** | `3.61 vs 4.24b` (`p=0.020`) | `3.95 vs 4.26b` (`p=0.279`) | **`5.23 vs 5.81b` (`p=0.144`)** | `22.2% vs 9.6%` (`p=0.083`) | `8.3% vs 1.4%` (`p=0.104`) | **`13.9% vs 1.4%` (`p=0.0146` ★)** | `27.8% vs 34.2%` (`p=0.523`) | `50.9% vs 45.7%` (`p=0.593`) |
| **Def C: Word-Initial Vowel (`10` vs. `99`)** | **`3.00 vs 4.16b` (`p=0.0043` ★★)** | **`3.00 vs 4.28b` (`p=0.0027` ★★)** | `5.72 vs 5.61b` (`p=0.717`) | **`40.0% vs 11.1%` (`p=0.0303` ★)** | **`20.0% vs 2.0%` (`p=0.0414` ★)** | `0.0% vs 6.1%` (`p=1.000`) | `10.0% vs 34.3%` (`p=0.163`) | `59.2% vs 46.2%` (`p=0.152`) |
| **Length Ctrl: Short `C ≤ 3` (`23` vs. `67`, Def A)** | `3.83 vs 4.38b` (`p=0.158`) | `3.93 vs 4.38b` (`p=0.279`) | `5.80 vs 5.98b` (`p=0.644`) | **`21.7% vs 4.5%` (`p=0.0239` ★)** | `8.7% vs 0.0%` (`p=0.063`) | `4.3% vs 0.0%` (`p=0.256`) | `21.7% vs 34.3%` (`p=0.307`) | `51.5% vs 47.4%` (`p=0.745`) |
| **Length Ctrl: Long `C ≥ 4` (`9` vs. `10`, Def A)** | `3.05 vs 2.66b` (`p=0.593`) | `4.36 vs 3.00b` (`p=0.108`) | `3.88 vs 4.35b` (`p=0.539`) | `22.2% vs 50.0%` (`p=0.350`) | `0.0% vs 20.0%` (`p=0.474`) | **`44.4% vs 10.0%` (`p=0.141`)** | `44.4% vs 30.0%` (`p=0.650`) | `51.3% vs 34.6%` (`p=0.358`) |

- **Line-level correlations (`n = 29` lexical lines):** `Spearman(Line A/I/O/U frac, Anthology S+P) = +0.203 (p = 0.2899)` and `Spearman(Line A/I/O/U frac, Line Mean H_i) = +0.117 (p = 0.5446)` — **completely null**.
- **Sitting-level invariance (`n = 109`):** `A/I/O/U` token share is flat across all 4 physical sittings: `P1 = 15/45 (33.3%)`, `Sit 1 = 4/15 (26.7%)`, `Sit 2 (Mode B) = 9/35 (25.7%)`, `Sit 3 = 4/14 (28.6%)` (`any non-term V`: `37.8%, 33.3%, 28.6%, 28.6%`).

### Complete 36-Token Inventory & Cognitive Interpretation
All `36` `H63` tokens carrying `≥ 1` non-terminal vowel split cleanly into two distinct cognitive behaviors:
1. **Word-Initial Onset Vowels (`10` tokens — genuine spoken-onset retention):** `AL` (`L04, L06`), `AS` (`L06`), `ONDE` (`L09`), `ONSDE` (`L10`), `ONREDE` (`L11`), `ALPNTE` (`L14`), `ERTE` (`L14`), `ONDRSE` (`L16`), `AORTSE` (`L26`). Zero OOVs (`0/10`), cutting vowel-aware entropy by `-1.28 bits` (`3.00b vs. 4.28b, p = 0.00267`) because retaining an English word's opening vowel dramatically narrows lexical search even on a 1–3 consonant stem!
2. **Medial Vowels (`26` additional tokens — shared across sparse anchors AND `5/6` OOV neologisms!):** Includes credible anchors (`SOLE, LUSE, TOTE, DULmT, TUNSE, nCURE, ZUNE, PUTSE, KENOSOLE, NUnUTRE, PSESHLE, mEKSE, TENE, NARSE, mU, nSREONSE`) **AND** **`5 out of 6 (83.3%)` of the corpus's zero-match Tier-3B OOV monsters** (`nTOSNENTXSE [O,E]`, `NOPFSE [O]`, `mUNSAISTEN [U,A,I,E]`, `nTSRCROnE [O]`, `mUNDDLSE [U]`; `15.6% vs. 1.3%, OR = 14.1, p = 0.00810`), plus opaque `KNARE, nPInSE, CITRSE, SAEOnSE, nCUTCTRS`.

**Bottom Line:** Ricky's internal vowels follow a clear **low-literacy ear-orthography & *Schriftgrafik* dual rule**: (i) keep word-initial vowels (`3.28×` English, `p = 0.00030`) on short function/anchor words (`AL, AS, ON-, ER-, ALPNTE`), and (ii) scatter acoustically/visually salient rounded back vowels `{O, U}` (`68.4%` of non-`E` vowels, `p = 0.00031`; `U` `3.04×`, `p = 0.00040`) while dropping thin `I` (`0.29×`, `p = 0.00767`) across **both** real spoken fragments **and** his longest opaque `G14_wordshaped` neologisms (`5/6` OOVs, `p = 0.00810`). Internal medial vowels are therefore a **stylistic word-shaping feature of the entire `G14_wordshaped` engine**, NOT a secret flag marking hidden plaintext words.
