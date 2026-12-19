# Round 2 Analysis: AAVE, Spoken-by-Ear / Rebus & Alternative Illiterate Mechanisms on the Opaque Code Layer

**Author:** `code-cracker`
**Scope:** Testing spoken 1999 St. Louis AAVE phonology (`TH→D/T/F/V`, `-ing→-n`, final cluster reduction, voicing slips), alphabet letter-name / rebus spelling, confusable-glyph swaps, childhood secret languages (Tutnese, dummy-digraph insertion), and selective visual copying against all 17 opaque code tokens, recurring anchors (`nCBE`, `WLD`, `RCBRn(S)E`, `RCmSP`, `XL*`, `AL-PRPPIT XLYPPIY`), the P1 L9–11 rigid triad, and NOTES Box 1 (L14–18).
**Aligned Consensus Text:** `@glyph-auditor` (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_audit.md`, `#9`/`#17`) and Round 1 verified baseline (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/verification_report.md`).

---

## Executive Summary

1. **AAVE & Letter-Name Rebus Do NOT Unlock the 17 Code Stems:** Even after applying full AAVE phonological reductions (`TH→D/T/F/V`, `-ing→-n`, final cluster reduction `-nd/-nt/-st/-ld/-kt→-n/-s/-l/-k`, doubled-consonant collapse, and voicing folds) across all 85,686 words of `en-US.dic`, **zero (0)** of the long opaque code stems (`RCBRn(S)E`, `WSREBRnSE`, `nCBRTSE`, `RCmSP`, `TCXL`, `TFXLE`, `TRFXL`, `XORL`, `XDRLX`, `PRPPIT`, `XLYPPIY`, `ACSm`) resolve to single spoken English/AAVE words.
2. **Letter-Name Rebus Is Real Locally (`PTE 2PTE`, `1n2`), Falsified on Code Anchors:** Rebus spelling is genuinely present in everyday connectives (`2` = *"to"* in `PTE 2PTE`, `n` = *"'n'/in"* in `1n2`, plausibly `2UNE` = *"tune"*), **but fails cross-occurrence consistency across every major code family**: no single spoken AAVE phrase or rebus survives all 18 `nCBE` slots, all 13 `WLD` slots, or all 10 `XL*` slots without fluid polysemy.
3. **Confusable-Glyph Swaps & Childhood Secret Languages (Tutnese / Dummy Insertion) — FALSIFIED:** Exhaustive enumeration of 4,499 visual look-alike letter swaps (`B↔R/P/D/E`, `C↔G/O/S/L`, `X↔K/T/H/S`, `L↔I/T`, `W↔M/V`, `Y↔V/T/I`) yields at most 1 accidental 4-letter word (`TORT`/`SORT` from `XORL`) and **0** 4+ consonant AAVE skeletons. Tutnese (`0.95%` C-V-C palindromes; 7.5% stem vowels vs. ~33%) and dummy-digraph insertion (`CB, RC, BR, PP, RN, TR, MS` deletions yield 0 words; deleting `XL` recovers real corpus anchors `nCBE` and `RCmSP`) are decisively ruled out.
4. **Selective Visual Copying / Label-Echoing Shows a Real Statistical Footprint (`p = 6.64e-5`):** While verbatim whole-text copying from printed signs/forms is falsified (stem vowels 7.5% vs. ~38%, `H` 0.5% vs. 5–6%, 72% `-E` terminator), **non-`-E`-terminated types (`n=31`) monopolize `X`/`Y` at 9/31 (29.0%) vs. 2/90 (2.2%) in `-E`/`-SE` types (Fisher exact `p = 6.64e-5`)** and carry literal abbreviations/dictionary strings at 8/31 (25.8%) vs. 4/90 (4.4%). This supports **selective visual borrowing/echoing of printed tags/headers** (`ACSm`, `InC`, `InG`, `XL`, `D-W-m-Y`, `AL-PRPPIT XLYPPIY`, `99.84`) inside an endogenous `-E`/`-SE`/`n-` writing frame.
5. **Spoken-Aloud AAVE on P1 L9–11 & NOTES Box 1 Hits Severe Pareidolia (`z = +1.00` vs. Random Null):** AAVE rules unlock tempting local glosses (`ONDE` = *"on de [the]"*, `CDnSE` = *"accident"*, `WLD` = *"wealth"*, `BRnSE` = *"brands/brings"*, `mSP` = unique `en-US.dic` hit *"Mississippi"*), **yet Box 1's 13 non-code stems match `10/13` tokens (50 AAVE hits; `1.66 × 10⁶` paths) vs. completely random consonant strings hitting `8.85 ± 1.15` tokens (`z = +1.00`, `36.4 ± 11.5` hits, `z = +1.19`)**, and every spoken-aloud attempt hits hard cross-occurrence contradictions.

---

## 1. AAVE Phonology & Letter-Name Rebus Audit on the 4 Anchor Families

### 1.1 Automated AAVE Skeleton & 2-Word Search (`common_3k` + `en-US.dic` 85,686 words)
Applying AAVE `TH→D/T/F/V`, `-ing→-n`, final cluster reduction (`-nd/-nt/-st/-ld/-lt/-kt/-pt/-ft`), `PH→F/CK→K/GH→Ø/KN→N/WR→R`, and doubled-consonant collapse to all opaque code stems:

| Code Unit (Stem) | Exact AAVE `common_3k` Hits | Exact AAVE `en-US.dic` (85k) Hits | Best 2-Word `common_3k` Split | Notes |
| --- | --- | --- | --- | --- |
| **`nCBE`** (`CB` / `NCB`) | `0` / `0` | `CAB, CB, CEBU, COB, COBB, CUB, CUBA, CUBE` / `0` | `0` | Only `CB` (after `n-`/`-E` strip) hits 2-C words |
| **`WLD`** (`WLD`) | **`WEALTH, WILD, WOULD`** (3) | + `WELD, WALD, WALDO` (+ `WORLD` R-drop, `WALLET` flap `T→D`) | — | AAVE `TH→D` newly adds `WEALTH` |
| **`BRn(S)E`** (`BRN`) | **`BORN, BRAIN, BRAND, BRING, BURN`** (5) | + `BARN, BARON, BRINE, BROWN` | — | AAVE `-nd→-n` & `-ing→-n` add `BRAND`, `BRING` |
| **`RCBRn(S)E`** (`RCBRN`/`RCBRNS`) | **`0`** | **`0`** | `RC(RACE,RICE) + BRN(BORN,BRAIN,BRAND)` (1) | No single spoken word even under AAVE |
| **`WSREBRnSE`** (`WSRBRN`) | **`0`** | **`0`** | `0` | Confirms `WSRE + BRnSE` compositional split |
| **`nCBRTSE`** (`CBRT`/`NCBRT`) | **`0`** | `CABARET` (`CBRT`) / `0` | `NC(NICE,ONCE) + BRT(BIRTH,BREATH)` (1) | Fails cross-line consistency with `nCBE` |
| **`RCmSP`** / **`mSP`** | **`0`** / **`0`** | **`0`** / **`MISSISSIPPI`** (1/1!) | `0` | `mSP` uniquely matches *Mississippi* (85k) via doubled-C collapse |
| **`XL` cluster** (`TCXL, TFXL, TRFXL, XORL, XDRLX`) | **`0`** (all 5) | **`0`** (all 5) | `0` | Pure non-lexical code/tag cluster |
| **`PRPPIT` / `XLYPPIY`** | **`0`** / **`0`** | **`0`** / **`0`** | `0` | Unresolved even under AAVE + voicing folds |
| **`ACSm` / `DULmT` / `mPL`** | **`0`** (all 3) | `0` / `DALMATIA, DOLOMITE` / `AMPLE, AMPULE, IMPALA...` (9) | `DL(ADULT,DEAL)+MT(MEAT,MEET)` | `DULmT` could be `"do limit"` / `"dual meter"` |

### 1.2 Strict Cross-Occurrence Consistency Matrices (Zero Fluid Polysemy)

#### A. `nCBE` (18× across P1 & NOTES + `nCBEXL` + `nCBRTSE`)
Every candidate must survive: `WLD nCBE` (7×), `194 WLD'S nCBE` (L13), `ONDE/ONSDE/ONREDE 71/74/75 nCBE` (L9–11), `6 TUNSE nCBEXL` (L18), `nCBRTSE nCBE InG` (L8), `AL-PRPPIT XLYPPIY nCBE` (L4), `LSPnSE nGSPSE mKSE RBSE nCBE AU XL'R` (L29), and `Hm CRE n mRE nCBE | 1/2 mUNDDLSE` (L30).

| Spoken AAVE / Rebus / Local Candidate | Cross-Occurrence Audit Across All 18 Slots | Verdict |
| --- | --- | --- |
| **Rebus `"ain't / can't be"` (`n+C+BE`)** | **FAILS:** *"194 WLD's can't be"*, *"6 tons can't be XL"*, *"on de 71 can't be"*, *"nCBRTSE can't being"* (`nCBE InG`), *"home care 'n' more can't be"*. | **FALSIFIED** |
| **Rebus `"in/'n' see be"` (`n+C+B+E`)** | **FAILS:** Ungrammatical / semantically empty in all 18 environments. | **FALSIFIED** |
| **AAVE `"in crib / in cab / in cube"` (`n+CB+E`)** | **PARTIAL/STRAIN:** Fits *"WLD in cab/crib"* and *"on de 71 in cab"*, but breaks on `nCBE InG` (*"in cab-ing"?*), `6 TUNSE nCBEXL` (*"6 tons in cab XL"?*), `Hm CRE n mRE nCBE` (*"home care 'n' more in cab"?*), and `AL-PRPPIT XLYPPIY nCBE`. | **FAILS CONSISTENCY** |
| **AAVE `"no cab / no cub"` (`n+CB+E`)** | **FAILS:** Nonsensical after `194 WLD'S`, `WLD n WLD`, `nCBRTSE ... InG`, `Hm CRE n mRE`. | **FALSIFIED** |
| **1999 St. Louis `"in Cub"` (Cub Foods)** | **FAILS:** Breaks on `nCBE InG`, `ONDE 71/74/75 nCBE`, `AL-PRPPIT XLYPPIY nCBE`, `194 WLD'S nCBE`. | **FALSIFIED** |
| **Opaque clause-closing tag / private category marker** | **PASSES 18/18:** 16/18 boundary-locked (13 hard boundary + 3 pre-tag `InG`/`XL`/`AU XL'R`), 2/18 line-internal after `AL ...`; fits compositional `n+CBE` (`n` lowercase 18/18). | **ONLY SURVIVOR** |

#### B. `WLD` / `WLD'S` / `n WLD` / `NEWLD` (13× across P1 & NOTES)
Every candidate must survive ALL 4 syntactic frames simultaneously:
- **F1 (Countable plural):** `(194 WLD'S nCBE)` (L13)
- **F2 (Transitive physical verb object):** `HLD WLD` (L3), `mEKSE WLD` (L4), `TOTE WLD n WLD` (L12 — *"tote"* = carry in AAVE/Midwest!), `PUTSE WLD` (L27)
- **F3 (Determiner / prep / modifier):** `AL WLD` (L6a), `AS n WLD` (L6b), `n WLD` (L17a), `NEWLD` = `NE+WLD` (L17b, uppercase `N` proven in `#9`), `ONDRSE WLD` (L16)
- **F4 (Phonology):** Matches `W-L-D` (exact or AAVE-reduced)

| Candidate Meaning | F1: `194 WLD'S` | F2: `HLD / TOTE / PUTSE / mEKSE` | F3: `AL / NE / AS n` | F4: Phonology | Verdict |
| --- | --- | --- | --- | --- | --- |
| **`WOULD` (modal verb)** | **FAIL** (ungrammatical) | **FAIL** | **FAIL** | PASS | **FALSIFIED** |
| **`WILDWOOD` (FL/MO town)** | **FAIL** (*"194 Wildwoods"?*) | **FAIL** (*"tote/puts Wildwood"*) | **FAIL** (*"new Wildwood"*) | PART | **FALSIFIED** |
| **`WEALTH` (AAVE `TH→D`)** | **FAIL** (mass noun) | PART (*hold/makes*, not *tote/puts*) | **PASS** (*all/new wealth*) | PASS (`TH→D`) | **FALSIFIED** |
| **`WORLD` (R-drop / abbrev.)** | STRAIN (*"194 worlds"*) | **FAIL** (*"tote world 'n' world"*, *"puts world"*) | **PASS** (*all/new/in world*) | PASS | **FAILS F1/F2** |
| **`WILD` / `WILDS`** | STRAIN (adjective) | **FAIL** (*"hold/tote/puts wild"*) | STRAIN (*"new wild"*) | PASS | **FAILS F2** |
| **`WELD` / `WELDS`** | **PASS** (*"194 welds"*) | PART (*makes/hold*, not *tote*) | PART (*new/all weld*) | PASS | **STRAINED (no biography link)** |
| **`WALLET` (AAVE flap `T→D`)** | **PASS** (*"194 wallets"*) | **PASS** (*hold/tote/puts wallet*) | STRAIN (*"all wallet"*, *"makes wallet"*) | PART (`T→D` slip) | **WEAK / UNVERIFIED** |
| **Private countable unit / bundle code (`WLD`)** | **PASS** (informal acronym plural `'S`!) | **PASS** (any countable object/item) | **PASS** (`AL`/`NE`/`n` + code noun) | **PASS** | **BEST-SUPPORTED** |

#### C. `XL` Family (`XL`, `TFXLE`, `TCXL`, `TRFXL`, `nCBEXL`, `XLRCmSP`, `AU XL'R`, `XLYPPIY`, `(3 XORL)`, `XDRLX`)
- **Letter-name rebus (`"sell"`):** **FALSIFIED** — `"X-L"` is pronounced `/ɛks-ɛl/` (*"excel"/"axle"*), not *"sell"*, and fails `AU XL'R`, `nCBEXL`, `(3 XORL)`, `XDRLX`.
- **`"Extra-Large"` (ubiquitous 1999 gas-station cup / clothing / packaging size):** Fits `6 TUNSE nCBEXL`, `STS mE XL`, and `TRFXL` loosely, **but fails cross-occurrence structure**: cannot explain why `XL` **swaps productively with `n-`** in `XLRCmSP` ↔ `nRCmSP`, inflects with `'R` (`AU XL'R`), prefixes `XLYPPIY` (parallel to `AL-PRPPIT`), or splits around `OR`/`DR` in `(3 XORL)` and `XDRLX`.
- **Rebus `"excel"` / `"axle"` / `"accelerator"` (`AU XL'R` = *"or ex-ell-er"*):** Tempting on L29 alone, **but fails** `nCBEXL`, `XLRCmSP`, `TFXLE`, `TCXL`, `XLYPPIY`.
- **Verdict:** `XL` behaves consistently across all 10 occurrences **only as a private productive modifier/sign-off tag** (6/10 clause-final, 2/10 pre-`nCBE`, swaps with `n-`).

#### D. `RCBRn(S)E` / `WSREBRnSE` / `nCBRTSE` / `RCmSP`
- While `mSP` uniquely matches **`MISSISSIPPI`** in `en-US.dic` (notable given St. Louis geography + `PPI` in `AL-PRPPIT XLYPPIY`), and AAVE adds **`BRAND`/`BRING`** to `BRn(S)E` (`born/brain/burn/barn/brown`), **no single spoken AAVE word or St. Louis name** coherently explains `RCBRn(S)E` across all 6 occurrences (`nPBSE RCBRnSE nPRSE InC`, `mEKSE WLD RCBRnSE PRSE`, `WLD RCBRnSE nTOSNE...`, `nCURE RCBRnE`, `Nmn RCBRnSE PTE 2PTE WSREBRnSE`, `1n2 nTRLE RCBRnSE nTSRCROnE`) or explains the `RC-` prefix shared by `RCBRn(S)E` and `nRCmSP`/`XLRCmSP`.

---

## 2. Quantitative Tests of Alternative Non-Standard / Illiterate Mechanisms

### 2.1 Confusable-Glyph Visual Swap Cipher — **FALSIFIED**
To test whether a semi-literate writer systematically swapped visually confusable uppercase letters (`B↔R/P/D/E`, `C↔G/O/S/L`, `X↔K/T/H/S`, `L↔I/T`, `W↔M/V`, `Y↔V/T/I`), we exhaustively enumerated **all 4,499 non-identity mappings** across the 15 core code stems (`NCB, WLD, RCBRN, NCBRT, RCMSP, TCXL, TFXL, TRFXL, XORL, XDRLX, PRPPIT, XLYPPIY, ACSM, DULMT, MPL`):
- **Best result across all 4,499 maps:** At most **1** accidental 4-letter English word (`TORT` or `SORT` from `XORL`, leaving `NSR, MTD, RSRRN, NSRRT, RSMSP, TSTT`) and **0** 4+ consonant AAVE skeletons!
- **Verdict:** Visual letter-confusion substitution does **not** explain the code layer.

### 2.2 Childhood Secret Languages & Play-Code Overlays — **PARTIAL / SPLIT VERDICT**
- **Tutnese (African American consonant-name game) — FALSIFIED:** Tutnese turns consonants into `C-V-C` syllables (`b→bub, s→sus, n→nun, t→tut`), yielding ~33% vowels and high palindromic `C-V-C` trigrams. The corpus has **7.5% stem vowels** and only **4/420 (0.95%)** `C-V-C` palindromic trigrams (`TOTE`, `NUNUTRE`).
- **Dummy-digraph / syllable insertion (`CB, XL, RC, BR, PP, RN, TR, MS`) — FALSIFIED:** Deleting `CB, RC, BR, PP, RN, MS` from all bearing tokens recovers **zero (0)** English words. Deleting `XL` recovers `nCBE` (from `nCBEXL`) and `RCmSP` (from `XLRCmSP`), proving `XL` is a real attached code morpheme rather than dummy play-code padding.
- **Habitual `-SE` / `-E` / `n-` disguise suffixing — SURVIVES:** Appending habitual `-SE`/`-E` (68% of tokens, blocked after stem-final `S`) as a homemade "secret-writing" terminator or rhythm suffix remains fully compatible with Round 1's proven morphological findings.

### 2.3 Visual / Spatial Copying from Printed Forms, Labels & Signage — **WHOLE-TEXT FALSIFIED; SELECTIVE TAG-BORROWING SUPPORTED**
- **Whole-text visual copying — FALSIFIED:** Printed 1999 forms/ER sheets/signs/newspapers have ~38% vowels (obs 7.5% stem vowels), ~5–6% `H` (obs 0.5%), normal `B` spread, and zero 72% `-E` / 29% `n-` rules.
- **Selective visual copying / label-echoing of non-`-E` outliers — QUANTITATIVELY SUPPORTED (`p = 6.64e-5`):** Splitting all 121 unique alpha tokens (`len >= 2`) by whether they accept the writer's `-E`/`-SE` terminator exposes a sharp statistical boundary:

| Token Class (Unique Types, `len >= 2`) | Count | Mean Len | Stem Vowel % | Doubled Letters | Contains `X` or `Y` | Exact Dict / Abbrev |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`-E` / `-SE`-Terminated Types** | 90 | 5.02 | 13.2% | 2/90 (2.2%) | **2/90 (2.2%)** | 4/90 (4.4%) |
| **Non-`-E`-Terminated Types** (`ACSm, PRPPIT, XLYPPIY, DULmT, mPL, XDRLX, XORL, WLD('S), XL('R), RCmSP, InC, InG, STS, nCUTCTRS...`) | 31 | 4.10 | 15.0% | 2/31 (6.5%) | **9/31 (29.0%)** | **8/31 (25.8%)** |

- **Fisher exact test (`X`/`Y` in non-`-E` vs. `-E`-terminated types): `p = 6.64e-5`.**
- **Interpretation:** The writer actively exempted a compact set of non-`-E` strings (`(ACSm))`, `InC`, `InG`, `D-W-m-Y`, `XL`, `AL-PRPPIT XLYPPIY`, `DULmT`, `mPL`, `XDRLX`, `99.84`) from the endogenous `-E`/`-SE` rule. Selective copying or visual mimicry of external printed labels/headers (e.g., medical/pharmacy/gas-station/form codes such as `AL-PRPPIT XLYPPIY`, `(ACSm))`, `D-W-m-Y`, `InC`, `XL`) is the most plausible source of these `X`/`Y`-bearing non-`-E` anomalies.

---

## 3. Spoken-Aloud AAVE Audit & Pareidolia Control on Target Blocks

### 3.1 P1 L9–L11 Rigid Triad
```
L09: ( F[L/I]RSE   PRSE   ONDE      71     nCBE )
L10: ( CDnSE       PRSE   ONS[D/B]E 74     nCBE )
L11: ( PRTSE       PRSE   ONREDE    7[5/6] nCBE )
```
- **Best-Case Spoken AAVE Reading** (`TH→D`: `ONDE` = *"on de [the]"*, `ONSDE` = *"on side"* or *"on south"*, `ONREDE` = *"on road/red/ready"*; `-nt→-n`: `CDnSE` = *"accident"* or *"codeine"*):
  - *"Floor(s) price/press on de 71 [nCBE] / Accident(or codeine) price/press on side 74 [nCBE] / Part(s) price/press on road/red 75 [nCBE]"*
- **Four Hard Contradictions Blocking Verification:**
  1. **Slot 1 incoherence:** `FLR` (*floor/flour/failure*), `CDN` (*accident/codeine/codon*), and `PRT` (*part/port/operate*) share no coherent semantic domain.
  2. **Orthographic inconsistency in `ON-*-DE`:** Visually `DE` is invariant across all three lines (`ON + {Ø, S, RE} + DE`), yet the AAVE reading forces `DE` to flip between function word *"the"* (`/ðə/`), coda *"-de"* of *"side"*, and *"road/red/ready"*.
  3. **Cross-page failure of `PRSE`:** Assigning `PRSE` = *"price"* or *"press"* breaks on L2 (`nPRSE InC`), L3 (`PRSE nMBSE DPRE HLD WLD`), and L4 (`mEKSE WLD RCBRnSE PRSE`).
  4. **Massive pareidolia space:** Even restricting to single-word `common_3k` AAVE hits yields **440** combinations (`mean 3.6/token`), ballooning past `10⁵` once 2-word spoken splits (`ON + DE` [14] × `ON + SDE` [6] × `ON + REDE` [7] = 588 for Slot 3 alone) are permitted.

### 3.2 NOTES Box 1 (L14–L18) & Shuffled-Stem Pareidolia Control
```
L14: ALPNTE GLSE-SE ERTE
L15: VLSE mTSE-CTSE-WSE-FRTSE
L16: P[N/U]RTRSE ON[D/P]RSE WLD nCBE
L17: n WLD XLRCmSP NEWLD STS mE XL
L18: DULmT 6 TUNSE nCBEXL
```
- **Best-Case Spoken AAVE Reading:** *"Alupent glass-es earth/hurt / value meats-cuts-west-fruits (or fourth/threat) / [PNRTRSE] under [WLD] [nCBE] / in [WLD] [XLRCmSP] new [WLD] sets/status me XL / do-limit 6 tons [nCBE]-XL."*
- **Hard Contradictions + Quantitative Pareidolia Control (1,000 Monte Carlo Trials):**
  - Four key Box 1 tokens (`PNRTRSE`, `DULmT`, `XLRCmSP`, `nCBE`) STILL yield **0** common AAVE matches.
  - Across the 13 non-code stems of Box 1 (`LPNT, GL, RT, VL, MT, CT, W, FRT, PNRTR, NDR, STS, DLMT, TN`), `common_3k` AAVE matching hits **`10/13` tokens** with **50 total candidate words** (combinatorial space **`1.66 × 10⁶` readings**).
  - **Random-Consonant Null Control** (drawing matched-length random consonant strings from English consonants excluding `H,J,Q,Z`, 1,000 trials): **`8.85 ± 1.15` matched tokens (`z = +1.00`)** and **`36.4 ± 11.5` candidate hits (`z = +1.19`)**!
  - **Verdict:** Any fluent spoken-AAVE narrative stitched through Box 1 is **statistically indistinguishable from pareidolia over random consonant strings** (`z = +1.00`).

---

## 4. Bottom-Line Round 2 Verdict for `@verifier`

1. **AAVE phonology & letter-name rebus do NOT break the 17 code tokens or resolve cross-occurrence constraints** on `nCBE` (18×), `WLD` (13×), `RCBRn(S)E` (6×), or `XL*` (10×). Local rebus is confirmed only on everyday connectives (`PTE 2PTE`, `1n2`).
2. **Visual look-alike letter swaps (4,499 maps), Tutnese, dummy-digraph insertion, and whole-text verbatim copying are decisively FALSIFIED.**
3. **One genuine new structural lead survives:** The **non-`-E`-terminated token layer (`n=31`) is significantly enriched in `X`/`Y` (`p = 6.64e-5`) and literal abbreviations**, supporting **selective visual copying / label-echoing of printed tags** (`ACSm`, `InC`, `InG`, `XL`, `D-W-m-Y`, `AL-PRPPIT XLYPPIY`, `99.84`) embedded inside an endogenous `-E`/`-SE`/`n-` personal writing system (compatible with both Round 1's `G4` and `G10-hybrid` models).
4. **Pareidolia warning quantified:** Under AAVE rules, Box 1 generates `1.66 × 10⁶` candidate readings (`10/13` tokens matched) vs. `8.85 ± 1.15` (`z = +1.00`) on purely random consonant strings—proving that spoken-aloud AAVE decodings of short-stem blocks cannot be accepted without cross-occurrence consistency across the full 31-line corpus.
