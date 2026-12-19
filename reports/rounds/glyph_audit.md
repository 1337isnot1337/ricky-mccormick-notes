# Forensic Handwriting & Visual-Layout Audit — Ricky McCormick Notes (P1 & NOTES)

**Auditor:** `glyph-auditor`
**Sources inspected:**
- Originals:
  - P1: `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg` (1225×1584)
  - NOTES: `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg` (1224×1584)
- High-resolution crops & forensic contact sheets generated in `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_crops/`:
  - `p1_zoom_1.png`, `p1_zoom_2.png`, `notes_zoom_1.png`, `notes_zoom_2.png` (3× line strips)
  - `superzoom_p1.png`, `notes_fixed_zoom.png`, `ultra_6x_disputed.png` (4×–6× token zooms with local background-subtracted smudge enhancement)
  - `exemplars_matrix.png` (4× side-by-side comparison of all 13 `WLD` tokens plus `U/V`, `G/C/O`, `I/L/1`, digits `2/3/5/6/7/8/9`, `D/P/B/K/R`, `T/J/N`)
  - `forensic_final_10.png` (5×–7× ultra-zooms + thresholded smudge views), `fable_crosscheck.png` (5× cross-check vs. Fable #10 & Verifier #14)
  - `notes_box_junctions.png` (2× box-border & arrow junction traces)

---

## 1. High-Impact Corrections & Findings That Change Downstream Decoding

Comparing ambiguous strokes directly against the writer's own unambiguous letterforms (`exemplars_matrix.png` and `forensic_final_10.png`) yields **10 concrete corrections/revisions** to standard FBI/community and Lane A transcriptions:

1. **L8 ends in `ING)`, NOT `INC)`:** At 7× zoom (`forensic_final_10.png` #4), the final letter of L8 `(TENE TFRNE NCBRTSE NCBE ING)` has a clear rounded `C`-body plus a deliberate inward horizontal bar/hook forming **`G`**, completely separated by white space from the closing `)`. Compare directly with L2 `INC` (clean open `C`) and L6/L7/L14/L24/L29 `G`s. Downstream impact: `INC` appears only **once** (L2); L8 is **`NCBE ING`** (`IN[G/C]`, strongly `G`).
2. **L5 `CLTRSE` is `CITRSE`:** The 2nd glyph of L5 `C[I/L]TRSE` has clear **top AND bottom horizontal serifs** (`ultra_6x_disputed.png`, `exemplars_matrix.png` row 4), matching the serifed capital `I` in `PRPPIT` and `PPIY` immediately above it on L4 (whereas `L` in `CRSLE` on the same line L5 has no top bar). Primary reading: **`CITRSE`** (`C[I/L]TRSE`).
3. **L7 `NCVRE` and L25 `NCVTCTRS` use rounded `U`, NOT pointed `V` (and L29 `AV` leans `AU`):** The writer's true `V` (`L15 VLSE`, `L6 vRGLSnE`) is sharply pointed at the base; his `U` (`L12 LUSE`, `L18 DULMT`, `L18 TUNSE`, `L24 NUNUTRE`, `L26 2UNE`, `L27 PUTSE`) is a wide rounded cup. Both L7 **`nCURE`** (`nC[U/V]RE`) and L25 **`nCU[T/J]CTRS`** (`nC[U/V][T/J]CTRS`) have wide rounded `U` cups. L29 **`A[U/V]`** also has a rounded `U`-like base.
4. **L12 is `SOLE MRDE LUSE` (3 tokens), NOT `SOLEM RDELUSE`:** There is a clear word gap after `SOLE` and another clear word gap after `mRDE` (`ultra_6x_disputed.png`). All three tokens cleanly terminate in `-E` (`SOLE` / `MRDE` / `LUSE`), eliminating the spurious non-`-E` token `SOLEM`.
5. **L16 `ONPRSE` is visually `ONDRSE`:** Comparing L16 `ON[D/P]RSE` directly against `P` at the start of the same line (`PNRTRSE`, where `P` has a small upper loop and long bare stem below), the 3rd letter of `ON[D/P]RSE` has a full-height closed bowl reaching the baseline (`D`, possibly overwritten over `P`). Primary reading: **`ONDRSE`** (`ON[D/P]RSE`).
6. **L23 `173 RTRSE` leans `175 RTRSE` (and `36` is `[3/8]6`):** Under local background subtraction (`forensic_final_10.png` #6), the 3rd digit of `17[5/3]` shows a flat top bar with a left-side vertical drop into a curved lower belly—structurally matching the writer's `5` (`35`, `651`, `99.84.5`) better than `3`, though heavy toner speckle leaves `173` possible (`17[5/3]`). For `[3/8]6` (#5), the top is open on the upper-left like `3` (cf. `35` directly below it), while the lower loop is heavily closed/retraced like `8`.
7. **L26 `99.84.5 2UNE`:** The separator between `99` and `84` is a clean round period `.`, while the mark between `84` and `5` is a slightly lower short vertical tick/comma (`99.84[.,]5`). The first glyph of `[2/Z]UNE` has a diagonal downstroke and flat horizontal bottom base matching `2` in `29`, `1/2`, and `2PTE` (and plausibly `Z`, since no unambiguous `Z` occurs elsewhere in the corpus), and does **not** resemble `J`.
8. **L25 `NCU[T/J]CTRS` and L24 `[N/J/U]UNUTRE`:** On L25, char 4 has a flat top bar whose vertical stem hooks cleanly to the left at the bottom—looking like a serifed `J` or left-hooked `T` (`[T/J]`), contrasting with the straight/right-leaning `T` two letters later (`CTRS`). On L24, char 1 is a small low curved cup (`J`/`U` or partially dropped-out `n`) with clean white paper above it (`[N/J/U]UNUTRE`).
9. **L31 `D-W-M[/,-]Y`:** The first two separators are horizontal hyphens (`D-W-M`), whereas the mark between `m` and `Y` is a short diagonal stroke tilted ~45° (`/` or high comma `,`, parallel to `/` in `1/2` directly above it; could also be a hasty slanted hyphen).
10. **Systematic `n` (lowercase cursive) vs. `N` (uppercase block) Orthographic Split:** The writer does **not** alternate `n` and `N` randomly (Section 3A below). Lowercase `n` marks clitic/prefix/syllabic `n` (`nCBE` 18/18, standalone `n` 5/5, `RCBRn(S)E` 6/6, consonant-cluster `n-`), whereas uppercase `N` appears almost exclusively adjacent to a written vowel (`ON-` 5/5, `-UN-`/`-EN` 6/6, `NE`/`NEWLD`, `NOPFSE`, `TENE`, `TFRNE`, `KENOSOLE`, `KNARE`).

---

## 2. Detailed Ambiguous-Token Audit (All Requested + Additional Tokens)

| Line | Standard / Prior | Forensic Reading | Confidence / Notes |
| --- | --- | --- | --- |
| **L1** | `MRSE` | **`[M/A]RSE`** | Heavy overwrite: arched `A` (with crossbar) and center vertical stroke of `M` superimposed. |
| **L1** | `-N-S-M-KNARE` | **`-n-S-[M/A]-KNA[R/B]E`** | Horizontal stroke runs directly through an overwritten/struck `M`/`A` between `S-` and `K`. `R` in `KNARE` has a slightly looped lower tail (`[R/B]`, primary `R`). |
| **L1** | `(ACSM))` | **`(ACSm))`** | Far-right tag (~180 px gap). Opening `(` heavily overwritten; closing `))` doubled/heavily re-traced. |
| **L2** | `(blob) TFRNE` | **`[scribbled blot] TFRNE`** | Circular black scribble-out (~4–5 loops, possibly cancelling an initial `O` or `(`) at flush-left margin before `TFRNE`. |
| **L2** | `NPINSE` | **`nP[I/1/L]nSE`** | Tall slanted serifless stroke between `P` and `n` (same angle as `I` in `InC` at line end, though taller; tiny speck above is scanner noise, not a dot). |
| **L2** | `INC` | **`InC`** | Clean slanted `I`, lowercase `n`, unmistakable open `C` (unlike L8 `InG)`). Tiny curved mark above `n` is stray artifact. |
| **L3** | `NMBSE DPRE` | **`nm[B/R]SE [D/B/O]PRE`** | `B` in `nmBSE` closes at bottom left (matches clear `nmBSE` on L21; primary `B`). `D` in `DPRE` is heavily overwritten over `O`/`B`/`P`. |
| **L3** | `HLD WLD` | **`HLD WLD`** | Small curved entry loop on left of `W` is part of `W` (not a separate `n`; cf. separate `n WLD` on L17). |
| **L3** | `TFXLE` | **`TFXL[E/F]`** | Final `E` has a faint/short bottom curve (primary `E`). |
| **L4** | `AL-PRPPIT` | **`AL-[P/R/B]RPPIT`** | First `P` heavily overwritten (dark vertical stem + upper loop over `R`/`B`/`F`). `I` has clear top & bottom serifs (identical to `PPIY`). |
| **L4** | `MEKSE WLD` | **`mEKSE [W/IW]LD`** | `mEKSE` is clean (`E` is the writer's standard uncial `∈`). Extra vertical stroke touching left of `W` matches the writer's recurring double-start habit on `W` (cf. L5a, L12b, L16). |
| **L5** | `NTOSNENTXSE` | **`nTOSNE[N/O]TXSE`** | 11 characters total (not 12). Char 5 is uppercase `N`; char 7 is a heavily overwritten `O`/`N` blob (`O` with diagonal/vertical stroke inside). Hyphens before `CRSLE` and `CITRSE` are short mid-dashes/dots. |
| **L5** | `CLTRSE` | **`C[I/L]TRSE`** | **Primary `CITRSE`**: char 2 has full top and bottom horizontal serifs matching L4 `I`. Char 4 `R` is heavily overwritten/re-traced. |
| **L6** | `VRGLSNE` / `WLD` | **`vRGLSnE` / `AS n WLD`** | `v` is small and pointed (slightly smaller than L15 `V`). In `AS n WLD`, standalone lowercase `n` precedes `WLD` whose `L` and `D` are heavily overwritten/darkened. |
| **L7** | `NCVRERCBRNE` | **`nC[U/V]RE RCBRnE`** | **Primary `nCURE`**: char 3 is an unmistakable wide rounded `U` (not `V`). Written continuously with no space before `RCBRnE`. |
| **L8** | `INC)` | **`In[G/C])`** | **Primary `InG)`**: unmistakable `G` with inward horizontal hook, well separated from `)`. `B` in `nCBRTSE` and `R` in `TFRNE` slightly re-traced. |
| **L9** | `FLRSE` / `ONDE 71` | **`F[L/I]RSE PRSE ONDE 71`** | Char 2 of `FLRSE` has a tiny bottom-right foot (`L`, with stray speckle above; `[L/I]`). `ONDE` uses uppercase `N`. `71` is clean (`7` has tiny top-left serif). |
| **L10** | `CDNSE` / `ONSDE 74` | **`CDnSE PRSE ONS[D/B]E 74`** | Lowercase `n` in `CDnSE`; uppercase `N` in `ONSDE`. `D` in `ONSDE` is heavily overwritten (`D`/`B`). `74` is clean. |
| **L11** | `PRTSE` / `ONREDE 75` | **`PRTSE PRSE ONREDE 7[5/6]`** | `T` in `PRTSE` is cross-like (`+`); `P` in `PRSE` re-traced; uppercase `N` in `ONREDE`; `5` in `75` has a clear horizontal top bar matching L24/L26 `5` (bottom slightly closed, minor `[5/6]`). |
| **L12** | `SOLEM RDELUSE` | **`SOLE mRDE LUSE`** | Clear horizontal word spaces after `SOLE` and after `mRDE` (3 `-E`-terminated tokens). Second `WLD` (`WLD n WLD`) has an overwritten left stem on `W`. |
| **L13** | `(194 WLD'S NCBE) (TRFXL)` | **`(194 WLD'S nCBE) (TRFXL)`** | Slightly angular outer parens (`<` / `>`); crystal-clear apostrophe in `WLD'S`. |
| **L14** | `ALPNTE` | **`ALPNTE`** | Clean (`L` slightly re-traced at bottom corner; uppercase `N`; `T` in `ERTE` is `+`-shaped). Clear hyphen in `GLSE - SE`. |
| **L16** | `PNRTRSE ONPRSE` | **`P[N/U]RTRSE ON[D/P]RSE`** | Char 2 of `PNRTRSE` is uppercase `N` (slightly curved bottom, `[N/U]`); 1st `R` heavily overwritten. Char 3 of `ON[D/P]RSE` has full-height closed bowl to baseline (**primary `ONDRSE`**). |
| **L17** | `STS ME XL` | **`STS mE XL`** | Confirmed cleanly through toner smudge via local background subtraction (`notes_zoom_1.png`). |
| **L18** | `DULMT 6 TUNSE NCBEXL` | **`DULmT 6 TUNSE nCBEXL`** | `D` heavily re-traced. `XL` sits under the darkest toner blot on NOTES, but both `X` and `L` are clearly visible in enhanced crop (`notes_zoom_1.png`). |
| **L19** | `(MUNSAISTEN MUNARSE)` | **`(mUNSA[I/1]STEN mU NARSE)`** | Opening `(` re-traced; `I` in `mUNSAISTEN` is a thick vertical stroke/blot; slight gap between `mU` and `NARSE`; all three `N`s are uppercase `N`. |
| **L20** | `LRSTE-TRSE-TRSE-MKSE N-MKSE` | **`[L/I]RSTE-TRSE-T[R/h]SE-mKSE n-m[K/R]SE`** | 1st char of `LRSTE` has minimal foot (`[L/I]`). 2nd `TRSE` has tall hasty `R` looking like `h`. Under heavy smudge, enhanced crop of `n-m[K/R]SE` shows vertical stem + lower-right leg + faint upper-right arm (**primary `n-mKSE`**, paralleling `mKSE`). |
| **L21** | `(SAEONSE SE NMBSE)` | **`(SAE[O/6]nSE SE nmBSE)`** | Char 4 is a tiny closed loop with upper flick (`[O/6]`), followed by lowercase `n`. `nmBSE` is clean. |
| **L22** | `NMN ... WSREBRNSE` | **`Nmn RCBRnSE PTE 2PTE WSREBRnSE`** | `Nmn` = uppercase `N`, `m`, lowercase `n`. `R` in `RCBRnSE` is tall/hasty like L20. Enhanced crop (`forensic_final_10.png` #7) confirms all 9 letters of **`WSREBRnSE`** through the smudge. |
| **L23** | `36 ... 29 KENOSOLE 173 RTRSE` | **`[3/8]6 mLSE 74 SPRKSE 29 KENOSOLE 17[5/3] RTRSE`** | `[3/8]6`: open upper-left curve (like `35` below it), heavy closed lower loop (`36` primary, `86` real alternative). `KENOSOLE`: `K` re-traced; `S` has a heavy re-traced/looped lower curl (overwritten `S` over `5`/`G`, intended `S`). `17[5/3]`: enhanced crop favors **`175`** (flat top bar + left drop); `RTRSE` confirmed clean. |
| **L24** | `NUNUTRE DKRSE` | **`[N/J/U]UnUTRE [D/B/O]KRSE`** | Char 1 of `NUNUTRE` is a small low rounded cup (`J`/`U` or faint dropped-out `n`); chars 2–7 are `U n U T R E`. `D` in `DKRSE` is heavily overwritten (`D`/`B`/`O`). `PSESHLE` is clean. |
| **L25** | `NCVTCTRS` | **`nC[U/V][T/J]CTRS`** | **Primary `nCU[T/J]CTRS`**: unmistakable rounded `U`; char 4 has a wide top bar + stem curving left at base (`T` or serifed `J`). No terminal `-E`. |
| **L26** | `99.84.5 2UNE ... NSKSE NBSE` | **`99.84[.,]5 [2/Z]UNE PLSE nCRSE AORTSE nSKSE n[B/D/R]SE`** | Clear `.` after `99`; lower short vertical tick/comma after `84`. `[2/Z]UNE`: primary `2` (matches `29`/`1/2`/`2PTE`), plausible `Z`, **not** `J`. `nSKSE`: unmistakable open `K`. `nBSE`: `B` heavily overwritten over `D`/`R`/`P`; stray dots above `S`. |
| **L27** | `NSREONSE ... (3 XORL)` | **`nSREONSE PUTSE WLD nCBE (3 XORL)`** | Lowercase `n` initial, uppercase `N` in `ONSE`. Sits **inside Box 3** along its bottom border line. |
| **L28** | `BNMSE NRSE 1N2 ... NTSRCRONE` | **`[B/P/D/E]NMSE NRSE 1n2 nTRLE RCBRnSE nTSRCROnE`** | First char of `BNMSE` is a heavy dark overwrite (`B` over `P`/`D`/`E`). `NRSE` has uppercase `N`. `1n2` is clean (`1`, lowercase `n`, `2`). `nTSRCROnE` ends with a small elevated `O`, tiny lowercase `n`, `E`. |
| **L29** | `AV XL'R` | **`A[U/V] XL'R`** | 2nd letter of `AV` has a rounded U-like base (`A[U/V]`). Clear high apostrophe `'` between `L` and `R` (matching `WLD'S`). |
| **L30** | `HM CRE N MRE NCBE 1/2 MUNDDLSE` | **`Hm CRE n mRE nCBE   1/2 mUNDDLSE`** | ~75 px horizontal gap between `nCBE` and `1/2 mUNDDLSE`. Clean fraction slash `/`. Uppercase `N` and double `DD` in `mUNDDLSE`. |
| **L31** | `D-W-M-Y MPL XDRLX` | **`D-W-m[/,-]Y mPL XDRLX`** | Horizontal hyphens `-` after `D` and `W`; short ~45° diagonal slash/comma mark between `m` and `Y` (`D-W-M[/,-]Y`). Clean `mPL XDRLX`. |

---

## 3. Visual Structure & Handwriting Systematics

### A. Lowercase Cursive `n` vs. Uppercase Block `N` (Systematic Split)
Across both pages, Ricky McCormick's choice between lowercase cursive `n` and uppercase block `N` follows a strong structural rule (not random style drift):
- **Lowercase `n` (55+ occurrences):**
  - **100% of standalone `n` (5/5):** L1 `-n-`, L6 `AS n WLD`, L12 `WLD n WLD`, L28 `1n2`, L30 `CRE n mRE`.
  - **100% of `nCBE` (18/18)** and **`nCBEXL` (1/1)** and **`nCBRTSE` (1/1)**.
  - **100% of `RCBRnSE` / `RCBRnE` / `WSREBRnSE` (6/6)**.
  - **~92% of word-initial `n-` before a consonant:** `nPInSE`, `nPBSE`, `nPRSE`, `nMBSE` (2×), `nTOSNE...`, `nLSRE`, `nTE`, `nCURE`, `nRCmSP`, `n WLD`, `n-mKSE`, `nCRSE`, `nSKSE`, `nBSE`, `nSREONSE`, `nTRLE`, `nTSRCROnE`, `nGSPSE`, `nCU[T/J]CTRS`, `nMRE`. (Only 3 word-initial exceptions before consonants/mixed: `NmN` L22, `NRSE` L28, and faded `[N/J/U]UNUTRE` L24.)
  - **Syllabic / post-consonantal `n`:** `mKnE` (L1), `CDnSE`, `GDDmnSE`, `vRGLSnE`, `LSPnSE`, `nPInSE`, `InC`, `InG`, `SAE[O/6]nSE`, `nTSRCROnE`, `Nmn` (2nd `n`).
- **Uppercase `N` (23 occurrences):**
  - **100% of `ON-` stems (5/5):** `ONDE`, `ONSDE`, `ONREDE`, `ONDRSE`, `nSREONSE`. (Contrast `SAE[O/6]nSE` which uses lowercase `n`, supporting either `6nSE` or a different morpheme boundary `SAEO`+`nSE`!)
  - **100% of `-UN-` / `-EN` vocalized units (6/6):** `TUNSE`, `mUNSAISTEN` (both `N`s), `mUNARSE`, `[2/Z]UNE`, `mUNDDLSE`.
  - **Other vowel-adjacent `N`s (9/9):** `mND`, `KNARE` (L1), `TFRNE` (L2, L8), `TENE` (L8), `nTOSNE...` (L5 internal `NE`), `NOPFSE` (L7), `NEWLD` (L17 — confirming `NE`+`WLD`, not `n`+`EWLD`), `KENOSOLE` (L23).
  - Only 4 non-vowel-adjacent uppercase `N`s: `ALPNTE` (L14), `PNRTRSE` (L16), `NmN` (L22 initial), `BNMSE` (L28), `NRSE` (L28).

### B. Other Characteristic Letterforms & Punctuation Inventory
- **Letterforms:** Rounded uncial `E` (`∈`-like) throughout; rounded lowercase-style `m` throughout (`ACSm`, `mKSE`, `mLSE`, `mUN-`, `mPL`); `+`-shaped `T` in several clusters (`PRTSE`, `ERTE`, `PTE`, `RTRSE`); occasional hasty tall `h`-like `R` (`L20 TRSE`, `L22 RCBRnSE`); serifed capital `I` (`PRPPIT`, `PPIY`, `CITRSE`) vs. serifless slanted `I` (`nPInSE`, `InC`, `InG`, `mUNSAISTEN`).
- **Overwrites / self-corrections (17 clear instances):** L1 `[M/A]RSE`, L1 `-M-` strike-through, L1 `(ACSm))`, L2 initial circular scribble-out, L3 `DPRE`, L4 `AL-PRPPIT` (first `P`), L4/L5/L12/L16 double-downstroke `W` in `WLD`, L5 `nTOSNE[N/O]TXSE`, L5 `CITRSE` (`R`), L6 `WLD` (`L`/`D`), L10 `ONSDE` (`D`), L16 `PNRTRSE` (first `R`), L18 `DULmT` (`D`), L23 `KENOSOLE` (`S`), L24 `DKRSE` (`D`), L26 `nBSE` (`B`), L28 `BNMSE` (`B`). This shows active, attentive self-correction while writing—inconsistent with mindless doodling.
- **Punctuation inventory:**
  - **Parentheses `(...)` (12 pairs):** P1 L1 (2 pairs, right one doubled `))`), L3 (inner), L7 (left clause), L8 (full line), L9–11 (all 3 triad lines), L12 (full line), L13 (2 angular pairs `<...>`), NOTES L19 (full line), L21 (full line), L27 (`(3 XORL)`).
  - **Hyphens `-` (12 clear + 1 slanted):** L1 (`-n-S-M-`, 3 hyphens), L4 (`AL-PRPPIT`), L5 (2 short mid-dashes `-CRSLE-`), L14 (`GLSE - SE`), L15 (`mTSE-CTSE-WSE-FRTSE`, 3 hyphens), L20 (`KLSE-LRSTE-TRSE-TRSE-mKSE` + `n-mKSE`, 5 hyphens), L31 (`D-W-m[/,-]Y`, 2 horizontal + 1 slanted slash/comma).
  - **Apostrophes `'` (2 exact instances):** L13 `WLD'S`, L29 `XL'R`.
  - **Slashes `/` (1 certain + 1 possible):** L30 `1/2`, L31 `D-W-m/Y` (slanted separator).
  - **Periods / decimal / comma (2 on L26):** `99.84[.,]5` (clear `.` then lower tick/comma).

### C. Indentation Hierarchy on P1 (measured from notebook vertical margin line at `x = 130 px`)
- **Header line (L1):** Indented **89 px** (`x = 219..795`), with far-right marginal tag `(ACSm))` at `x = 978..1105`.
- **Flush-left body block (L2–L7):** Indented **4–19 px** (`x = 134..149`) — 6 continuous full-width lines.
- **Step-1 indent (L8):** Indented **116 px** (`x = 246`) — `(TENE TFRNE nCBRTSE nCBE InG)`.
- **Step-2 indent — rigid triad (L9–L11):** All three lines vertically aligned within **6 px** (**217 px**, **221 px**, **223 px**), visually forming a sub-list nested under L8!
- **Return to flush-left (L12):** Indented **4 px** (`x = 134`) — full-width parenthesized line.
- **Deep right-shifted closing line (L13):** Indented **364 px** (`x = 494`) — `(194 WLD'S nCBE) (TRFXL)`.

### D. Exact Topology of the 5 Hand-Drawn Boxes + Upward Arrow on NOTES (`notes_box_junctions.png`)
1. **Box 1 (L14–L18):** Independent closed loop around L14–L18 (`ALPNTE...` through `DULmT 6 TUNSE nCBEXL`), separated by a clear horizontal gap from Box 2 below.
2. **Upward Insertion Arrow (`↑`):** Originates directly on top of Box 2's upper border at the closing `)` of L19 `(mUNSAISTEN mUNARSE)`, rises straight across the gap, and terminates with a deliberate **upward-pointing arrowhead** touching Box 1's bottom border—linking Box 2 (or L19) upward into Box 1.
3. **Box 2 (L19–L21):** Closed loop enclosing L19–L21, bulging left and right to fit L20, with its bottom border passing tightly beneath L21 `(SAE[O/6]nSE SE nmBSE)`.
4. **Box 3 (L22–L27):** Hangs from the underside of Box 2 and encloses all six lines L22 through **L27** (`nSREONSE PUTSE WLD nCBE (3 XORL)`). Crucially, the bottom border of Box 3 runs straight beneath L27 (grazing the baseline of L27 and cleanly separating L27 above from L28 below).
5. **Box 4 (L28–L30):** Hangs from the lower-left of Box 3, wrapping right around L28 (`nTSRCROnE`), L29 (`XL'R`), and L30 (`Hm CRE n mRE nCBE` on the left + `1/2 mUNDDLSE` on the right). Its bottom border crosses slightly across the bottom of `Hm`, runs under `CRE n mRE nCBE`, and continues straight underneath `1/2 mUNDDLSE` on the right.
6. **Box 5 (L31 only):** Small compact enclosure hanging beneath the left half of Box 4's bottom border (directly under `Hm CRE n mRE nCBE` and left of `1/2 mUNDDLSE`), enclosing only L31 (`D-W-m[/,-]Y mPL XDRLX`).

---

## 4. Consensus Forensic Transcription (All 31 Lines)

Conventions: lowercase `n` vs. uppercase `N` preserved exactly as written; bracketed `[primary/alt]` marks genuine visual ambiguities; `{...}` marks physical layout/marks.

### Page 1 (`P1`)
- **L01** `{indent 89px}`: `(mND mKnE [M/A]RSE-n-S-[M/A]-KNA[R/B]E)` `{gap ~180px}` `(ACSm))`
- **L02** `{flush}`: `{scribbled-out blot}` `TFRNE nP[I/1/L]nSE nPBSE RCBRnSE nPRSE InC`
- **L03** `{flush}`: `PRSE nm[B/R]SE [D/B/O]PRE HLD WLD nCBE (TFXL[E/F] TCXL nCBE)`
- **L04** `{flush}`: `AL-[P/R/B]RPPIT XLYPPIY nCBE mEKSE [W/IW]LD RCBRnSE PRSE`
- **L05** `{flush}`: `WLD RCBRnSE nTOSNE[N/O]TXSE-CRSLE-C[I/L]TRSE WLD nCBE`
- **L06** `{flush}`: `AL WLD nCBE TSmE LRSE RLSE vRGLSnE AS n WLD nCBE`
- **L07** `{flush}`: `(NOPFSE nLSRE nCBE) nTE GDDmnSE nC[U/V]RE RCBRnE`
- **L08** `{indent 116px}`: `(TENE TFRNE nCBRTSE nCBE In[G/C])`
- **L09** `{indent 217px}`: `(F[L/I]RSE PRSE ONDE 71 nCBE)`
- **L10** `{indent 221px}`: `(CDnSE PRSE ONS[D/B]E 74 nCBE)`
- **L11** `{indent 223px}`: `(PRTSE PRSE ONREDE 7[5/6] nCBE)`
- **L12** `{flush}`: `(TF nRCmSP SOLE mRDE LUSE TOTE WLD n WLD nCBE)`
- **L13** `{indent 364px}`: `(194 WLD'S nCBE) (TRFXL)`

### Page 2 (`NOTES`)
- `{BOX 1: L14–L18}`
  - **L14**: `ALPNTE GLSE-SE ERTE`
  - **L15**: `VLSE mTSE-CTSE-WSE-FRTSE`
  - **L16**: `P[N/U]RTRSE ON[D/P]RSE WLD nCBE`
  - **L17**: `n WLD XLRCmSP NEWLD STS mE XL`
  - **L18**: `DULmT 6 TUNSE nCBEXL`
- `{UPWARD ARROW ↑ from top of Box 2 at L19 ")" to bottom border of Box 1}`
- `{BOX 2: L19–L21}`
  - **L19**: `(mUNSA[I/1]STEN mU NARSE)`
  - **L20**: `KLSE-[L/I]RSTE-TRSE-T[R/h]SE-mKSE n-m[K/R]SE`
  - **L21**: `(SAE[O/6]nSE SE nmBSE)`
- `{BOX 3: L22–L27}`
  - **L22**: `Nmn RCBRnSE PTE 2PTE WSREBRnSE`
  - **L23**: `[3/8]6 mLSE 74 SPRKSE 29 KENOSOLE 17[5/3] RTRSE`
  - **L24**: `35 GLE CLGSE [N/J/U]UnUTRE [D/B/O]KRSE PSESHLE`
  - **L25**: `651 mTCSE HTLSE nC[U/V][T/J]CTRS nMRE`
  - **L26**: `99.84[.,]5 [2/Z]UNE PLSE nCRSE AORTSE nSKSE n[B/D/R]SE`
  - **L27**: `nSREONSE PUTSE WLD nCBE (3 XORL)`
- `{BOX 4: L28–L30}`
  - **L28**: `[B/P/D/E]NMSE NRSE 1n2 nTRLE RCBRnSE nTSRCROnE`
  - **L29**: `LSPnSE nGSPSE mKSE RBSE nCBE A[U/V] XL'R`
  - **L30**: `Hm CRE n mRE nCBE` `{gap ~75px}` `1/2 mUNDDLSE`
- `{BOX 5: L31, tucked under left half of Box 4}`
  - **L31**: `D-W-m[/,-]Y mPL XDRLX`

---

## 5. Cross-Check Against Independent Readings (Fable #10 & Verifier #14)

Verified at 5× magnification in `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_crops/fable_crosscheck.png`:

1. **L1 `mKnE` (Verifier #14):** Confirmed — uniform ~8 px intra-word spacing between `m`, `K`, `n`, `E` (no word break), and the `n` is **lowercase cursive `n`** (further strengthening the post-consonantal `n` vs. vowel-adjacent `N` split).
2. **L4 `mEKSE` vs. Fable's `MGKSE`:** Confirmed **`mEKSE`** — char 2 is the writer's standard uncial `∈`-shaped `E` with a horizontal middle bar extending right (identical to the final `E` of `mEKSE`), with no inward `G` hook.
3. **L25 `mTCSE` vs. Fable's `MT[C/L]SE`:** Confirmed **`mTCSE`** — char 3 has a distinct upper-right curved arch and smooth rounded base (`C`), contrasting directly with straight-backed `L` in `HTLSE` on the same line.
4. **L26 `AORTSE` vs. Fable's `AOKTSE`:** Confirmed **`AORTSE`** (`AO[R/K]TSE`, strongly `R`) — char 3 is a narrow/hasty `R` (matching L20 `TRSE` and L22 `RCBRnSE`), distinct from the wide open-angle `K` in `nSKSE` on the same line.
5. **L31 `D-W-m[/,-]Y` vs. Fable's `D-W-M-[Y/4]`:** Confirmed **`Y`** — features a long diagonal descender sweeping below the baseline from a rounded cup (cursive `y`), unlike the writer's flat-bottomed, baseline-stopped `4` in `74` (L10, L23) and `194` (L13).
