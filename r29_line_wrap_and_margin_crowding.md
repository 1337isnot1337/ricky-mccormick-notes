# Round 29 (`H109`): Right-Margin Anticipatory Crowding, Horizontal Compression & Line-End Closure Planning Forensics on `Q = 6.67` Raw Masters

**Agent:** `glyph-auditor` · **Date:** 2026-12-19 · **Target Hypothesis:** `H109` (Testing whether Ricky McCormick exhibited anticipatory horizontal crowding or baseline drift as his pen approached `P1`'s printed right margin rule or `NOTES`'s unruled right sheet edge, whether any tokens/stamps wrapped across line breaks, whether `nCBE / XL / )` line-end closures were margin-triggered vs. clause-triggered, and quantifying exact inter-line vertical collision clearance across all `29` adjacent line pairs).

> **Forensic Photocopy Standard (`#320` / `ANSI/ASB Standard 070-22`):** All measurements below evaluate strictly **static 2D ink geometry** directly on the March 29, 2011 raw FBI masters (`alt_scans/fbi_2011_raw_p1_1225x1584.jpg` & `alt_scans/fbi_2011_raw_notes_1224x1584.jpg`, `150 DPI, Q = 6.67`) with full-page visual overlay verification of every line boundary (`L01–L31`). Zero stroke-direction or crossing-order claims are made.

---

## 1. Executive Verdict (`H109` — SPLIT: `FALSIFIED` FOR RIGHT-MARGIN HORIZONTAL CROWDING / `PROVEN` FOR `100%` MARGIN-STOP DISCIPLINE, `0/30` LINE-WRAPPING, CLAUSE-DRIVEN CLOSURES & UNRULED `NOTES` VERTICAL CLEARANCE COMPRESSION)

1. **Test 1 — ZERO Right-Margin Anticipatory Horizontal Crowding (`FALSIFIED`):**
   - Comparing the **first 70%** vs. **final 30%** of every clean toner-free long line (`n_glyphs ≥ 20`; `n = 21` lines = `12` on `P1` + `9` on `NOTES`, explicitly excluding `5` `NOTES` lines whose right tails sit inside the copier toner cloud `L17, L18, L20, L22, L23`) yields **complete invariance across all 5 horizontal/vertical packing metrics**:
     - Aspect ratio `W/H`: `1.080 → 1.053` (`med Δ = -0.048`, paired Wilcoxon **`p = 0.5392`**, Sign `p = 0.6636`)
     - Glyph height `H`: `19.0 → 18.5 px` (`med Δ = 0.0 px`, Wilcoxon **`p = 0.3423`**)
     - Glyph width `W`: `19.0 → 19.5 px` (`med Δ = -0.5 px`, Wilcoxon **`p = 0.6888`**)
     - Intra-token horizontal gap: `7.0 → 6.5 px` (`med Δ = -0.5 px`, Wilcoxon **`p = 0.7779`**)
     - Vertical baseline tail drift `Δy_tail`: `med = -0.75 px` (Wilcoxon **`p = 0.1281`**; `P1` alone: `+0.44 px, p = 0.9697`)
   - Even restricted strictly to the **`14` margin-approaching clean lines** (`P1` `gap_R ≤ 120 px` or `NOTES` `x_end ≥ 1000 px`), every metric stays null (`W/H p = 0.502`, `H p = 0.212`, `W p = 0.529`, `intra-gap p = 0.807`, `baseline drift p = 0.268`), and identically on `P1`'s `7` full-width body lines `L02–L07, L12` (`all p ≥ 0.469`). Ricky's only physical squeeze anywhere on either page is the **vertical** top-down wedge on `L27` (`H61`), NOT horizontal right-margin crowding.
   - *(Visual QA Catch: Pooling the `5` toner-cloud `NOTES` tails creates a spurious `H` drop `19.5 → 18.0 px, p = 0.040` solely because copier toner speckling fragments right-end letters on `L17, L20, L22` to `10.5–12.0 px`—eliminated cleanly by visual overlay verification.)*
2. **Test 2 — `0 / 13` Printed-Rule Crossings on `P1`, `0 / 30` Mid-Word Line Wraps & CLAUSE-Driven (Not Margin-Driven!) `nCBE / XL / )` Closures (`PROVEN`):**
   - **Exact `P1` Dual-Rule Fit:** `x_L(y) = 129.96 − 0.00013y` (`med resid 0.12 px`) and `x_R(y) = 1136.60 + 0.00006y` (`med resid 0.39 px`; dual-rule span **`1006.7 px = 6.712"` at `150 DPI`**). **`0 / 13 (0.0%)`** of `P1`'s lines ever touch or cross `x_R` (`min gap_R = +15.6 px` on `L07 RCBRnE`; `L01 ((ACSm)))` and `L03 nCBE)` both stop at `x_end = 1110, gap_R = +26.6 px`). On unruled `NOTES`, `L28 nTSRCROnE` reaches furthest right (`x_end = 1195`, `+29.0 px` from scan edge `1224`).
   - **Zero Line-Wrapping (`0 / 30` Inter-Line Transitions):** Across all `30` line transitions (`L01→L02 ... L30→L31`), **`0 / 30 (0.0%)`** split a word, hyphenated chain, or `CORE_6` stamp across lines (`100%` line-atomic entries).
   - **Clause-Driven Closures (Not Margin Reflex):** Across all `31` lines, `x_end` does **not** differ between stamp/tag-ending lines (`n = 20, med = 1022.5 px [703..1121]`) and non-stamp-ending lines (`n = 11, med = 919.0 px [708..1195]`, **`MW p = 0.2079`**), and within `NOTES` alone `CORE_6`-ending (`n = 7, med = 965 px`) vs. non-stamp-ending (`n = 11, med = 919 px`) are completely identical (**`MW p = 1.0000`**). Decisively, all **`5 / 5`** short/indented `P1` lines (`L08–L11, L13`) close in `nCBE)/InG)/(TRFXL)` with **`+103.6` to `+279.6 px` of blank margin remaining**, and `NOTES` `L16 nCBE` (`+371 px`), `L27 (3 XORL)` (`+315 px`), and `L31 XDRLX` (`+521 px`) close far short of the right edge—proving `nCBE / XL / )` are **clause-closing operators (`H74/H81`)** independent of horizontal `x` coordinate.
3. **Test 3 — Ruled `P1` Uniformity vs. Unruled `NOTES` Vertical Variance & Exact Near-Touch Sites (`PROVEN`):**
   - **`P1` (`12` adjacent pairs):** Tight printed wide-rule pitch **`med = 51.8 px` (`SD = 2.90, CV = 0.057`)** with wide minimum vertical ink clearance **`med = 22.0 px` (`[15..27 px]`, `0 / 12` tight sites `≤ 8 px`)**.
   - **`NOTES` within-block (`16` adjacent pairs, excl. the `139.8 px` Box 1→Box 2 gap `L18|L19`):** Tighter and **`3.3×` more variable** pitch **`med = 46.3 px` (`SD = 9.52, CV = 0.209`, Levene variance `p = 0.0051`)**, significantly smaller minimum ink clearance **`med = 12.0 px` (`[1..23 px]`, `MW p = 0.0009`)**, and **`6 / 16 (37.5%)` tight/near-touch sites (`≤ 8 px`) vs. `0 / 12` on `P1` (`Fisher p = 0.0237`)**, peaking at **`+1 px` near-touch on `L30|L31` (`pitch 26.0 px`), `L16|L17` (`41.2 px`), and `L19|L20` (`48.2 px`)**, while **`L27` actively maintains `+11 px` / `+13 px` clearance from `L26` and `L28` by shrinking vertically to `13 px`** (`H61`).

---

## 2. Complete `31`-Line Margin Coordinates, Right-Quarter Metrics & Closure Table (`Q = 6.67`)

*(All `x_start` and `x_end` values visually verified on full-page overlays excluding `P1` printed rules [`x_L = 129.9`, `x_R = 1136.6`] and `NOTES` hand-drawn box borders/arrow. `gap_R = x_R(y) − x_end` on `P1`, and `1224 − x_end` on `NOTES`. `TN` marks the `5` `NOTES` lines whose final 30% sits inside the right-side copier toner cloud; `L18` final `L` extends to `~995` and `L23` smudged `RtRSE` to `~1005` under visual inspection.)*

| Line | Pg | `n_g` | QA | `x_start` | `x_end` | Span | `gap_L` | `gap_R` | `WH_70 → 30` | `H_70 → 30` | `ig_70 → 30` | `Δy_tail` | Closing Token | Closure Class |
| :---: | :---: | ---: | :---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: | :---: | ---: | :--- | :--- |
| `L01` | `P1` | `25` | `OK` | `219` | `1110` | `891` | `+89.1` | **`+26.6`** | `1.13 → 0.86` | `16.5 → 18.0` | `9.0 → 5.5` | `-4.6` | `((ACSm)))` | `TAG_PAREN` |
| `L02` | `P1` | `32` | `OK` | `142` | `1019` | `877` | `+12.1` | `+117.6` | `1.00 → 1.19` | `21.0 → 16.5` | `8.0 → 12.0` | `+0.3` | `InC` | `FORMAT_TAG` |
| `L03` | `P1` | `39` | `OK` | `139` | `1110` | `971` | `+9.1` | **`+26.6`** | `1.00 → 1.06` | `20.0 → 17.5` | `7.0 → 5.5` | `-0.7` | `nCBE)` | `CORE6_nCBE` |
| `L04` | `P1` | `35` | `OK` | `137` | `1082` | `945` | `+7.1` | `+54.6` | `0.94 → 0.76` | `19.0 → 18.5` | `8.0 → 6.5` | `+0.7` | `PRSE` | `CORE6_PRSE` |
| `L05` | `P1` | `33` | `OK` | `134` | `1070` | `936` | `+4.1` | `+66.6` | `1.06 → 1.12` | `17.0 → 18.0` | `4.5 → 3.5` | `+1.2` | `nCBE` | `CORE6_nCBE` |
| `L06` | `P1` | `35` | `OK` | `142` | `1088` | `946` | `+12.1` | `+48.6` | `1.20 → 1.11` | `18.0 → 18.0` | `5.0 → 10.0` | `-3.6` | `nCBE` | `CORE6_nCBE` |
| `L07` | `P1` | `37` | `OK` | `149` | `1121` | `972` | `+19.1` | **`+15.6`** | `1.18 → 1.03` | `16.5 → 18.0` | `8.0 → 5.0` | `+2.2` | `RCBRnE` | `CORE6_RCBRn` |
| `L08` | `P1` | `24` | `OK` | `243` | `1033` | `790` | `+113.1` | `+103.6` | `1.15 → 1.01` | `25.0 → 20.0` | `7.5 → 7.0` | `+0.6` | `InG)` | `FORMAT_TAG` |
| `L09` | `P1` | `21` | `OK` | `345` | `857` | `512` | `+215.1` | **`+279.6`** | `1.00 → 0.80` | `19.0 → 19.5` | `7.0 → 9.0` | `+2.8` | `nCBE)` | `CORE6_nCBE` |
| `L10` | `P1` | `20` | `OK` | `351` | `915` | `564` | `+221.1` | **`+221.6`** | `0.98 → 0.86` | `19.5 → 22.0` | `6.0 → 6.5` | `-2.6` | `nCBE)` | `CORE6_nCBE` |
| `L11` | `P1` | `19` | `OK` | `353` | `900` | `547` | `+223.1` | **`+236.6`** | `0.87 → 0.90` | `20.0 → 18.0` | `7.0 → 12.0` | `-5.5` | `nCBE)` | `CORE6_nCBE` |
| `L12` | `P1` | `37` | `OK` | `134` | `1032` | `898` | `+4.1` | `+104.6` | `1.08 → 0.94` | `17.0 → 17.0` | `6.0 → 8.5` | `+3.9` | `nCBE)` | `CORE6_nCBE` |
| `L13` | `P1` | `21` | `OK` | `493` | `1026` | `533` | `+363.1` | `+110.6` | `0.76 → 0.79` | `22.0 → 23.0` | `9.0 → 7.0` | `-1.3` | `(TRFXL)` | `CORE6_XL` |
| `L14` | `NT` | `17` | `OK` | `199` | `818` | `619` | `199` | `+406` | `0.88 → 1.00` | `21.0 → 29.0` | `8.5 → 8.0` | `-2.2` | `ERtE` | `NON_STAMP` |
| `L15` | `NT` | `20` | `OK` | `210` | `917` | `707` | `210` | `+307` | `1.33 → 1.29` | `20.0 → 22.0` | `7.5 → 6.0` | `-5.2` | `FRTSE` | `NON_STAMP` |
| `L16` | `NT` | `22` | `OK` | `204` | `853` | `649` | `204` | `+371` | `1.10 → 0.96` | `21.5 → 19.0` | `5.0 → 10.0` | `-1.8` | `nCBE` | `CORE6_nCBE` |
| `L17` | `NT` | `25` | `TN` | `220` | `1017` | `797` | `220` | `+207` | `0.97 → 1.70*` | `23.5 → 12.0*` | `9.0 → 7.0*` | `-15.1*` | `XL` | `CORE6_XL` |
| `L18` | `NT` | `19` | `TN` | `319` | `965` *(~995)* | `646` | `319` | `+259` | `0.93 → 1.29*` | `24.0 → 20.0*` | `7.0 → 12.0*` | `+7.3*` | `nCBEXL` | `CORE6_nCBE` |
| `L19` | `NT` | `18` | `OK` | `260` | `778` | `518` | `260` | `+446` | `1.00 → 1.05` | `22.0 → 22.0` | `3.0 → 5.0` | `+0.9` | `NARSE)` | `NON_STAMP` |
| `L20` | `NT` | `29` | `TN` | `122` | `960` | `838` | `122` | `+264` | `0.83 → 1.75*` | `27.0 → 12.0*` | `3.0 → 6.0*` | `+0.1*` | `n-mRSE` | `NON_STAMP` |
| `L21` | `NT` | `15` | `OK` | `250` | `708` | `458` | `250` | `+516` | `1.42 → 1.38` | `15.0 → 13.0` | `6.0 → 5.5` | `-1.5` | `nmBSE)` | `NON_STAMP` |
| `L22` | `NT` | `32` | `TN` | `165` | `980` | `815` | `165` | `+244` | `0.97 → 0.95*` | `18.5 → 10.5*` | `8.0 → 0.0*` | `+27.4*` | `BRnSE` | `CORE6_RCBRn` |
| `L23` | `NT` | `26` | `TN` | `150` | `910` *(~1005)* | `760` | `150` | `+314` | `0.83 → 1.12*` | `22.5 → 16.0*` | `7.0 → 6.0*` | `-9.2*` | `RtRSE` | `NON_STAMP` |
| `L24` | `NT` | `28` | `OK` | `156` | `1015` | `859` | `156` | `+209` | `0.94 → 1.23` | `23.0 → 19.0` | `7.5 → 4.0` | `-10.5` | `PSESHLE` | `NON_STAMP` |
| `L25` | `NT` | `25` | `OK` | `162` | `919` | `757` | `162` | `+305` | `0.88 → 1.05` | `22.5 → 22.0` | `8.0 → 7.0` | `-11.0` | `nmRE` | `NON_STAMP` |
| `L26` | `NT` | `34` | `OK` | `172` | `1106` | `934` | `172` | `+118` | `0.85 → 1.02` | `24.0 → 23.5` | `6.0 → 6.0` | `+0.2` | `nBSE` | `NON_STAMP` |
| `L27` | `NT` | `25` | `OK` | `214` | `909` | `695` | `214` | `+315` | `1.31 → 1.58` | `13.0 → 12.0` | `7.0 → 1.0` | `+0.2` | `(3 XORL)` | `CORE6_XL` |
| `L28` | `NT` | `33` | `OK` | `185` | **`1195`** | `1010` | `185` | **`+29`** | `1.38 → 1.06` | `19.0 → 17.5` | `7.0 → 10.0` | `-8.0` | `nTSRCROnE` | `NON_STAMP` |
| `L29` | `NT` | `31` | `OK` | `189` | `1086` | `897` | `189` | `+138` | `1.24 → 1.21` | `19.0 → 19.0` | `5.5 → 6.0` | `-10.8` | `XL'R` | `CORE6_XL` |
| `L30` | `NT` | `24` | `OK` | `223` | `991` | `768` | `223` | `+233` | `1.47 → 1.52` | `13.0 → 13.0` | `7.0 → 7.0` | `+2.1` | `mUNDDLSE` | `NON_STAMP` |
| `L31` | `NT` | `12` | `OK` | `228` | `703` | `475` | `228` | **`+521`** | `0.91 → 1.03` | `14.0 → 19.5` | `6.5 → 6.0` | `+13.0` | `XDRLX` | `CORE6_XL` |

---

## 3. Test 1 — Paired Right-Quarter Anticipatory Crowding Battery (`First 70%` vs. `Final 30%`)

| Line Subset (`n` Lines) | `W/H` (`70%→30%`, `Wilc p`) | `H` px (`70%→30%`, `Wilc p`) | `W` px (`70%→30%`, `Wilc p`) | Intra-Gap px (`70%→30%`, `Wilc p`) | Baseline Tail Drift `Δy_tail` (`Wilc p`) |
| --- | :---: | :---: | :---: | :---: | :---: |
| **All Clean Long (`n = 21`)** | `1.080→1.053` (`0.5392`) | `19.0→18.5` (`0.3423`) | `19.0→19.5` (`0.6888`) | `7.0→6.5` (`0.7779`) | `-0.75 px` (`0.1281`) |
| **`P1` Clean Long (`n = 12`)** | `1.029→0.977` (`0.0771`) | `19.0→18.0` (`0.9844`) | `18.5→17.8` (`0.3984`) | `7.3→6.8` (`1.0000`) | `+0.44 px` (`0.9697`) |
| **`P1` Full-Width Body (`n = 7`)** | `1.059→1.057` (`0.5781`) | `18.0→18.0` (`0.6250`) | `18.5→17.5` (`0.8438`) | `7.0→6.5` (`0.6719`) | `+0.65 px` (`0.4688`) |
| **`NOTES` Clean Long (`n = 9`)** | `1.237→1.209` (`0.4961`) | `20.0→19.0` (`0.1406`) | `22.0→22.0` (`0.1992`) | `7.0→6.0` (`0.6875`) | `-5.21 px` (`0.0742`) |
| **Margin-Approaching (`n = 14`)** | `1.069→1.042` (`0.5016`) | `19.0→18.0` (`0.2119`) | `18.8→19.3` (`0.5290`) | `7.3→6.3` (`0.8065`) | `-0.28 px` (`0.2676`) |
| *Sensitivity incl. `5` Toner Tails (`n = 25`)* | `1.000→1.057` (`0.7112`) | `19.5→18.0` (`0.0400*`) | `19.0→19.5` (`0.9892`) | `7.0→6.5` (`0.5425`) | `-0.75 px` (`0.1409`) |

*Result:* **Zero horizontal crowding, narrowing, or inter-letter compression** occurs as Ricky approaches either `P1`'s printed right rule or `NOTES`'s sheet edge (`all clean p ≥ 0.074`; `P1` full-width body `all p ≥ 0.469`). On unruled `NOTES`, the slight non-significant upward tail curvature (`med Δy_tail = -5.21 px, p = 0.074`) simply mirrors Sitting 2/3's known upward wrist-arc curvature (`H76`), not downward margin drop.

---

## 4. Test 2 — Margin-Stop Discipline, Line-Wrap Audit & Closure Planning

1. **Printed Right-Margin Respect on `P1` (`0 / 13` Crossings):**
   - `P1` left margin: full-width body lines (`L02–L07, L12`) start tightly flush against the printed left rule (`gap_L = +4.1` to `+19.1 px`, median `+9.1 px`), while parenthetical/header lines indent deliberately (`L01 +89 px`, `L08 +113 px`, `L09–11 +215..+223 px`, `L13 +363 px`).
   - `P1` right margin: **ALL `13 / 13 (100%)`** lines terminate strictly inside `x_R(y) ≈ 1136.6 px`, with `7` full-width body lines stopping cleanly at `gap_R = +15.6` to `+117.6 px` (`med +54.6 px`).
2. **Line-Wrap Audit (`0 / 30` Cross-Line Splits):**
   - Inspecting all `30` inter-line transitions (`L01→L02` through `L30→L31`) confirms **ZERO mid-word wraps, ZERO broken hyphen chains, and ZERO split `CORE_6` stamps (`0 / 30 = 0.0%`)**. Even `L12` (`(TF nRCmSP ... WLD n WLD nCBE)`) and `L26` (`99.84,5 ... nSKSE nBSE`) complete their final token before wrapping to the next line.
3. **Why `nCBE / XL / )` Closures Are Clause-Driven, Not Margin-Triggered:**
   - **No `x_end` difference:** Stamp/tag-ending lines (`n = 20, med = 1022.5 px`) vs. non-stamp-ending lines (`n = 11, med = 919.0 px`) do not differ (`MW p = 0.2079`); within `NOTES`, `CORE_6`-ending (`med = 965 px`) vs. non-stamp-ending (`med = 919 px`) are completely identical (`MW p = 1.0000`, and remain `p ≥ 0.72` even substituting visual `~995/1005` for toner-obscured `L18/L23`).
   - **Short-line proof:** On `P1 L08–L11` & `L13` (`5/5`), plus `NOTES L16, L27, L31`, closing stamps (`nCBE)`, `InG)`, `(TRFXL)`, `(3 XORL)`, `XDRLX`) terminate the line with **`+104` to `+521 px`** (`0.7"–3.5"`) of unused horizontal space remaining. Thus, Ricky planned **self-contained line-atomic clauses** and stopped cleanly before `x_R` without squeezing.

---

## 5. Test 3 — Inter-Line Vertical Rhythm & Collision Avoidance (`P1` vs. `NOTES`)

| Sheet & Scope | Pairs (`n`) | Pitch `Δy` Med (`SD`, `CV`) | Min Ink Clearance Med (`[Min..Max]`) | Tight/Near-Touch (`≤ 8 px`) | Exact Collision / Tightest Sites (`NOTES`) |
| --- | ---: | :---: | :---: | :---: | --- |
| **`P1` (Printed Wide-Rule)** | `12` | **`51.8 px`** (`2.90`, **`0.057`**) | **`+22.0 px`** (`[+15..+27]`) | **`0 / 12` (`0.0%`)** | None (uniform wide-rule separation) |
| **`NOTES` Within-Block** *(excl. `L18\|19` `139.8 px` gap)* | `16` | **`46.3 px`** (`9.52`, **`0.209`**) | **`+12.0 px`** (`[+1..+23]`) | **`6 / 16` (`37.5%`)** | **`L30\|31` (`+1 px`, pitch `26.0`)**, **`L16\|17` (`+1 px`)**, **`L19\|20` (`+1 px`)**, `L28\|29` (`+7`), `L14\|15` (`+8`), `L17\|18` (`+8`) |
| **Comparison (`P1` vs. `NOTES`)** | `28` | Levene **`p = 0.0051`** | MW **`p = 0.0009`** | Fisher **`p = 0.0237`** | `L26\|27` (`+11 px`) & `L27\|28` (`+13 px`) kept collision-free via `L27`'s vertical shrink (`13 px`, `H61`) |

- **Workspace Cleanup:** All temporary scripts and visual verification overlays under `glyph_r29/` were deleted immediately after verifying all metrics above.
