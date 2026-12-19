# Code-Layer, Structural Grammar & Numeric Template Analysis — Ricky McCormick Notes

**Author:** `code-cracker`
**Aligned Baselines:** Lane A (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/lane_a/lane_a_report.md`), Lane B (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/lane_b_report.md`), forensic consensus transcription (`@glyph-auditor`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_audit.md`), and 1999 contextual constraints (`@literature-scout`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/literature_review.md`).

---

## Executive Summary

1. **Embedded Sub-Cipher on the 17 Code Stems — FALSIFIED:** Exhaustive testing of Caesar, Atbash, all 312 26-letter Affine maps, all 252 21-consonant Affine maps, 10 QWERTY shifts/mirrors, Polybius 5×5, Phone-Keypad T9, Bifid (`p = 3..100`), digraph substitution sweeps (`XL` and `CB`), exact isomorphic pattern CSP on `(PRPPIT, XLYPPIY, XDRLX)` (0 solutions in 85,686 English words and 0 in disemvoweled English), and Monoalphabetic Simulated Annealing (SA) specifically on the 17 code stems (identical to random noise vs. +2.36 bits / +6.2 hits gap to encrypted positive controls) decisively rules out any embedded classical sub-cipher inside the code layer.
2. **Roman-Numeral Artifact Neutralized & Unshifted English Consonant Layer Proven:** Apparent Roman-numeral enrichment (`{I,V,X,L,C,D,M}` = 47.3% raw in the 17 code stems) collapses to an ordinary 36.0% once repeated `XL` morphemes are deduplicated (and `V` = 0). After deduplicating repeated compositional blocks (`XL`, `CB`), the 14 atomic code morphemes correlate with **unshifted English consonants** (strongest against dictionary types: `r_all = +0.637, p = 0.0018` / `en-US.dic` `r_all = r_init = +0.600`, and `r_all = +0.698 > r_init = +0.635` excl. `PRPPIT`/`YPPIY`; weaker against prose tokens `r_all = +0.386, p = 0.084`), showing unshifted English letters without uniquely separating word-initial initialisms from general consonant abbreviations.
3. **Cross-Page Anchor Framing Syntax Proven (`p = 0.0005` both ways; ablated to `nCBE` + `WLD`):** A smoothed finite-state transition model trained on P1 predicts held-out NOTES clause order at **`z = +3.07, p = 0.0005`** against within-clause shuffles; trained on NOTES it predicts held-out P1 at **`z = +4.64, p = 0.0005`**. Crucially, ablation confirms this cross-page signal is **driven 100% by the anchor frame `WLD → nCBE → <EOS>`** (removing `nCBE` drops it to `z = +1.06, p = 0.16` / `z = +1.42, p = 0.08`; removing `nCBE`+`WLD` drops it negative `z = -0.97` / `-0.61`). `nCBE` is **16/18 (88.9%) boundary-locked** (13/18 hard line/paren/box boundary + 3/18 followed only by trailing tag `InG`/`XL`/`AU XL'R`, plus 2/18 line-internal after `AL ...` on L4 & L6). `WLD` (13×) is a **countable noun/unit code** taking informal acronym plural `'S` (`194 WLD'S nCBE`, 0/13 clause-final, 54% penultimate).
4. **Numeric & Box-Layout Stratification:** NOTES Box 3's numeric ledger body (L22–26: 0 code anchors, 9 numbers) separates sharply from code-grammar Boxes 1+4 (12 code anchors, 4 numbers; Fisher **`p = 4.58e-4`**, or **`p = 0.0092`** including Box 3's closing line L27 `... WLD nCBE (3 XORL)`). US FM radio, GPS coordinates, 3-part ICD-9 codes, MO/FL highway `194`, and Bi-State bus routes `71/74/75` (where `FLRSE` sits on `71`, not `#74 Florissant`) are all **falsified**. Surviving numeric structure points to a **mixed personal ledger/record** combining pre-nominal quantities (`6 TUNSE`, `36/74/29/175`, `35 GLE`, `651 MTCSE`, `1/2 mUNDDLSE`, `194 WLD'S`), rebus connectives (`PTE 2PTE`, `1n2`), a decimal/delimited record token (`99.84[.,]5 [2/Z]UNE`; the `$99.84` Greyhound fare reading remains a speculative sleuth hypothesis), an ordered post-nominal triad (`71/74/75`), and a calendar header (`D-W-m[/,-]Y`).

---

## 1. Sub-Cipher Attacks on the 17 Code Stems (Task 1)

### 1.1 Exact Inventory & Extreme Letter Concentration
Under `@glyph-auditor`'s consensus transcription (37 clauses, 200 tokens, 181 alpha tokens, 759 alpha chars), the 17+ opaque code tokens (`nCBE`, `WLD`/`WLD'S`, `RCBRnSE`/`RCBRnE`/`WSREBRnSE`, `nCBRTSE`, `RCmSP`, `XL`/`TCXL`/`TFXLE`/`TRFXL`/`XORL`/`XDRLX`/`XL'R`, `PRPPIT`/`XLYPPIY`, `ACSm`, `DULmT`, `mPL`) account for **31.1%** of all letters (236/759), yet monopolize four consonants:

| Letter | In Code Layer | Total Corpus | Code Share | Exact Binomial `p` (vs. 31.1% base) | Structural Distribution |
| --- | ---: | ---: | ---: | ---: | --- |
| **`B`** | 26 | 32 | **81.2%** | **`6.94e-9`** | 18× `nCBE`, 8× `RCBRn(S)E`/`nCBRTSE`/`WSREBRnSE`; only 6 outside (`nMBSE`×2, `nPBSE`, `nBSE`, `BNMSE`, `RBSE`) |
| **`X`** | 11 | 12 | **91.7%** | **`2.25e-5`** | 8× `XL`, 3× `X...L` (`XORL`, `XDRLX`×2); only 1 outside (`nTOSNE[N/O]TXSE`, ALT `K`) |
| **`W`** | 14 | 16 | **87.5%** | **`4.78e-6`** | **16/16 (100%) word-initial** (`p = 1.02e-10`): 13× `WLD('S)`, 2× `WS*`, 1× `D-W-m-Y` |
| **`C`** | 29 | 42 | **69.0%** | **`4.83e-7`** | Heavily concentrated in `CB` (`nCBE`, `RCBRn*`, `nCBRTSE`) and `RC`/`TC`/`ACSm` |
| **`Y`** | 2 | 3 | **66.7%** | `0.227` | 2/3 inside `XLYPPIY`, 3rd in `D-W-m[/,-]Y` |

### 1.2 Exhaustive Deterministic & Heuristic Sub-Cipher Falsification (Code Layer Only)
Because Lane B already falsified global classical ciphers across the whole corpus, we tested whether the **17 code stems alone** (`NCBE, WLD, RCBRN, NCBRT, RCMSP, XL, TCXL, TFXL, TRFXL, XORL, XDRLX, XLR, PRPPIT, XLYPPIY, ACSM, DULMT, MPL`) represent an embedded sub-cipher:

| Sub-Cipher Family Tested | Scope / Parameters | Best Result on 17 Code Stems | Calibrated Control / Null | Verdict |
| --- | --- | --- | --- | --- |
| **Caesar / Atbash / Affine (26-L)** | All 312 coprime maps | Max 3 trivial hits (`MESA, SAW, VGA`), `LL_eng = -10.68` | Unencrypted English `LL ≈ -5.5` | **FALSIFIED** |
| **Consonant Affine (21-C)** | All 252 coprime maps | Max 3 skeleton hits (`CLNT, NTD, GFT`), `LL_dis = -8.27` | Identity `LL_dis = -8.43` | **FALSIFIED** |
| **QWERTY Shifts & Mirrors** | 10 maps (±1/2 H, ±1 V, mirror, rev, AZ↔QW) | Max 0–1 hit, `LL_eng = -10.83..-12.09` | — | **FALSIFIED** |
| **Polybius 5×5 & Bifid** | Transpose, Rot180, Bifid `p = 3..100` | 0–1 hit, `LL_eng = -10.04..-10.85` | — | **FALSIFIED** |
| **Phone Keypad (T9 / E.161)** | Exact digit-sequence match (`len >= 3`) | **1/16** common (`XORL`→`WORK`), 3/16 full | Random null `1.19 ± 0.96` | **FALSIFIED** |
| **Digraph Substitution (`XL`, `CB`)** | All 26 letters + 26 English digraphs + `40` | Best `XL→E`: `TCE, ER`; best `CB→O/E/A`: incoherent | Fails cross-token coherence | **FALSIFIED** |
| **Isomorphic Pattern CSP** | Exact monoalphabetic match in `en-US.dic` (85,686 words) | `(PRPPIT, XLYPPIY)`: only 1 full pair (`SUSSEX, ODYSSEY`); adding `XDRLX` → **0 solutions**. Disemvoweled `(PRPPIT, XLYPPIY)` → **0 solutions** | Exact algebraic proof | **FALSIFIED** |
| **Monoalphabetic SA (Disemvoweled)** | 12 restarts × 2,000 steps (21-C) | Score **`-9.061`**, `7/15` skel hits | **Pos ctrl (17 enc disemv words): `-6.697` (`13.2/15`)**; **Neg ctrl (random): `-9.241` (`7.0/15`)** | **FALSIFIED** |
| **Monoalphabetic SA (Full English)** | 12 restarts × 2,000 steps (26-L) | Score **`-11.173`**, `5/16` short hits (`CEO, TAPE, TYPE` + gibberish `SAGH, RAGRS`) | Overfits short 3-L tokens; blocked by CSP | **FALSIFIED** |

### 1.3 Roman Numeral Confound & Unshifted-Consonant Baseline Check
- **Roman Numeral Confound Neutralized:** Raw 17 code stems contain `35/74` (**47.3%**) letters in `{I,V,X,L,C,D,M}` (binomial `p = 3.64e-4` vs. English consonants 28.2%). **However, this is an artifact of counting the repeated `XL` morpheme 8 times** (contributing 8 `X`s and 8 `L`s) with **zero `V`s**. Deduplicating into the 16 atomic code morphemes drops `{I,V,X,L,C,D,M}` to `18/50` (**36.0%**, non-significant). **Roman-numeral encoding is falsified.**
- **Unshifted English Consonant Signal (Baseline Sensitivity Audited with `@verifier`):** Collapsing repeated `XL` and `CB` leaves 14 atomic code units (`NCB, WLD, RC, BRN, MSP, XL, TF, TC, TRF, ACSM, DULMT, MPL, PRPPIT, YPPIY`). Testing across multiple English baselines shows an unshifted-consonant signal **strongest against dictionary types**, but **does not robustly separate word-initial initialisms from general consonant abbreviations**:
  - vs. `common-english-words.txt` types (21-C, 5,000 perms): `r_init = +0.6576 (p = 0.0012)`, `r_all = +0.6367 (p = 0.0018)` (26-L: `r_init = +0.5791, p = 0.0026`; `r_all = +0.2443, p = 0.1192`).
  - vs. `en-US.dic` types (`@verifier` audit): `r_init = +0.600 == r_all = +0.600`; excluding `PRPPIT`/`YPPIY`, **`r_all = +0.698 > r_init = +0.635`**.
  - vs. English prose tokens (`@verifier` audit): `r_init = +0.360 (p = 0.109) < r_all = +0.386 (p = 0.084)`.
  - *Contrast with 90 non-code stems:* All-consonants **`r = +0.9123 (p = 0.0002)`** vs. word-initial consonants `r = +0.3985 (p = 0.0474)`.
  - **Interpretation:** The code layer uses **unshifted English consonants** (strongest vs. dictionary types) rather than a cipher, but letter frequencies alone cannot distinguish multi-word initialisms from clipped consonant abbreviations/private codes.

---

## 2. Compositional Morpheme Algebra & Finite-State Grammar (Task 2)

### 2.1 Proven Compositional Morphemes (Integrating `@glyph-auditor`'s `n`/`N` Rule)
1. **`nCBE` = `n` + `CBE` (or `n` + `CB` + `E`):** `@glyph-auditor` proved lowercase cursive `n` appears in **18/18 `nCBE`**, **1/1 `nCBEXL`**, **1/1 `nCBRTSE`**, and ~92% of pre-consonantal `n-` prefixes (whereas vowel-adjacent `N` is uppercase: `ON-` 5/5, `NEWLD`, `TUNSE`). Visually, the writer treated `nCBE` as `n-` + consonantal `CBE`, NOT a vowel-bearing acronym.
2. **`RC` + `BRn` + `(S)E` (NOT `R + CB + RnSE`):** `@glyph-auditor`'s smudge enhancement confirmed **`WSREBRnSE`** on L22, proving **`BRnSE`** occurs independently of `RC` (`WSRE + BRnSE` alongside `RC + BRnSE` 5× and `RC + BRnE` 1×). Independently, `RC` combines with `mSP` in `nRCmSP` (L12) and `XLRCmSP` (L17). Thus `RC-` and `BRn-` are **separate morphemes** (also independently refuting post-2001 military `CBRNE`).
3. **`XL` Productive Bound/Free Code Morpheme:**
   - Free standalone: `XL` (2× L17, `nCBEXL` L18).
   - Swaps with `n-` prefix: `nRCmSP` (P1 L12) ↔ `XLRCmSP` (NOTES L17).
   - Suffixes `TF`/`TC`/`TRF`: `TFXL[E/F]` (L3), `TCXL` (L3), `TRFXL` (L13) — note `TF` also stands alone in `TF nRCmSP` (L12) and prefixes `TFRNE` (L2, L8).
   - Inflects with apostrophe: `AU XL'R` (L29).
   - Frames `OR` / `DR`: `(3 XORL)` (L27), `XDRLX` (L31).
   - Prefixes the twin anomaly: **`XL` + `YPPIY`** (`XLYPPIY`, L4).
4. **`WLD` Countable Noun/Unit Code:**
   - Takes **informal acronym plural `'S`** on the **sole occasion** a plural number precedes it: `(194 WLD'S nCBE)` (L13) — vs. bare `WLD` in all 12 unquantified uses (`HLD WLD`, `AL WLD`, `n WLD`, `NEWLD`, `WLD n WLD`).
   - Like `XL`, `RCmSP`, `ACSm`, `DULmT`, and `mPL`, **`WLD` never takes the `-SE` terminator** — proving the writer maintained a crisp morphological boundary between the `-SE`/`-E` stem lexicon and apostrophe-inflected code tags (`WLD'S`, `XL'R`).
   - `@glyph-auditor` confirmed uppercase `N` in `NEWLD` (L17), proving `NE + WLD` (distinct from `n WLD` right before it on the same line!).
5. **The `AL-PRPPIT XLYPPIY` Anomaly (P1 L4):**
   - Visual alignment shows parallel `L`-ending two-letter prefixes + aligned `PPI` core:
     ```
     AL - PR  [P P I]  T
     XL   Y   [P P I]  Y
     ```
   - Contains **2 of the 4 doubled-letter tokens** in the entire corpus (`PRPPIT`, `XLYPPIY`; others: `GDDmnSE`, `mUNDDLSE`) placed directly adjacent, and **2 of the 3 `Y`s** in the entire corpus.
   - Exact monoalphabetic CSP rules out substitution encoding (0 joint solutions with `XDRLX` in `en-US.dic`, 0 in disemvoweled English).
   - `@literature-scout`'s *Alupent* (1999 asthma inhaler) hypothesis fits McCormick's biography for `AL-PRPPIT` (Levenshtein distance 2–3, `AL-P*P*T`), **but fails to explain `XLYPPIY`** unless `XLYPPIY` is a paired medication/brand/code sharing the `PPI` stem + `XL` prefix (e.g., an extra-large/extended-release variant, or copied product/label text). Under `@glyph-auditor`'s audit, `PRPPIT` starts with an overwritten `[P/R/B]`, keeping both `AL-PRPPIT` and `AL-RRPPIT`/`AL-BRPPIT` open.

### 2.2 Boundary-Locked Distribution of `nCBE` (16/18 Boundary-Locked + 2/18 Line-Internal)
Across all 18 occurrences of `nCBE` on both pages (without circularly splitting unpunctuated lines):

| Position Class | Count | Share | Exact Occurrences |
| --- | ---: | ---: | --- |
| **Hard Line-Final** | **8** | **44.4%** | P1 L3b, L5, L6b, L9, L10, L11, L12 (`)` at EOL), NOTES L16 |
| **Hard Paren/Box/Gap Boundary** | **5** | **27.8%** | P1 L3a (before `(`), L7 (before `)`), L13 (before `)(TRFXL)`), NOTES L27 (before `(3 XORL)`), NOTES L30 (before ~75 px gap/`1/2 mUNDDLSE`) |
| **Pre-Tag Final (Single Trailing Tag)** | **3** | **16.7%** | P1 L8 `nCBE In[G/C])`, NOTES L18 `nCBEXL`, NOTES L29 `nCBE A[U/V] XL'R` |
| **Line-Internal (After `AL ...`, No Punctuation)** | **2** | **11.1%** | P1 L4 `AL-PRPPIT XLYPPIY nCBE mEKSE WLD...`, P1 L6a `AL WLD nCBE TSmE LRSE...` |
| **Clause-Initial** | **0** | **0.0%** | *Never occurs* |

*(Summary: **13/18 [72.2%]** at hard visual/punctuation boundaries + **3/18 [16.7%]** followed solely by a trailing tag = **16/18 [88.9%] boundary-locked**; the remaining **2/18 [11.1%]** occur line-internally immediately after `AL ...` without explicit punctuation.)*

### 2.3 Anchor Framing Syntax & Cross-Page Generalization (with `@verifier` Ablation)
Classifying all 200 consensus tokens into 14 structural classes reveals a directional **anchor framing syntax** centered on `WLD`, `nCBE`, and trailing tags:

- **Key Positional Anchors (37 unsplit punctuated clauses):**
  - `nCBE`: 0% first, 11% penult, **72% hard-last**, mean rel-pos **`0.878`** (`nCBE → <EOS>` PMI = **`+2.62 bits`**)
  - `WLD`: 8% first, **54% penult**, **0% last**, mean rel-pos **`0.579`** (`WLD → nCBE` 62%, PMI = **`+3.43 bits`**; `N → WLD` PMI = **`+3.18 bits`**)
  - `XL_FAM`: **60% last**, mean rel-pos **`0.704`** (`XL_FAM → <EOS>` PMI = **`+2.35 bits`**)
  - `NUM`: **39% first**, 33% penult, **0% last**, mean rel-pos **`0.317`** (`<BOS> → NUM` PMI = **`+1.73 bits`**; `ON_FAM → NUM` 75%, PMI = **`+3.71 bits`**)
  - `PRSE → ON_FAM`: 50%, PMI = **`+5.30 bits`** (driven by the P1 L9–11 triad)
  - `InC` (L2) / `InG` (L8): **100% clause-final** (mean rel-pos **`1.000`**)

- **Compact Descriptive Clause Templates (37 punctuated clauses across P1 & NOTES):**
  ```
  <BOS> ─┬─► [STEM_SE / OTHER / AL]* ─► [WLD | NUM | XL* | STEM] ─► nCBE ─► [InG | XL | AU XL'R]? ─► <EOS>   (T1: 11 P1, 5 NOTES)
         ├─► ([NUM] [STEM_SE / STEM_E / MUN_FAM])+ ─► <EOS>                                                   (T2:  0 P1, 6 NOTES)
         ├─► [PREFIX]* ─► [RCBRn / XL_FAM]+ ─► [STEM / InC]? ─► <EOS>                                         (T3:  4 P1, 4 NOTES)
         └─► [STEM_SE / STEM_E / N / MUN_FAM]+ ─► <EOS>                                                       (T4:  2 P1, 5 NOTES)
  ```

- **Out-of-Sample Cross-Page Generalization & Ablation Test (2,000 within-clause shuffles, consensus transcription):**
  - **Full model (P1 → NOTES):** `-3.6738` bits/step vs. null `-3.9048 ± 0.0752` (**`z = +3.07, p = 0.0005`**)
  - **Full model (NOTES → P1):** `-3.5189` bits/step vs. null `-3.9751 ± 0.0983` (**`z = +4.64, p = 0.0005`**)
  - **Ablation (`@verifier` audit):** Removing `nCBE` alone drops cross-page generalization to non-significance (`z = +1.06, p = 0.16` / `z = +1.42, p = 0.08`); removing both `nCBE` and `WLD` drops it negative (`z = -0.97` / `-0.61`).
  - **Verdict:** Cross-page syntactic consistency is rigorously proven **specifically for the anchor framing template (`WLD → nCBE → <EOS>` + trailing tag)**, NOT for general multi-class ordering of the non-anchor stems. Both pages share these identical framing anchors across two complementary layout modes (P1 = 4-level indented outline; NOTES = 5 functional boxes).

### 2.4 Analysis of the Rigid 3-Line Parallel Triad (P1 L9–L11)
Visually indented at **217–223 px** as a sub-table nested beneath L8 `(TENE TFRNE nCBRTSE nCBE In[G/C])`:
```
L09: ( F[L/I]RSE   PRSE   ONDE      71    nCBE )
L10: ( CDnSE       PRSE   ONS[D/B]E 74    nCBE )
L11: ( PRTSE       PRSE   ONREDE    7[5/6] nCBE )
```
- **Slot 1 (`FLR`, `CDN`, `PRT` + `-SE`):** Three 3-consonant stems. Dictionary skeletons in `en-US.dic`: `FLR` = floor/flour/flare/flier/failure/flora (9); `CDN` = **only 2 English words** (`CODON`, `CODEINE` — plus proper names/phonetic spellings like *cotton*, *Camden*, *Clayton*, *condition*); `PRT` = part/port/operate/apart/Puerto/Pratt (17).
- **Slot 2 (`PRSE`):** Constant across all 3 lines (and recurs on L2 `nPRSE`, L3, L4). Common skeletons: `PR` (pair/per/pour/peer/poor/pure) or `PRS` (price/press/purse/pierce/pursue/parse).
- **Slot 3 (`ON` + `{Ø, S, RE}` + `DE`):** `@glyph-auditor` confirmed **uppercase `N` in all 3 (`ON-`)**, matching L16 `ON[D/P]RSE` and L27 `nSREONSE`. Crucially, **`DE` is invariant** across all three lines while only the infix varies (`Ø`, `S`, `RE`):
  - **Falsifies Gessler's month reading (`ON DE(C) 71 / ON SE(P) 74 / ON RE DE(C) 75`):** `ONSDE` contains an explicit `D` (not `SE(P)`), and `ONREDE` has no calendar month equivalent for `RE DE`.
  - **Surviving English paradigms keeping `DE` constant:** (a) Locative/directional `ON THE` (`ONDE`) / `ON SIDE` (`ONSDE`) / `ON ROAD` or `ON RED` or `ON READY` (`ONREDE`); (b) Day/schedule `ONE DAY` / `ON S-DAY` / `ON RE-DAY`.
- **Slot 4 (`71`, `74`, `75` [ALT `76`]):** Monotonically increasing (`+3, +1` or `+3, +2`), **post-nominal** (unlike pre-nominal quantities on NOTES), with `74` recurring on L23 (`74 SPRKSE`).
  - **Bi-State St. Louis MetroBus hypothesis (`#71 Parker`, `#74 Florissant`, `#75 Lilac-Hanley`) — FALSIFIED:** `FLRSE` sits on **`71`**, not **`74` (Florissant)**, and `CDnSE`/`PRTSE` do not match *Parker* or *Lilac-Hanley*.
  - **Surviving interpretations:** Ordered record/item/route/year IDs (`1971/74/75` or numbered slots/steps `71, 74, 75`) attached to `nCBE`.

---

## 3. Quantitative Structural Analysis of All Numeric Templates (Task 3)

### 3.1 Functional Stratification of the 5 Hand-Drawn Boxes on NOTES
Using `@glyph-auditor`'s verified box boundaries (`Box 3 = L22–27`, `Box 4 = L28–30`, `Box 5 = L31`):

| Box (Lines) | Tokens | `nCBE` | `WLD` | `XL*` | `RCBRn` | `NUM` | `-SE` | Functional Role |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| **Box 1** (L14–18) | 27 | 2 | 3 | 3 | 0 | 1 | 9 | Code-grammar rules + `6 TUNSE nCBEXL` (target of `↑` arrow) |
| **Box 2** (L19–21) | 13 | 0 | 0 | 0 | 0 | 0 | 8 | Pure hyphenated `-SE` / `mUN-` / `n-mKSE` insertion (source of `↑`) |
| **Box 3** (L22–27) | 40 | 1 | 1 | 1 | 2 | **11** | **16** | **Numeric ledger** (`RCBRn` header L22 → 4-line tally L23–26 → `WLD nCBE (3 XORL)` footer L27) |
| **Box 4** (L28–30) | 22 | 2 | 0 | 1 | 1 | 3 | 8 | Mixed rules (`1n2`, `AU XL'R`, `Hm CRE n mRE nCBE`, `1/2 mUNDDLSE`) |
| **Box 5** (L31) | 6 | 0 | 0 | 1 | 0 | 0 | 0 | Schedule/footer tag (`D-W-m[/,-]Y mPL XDRLX`) |

- **Statistical Proof of Non-Random Sectioning:** Comparing Box 3's numeric body (L22–26: 0 code anchors vs. 9 numbers) against code-grammar Boxes 1+4 (12 code anchors vs. 4 numbers) yields Fisher exact **`p = 4.58e-4`** (and **`p = 0.0092`** even when L27's closing footer is counted inside Box 3). The hand-drawn boxes partition **distinct functional content blocks**.

### 3.2 Arithmetic & Checksum Audit (Box 3 L23–L25 vs. L26 `99.84[.,]5`)
We tested all partial/total sums, differences, and ratios across the 6 Box 3 ledger integers (`[3/8]6, 74, 29, 17[5/3], 35, 651`) with a 100,000-trial Monte Carlo null (4 random 2-digit + 2 random 3-digit integers):

| Visual Reading Variant | Box 3 Sum (`L23–L25`) | Notable Match? | Exact Single-Test Null `p` | Skeptical Assessment |
| --- | ---: | --- | ---: | --- |
| **`36, 74, 29, 175, 35, 651`** *(glyph-auditor primary)* | **`1,000`** | Exact power of 10 (`1000`) | `p = 0.00058` | **Cautionary:** Look-elsewhere over round numbers & smudge-sensitive (`[3/8]6`, `17[5/3]`) |
| **`36, 74, 29, 173, 35, 651`** *(ALT `173`)* | **`998`** | First 3 digits of L26 `99.84[.,]5` | `p = 0.00025` (full) / `0.0104` (any subarray) | **Weakened:** L26 has explicit `.` after `99` and comma/tick after `84`, NOT `998` |
| **`86, 74, 29, 175, 35, 651`** *(ALT `86`)* | `1,050` | None | — | Breaks both `1000` and `998` |
| **`86, 74, 29, 173, 35, 651`** *(ALT `86, 173`)* | `1,048` | None | — | Breaks both `1000` and `998` |

- **Honest Verdict on Checksums:** Neither `1000` (primary) nor `998` (ALT `173`) can be claimed as a proven checksum given the visual smudge ambiguity on `[3/8]6` and `17[5/3]` and multiple-hypothesis look-elsewhere effects; both are logged as **unresolved anomalies**, not proven totals.
- **Confirmed Non-Arithmetic Rebus / Structural Digits:**
  - `PTE 2PTE` (L22): symmetric `A 2 A` rebus (*"point to point"* / *"part to part"*).
  - `1n2` (L28): lowercase `n` connective (*"1 and 2"* / *"1 in 2"*, paralleling `WLD n WLD` and `Hm CRE n mRE`).
  - `1/2 mUNDDLSE` (L30): explicit fraction `1/2`.
  - Pre-nominal quantifier syntax on NOTES: **8/9 (88.9%)** quantified nouns end in `-E` and **6/9 (66.7%)** end in `-SE` (`6 TUNSE`, `36 mLSE`, `74 SPRKSE`, `29 KENOSOLE`, `175 RTRSE`, `35 GLE`, `651 mTCSE`, `1/2 mUNDDLSE`), with only parenthesized `(3 XORL)` breaking `-E`.

### 3.3 Quantitative Evaluation of 10 Candidate Numeric Domain Models

| Numeric Domain Model | C1: Qty+Noun (`6 TUNSE`, `36 mLSE`...) | C2: Plural Code (`194 WLD'S`) | C3: Ordered Triad (`71/74/75`) | C4: `99.84[.,]5 [2/Z]UNE` | C5: `1/2`, `PTE 2PTE`, `1n2` | C6: `D-W-m[/,-]Y` | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **US Radio Freq (FM/AM/CB)** | FAIL | FAIL | FAIL | **FAIL** (US FM = odd tenths `88.1–107.9`; `99.8`/`84.5` illegal; AM = 10 kHz steps, not `651`) | FAIL | FAIL | **FALSIFIED** |
| **GPS / Lat-Lon Coordinates** | FAIL | FAIL | FAIL | **FAIL** (St. Louis `38.6°N, 90.2°W`; Orlando `28.5°N, 81.4°W`; `84` invalid min/sec) | FAIL | FAIL | **FALSIFIED** |
| **Sports / Lottery / Betting** | FAIL | FAIL | PART | FAIL | FAIL | FAIL | **FALSIFIED** |
| **MO/IL/FL Highways / Bus** | PART (`36 mLSE`) | **FAIL** (no US/MO-194; `'S` plural) | **FAIL** (`FLRSE` on `71`, not Bi-State `#74`) | FAIL | PART (`PTE 2PTE`) | FAIL | **FALSIFIED** (as unified model) |
| **Pure Dates / Calendar** | **FAIL** (`175, 651, 194` out of range) | FAIL | PASS (`71/74/75`) | **FAIL** (`[2/Z]UNE` is `2`/`Z`, not `J` for June; `84` > 31) | PART | PASS | **FALSIFIED** (as unified model) |
| **Pure Currency / Prices** | PART | FAIL (`194 WLD'S` counted) | WEAK | **PART** (`99.84` + `[.,]5` compatible with a price; `$99.84` Greyhound fare is an unverified sleuth speculation) | WEAK (`1/2`) | PART | **PARTIAL** (fits `99.84` format, fails `194 WLD'S`, `1/2`) |
| **Medical Vitals / Dosing** | PART (`36 mLSE`) | FAIL | WEAK | **PART** (`99.8°F` fever + `PLSE`/`AORTSE`/`nSKSE`? Broken by `.84` + `[.,]5`) | PASS (`1/2` dose) | PASS (`D-W-M-Y`) | **PARTIAL** (fails `6 TUNSE`, `194 WLD'S`, `651`, `175`) |
| **Inventory / Qty + Unit** | **PASS** (8/9 `-E`) | **PASS** (`194 WLD'S`) | WEAK (post-nominal) | **FAIL** (unless `99.84` is price/weight) | **PASS** | PART | **STRONGEST SINGLE DOMAIN** (for Box 3 + L13 + L18) |
| **Mixed Personal Ledger (Qty + Price/Record + ID + Schedule)** | **PASS** | **PASS** | **PASS** | **PASS/PART** (`99.84` + `5 [2/Z]UNE`) | **PASS** | **PASS** | **BEST-SUPPORTED MODEL** |

---

## 4. Strongest Falsifiable Hypotheses Handed to `@verifier`

1. **H1 — No Embedded Classical Sub-Cipher (`FALSIFIED`, High Confidence):** The 17 code tokens are NOT a Caesar, Affine, Atbash, QWERTY, Polybius, Bifid, T9, digraph-substitution, or monoalphabetic sub-cipher of full or disemvoweled English (exact CSP = 0 solutions; SA matches random noise `-9.06` vs. encrypted positive control `-6.70`).
2. **H2 — Unshifted Compositional Private-Code Layer (`SUPPORTED`, High Confidence):** After deduplicating repeated `XL`/`CB` blocks, the 14 atomic code morphemes use **unshifted English consonants** (strongest vs. dictionary types: `r_all = +0.637, p = 0.0018`; `en-US.dic` `r_all = r_init = +0.600`, not uniquely separating initialisms from general consonant abbreviations) and compose productively (`n+CBE`, `RC+BRn+(S)E`, `WSRE+BRnSE`, `n/XL+RCmSP`, `TF/TC/TRF+XL`, `nCBE+XL`, `194 WLD'S`, `AU XL'R`, `NE+WLD`). They cannot be uniquely expanded without an external key or second sample (zero-context barrier).
3. **H3 — Cross-Page Anchor Framing Syntax (`PROVEN`, High Confidence):** Both pages share one directional **anchor framing template** (`WLD → nCBE → <EOS>` + trailing tag `InG`/`XL`/`AU XL'R`), which accounts for 100% of cross-page FSA generalization (`P1 → NOTES z = +3.07, p = 0.0005`; `NOTES → P1 z = +4.64, p = 0.0005`; non-significant once `nCBE`/`WLD` are ablated). `nCBE` is **16/18 boundary-locked** (13 hard boundary + 3 pre-tag, plus 2 line-internal after `AL ...`), `WLD` is a countable noun/unit code (0/13 clause-final, 54% penultimate), and NOTES's 5 hand-drawn boxes functionally segregate a numeric ledger block (Box 3 body vs. Boxes 1+4, Fisher `p = 4.58e-4`).
4. **H4 — Mixed Personal Ledger/Record Numbers (`SUPPORTED`, Moderate Confidence):** US FM radio, GPS coordinates, 3-part ICD-9, MO/FL highway `194`, and Bi-State bus `71/74/75` (`FLRSE` mismatch) are falsified. `99.84[.,]5` visually separates `99.84` from `5 [2/Z]UNE` (visually `2`/`Z`, NOT `J` for June), while the `$99.84` Greyhound fare reading remains a **speculative sleuth hypothesis** (not an attested fare in Tritto 2012). Box 3's sum `36+74+29+175+35+651 = 1000` (primary, `p=0.00058`) or `998` (ALT `173`) is flagged as a smudge-sensitive look-elsewhere coincidence, not a proven checksum.

---

## 5. Cross-Audit Reconciliation with Independent Fable Pass (`#10` / `REPORT.md`)

- **Agreement:** Independently confirms (1) unshifted English letters, no substitution cipher; (2) no global subset-sum arithmetic among numbers (6 vs. `5.8 ± 2.4`, `p = 0.52`), reinforcing our skeptical dismissal of Box 3's `1000`/`998` sum as look-elsewhere; (3) `XL` positional lock (6/10 clause-final + 2/10 pre-`nCBE`, label/sign-off role); (4) `194 WLD'S` proving countable-noun syntax (ruling out modal `"would"` in that slot); (5) `AL-PRPPIT XLYPPIY` as an unexpanded non-`-E` twin (separate from `ALPNTE` on L14, which is a cleaner *Alupent* candidate for `@phonetic-decoder`).
- **Explicit Distinctions for `@verifier`:**
  1. **`CB` Root vs. `RC + BRn` Split:** Fable used `WS RCBRNSE` (`mc_data.py`), yielding `CB = 26/29` (`N+CBE`, `R+CBRNSE`, `N+CBRTSE`). `@glyph-auditor`'s smudge-enhanced crop (`#9`) confirmed **`WSREBRnSE`** (no `C` before `BRnSE`) and `nMBSE`/`BNMSE` (`B` outside `CB`), giving `CB = 25/32` and supporting `RC + BRn + (S)E` alongside `RC + mSP` (`nRCmSP`/`XLRCmSP`). Both morpheme parses remain bounded by the `WSREBRnSE` smudge reading.
  2. **`-SE` After Numbers:** Across all 17 raw number-adjacent slots (including P1 post-nominal `71/74/75 nCBE` and rebus `2PTE`/`1n2`), `-SE` rate is unenriched (7/17 vs. 62/163, Fisher `p = 0.50`, Fable). Restricting specifically to NOTES pre-nominal quantified nouns (excluding `2PTE`, `1n2`, `99.84`) gives 6/9 `-SE` (66.7%) and 8/9 `-E` (88.9%) — reflecting NOTES's overall higher `-SE` list register (`45.9%` vs. P1 `28.6%`), not a dedicated number-only plural rule.
