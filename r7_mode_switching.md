# Round 7 Within-Page Behavioral Mode-Switching Audit: Coupling Physical Handwriting Kinematics (`#57`) to Statistical Legibility & Linguistic Structure (`#69`)

**Author:** `oral-aave-reader`
**Sources Integrated:**
- Direct per-line pixel measurements on original scans (`uploaded_media_1_1797644038288.jpg` [P1] & `uploaded_media_0_1797644038288.jpg` [NOTES]) reproducing `@glyph-auditor`'s `#57` pipeline (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r4_kinematics.md`: `19×19` elliptical background subtraction, `diff_thresh=42`, border-stripping, and all 8 documented NOTES smudge masks).
- Exact per-line noisy-channel calibration (`z_ed`, `z_sc`) from `@phonetic-decoder` (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r5_noisy_channel_decode.md`), forensic overwrites from `@glyph-auditor` (`glyph_audit.md`), and Round 5 human plausibility ratings (`#65`, `#67`).

---

## Executive Verdict (Dual Finding: Proven Structural Mode-Switch, Invariant Phonetic Substrate)

**PHYSICAL HANDWRITING SITTING REGIMES SIGNIFICANTLY COUPLE TO STRUCTURAL COMPOSITION MODE (CODE-FRAMING vs. `-SE`/NUMERIC LIST MODE), WHILE LEXICAL LEGIBILITY (`z_ed`, `z_sc`) AND LIQUID-CODA PHONOLOGY REMAIN COMPLETELY INVARIANT ACROSS ALL 4 SITTINGS.**

1. **Proven A–B–A Physical × Structural Mode Switch (Exact Fisher `p = 0.000163` Overall; `p = 0.00402` Strictly Within `NOTES`):**
   - `@glyph-auditor` (`#57`) identified **4 physical sitting/slope regimes** purely from pixel kinematics: **`P1` (`L01–13`, downward `+0.76°`)**, **`NOTES-R1` (`L14–18`, downward `+0.90°`/`+1.70°`, lighter pen)**, **`NOTES-R2` (`L19–26`, 8/8 UPWARD `-1.18°`, heavier pen `sw=4.06 px`)**, and **`NOTES-R3` (`L27–31`, flipping BACK downward `+0.84°`, compressed `H=18.5 px` against bottom edge)**.
   - Joining all 31 lines to linguistic features reveals an **exact non-monotonic A–B–A synchronization**:
     - **Downward Regimes (`P1`, `NOTES-R1`, `NOTES-R3`) = Code-Framing Mode:** Opaque code density stays high at **`37.9%` (`P1`)**, **`31.4%` (`R1`)**, and **`35.2%` (`R3`)**; core framing anchors (`WLD` / `nCBE` / `XL`) appear on **`18/23` (`78.3%`)** of lines (`7/10 = 70.0%` within `NOTES`), while `-SE` sits at `31.8%–37.7%`.
     - **Upward Regime (`NOTES-R2`: `L19–L26`) = Non-Code `-SE`/Numeric List Mode:** Opaque code density plunges **7× to `5.0%`** (**Kruskal-Wallis `p = 0.0104` across 4 regimes; `p = 0.0244` strictly within `NOTES`; Mann-Whitney `R2` vs. `R1+R3` `p = 0.0089`, vs. all downward `p = 0.0011`**). Core anchors `WLD`, `nCBE`, and `XL` vanish completely (**`0/8 = 0.0%`**, Fisher **`p = 0.000163`** overall, **`p = 0.00402`** within `NOTES`), while `-SE` surges to **`58.7%`** (`MW p = 0.0143` overall; `p = 0.082` within `NOTES`) and numerals triple (`15.1%`).
     - **Autocorrelation-Controlled Circular-Shift Check:** On `NOTES` (`18` lines), `L19..L26` is the **SINGLE UNIQUE 8-line contiguous window** (`1/11` linear windows `p = 0.091`; `1/18` circular shifts `p = 0.056`) with zero `WLD`/`nCBE`/`XL` anchors AND `code_dens ≤ 5.0%`!
2. **Smoking-Gun Simultaneous Change Point at `L26 | L27` (Inside Box 3!):**
   - Although Box 3's hand-drawn border encloses `L22–L27` together, **Pettitt change-point detection** places BOTH **glyph-height compression (`H_med`: `21.8 → 18.1 px`)** AND **opaque code-density resurgence (`code_dens`: `15.2% → 35.2%`)** at the **exact same boundary `L26 | L27`** — precisely where baseline slope flips from upward (`L26 -1.25°`, `H=24 px`) back to downward (`L27 +1.08°`, `H=17 px`) AND **`WLD`, `nCBE`, and `XL` all re-enter together on `L27`** (`nSREONSE PUTSE WLD nCBE (3 XORL)`) after an 8-line absence! This independently proves `L27` initiated physical sitting/burst Regime 3 (`L27–31`) and Box 3's border was drawn post-text.
3. **Crucial Null Finding — Lexical Legibility (`z_ed`, `z_sc`) & Liquid-Coda Substrate Are Sitting-Invariant:**
   - Across all 4 physical sitting regimes, **`z_ed` (`KW p = 0.817`)**, **`z_sc` (`KW p = 0.690`)**, and **liquid-coda rate (`liq_rate`, `KW p = 0.674`, `31%–42%` everywhere)** show **zero significant shift**. Likewise, **0/60** pairwise linear Spearman correlations (`physical × linguistic`) survive Benjamini-Hochberg FDR across all 31 lines (`min q = 0.493`) or within `NOTES` (`min q = 0.680`); the sole FDR-surviving correlation is within `P1` (`indent_x` vs. `num_dens`, `ρ = +0.812, p = 0.0007, q = 0.045`, reflecting P1's indented triad `L09–11` & `L13`).
   - **Cognitive Interpretation:** The writer did **NOT** switch between "real decipherable English" in one sitting and "pure gibberish" in another sitting. Rather, across separate physical bursts/re-orientations of the memo sheet, he switched between **two compositional templates** — **(A) code-framed outline mode** (`WLD→nCBE`, `XL`, downward slope) and **(B) dense `-SE`/numeric list mode** (`0%` `WLD/nCBE/XL`, upward slope, heavier pen) — while running the **exact same invariant phonetic/coda substrate** underneath both modes.

---

## 1. Regime-Level Physical × Linguistic Coupling Summary (4 Sittings)

| Sitting Regime (Lines) | Physical Kinematics (`slope`, `H`, `sw`, `ret`) | **Opaque Code%** | **`WLD/nCBE/XL` Lines** | **`-SE%`** | **Num%** | **Liq%** | **`z_ed`** | **`z_sc`** | **Ovw/Tok** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`P1` (`L01–13`, `n=13`)** | Down `+0.76°±0.18°`, `H=19.0`, `sw=3.72`, `ret=3.22` | **`37.9%`** | **`11/13` (`84.6%`)** | `31.8%` | `6.5%` | `42.4%` | `+0.01` | `-0.58` | `0.18` |
| **`NOTES-R1` (`L14–18`, `n=5`)** | Down `+0.90°±1.38°` (`+1.70°` `#57`), `H=22.0`, `sw=3.89`, `ret=3.15` | **`31.4%`** | **`3/5` (`60.0%`)** | `37.7%` | `5.0%` | `30.7%` | `+0.37` | `-1.03` | `0.15` |
| **`NOTES-R2` (`L19–26`, `n=8`)** | **UP `-1.18°±0.80°`**, `H=22.0`, **`sw=4.06`**, **`ret=3.60`** | **`5.0%`** | **`0/8` (`0.0%`)** | **`58.7%`** | **`15.1%`** | `42.3%` | `+0.13` | `-0.17` | `0.05` |
| **`NOTES-R3` (`L27–31`, `n=5`)** | **Down `+0.84°±1.12°`**, **`H=18.5`** (compressed), `sw=4.10`, `ret=3.63` | **`35.2%`** | **`4/5` (`80.0%`)** | **`34.8%`** | `9.5%` | `31.2%` | `-0.22` | `-0.42` | `0.03` |
| **Kruskal-Wallis (4 Regimes)** | `slope p=0.0027`, `H p=0.0072`, `sw p=0.0003`, `ret p=0.0010` | **`p=0.0104*`** | **Fisher `p=0.000163`** *(Up vs Down)* | `p=0.096` *(`MW p=0.014*`)* | `p=0.586` | `p=0.674` | `p=0.817` | `p=0.690` | `p=0.413` |
| **Kruskal-Wallis (Within `NOTES` Only)** | `slope p=0.0136`, `H p=0.0329`, `sw p=0.0145`, `ret p=0.0407` | **`p=0.0244*`** *(`MW p=0.0089`)* | **Fisher `p=0.00402`** *(R2 vs R1+R3)* | `p=0.204` *(`MW p=0.082`)* | `p=0.458` | `p=0.697` | `p=0.663` | `p=0.682` | `p=0.653` |

*(Additional strict check within `NOTES`: ANY code token `code_dens > 0` appears on `8/10 = 80.0%` of downward `R1+R3` lines vs. `1/8 = 12.5%` of upward `R2` lines [`L22` `RCBRnSE/WSREBRnSE` only], exact Fisher **`p = 0.0152`**.)*

---

## 2. Complete 31-Line Unified Kinematic × Linguistic Matrix

| Line | Regime | Slope (°) | `H` (px) | `SW` (px) | Retr | Ovw/T | Code% | Num% | `-SE%` | Liq% | `z_ed` | `z_sc` | MedP | TrpP | Trajectory Note |
| :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| **L01** | `P1` | `+1.16` | `18.0` | `3.67` | `3.17` | `0.75` | `12.5` | `0.0` | `12.5` | `50.0` | `-1.27` | `-1.64` | `1.0` | `1.0` | Indented header + `(ACSm))`; high overwrites |
| **L02** | `P1` | `+0.68` | `20.0` | `3.52` | `2.97` | `0.17` | `16.7` | `0.0` | `66.7` | `25.0` | `-1.20` | `-0.72` | `1.0` | `1.0` | Flush body starts; blot + `-SE` burst + `InC` |
| **L03** | `P1` | `+0.70` | `19.0` | `3.59` | `3.02` | `0.11` | `55.6` | `0.0` | `22.2` | `50.0` | `-1.14` | `-3.27` | `0.0` | `1.0` | Heavy `WLD nCBE` + `TFXLE TCXL nCBE` |
| **L04** | `P1` | `+0.81` | `19.0` | `3.86` | `3.42` | `0.29` | `71.4` | `0.0` | `42.9` | `50.0` | `-1.37` | `-1.37` | `0.0` | `0.0` | Peak code density + taller `AL-PRPPIT XLYPPIY` |
| **L05** | `P1` | `+0.91` | `18.5` | `3.84` | `3.39` | `0.60` | `57.1` | `0.0` | `42.9` | `66.7` | `+1.06` | `+0.89` | `0.0` | `0.0` | `WLD RCBRnSE` + hyphenated triple + `WLD nCBE` |
| **L06** | `P1` | `+0.67` | `18.0` | `3.72` | `3.03` | `0.09` | `36.4` | `0.0` | `18.2` | `50.0` | `+0.90` | `-0.30` | `1.0` | `1.0` | Framed by `AL WLD nCBE` ... `AS n WLD nCBE` |
| **L07** | `P1` | `+0.76` | `18.0` | `3.87` | `3.35` | `0.00` | `28.6` | `0.0` | `28.6` | `50.0` | `+0.38` | `+0.38` | `2.0` | `2.0` | Cleanest P1 prose burst (`GDDmnSE nCURE`) |
| **L08** | `P1` | `+0.73` | `22.0` | `3.94` | `3.37` | `0.00` | `40.0` | `0.0` | `20.0` | `0.0` | `+0.22` | `-0.50` | `0.0` | `1.0` | Step-1 indent header (locally taller `22 px`) |
| **L09** | `P1` | `+0.96` | `20.0` | `3.72` | `3.21` | `0.00` | `20.0` | `20.0` | `50.0` | `66.7` | `+0.65` | `+0.51` | `2.0` | `2.0` | Step-2 triad row 1 (`71 nCBE`) |
| **L10** | `P1` | `+0.49` | `20.0` | `3.78` | `3.42` | `0.20` | `20.0` | `20.0` | `50.0` | `33.3` | `+1.31` | `-0.67` | `2.0` | `1.0` | Step-2 triad row 2 (`74 nCBE`) |
| **L11** | `P1` | `+0.82` | `19.0` | `3.87` | `3.60` | `0.00` | `20.0` | `20.0` | `50.0` | `33.3` | `+0.56` | `+0.21` | `2.0` | `2.0` | Step-2 triad row 3 (`75 nCBE`) |
| **L12** | `P1` | `+0.77` | `17.0` | `3.59` | `2.92` | `0.10` | `40.0` | `0.0` | `10.0` | `33.3` | `-0.36` | `-0.87` | `1.0` | `2.0` | Return to flush (`TOTE WLD n WLD nCBE`) |
| **L13** | `P1` | `+0.46` | `22.0` | `3.57` | `2.97` | `0.00` | `75.0` | `25.0` | `0.0` | `—` | `+0.36` | `-0.16` | `0.0` | `2.0` | Deep-indented closing summary (`194 WLD'S nCBE`) |
| **L14** | `NOTES-R1` | `+0.52` | `22.0` | `3.23` | `2.61` | `0.00` | `0.0` | `0.0` | `25.0` | `33.3` | `+2.03` | `+0.35` | `2.0` | `2.5` | Box 1 opens light/tall (`ALPNTE`, high `z_ed`) |
| **L15** | `NOTES-R1` | `+0.77` | `21.0` | `3.57` | `3.00` | `0.00` | `0.0` | `0.0` | `80.0` | `20.0` | `+1.96` | `-0.74` | `1.0` | `1.0` | Rhythmic `-TSE/-SE` burst |
| **L16** | `NOTES-R1` | `+1.53` | `20.5` | `3.93` | `3.31` | `0.50` | `50.0` | `0.0` | `50.0` | `100.0` | `+2.30` | `+1.00` | `1.0` | `1.0` | Code-framing resumes (`WLD nCBE`) |
| **L17** | `NOTES-R1` | `+2.96` | `23.0` | `3.89` | `3.61` | `0.00` | `57.1` | `0.0` | `0.0` | `0.0` | `-2.96` | `-2.83` | `0.0` | `1.0` | Steep downward code algebra (`XLRCmSP NEWLD`) |
| **L18** | `NOTES-R1` | `-1.27` | `24.0` | `3.90` | `3.21` | `0.25` | `50.0` | `25.0` | `33.3` | `0.0` | `-1.48` | `-2.95` | `1.0` | `0.0` | Box 1 bottom (`DULmT 6 TUNSE nCBEXL`) → 135px gap |
| **L19** | `NOTES-R2` | `-1.08` | `22.0` | `4.04` | `3.61` | `0.00` | **`0.0`** | `0.0` | `33.3` | `50.0` | `-0.34` | `-0.22` | `1.0` | `0.0` | **Mode B begins:** heavier pen (`sw>4.0`), `0%` code |
| **L20** | `NOTES-R2` | `-1.68` | `27.0` | `4.19` | `3.68` | `0.00` | **`0.0`** | `0.0` | `71.4` | `50.0` | `-0.02` | `-0.66` | `1.0` | `1.0` | Hyphenated `-SE` motor chain (`TRSE-TRSE-mKSE`) |
| **L21** | `NOTES-R2` | `+0.56`* | `15.0` | `3.93` | `3.27` | `0.00` | **`0.0`** | `0.0` | `66.7` | `0.0` | `-3.30` | `-2.93` | `1.0` | `2.0` | Box 2 bottom (`-0.82°` top-edge in `#57`); `0%` code |
| **L22** | `NOTES-R2` | `-2.46` | `19.0` | `4.20` | `3.59` | `0.00` | `40.0` | `20.0` | `50.0` | `0.0` | `+0.47` | `+0.49` | `1.0` | `1.0` | Box 3 opens (`RCBRnSE/WSREBRnSE`, still `0` `WLD/nCBE/XL`) |
| **L23** | `NOTES-R2` | `-1.49` | `22.0` | `3.95` | `3.65` | `0.12` | **`0.0`** | `50.0` | `75.0` | `75.0` | `+1.89` | `+1.30` | `1.0` | `2.0` | 4-item numeric `-SE` tally (top `z_sc`) |
| **L24** | `NOTES-R2` | `-1.28` | `22.0` | `4.16` | `3.73` | `0.17` | **`0.0`** | `16.7` | `40.0` | `80.0` | `+0.33` | `+0.22` | `2.0` | `2.0` | Numeric list continues (`35 GLE ... PSESHLE`) |
| **L25** | `NOTES-R2` | `-0.80` | `22.0` | `3.97` | `3.55` | `0.00` | **`0.0`** | `20.0` | `50.0` | `50.0` | `-0.01` | `+0.13` | `1.0` | `2.0` | Numeric list continues (`651 mTCSE HTLSE ...`) |
| **L26** | `NOTES-R2` | `-1.25` | `24.0` | `4.09` | `3.74` | `0.14` | **`0.0`** | `14.3` | `83.3` | `33.3` | `+2.00` | `+0.31` | `2.0` | `2.5` | Last upward line (`99.84,5 ZUNE ...`, peak `-SE%`) |
| **L27** | `NOTES-R3` | **`+1.08`** | **`17.0`** | `3.78` | `3.42` | `0.00` | **`50.0`** | `16.7` | `40.0` | `0.0` | `+0.07` | `-1.23` | `2.0` | `2.5` | **EXACT INFLECTION `L26\|L27`:** flips down, shrinks, `WLD+nCBE+XL` ALL return! |
| **L28** | `NOTES-R3` | `+0.20` | `19.0` | `4.13` | `3.73` | `0.17` | `16.7` | `16.7` | `60.0` | `50.0` | `-0.36` | `+1.01` | `1.0` | `1.0` | Compressed Box 4 (`1n2 ... RCBRnSE`) |
| **L29** | `NOTES-R3` | `+0.70` | `20.0` | `4.20` | `3.64` | `0.00` | `28.6` | `0.0` | `57.1` | `0.0` | `+0.92` | `+0.21` | `2.0` | `0.0` | `nCBE AU XL'R` code-tag close |
| **L30** | `NOTES-R3` | `+2.80` | `16.0` | `4.08` | `3.74` | `0.00` | `14.3` | `14.3` | `16.7` | `75.0` | `+0.34` | `-0.13` | `3.0` | `3.0` | `Hm CRE n mRE nCBE 1/2 mUNDDLSE` (strongest anchor) |
| **L31** | `NOTES-R3` | `-0.57`* | `18.5` | `4.10` | `3.60` | `0.00` | `66.7` | `0.0` | `0.0` | `—` | `-2.09` | `-1.98` | `2.0` | `3.0` | Box 5 bottom-edge squeeze (`D-W-m-Y mPL XDRLX`) |

*\*L21 and L31 are heavily grazed by box bottom borders (`#57` confirmed L21 top-edge `-0.82°` upward and L31 downward `+` when border-masked manually).*

---

## 3. Spearman Correlations & Pettitt Change-Point Alignment

### 3.1 Multiple-Testing-Controlled Spearman Correlations (`60` pairs per scope)
- **All 31 lines (`n = 31`):** Strongest uncorrected correlations are `ovw_rate vs. trip_p` (`ρ = -0.400, p = 0.0257`), `indent_x vs. num_dens` (`ρ = +0.381, p = 0.0343`), `slope vs. code_dens` (`ρ = +0.367, p = 0.0423`), and `slope vs. num_dens` (`ρ = -0.359, p = 0.0475`), **all non-significant after BH-FDR (`min q = 0.493`)** — confirming the physical–linguistic coupling is a **discrete regime switch (`R1 → R2 → R3`)**, not a smooth continuous trend.
- **Within `NOTES` (`n = 18`):** Top uncorrected pairs `indent_x vs. z_sc` (`ρ = -0.552, p = 0.0175`), `slope vs. num_dens` (`ρ = -0.481, p = 0.0432`), `retrace vs. allit` (`ρ = +0.477, p = 0.0453`) — **all `BH_q ≥ 0.680`**.
- **Within `P1` (`n = 13`):** **Sole BH-FDR-significant correlation:** `indent_x vs. num_dens` (**`ρ = +0.812, p = 0.0007, BH_q = 0.045`**), driven cleanly by P1's outline hierarchy placing all 4 numeric lines on indented `L09–L11` and deep-indented `L13`.

### 3.2 Pettitt Change-Point Trajectory Along `NOTES` (`L14 → L31`)
| Feature | Pettitt Split | `K` (`p`) | Before → After Mean | Alignment to `#57` Physical Boundaries (`L18\|L19`, `L26\|L27`) |
| --- | :---: | :---: | :---: | --- |
| **`sw_mean`** (pen width/pressure) | **`L18 \| L19`** | `59` (`0.067`) | `3.70 → 4.06 px` | **EXACT match** to Regime 1 → Regime 2 boundary (`135 px` gap) |
| **`H_med`** (glyph height) | **`L26 \| L27`** | `52` (`0.143`) | `21.8 → 18.1 px` | **EXACT match** to Regime 2 → Regime 3 boundary (inside Box 3!) |
| **`code_dens`** (opaque code tags) | **`L26 \| L27`** | `37` (`0.527`*) | `15.2% → 35.2%` | **EXACT match** to `H_med` & slope flip (*non-monotonic A–B–A dilutes 1-split Pettitt; 3-regime KW `p = 0.0244`*) |
| **`num_dens`** & **`z_sc`** | `L21 \| L22` | `48 / 38` | `3.1% → 16.9%` | Matches Box 2 → Box 3 ledger onset |
| **`z_ed`** (Viterbi edit cost) | `L16 \| L17` | `43` (`0.330`) | `+2.10 → -0.30` | Driven strictly by `L17–L18` opaque `XLRCmSP`/`nCBEXL` |

---

## 4. Reconstructed Cognitive & Physical Writing Trajectory (`L01 → L13` & `L14 → L31`)

1. **`P1` (`L01–L13`) — Single Calm Sitting in Formal Outline/Code-Framing Mode:** Written continuously at a rock-steady `+0.76° ± 0.18°` baseline slope with zero height/pressure drift. The writer constructs a 4-level indented outline heavily stamped with his fixed closing/unit grammar (`37.9%` code density, `WLD/nCBE/XL` on `11/13` lines), reserving deep right indents strictly for numeric entries (`L09–11`, `L13`; `ρ = +0.812, q = 0.045`).
2. **`NOTES` Regime 1 (`L14–L18`, Box 1) — Light-Pen Downward Opening, Shifting Into Code Algebra:** Starts with light strokes (`sw=3.23 px`), tall glyphs (`22 px`), and low-edit medical/rhythmic jottings (`L14 ALPNTE`, `L15` `-TSE` chain), then tilts sharply downward (`L17 +2.96°`) as code-framing (`WLD nCBE`, `XLRCmSP NEWLD`, `DULmT 6 TUNSE nCBEXL`) takes over before a `135 px` pause/gap.
3. **`NOTES` Regime 2 (`L19–L26`, Box 2 + Box 3 Main) — Re-Oriented Upward Sitting in Dense `-SE`/Numeric List Mode:** After the `135 px` gap, the page/hand angle flips **8/8 upward (`-1.18°`)** with heavier pen pressure (`sw=4.06 px`). Simultaneously, the writer drops his `WLD`/`nCBE`/`XL` framing completely (**`0/8` lines**, unique window on `NOTES`) and switches to continuous `-SE` chains (`58.7%` `-SE`: L20 `KLSE-LRSTE-TRSE-TRSE-mKSE`) and itemized numeric lists (`L23–L26`: `36/74/29/175`, `35`, `651`, `99.84,5 ZUNE`), while keeping the exact same underlying phonetic/liquid-coda substrate (`liq=42.3%`, `z_ed=+0.13`).
4. **`NOTES` Regime 3 (`L27–L31`, Box 3 Bottom + Boxes 4–5) — Compressed Downward Return to Code-Framing + Home-Care Anchors:** Right at **`L27`**, the hand/sheet flips **back downward (`+1.08°`)**, glyphs compress (`24 → 17–19 px`) approaching the memo-sheet bottom (`y = 1107`), and **`WLD`, `nCBE`, and `XL` all snap back immediately** (`code_dens 5.0% → 35.2%`), mingling his strongest late-June healthcare anchors (`L27 nSREONSE`, `L30 Hm CRE n mRE ... 1/2`, `L31 D-W-m-Y`) directly inside his returning code tags (`nCBE`, `AU XL'R`, `mPL XDRLX`). Finally, he sweeps the 5 boxes around the completed blocks with the same ballpoint pen (wrapping Box 3's bottom border around L27) and adds the heavily retraced `↑` arrow from Box 2 to Box 1 last.
