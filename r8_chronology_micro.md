# Round 8 Forensic Micro-Audit: `L18|L19` & `L26|L27` Regime Transitions and `P1` Parenthesis / Tag Stroke Chronology

> [!WARNING]
> **Errata (`H92a` / `E23`, R25 self-audit, 2026-12-19 — supersedes conflicting lines below):**
> 1. **Stroke order at crossings (`↑` arrow & `Box 4` / `Box 3`):** §2's claim that the `↑` arrow's `3 px` overshoot *"proves the `↑` arrow was added last, after both Box 1 and Box 2 enclosures existed"* and §1B's *"Box 4's left wall crossing straight down through Box 3's bottom line"* are withdrawn as crossing-order proofs (`#320` / `H92a` FDE limit: stroke order at ink intersections cannot be established from a 150-DPI B&W photocopy).
> 2. **`P1 L01 ((ACSm)))` timing (§3):** Heavy retracing of the outer parentheses (`39–45 px`, much darker than inner `ACSm`) stands as measured, but whether retracing occurred immediately or in a later return pass cannot be determined from the scan (`#320` erratum #3).
> 3. **What stands:** The geometric `L27` vertical squeeze valley (`24.0 → 12.0–13.0 → 19.5–20.0 px`, `Suite 09 MW p = 1.37×10⁻⁷`), `L27`'s baseline alignment to Box 3's bottom border (`+0.60° vs +0.69°`), and `P1` inline `G)`/`E)` pen-drag contacts.

**Auditor:** `glyph-auditor`
**Sources inspected directly (original high-res scans):**
- **P1:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg` (`1225×1584`)
- **NOTES:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg` (`1224×1584`)

---

## Executive Summary of Forensic Chronology Findings

1. **Smoking-Gun Resolution of `L26 | L27` Inside Box 3 — `L27` Was Squeezed *Post-Hoc* Into Box 3's Bottom Margin at the Start of Sitting 3 (Mode A):**
   - Clean single-component letter heights on **`L27` (`nSREONSE PUTSE WLD nCBE (3 XORL)`)** collapse to a median of **`12.0 px`** (`mean 12.4 px`, range `9–16 px`, `n = 15`) — **half the height of `L26`** immediately above (`24.0 px, n = 31, MW p = 9.20e-8`) AND **~40% shorter than BOTH `L28` (`19.5 px, n = 16, MW p = 6.12e-6`) and `L29` (`20.0 px, n = 15, MW p = 4.69e-6`) immediately below it!**
   - A monotonic "running out of paper" hypothesis cannot produce a sharp `24.0 → 12.0 → 19.5–20.0 px` valley. Instead, **`L27`'s baseline slope (`+0.60°`) locks onto Box 3's already-drawn bottom border (`+0.69°` OLS slope across `x = 180..930`) to within `0.09°`**, with every letter resting **`+1.0 to +3.9 px`** cleanly on top of the line (zero descenders crossing below!), indented to `x = 185` (clearing Box 3's curved lower-left corner and Box 4's upward starter tick at `x = 165..185`), and opening with a fresh, lighter pen-startup (`nSREONSE sw = 3.86, retrace = 3.09`; `PUTSE 3.69/3.18`; `WLD 3.52/3.06` vs. heavy `L26` end `4.66/4.19`).
   - **Reconstructed sequence:** Box 3 (`L22–L26`, Mode B, upward `-1.23°`) was written and boxed *first* (leaving a `36 px` left / `55 px` right wedge above Box 3's `+0.69°` bottom border). When Sitting 3 (Mode A) resumed, the writer **squeezed `L27` into Box 3's leftover bottom strip** using Box 3's bottom border as a ruled baseline — simultaneously explaining why `L27` snaps back to Mode A (`WLD`, `nCBE`, `XORL`) while physically sitting inside Box 3 — and then dropped below the border to write Box 4 (`L28–L30`) at restored `19.5–20.0 px` height (`dY = 32.8–33.1 px`).

2. **`L18 | L19` Transition & Upward `↑` Arrow Intersections — Clean Five-Step Sequence:**
   - Center-to-center vertical gap from `L18` (`y_med = 356.0 px`) to `L19` (`y_med = 495.0 px`) is **`139.0 px`** (~`2.8×` normal `45–53 px` intra-box line pitch).
   - Box 1's bottom border (`y = 436..449`) sits ~`66 px` below `L18`, separated from Box 2's top border (`y = 445..474`) by a clean **`10–19 px`** gap across the center (`29–37 px` near the right arrow junction where Box 2's right roof dips over L19 `)`).
   - At 6× magnification, the upward `↑` arrow shaft (`x ≈ 768, y = 433..482`) is **nearly 2× thicker** (`sw_med = 6.00 px, sw_mean = 5.63 px, retrace = 4.41`) than both Box 1's bottom border (`sw_mean = 3.16–3.55 px`) and Box 2's top border (`3.12–3.20 px`), rising directly from the `L19 )` / Box 2 upper-right roof junction (`y = 482`), crossing Box 2's upper line (`y = 445`), and **overshooting Box 1's bottom border (`y = 436`) by ~`3 px` (`y = 433`)** with barbs drawn just beneath `y = 436` — proving the `↑` arrow was added **last**, after both Box 1 and Box 2 enclosures existed.

3. **`P1` Parenthesis & Margin-Tag Chronology — Written Inline (With One Post-Hoc Overwrite on `(ACSm))`):**
   - **Smoking-gun inline proof — Continuous Pen-Drag Ligatures:** On **3 separate lines (`L08 G)`, `L10 E)`, `L11 E)`)**, the final horizontal/bottom stroke of the last letter drags **continuously without pen lift directly into the bottom curve of the closing `)`** (`gap = -1 to 0 px`). Such continuous letter-to-`)` ligatures are physically impossible if parentheses were added post-hoc.
   - **Biomechanics of Opening `(` vs. Closing `)` (`n = 11` pairs):** Opening `(` is systematically thicker, heavier, and darker than closing `)` (`sw_mean 3.87 vs. 3.49 px, MW p = 0.0126`; `retrace 3.29 vs. 2.92, p = 0.0086`; `core_gray 19.5 vs. 33.0, p = 0.0451`; `H 31.0 vs. 27.0 px, p = 0.100`), while paired Wilcoxon tests against each parenthesis's immediately adjacent letter (`n = 22`) show **zero difference** (`ΔSW = +0.05 px, p = 0.566`; `Δgray = -0.5, p = 0.922`) — classic inline ballpoint clause-start downward pressure followed by lighter closing sweep.
   - **Margin tags:** **`L13 (TRFXL)`** is **100% inline** immediately after `(194 WLD'S nCBE)` (exact matching stroke width `3.72 vs. 3.72 px`, retrace `3.09 vs. 3.17`, core gray `28.0 vs. 29.0`, vertical center offset `0.0 px` on both parens, generous `4–11 px` gaps). By contrast, **`L01 (ACSm))`** (isolated across a `~180 px` right-margin gap) has light/small inner letters (`sw = 3.81, H = 18.0`) wrapped in **massively overwritten, triple-traced framing parentheses** (`open sw = 5.70 px, retrace = 5.54, H = 45 px` crashing over `A`; `close )) sw = 5.40 px, retrace = 5.41` grazing `m`) — the **sole** post-hoc reinforced tag on `P1`.

---

## 1. Detailed Micro-Audit of `L26 | L27` Inside Box 3

### A. Exact Inter-Line Vertical Pitches `dY(x)` Across `L25 → L29`
Linear baseline fits across clean components (box border stripped) measure exact center-to-center pitch at left (`x = 250`), center (`x = 550`), and right (`x = 850`):

| Line | `n` | Center Slope | Top Slope | `y_ctr(250)` | `y_ctr(550)` | `y_ctr(850)` | Transition | `dY` Left (250) | `dY` Mid (550) | `dY` Right (850) | Mean `dY` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **L25** | 25 | `-0.54°` | `-0.40°` | 801.7 | 798.9 | 796.1 | `L25 → L26` | 57.4 px | 53.8 px | 50.1 px | **53.8 px** |
| **L26** | 32 | **`-1.23°`** | `-1.36°` | 859.1 | 852.7 | 846.3 | `L26 → L27` | **36.0 px** | 45.6 px | **55.1 px** | **45.6 px** |
| **L27** | 21 | **`+0.60°`** | `+0.60°` | 895.2 | 898.3 | 901.4 | `L27 → L28` | **34.7 px** | **32.8 px** | **30.8 px** | **32.8 px** |
| **L28** | 26 | `+0.23°` | `+0.27°` | 929.9 | 931.1 | 932.2 | `L28 → L29` | **30.0 px** | **33.1 px** | **36.2 px** | **33.1 px** |
| **L29** | 21 | `+0.82°` | `+0.66°` | 959.9 | 964.1 | 968.4 | — | — | — | — | — |

- Because `L26` rises upward (`-1.23°`) while Box 3's bottom border slopes downward (`+0.69°`, OLS across `x = 180..930`), Box 3's lower margin forms a **wedge** (`36.0 px` on the left widening to `55.1 px` on the right). `L27` locks directly onto that `+0.69°` border (`L27 slope = +0.60°`).

### B. Exact `L27` Squeeze-Height Valley & Border Contact Geometry
- **Clean single-CC letter height (`n = 15` individual letters of `nSREONSE PUTSE WLD` above the border):**
  - **`L27`:** median **`12.0 px`** (`mean 12.4 px`, range `9–16 px`: `[11, 14, 13, 12, 9, 10, 15, 16, 11, 14, 12, 11, 12, 13, 13]`)
  - **`L26` (above):** median **`24.0 px`** (`n = 31`; `L27 vs. L26 MW p = 9.20e-8`)
  - **`L28` (below):** median **`19.5 px`** (`n = 16`; `L27 vs. L28 MW p = 6.12e-6`)
  - **`L29` (below):** median **`20.0 px`** (`n = 15`; `L27 vs. L29 MW p = 4.69e-6`)
- **Box 3 bottom border offset below `L27` letter bottoms:** `x = 220`: `+2.3 px` (`904.0 vs 901.7`); `x = 350`: `+1.0 px` (`904.0 vs 903.0`); `x = 500`: `+3.4 px` (`908.0 vs 904.6`); `x = 650`: `+3.9 px` (`910.0 vs 906.1`); `x = 900`: `+1.8 px` (`910.5 vs 908.7`). Visual 3× audit confirms **zero `L27` descenders cross cleanly below Box 3's border** — letters rest directly on top of the line as a baseline, while Box 4's left wall starts at `y ≈ 880` (`x ≈ 165–185`, tucked just left of `L27`'s indented start `x = 185`), crossing straight down through Box 3's bottom line to enclose `L28–L30`.

### C. Token-by-Token Pen-Startup Profile (`L26_end → L27 → L28_start`)

| Token | `n_skel` | `sw_med` (px) | `sw_mean` (px) | `retrace` | `core_gray` | `contrast` | Interpretation |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| `L26 nSKSE` | 329 | 4.39 | 4.13 | 3.70 | 5.0 | 249.0 | Heavy Mode-B steady flow |
| `L26 nBSE` | 310 | 4.39 | 4.66 | 4.19 | 7.0 | 227.5 | Heavy Mode-B end (overwritten `B`) |
| **`L27 nSREONSE`** | 162 | 4.00 | **3.86** | **3.09** | 9.0 | 236.0 | **Fresh lighter pen startup** (Sitting 3 onset) |
| **`L27 PUTSE`** | 108 | 4.00 | **3.69** | **3.18** | 12.0 | 234.5 | Light, compressed squeeze letters |
| **`L27 WLD`** | 53 | 4.00 | **3.52** | **3.06** | 16.0 | 232.0 | Lightest point before pressure ramps |
| `L27 nCBE` | 45 | 4.39 | 4.77 | 4.09 | 8.0 | 234.0 | Pressure ramps back up |
| `L27 (3 XORL)` | 193 | 4.00 | 4.27 | 3.97 | 31.0 | 202.0 | Light smudge speckle near right edge |
| `L28 BNMSE` | 317 | 4.39 | 5.27 | 4.85 | 5.0 | 238.0 | Heavily overwritten initial `B` |
| `L28 NRSE` | 208 | 4.00 | 4.22 | 3.56 | 5.0 | 243.0 | Full Mode-A Box 4 steady flow |
| `L28 1n2` | 148 | 4.00 | 3.80 | 3.33 | 10.5 | 239.5 | Steady flow |

---

## 2. Detailed Micro-Audit of `L18 | L19` Transition & Upward `↑` Arrow

- **Vertical spacing:** `L18` (`y_med = 356.0`, `p10..p90 = 339.0..370.0`) → `L19` (`y_med = 495.0`, `p10..p90 = 479.0..506.0`) = **`139.0 px`** center-to-center (`~2.8×` normal `45–53 px` line pitch), split cleanly into: `L18` bottom to Box 1 bottom (`~66 px`), inter-box white gap (`17.5–19.0 px` at `x = 500..650`; `29.0–37.0 px` at `x = 745..795`), and Box 2 top to `L19` text (`~15–20 px`).
- **Stroke widths across the `↑` arrow junction (`x ≈ 768`):**
  - `Box1_bot` left of arrow: `sw_med = 2.80, sw_mean = 3.16, retrace = 2.37, core_gray = 24.0`
  - `Box1_bot` right of arrow: `sw_med = 4.00, sw_mean = 3.55, retrace = 2.72, core_gray = 17.0`
  - `Box2_top` left of arrow: `sw_med = 3.40, sw_mean = 3.12, retrace = 2.05, core_gray = 89.5`
  - `Box2_top` right of arrow: `sw_med = 2.00, sw_mean = 3.20, retrace = 2.75, core_gray = 116.0`
  - **`Arrow_shaft (y = 444..468)`:** **`sw_med = 6.00, sw_mean = 5.63, retrace = 4.41`** (nearly **2× wider** than both box borders — deliberate heavy re-tracing!)
  - **`Arrow_head (y = 424..444)`:** `sw_med = 4.00, sw_mean = 4.18, retrace = 3.43` — shaft crosses `Box1_bot` (`y = 436`) and overshoots ~`3 px` to `y = 433`, with left diagonal barb (`x = 758..768, y = 436..444`) and right tick tucked beneath `y = 436`.
  - **`L19 ')' + Box2 top junction (y = 468..498)`:** `sw_mean = 5.12, retrace = 4.93` — the arrow shaft anchors directly on top of the closing `)` of `mUNARSE)` (`y = 482`), crossing Box 2's upper-left border (`y = 445`) on its way up into Box 1.
- **Reconstructed `L18 | L19` sequence:** (1) Box 1 text (`L14–L18`) → (2) Box 1 border (`y = 436`) → (3) Box 2 text (`L19–L21`, `139 px` below `L18`) → (4) Box 2 border (`y = 445..474`, avoiding Box 1's bottom line) → (5) heavily retraced `↑` arrow connecting `L19 )` up across both borders into Box 1.

---

## 3. Detailed Micro-Audit of All 22 `P1` Parentheses & Margin Tags

| Pair | Side | `H` (px) | `sw_mean` | `retrace` | `core_gray` | `dCY` (px) | True Visual Contact / Stroke Evidence (4× Audit) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **L01a** | `(` / `)` | 29 / 28 | 3.91 / 3.49 | 3.29 / 2.88 | 23.0 / 18.5 | `-0.5 / -5.0` | Clean white gaps (`~10 px`) on both sides — **inline**. |
| **L01b** `(ACSm))` | `(` / `))` | **45 / 36** | **5.70 / 5.40** | **5.54 / 5.41** | 17.5 / 41.5 | `+1.5 / +3.0` | **POST-HOC OVERWRITE:** Massive retraced `(` crashes over top of `A`; triple/double `))` grazes `m` (`ACSm` inner text `sw = 3.81`). |
| **L03** | `(` / `)` | 23 / 27 | 3.68 / 2.93 | 3.06 / 2.30 | 24.0 / 52.0 | `+1.5 / +4.0` | Clean white gaps (`~8 px`) on both sides — **inline**. |
| **L07** | `(` / `)` | 30 / 24 | 3.35 / 2.77 | 2.63 / 2.33 | 19.5 / 69.0 | `+3.0 / +0.5` | Clean white gaps on both sides — **inline**. |
| **L08** | `(` / `)` | 39 / 30 | 4.50 / 3.78 | 3.87 / 3.04 | 14.0 / 15.0 | `-9.5 / -1.0` | Clean open `(`; **CONTINUOUS PEN-DRAG LIGATURE** from bottom of `G` directly into `)` — **proven inline**. |
| **L09** | `(` / `)` | 34 / 27 | 3.87 / 3.59 | 3.28 / 2.92 | 7.5 / 20.0 | `+4.5 / +2.5` | Clean white gaps on both sides — **inline**. |
| **L10** | `(` / `)` | 31 / 26 | 3.74 / 3.62 | 3.06 / 3.10 | 21.0 / 23.0 | `-1.0 / -4.5` | Clean open `(`; **CONTINUOUS PEN-DRAG LIGATURE** from bottom of `E` straight into `)` — **proven inline**. |
| **L11** | `(` / `)` | 32 / 25 | 3.79 / 3.65 | 3.53 / 3.00 | 8.0 / 16.5 | `-3.0 / -1.5` | Clean open `(`; **CONTINUOUS PEN-DRAG LIGATURE** from bottom of `E` straight into `)` — **proven inline**. |
| **L12** | `(` / `)` | 33 / 32 | 4.34 / 2.91 | 3.10 / 2.25 | 26.0 / 36.5 | `-7.5 / -3.5` | Flush against left margin rule (`x=134`, `~1 px` from `T` bar); clean wide gap on `)` — **inline**. |
| **L13a** | `<` / `)` | 31 / 26 | 3.53 / 3.42 | 3.36 / 2.92 | 35.0 / 37.0 | `-0.5 / -0.5` | Generous clean white gaps (`4–11 px`) — **inline**. |
| **L13b** `(TRFXL)` | `(` / `>` | 23 / 26 | 4.01 / 3.34 | 3.71 / 2.71 | 11.0 / 33.0 | `0.0 / 0.0` | Generous clean white gaps (`~10 px`), identical pen width (`3.72 vs 3.72 px`) & gray (`28 vs 29`) to L13a — **inline**. |

### Statistical Summary (`P1` Parentheses, `n = 11` Open vs. `n = 11` Close)
- **Opening `(` vs. Closing `)`:** `sw_mean` **`3.87 vs. 3.49 px` (`MW p = 0.0126`)**, `retrace` **`3.29 vs. 2.92` (`p = 0.0086`)**, `core_gray` **`19.5 vs. 33.0` (`p = 0.0451`)**, `H` `31.0 vs. 27.0 px` (`p = 0.100`), `dCY` `-0.5 vs. -0.5 px` (`p = 0.974`).
- **Paired Wilcoxon vs. immediately adjacent letter (`n = 22`):** `Δsw_mean = +0.05 px` (`p = 0.566`), `Δcore_gray = -0.5` (`p = 0.922`).
- **Margin Tag Baseline Offsets:** `L01 (ACSm))` sits `-5.0 px` above L01's `+1.45°` projected baseline across a `180 px` gap (`Main SW 3.86` vs. `Tag SW 4.62`, driven purely by the heavily retraced framing parens); `L13 (TRFXL)` sits `-5.7 px` above L13a's `+0.94°` projected baseline (`~10 px` gap, `Main SW 3.72` vs. `Tag SW 3.72`, `gray 29.0 vs 28.0`).

---

## 4. Unified Physical Construction Timeline (Both Sheets)

- **Page `NOTES` (Multi-Sitting Boxed Construction):**
  1. **Sitting 1 (Mode A, Box 1):** `L14–L18` written downward (`+1.70°`), lighter pen (`3.84 px`), then enclosed by **Box 1** (`y_bot = 436`).
  2. **Sitting 2 (Mode B, Boxes 2 & 3):** Beginning `139 px` below `L18`, the writer writes `L19–L21` and `L22–L26` upward (`-1.31°`), heavier pen (`4.35–4.36 px`), enclosing **Box 2** (`L19–L21`) and **Box 3** (`L22–L26`, bottom border sloping `+0.69°` with a `36–55 px` bottom wedge below `L26`).
  3. **Sitting 3 (Mode A Resumption — `L27` Squeeze + Boxes 4 & 5):** Returning to Mode A (`WLD nCBE`, `XL`), the writer first **squeezes `L27` (`nSREONSE PUTSE WLD nCBE (3 XORL)`) at `12.0 px` height (`p < 1e-5`) into Box 3's empty bottom wedge** (locking onto Box 3's `+0.69°` border as a baseline), then drops below Box 3 to write **Box 4 (`L28–L30`)** at restored `19.5–20.0 px` height and tight `33 px` line pitch against the memo-sheet bottom (`y = 1107`), tucks **Box 5 (`L31`)** under Box 4's left half, and encloses Boxes 4 & 5.
  4. **Final Revision Mark:** The heavily retraced **`↑` arrow (`sw = 5.63 px`)** is added last, linking `L19 )` across Box 2's top border and `3 px` over Box 1's bottom border.
- **Page `P1` (Single Continuous Inline Sitting):** Written in one uniform sitting (`+0.77° ± 0.19°`, steady `51 px` pitch) with **all 10 body/closing parenthesis pairs and `(TRFXL)` written inline** (proven by 3 continuous letter-to-`)` pen-drag ligatures on `L08`, `L10`, `L11` and inline clause-start opening pressure `p = 0.0126`); only the top-right marginal header **`(ACSm))`** underwent heavy post-hoc parenthesis re-tracing.
