# Round 11 Forensic Imaging Audit: 6×–8× CLAHE Under Overwrites, `P1 L02` Blot, Toner Smudges & Blank Page Margins

**Auditor:** `glyph-auditor`
**Sources inspected directly (original high-res scans):**
- **P1:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg` (`1225×1584`)
- **NOTES:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg` (`1224×1584`)
**Methods:** 6×–8× multi-view inspection (RAW, CLAHE `clip=4–6`, dark-core density heatmap over grayscale `[0..140]`, Sobel edge-magnitude ridge maps, local `17×17` morphological-closing background subtraction, adaptive Gaussian thresholding, and extreme `[210..255 → 0..255]` margin/bleed histogram stretching).

---

## Executive Summary of Audited Findings

1. **Overwrites & Self-Corrections — Pure Motor Letterform Habit (`D + W = 55.6%`, `p = 1.84×10⁻⁸`), ZERO Evidence of "Plain-English Slip → Cipher Fix":**
   - Across all **18** verified non-parenthesis letter overwrites (19 including the L01 `-m-` hyphen-through; note `L11 75` is a clean single-pass fluid `5` with **zero** overwrite, `p5 = 74`), **more than half (`10/18 = 55.6%`) target just two rare letters (`D` and `W`)**, which together comprise only **`6.05%` (`46/760`)** of the corpus:
     - **Target `D`: `6/18` (`33.3%`)** vs. `3.95%` baseline (`30/760`) — **`8.4×` enrichment, exact binomial `p = 4.66×10⁻⁵`** (`6/19: p = 6.58×10⁻⁵`), occurring on **100% (`3/3`) of multi-letter `D`-initial tokens** (`L03 DPRE`, `L18 DULmT`, `L24 DKRSE`) plus `L06 WLD`, `L10 ONSDE`, and `L16 ONDRSE`!
     - **Target `W`: `4/18` (`22.2%`)** vs. `2.11%` baseline (`16/760`) — **`10.6×` enrichment, exact binomial `p = 4.74×10⁻⁴`** (`4/19: p = 5.91×10⁻⁴`), all 4 showing the identical **aborted left-stem motor restart** on `WLD` (`L04, L05, L12, L16`).
     - **Combined `D + W`: `10/18` (`55.6%`)**, exact binomial **`p = 1.84×10⁻⁸`** (`10/19: p = 3.67×10⁻⁸`)!
   - **Notable individual resolutions:** `P1 L02` blot is a saturated 4–5× spiral scribble (`min = 0, p5 = 2`) whose interior is unrecoverable, though its flush-left position directly under L01's `(` and oval outer contour most plausibly cancel a **false-start opening `(`** (or `O`); `P1 L01 -n-S-[m]-` is clearly lowercase **`m` with a horizontal hyphen/strike-through** (not `A`); `NOTES L16 ON[D/P]RSE` Sobel ridges show a tiny lower-left loop stub consistent with **`P → D`** (started echoing `PRSE`, closed into `ONDRSE`); `NOTES L23 [3/8]6` has an open upper-left `3`-head with a heavily re-traced closed bottom loop; and `NOTES L28 [B]NMSE` is saturated black (`min=0, p5=0`) inside a wide rectangular contour (`[B/P/E/D]` unrecoverable).
   - **Bottom line:** The writer's corrections reflect **ballpoint motor reinforcement (`D` spine/loop closure, `W` left-leg restart)** and occasional **template repair** (`L10 ONS[B/O→D]E` restoring the `ONDE/ONSDE/ONREDE` triad; `L16 ON[P→D]RSE`; `L01 (ACSm))` triple-traced closing `)))`), NOT accidental plain-English words being scrubbed into a cipher.

2. **Toner/Carbon Smudge Penetration (`NOTES` Right Side, `x = 620..1130, y = 220..735`) — ZERO Hidden Characters:**
   - Local morphological background subtraction (`17×17`) + CLAHE (`clip=6`) + adaptive Gaussian thresholding cleanly penetrates the entire dark Xerox/carbon smudge across `L17 STS mE XL`, `L18 nCBEXL`, `L20 n-mKSE`, `L22 WSREBRnSE`, `L23 175 RTRSE`, and `L28–L29` (`RCBRnSE` / `nCBE AU`).
   - Every previously audited glyph is confirmed intact (`nCBEXL` clear inside the darkest blot; `WSREBRnSE` all 9 letters clear; `n-mKSE` shows `K` stem + arms; `17[5/3] RTRSE` retains flat-top/left-drop `5`), and **ZERO hidden letters, digits, or punctuation exist anywhere between the line ends and the right-hand box borders** (`40–60 px` of pure stippled copier noise only).

3. **Full-Page Blank Margins, Headers & Reverse-Bleed Check — ZERO Hidden Writing or Reverse-Side Bleed-Through:**
   - **Bottom halves are pure digital white / copier backing:** `P1` (`y = 888..1584`): **`min = 255, med = 255.0, 0.00% < 240`** (100% pure white canvas below the half-sheet edge at `y = 887`); `NOTES` (`y = 1108..1584`): **`p01 = 255.0, med = 255.0, 0.00% < 240`** (`min = 251` JPEG edge ripple at `y = 1108`).
   - **Extreme `[210..255 → 0..255]` stretch across all 4 margins and body paper** exposes **ZERO** faint pencil annotations, **ZERO** cut-off edge characters (even `L28 nTSRCROnE` ends cleanly intact at `x = 1210`), and **ZERO** mirror-image reverse-side ink bleed-through on either page.
   - **Non-text header marks confirmed:** P1 top-center (`x = 640, y = 18`) is a small triangular staple/toner speck; P1 top-right circled **`(P1)`** (`ink med = 54.0`) is an evidence page mark; NOTES top-right (`x = 725..940, y = 0..45`) shows three irregular glue-strip/binding-tear or copier-edge dark blotches beside printed `N O T E S` (`height = 47 px`), containing no letterforms.

---

## 1. Complete First-Attempt → Corrected-Letter Error Matrix (All 20 Inspected Sites)

| # | Site | Observed Final | Dark-Core / Sobel Ridge Evidence (6×–8×) | Plausible First Attempt → Final | Recoverability | Mechanism Class |
| :-: | --- | --- | --- | --- | :---: | --- |
| 1 | **P1 L02** left margin | `[blot]` | 4–5× spiral oval scribble (`min=0, p5=2`) completely saturating interior; oval outer contour directly below L01's `(` | `(` or `O` → **cancelled** | Unrecoverable (saturated) | False-start margin cancellation |
| 2 | **P1 L01** `[M/A]RSE` | `[M/A]` | Distinct 3-leg rounded `m` superimposed with outer `A`-arch + horizontal crossbar (`p5=23`) | `m ↔ A` | Both strokes visible; order ambiguous | Letter-slip overwrite |
| 3 | **P1 L01** `-n-S-[m]-` | `m` (struck) | Clean 2-hump lowercase `m` with single continuous horizontal hyphen passing straight through midline (`p5=17`) | `m` → struck `-m-` (or merged hyphens) | Clear `m` (not `A`) | Strike-through / hyphen merge |
| 4 | **P1 L01** `(ACSm))` | `( ... )))` | Opening `(` has 2 stacked arcs crashing into `A`; closing shows 3 concentric arcs `)))` grazing `m`; inner `ACSm` light/clean | `(ACSm)` → heavily reinforced `((ACSm)))` | Clear post-hoc re-trace | Post-hoc framing reinforcement |
| 5 | **P1 L03** `[D]PRE` | **`D`** | Inner vertical stem + upper-right loop (`P/B`) enclosed by full-height heavy `D` bowl (`p5=17`) | `B/P/O → D` | Clear `D` target | **Word-initial `D` reinforcement (1/3)** |
| 6 | **P1 L04** `AL-[P]RPPIT` | **`P`** | Tall vertical stem + closed upper loop + lower-right stub (`p5=9`) | `R/B → P` | Clear `P` target | Letter-slip overwrite |
| 7 | **P1 L04** `[I?]WLD` | **`W`** | Clean isolated vertical downstroke immediately left of `W` (`p5=30`) | Aborted left leg → `W` | Clear motor restart | **`W` left-stem restart (1/4)** |
| 8 | **P1 L05** `nTOSNE[N/O]T` | `[N/O]` | Closed oval `O` crossed by heavy top-left to bottom-right diagonal (`p5=33`) | `O ↔ N` | Both shapes visible | Letter-slip overwrite |
| 9 | **P1 L05** `CIT[R]SE` | **`R`** | Clean serifed `I` + `T`; heavy doubled upper loop & diagonal leg on `R` (`p5=11`) | `P/K/R → R` | Clear `R` target | `R` re-trace / repair |
| 10 | **P1 L05** `[W]LD` | **`W`** | Doubled left vertical downstroke on `W` (identical to L04/L12/L16) | Aborted left leg → `W` | Clear motor restart | **`W` left-stem restart (2/4)** |
| 11 | **P1 L06** `W[LD]` | **`L`, `D`** | Heavily darkened vertical stem + foot on `L`; heavily re-traced vertical spine + curved bowl on `D` (`p5=10`) | `I/L → L`; `O/D → D` | Clear `LD` target | **`D` (and `L`) reinforcement** |
| 12 | **P1 L10** `ONS[D]E` | **`D`** | Vertical spine bisecting a rounded/pinched `B/O/S` body (`p5=11`) | `B/O/S → D` | Clear `D` target | **`D` triad-template repair** (`ONDE/ONSDE/ONREDE`) |
| 13 | **P1 L11** `7[5/6]` | **`5`** | Single clean fluid stroke (`p5=74`), horizontal top bar + left drop + rounded lower belly | **NONE (no overwrite)** | Clean single-pass `5` | *(False positive eliminated)* |
| 14 | **P1 L12** `n [W]LD` | **`W`** | Clean curved vertical downstroke directly left of `W` (`p5=69`), identical to L04 | Aborted left leg → `W` | Clear motor restart | **`W` left-stem restart (3/4)** |
| 15 | **N L16** `PN[R]TRSE` | **`R`** | Heavy crossbar/loop overwrite on `R` (`p5=6`) | `T/K/R → R` | Clear `R` target | `R` re-trace / repair |
| 16 | **N L16** `ON[D/P]RSE` | **`D`** | Full-height `D` bowl reaching baseline with tiny lower-left loop stub (`p5=5`) | `P → D` (echoed `PRSE`?) | Strong `D` over `P` | **`D` reinforcement / template fix** |
| 17 | **N L16** `[W]LD` | **`W`** | Doubled left vertical downstroke on `W` | Aborted left leg → `W` | Clear motor restart | **`W` left-stem restart (4/4)** |
| 18 | **N L18** `[D]ULmT` | **`D`** | Two parallel vertical left spines + heavy `D` bowl + top-left cross-tick (`p5=3`) | `B/P/D → D` | Clear `D` target | **Word-initial `D` reinforcement (2/3)** |
| 19 | **N L23** `[3/8]6` & `KENO[S]OLE` | **`3`**, **`S`** | `36`: open upper-left `3`-head + heavily re-traced closed lower loop (`p5=7`). `S`: clean upper `S` + doubled lower-left loop (`p5=12`) | `3 → 3/8`; `5/6/G → S` | Clear `S`; `[3/8]` genuine | Motor re-trace / digit-letter slip |
| 20 | **N L24/L26/L28** `[D]KRSE`, `n[B]SE`, `[B]NMSE` | **`D`**, **`B`**, `[B/P/E/D]` | `L24 D`: heavy re-traced spine + wide bowl (`p5=8`). `L26 B`: heavy `B` with extra left loop (`p5=1`). `L28 B`: wide saturated rectangular block (`min=0, p5=0`, interior unrecoverable) | `O/B → D`; `D/R/P → B`; `[?] → B` | `L24/L26` clear; `L28` saturated | **Word-initial `D` (3/3)** + `B` reinforcement |

### Quantitative Test of Target-Letter Clustering (Exact Binomial vs. Corpus Frequencies, `N = 760` Alpha)
- **Target `D`:** `6 / 18` (`33.3%`) vs. `30 / 760` (`3.95%`) → **`8.4×` enriched, `p = 4.66×10⁻⁵`** (`6/19: p = 6.58×10⁻⁵`). Multi-letter `D`-initial tokens (`DPRE`, `DULmT`, `DKRSE`): **`3/3 (100%)` overwritten!**
- **Target `W`:** `4 / 18` (`22.2%`) vs. `16 / 760` (`2.11%`) → **`10.6×` enriched, `p = 4.74×10⁻⁴`** (`4/19: p = 5.91×10⁻⁴`).
- **Combined `D + W`:** `10 / 18` (`55.6%`) vs. `46 / 760` (`6.05%`) → **`9.2×` enriched, `p = 1.84×10⁻⁸`** (`10/19: p = 3.67×10⁻⁸`).

---

## 2. Toner/Carbon Smudge Penetration Audit (`NOTES` Right Side)

| Smudged Zone (`NOTES`) | Line-End Text Verified (BG-Sub + CLAHE + Adaptive Thresh) | Distance to Right Box Border | Hidden Strokes / Punctuation Found? |
| --- | --- | :---: | :---: |
| `L17` (`x = 720..1110`) | `STS mE XL` (all 7 chars clear) | ~60 px | **NONE** (pure stippled noise) |
| `L18` (`x = 740..1110`) | `nCBEXL` (`X` and `L` clearly resolved in darkest blot) | ~100 px | **NONE** |
| `L20` (`x = 730..1080`) | `n-mKSE` (`K` vertical stem + upper/lower diagonal arms clear) | ~45 px | **NONE** |
| `L22` (`x = 650..1080`) | `WSREBRnSE` (all 9 letters traced cleanly) | ~40 px | **NONE** |
| `L23` (`x = 790..1100`) | `17[5/3] RTRSE` (flat-top/left-drop `5` primary; `RTRSE` clean) | ~60 px | **NONE** |
| `L28–29` (`x = 740..1020`) | `RCBRnSE nTSRCROnE` / `nCBE A[U/V] XL'R` | extends clean | **NONE** |

---

## 3. Full-Page Blank Margins, Headers & Reverse-Bleed Quantitative Audit

| Page Region | `min` | `p01` | `p05` | `median` | `% < 240` | `% < 200` | `% < 120` | Visual Verdict (Under `[210..255 → 0..255]` Stretch) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **P1 Top margin (`y=0..195`)** | 0 | 226.0 | 240.0 | 250.0 | 4.90% | 0.43% | 0.26% | Circled `(P1)` evidence mark + top-center staple speck only; **0 hidden text**. |
| **P1 Left margin (`x=0..126`)** | 202 | 241.0 | 243.0 | 251.0 | 0.36% | 0.00% | 0.00% | Uniform paper tone + faint top-left fold shadow; **0 hidden text**. |
| **P1 Right margin (`x=1138..1225`)** | 80 | 250.0 | 252.0 | 252.0 | 0.19% | 0.02% | 0.00% | Short sheet-edge shadow line beside `(ACSm))` + 1 ink speck; **0 clipped chars**. |
| **P1 Bottom blank (`y=888..1584`)** | **255** | **255.0** | **255.0** | **255.0** | **0.00%** | **0.00%** | **0.00%** | **100% pure digital white** below half-sheet cutoff; **0 pencil/bleed**. |
| **NOTES Top header (`y=0..125`)** | 0 | 3.0 | 222.0 | 248.0 | 16.26% | 3.18% | 2.24% | Printed `N O T E S` + 3 top-edge binding/glue blotches (`x=725..940`); **0 text**. |
| **NOTES Left margin (`x=0..50`)** | 52 | 243.0 | 246.0 | 251.0 | 0.25% | 0.02% | 0.01% | Faint vertical paper crease near `x=60`; **0 hidden text**. |
| **NOTES Right margin (`x=1165..1224`)** | 0 | 239.2 | 250.0 | 251.0 | 1.00% | 0.65% | 0.45% | Intact final `nE` of `L28 nTSRCROnE` (`x=1210`); **0 clipped chars**. |
| **NOTES Bottom blank (`y=1108..1584`)** | **251** | **255.0** | **255.0** | **255.0** | **0.00%** | **0.00%** | **0.00%** | **100% blank** scanner backing below memo-sheet cutoff; **0 pencil/bleed**. |

- **Reverse-side bleed-through verdict:** **Negative on both pages** — extreme `[210..255 → 0..255]` paper-tone amplification shows zero mirror-image ink ghosts anywhere on `P1` or `NOTES`.

---

## 4. Definitive Verification on Un-Clipped 2011 Quantico Continuous-Tone Printout (`#152` CNN & Fox 5 DC Assets)

Direct high-res inspection of `@stlouis-local`'s newly recovered 2011 FBI Quantico continuous-tone working-copy frames (`alt_scans_press/compare_smudge_base_vs_cnn.png`, `fox5_2011_notes_smudge_pan.png`, `compare_bottom_base_vs_cnn.png`, `cnn_2011_t1larg_notes_quantico.jpg`)—filmed *before* the March 29, 2011 web contrast-crush—resolves the heaviest right-side smudge glyphs with zero black-blob obstruction:

1. **`L23 175 RTRSE` — DEFINITIVELY CONFIRMED `175` (Falsifying 27-Year Standard `173`):** Both CNN and Fox 5 show an unobstructed, razor-sharp **`5`** (flat horizontal top bar, crisp left-side vertical drop, open rightward belly looping back left; zero upper-right `3` arch), followed by clean lowered-crossbar `RtRSE` (independently confirming `#145`'s post-`R` lowered-crossbar `t` rule).
2. **`L22 WSREBRnSE` — 100% RESOLVED (incl. `R2`):** All 9 letters (`W S R E B R n S E`) are cleanly legible; `R2` (the `R` in `BRnSE`, previously omitted as smudged in `#145`) is a clean open/angular capital `R` (straight vertical stem + upper-right hook + straight diagonal right leg), and the `+13 px` pause between `WSRE` and `BRnSE` is visibly clear.
3. **`L20 n-m[R/K]SE` — REVISED LEAN FROM `K` TO `R` (`n-m[R/K]SE`, Favoring `n-mRSE`):** Un-crushed continuous tone reveals a tall vertical left stem + single rounded lower arch with no clear upper-right `K`-arm—matching the writer's exact hasty `h`-shaped cursive `R` allograph seen in `L20 T[R/h]SE` (on the same line) and `L22 RCB[R/h]nSE`, contrasting with the clear `K` in `mKSE` directly to its left.
4. **Additional Continuous-Tone Confirmations:** `L24 [N/J/U]UnUTRE` retains its tiny low rounded hook with clean blank paper above it (confirming it is NOT a web-threshold dropout); `L25 nCU[T/J]CTRS`, `L26 99.84,5 ZUNE` (clear lower comma `,` + sharp unlooped `<` base), and `L28 [B]NMSE` (still ink-saturated overwrite) are 100% confirmed; and the straight horizontal gray shadow below `L31` confirms `#152` that the FBI web `y = 1108` white-out merely erased the shorter memo pad's copier-edge shadow (zero hidden lower text).
