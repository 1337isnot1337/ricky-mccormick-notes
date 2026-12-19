# Round 11: Physical Paper Provenance, `N O T E S` Header Typography, Top-Edge Marks & Pocket-Fold Crease Geometry

> [!WARNING]
> **Errata (`H92a` / `E24`, R25 self-audit, 2026-12-19 — supersedes conflicting lines below):**
> 1. **`144 DPI` vs. `150 DPI` scale reconciliation:** This report assumed `1224 × 1584 px = 8.50" × 11.00"` (`144.0 DPI`), yielding `P1` dual-rule span `6.98"` and pitch `0.355"` (requiring `"103% copier scale"`). Subsequent archival recovery (`H59`, `r11_alternate_scans.md`) recovered the FBI March 2011 JFIF header declaring **`150 DPI`** (`8.16" × 10.56"` cropped frame, `P1` dual-rule span **`6.70"`**, `P1` pitch **`0.3400"`** matching US wide-rule `11/32" = 0.3438"` to `1.1%` in `Suite 13`). Absolute inch dimensions carry a `~4%` scanner-DPI uncertainty unless physical `Q3` is measured directly.
> 2. **Paper source & `P1` lower sheet length:** Characterizing `P1` as a *"framed office/hospital/legal form"* or full `11"` sheet below `y = 888` goes beyond the scan evidence (`P1`'s physical length below the `y = 888` digital white-out is unobservable on public scans). What stands: two distinct paper stocks (`P1` dual vertical rules + wide-rule pitch vs. `NOTES` unruled + centered geometric sans-serif `N O T E S` header + 3 irregular top-edge marks), `+1.09°` CW `NOTES` tilt, and the text-free fold null (`r = +0.031`).

**Specialist:** `stlouis-local`
**Sources measured directly:**
- `P1`: `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg` (`1225 × 1584 px`)
- `NOTES`: `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg` (`1224 × 1584 px`)
- **Scale Anchor:** `1224 × 1584 px` on a standard US Letter (`8.500" × 11.000"`) photocopy frame = **exact `144.0 DPI`** (`8.5 × 144 = 1224`, `11.0 × 144 = 1584`; `1 pt = 2.0 px`, `1 mm = 5.669 px`).

---

## Executive Verdict (5 Concrete Physical Findings)

1. **Bottom Cutoffs (`y = 886` on `P1`, `y = 1106` on `NOTES`) Are Flat Digital White-Out Crops — NOT Torn Half-Sheet Edges (Correcting Round 4 Assumption):** Both scans jump abruptly to pure digital white (`255.00`, `0.0% < 253`) along razor-flat horizontal pixel boundaries (`±1 px` across the entire `1,224 px` width), guillotining `P1`'s printed vertical margin rules and `NOTES`'s dark bottom-center stain mid-stroke. Both originals were **`8.5"`-wide sheets** whose lower blank/footer zones were masked cleanly to `255` before the 2011 FBI public release.
2. **`P1` and `NOTES` Come From Different Paper Formats (`P1` Has Dual Printed Vertical Margin Rules Spaced Exactly `7.00"` Apart):**
   - **`P1`** carries **TWO** dead-vertical printed rules — a clear **left rule at `x = 130.2 px` (`0.903"`, tilt `+0.08°`)** AND a fainter **right rule at `x = 1137.2 px` (`7.896"`, tilt `-0.11°`)** — enclosing a **`1005.2 px = 6.981"` (`~7.00"`, `177.3 mm`)** printed body column (matching a standard `8.5" × 11"` framed pad/office/hospital form with `~0.75"` left/right margins; NOT standard `1.25"` loose-leaf notebook margins, which span only `6.00"`). Although no horizontal ruling survives the B&W photocopy (`0` troughs, FFT max `1.10×` noise), `P1`'s text pitch (`dY = 51.1 ± 3.0 px = 0.355"`) sits directly on standard US **wide-rule (`11/32" = 0.344" = 49.5 px` at `144 DPI`, `51.1 px` at `103%` copier scale)** whose pale-blue lines typically drop out on 1999 B&W copiers.
   - **`NOTES`** has **zero** vertical margin rules and **zero** surviving horizontal ruling (`FFT max 1.09×` noise), carrying instead a centered printed **`N O T E S`** header at top.
3. **`N O T E S` Header Typography & `+1.09°` Clockwise Sheet Rotation (Recalibrating Rounds 4/7/8 Baseline Slopes!):**
   - Visually verified at `5×` zoom as a **tracked-out geometric bold sans-serif** (*Futura Bold* / *Avant Garde* / *Twentieth Century Bold* — perfectly circular `O`, pointed `N` vertices, wide flat `T`, narrow `E`, open circular `S`), **`14.0–15.0 pt`** (`28–30 px`), total span **`224 px` (`1.556"`)**, uniform inter-letter whitespace gaps **`[26, 27, 27, 27] px` (`~0.185"`)**, centered at `x = 595.5 px` (`4.135"`, `-0.11"` from `8.5"` midpoint).
   - Measuring `N` through `S` proves the printed `NOTES` sheet itself was rotated **`+1.09°` clockwise** on the copier glass (`top +1.28°`, `baseline +0.91°`). Subtracting `+1.09°` from `#57`'s raw scan slopes leaves all A–B–A differences unchanged (`p = 0.000163` intact!), while revealing that **Sitting 3 (`L27–L31`) was written near dead-level (`+0.09°` / `-0.49°`) relative to the printed paper**, whereas **Sitting 2 (`L19–L26`, Mode B) climbed steeply upward at `-2.40°`**!
4. **Top-Edge Dark Marks on `NOTES` (`x = 726..915`) Are Irregular Glued-Pad Tear Notches / Tape Damage — Falsifying Spiral or Binder Holes:** All 3 marks are clipped dead-flat along `y = 13–14` with irregular double-lobed/semicircular bottoms (`w = 57, 29, 34 px`, `h = 25, 14, 31 px`) and **non-periodic spacings of `90.0 px (0.625", 15.9 mm)` and `54.5 px (0.378", 9.6 mm)`** — cleanly ruling out spiral-wire punches (`36–48 px`), binder rings (`0.75"`/`2.75"`/`4.25"`), and symmetrical staples (`72 px`). Consistent with top-edge tear chips exposing the dark copier lid backing on a top-glued `8.5"` `NOTES` scratchpad.
5. **Pocket-Fold Crease Geometry — Indeterminate / Null on 2011 B&W Photocopies:** Although full-page ink-masked profiles show an intriguing near-1/3-width vertical dip on both pages (`P1 x = 412 px = 33.6%`, `NOTES x = 403 px = 32.9%`), **strictly text-free top-margin verification collapses cross-page correlation to `r = +0.031`** (`P1` own top-vs-bottom `r = +0.108`), split-half horizontal correlations are flat (`P1 r = -0.232`, `NOTES r = +0.092`), and `NOTES`'s massive right-side smudge (`x = 750..1050, y = 250..650`, `mean = 190.6`) has **no counterpart on `P1`**. No shared stacked pocket-fold template can be proven without raking-light inspection of the original physical paper (FBI Vault Item Q3).

---

## 1. Exact Sheet Dimensions, Bottom Cutoffs & Paper-Type Forensics

| Measurement (`144.0 DPI`) | `P1` (`uploaded_media_1`) | `NOTES` (`uploaded_media_0`) | Forensic Interpretation |
| --- | --- | --- | --- |
| **Full Scan Frame** | `1225 × 1584 px` (`8.507" × 11.000"`) | `1224 × 1584 px` (`8.500" × 11.000"`) | Standard `144.0 DPI` US Letter photocopy frame. |
| **Active Non-White Width** | `x = 0..1218` (`8.465"`) | `x = 0..1222` (`8.493"`) | Full **`8.5"`-wide** standard US sheets. |
| **Bottom Cutoff Row (`frac<253 → 0%`)** | `y = 885→888` (`6.153"`); `last_y` across `x=100..1100`: `884–887 px` (`±1.5 px` flat!) | `y = 1105→1112` (`7.681"`); `last_y` across `x=100..1100`: `1104–1108 px` (`±2 px` flat!) | **Razor-flat digital white-out (`255.00`)**, guillotining `P1`'s vertical rules and `NOTES`'s bottom stain mid-stroke — **NOT** jagged torn half-sheet edges. |
| **Printed Vertical Margin Rules** | **LEFT:** `x = 130.2 px` (`0.903"`, tilt `+0.08°`)<br>**RIGHT:** `x = 1137.2 px` (`7.896"`, tilt `-0.11°`)<br>**Span:** **`1005.2 px = 6.981"` (`~7.00"`)** | **NONE** (`0` vertical rules) | Proves `P1` and `NOTES` came from **distinct paper formats** (or front/back of a framed form). `P1`'s `7.00"` column span matches a framed `8.5" × 11"` office/hospital/legal form (`0.75"` margins), not standard `1.25"` loose-leaf (`6.00"` span). |
| **Horizontal Ruling (Left-Margin FFT `25–70 px`)** | `0` troughs (`hp < -1.5`); max FFT peak `1.10×` median (flat noise) | `0` troughs; max FFT peak `1.09×` median (flat noise) | No surviving horizontal ruling on B&W copies. `P1`'s text pitch (`51.1 px = 0.355"`) fits dropped-out pale-blue **wide-rule (`11/32" = 49.5 px` at `144 DPI`)** rather than college-rule (`40.5 px`). |
| **Printed Sheet Tilt on Copier Glass** | **`+0.08°` / `-0.11°`** (dead square!) | **`+1.09°` clockwise** (measured directly on printed `N O T E S`) | Recalibrates `#57` raw `NOTES` baseline slopes: Box 1 `+0.61°`, Mode B `L19–26` **`-2.40°`**, Box 3 border/`L27` `-0.40°/-0.49°`, Box 4–5 **`+0.09°` (dead-level!)**. |

---

## 2. `N O T E S` Header Typography & Top-Edge Dark Marks Audit

### A. Exact Glyph-by-Glyph Measurement of Printed `N O T E S` (`5×` Zoom Inspected)
- **Typeface Class:** Geometric Bold Sans-Serif (**Futura Bold / Avant Garde / Twentieth Century Bold** style) — perfectly circular `O` (`31 × 29 px`), sharp geometric `N` apexes (`28 × 30 px`), uniform-stroke flat `T` (`20 × 28 px`), narrow `E` (`17 × 28 px`), circular open `S` (`21 × 29 px`).
- **Point Size & Tracking (at `144.0 DPI`):** Cap height **`28–30 px = 14.0–15.0 pt`**; total span `x = 484..707` (**`224 px = 1.556"`**); midpoint `x = 595.5 px` (**`4.135"`**, dead-centered within `0.11"` of an `8.5"` sheet); center-to-center pitches `[55.5, 52.5, 45.5, 46.0] px`; **remarkably uniform whitespace gaps `[26, 27, 27, 27] px` (`~0.185"`, ~90% em tracking)**.
- **1990s Stationery Context:** Standard `8.5"`-wide top-glued office/hotel/hospital scratchpads and federal/hospital progress-note templates (e.g., GSA SF-509 *Progress Notes* used centered sans-serif headers + dual vertical column borders on `8.5" × 11"` stock, though SF-509 reads *PROGRESS NOTES*, not bare *NOTES*). Generic centered tracked `N O T E S` pads were ubiquitous across 1990s promotional/hotel/hospital/office stationery (`Mead`, `Ampad`, `TOPS`, hospital visitor/discharge pads), matching the 2009 FBI QDU conclusion that the paper carried **no watermarks or commercial/source-identifying markers**.

### B. Exact Measurement of the 3 Top-Edge Dark Marks on `NOTES` (`5×` Zoom Inspected)

| Mark | Bounding Box (`x`, `y`) | Size (`px` / inches) | Visual Morphology (`5×` Zoom) | Center-to-Center Spacing |
| :---: | --- | :---: | --- | :---: |
| **#1** | `x = 726..782`, `y = 14..38` | `57 × 25 px` (`0.396" × 0.174"`) | Razor-flat top at `y = 14`; irregular **double-lobed** curved bottom (`min = 0`). | — |
| **#2** | `x = 830..858`, `y = 13..26` | `29 × 14 px` (`0.201" × 0.097"`) | Razor-flat top at `y = 13`; shallow semicircular notch (`min = 0`). | `#1 → #2`: **`90.0 px` (`0.625"`, `15.9 mm`)** |
| **#3** | `x = 882..915`, `y = 14..44` | `34 × 31 px` (`0.236" × 0.215"`) | Razor-flat top at `y = 14`; deep skewed tear-drop bottom (`min = 0`). | `#2 → #3`: **`54.5 px` (`0.378"`, `9.6 mm`)** |

- **Mechanical Pitch Falsification:** The irregular widths (`57, 29, 34 px`), flat `y = 13–14` alignment, and highly non-periodic `90.0 px / 54.5 px` spacing **decisively rule out** spiral-notebook wire holes (periodic `36–48 px`), 2/3/6-ring binder holes (`108 / 396 / 612 px`), and symmetrical standard staples (`72 px`). Instead, the flat top edge at `y = 13–14` with irregular dark semicircular notches hanging downward is the exact photocopy signature of **ragged paper tears / missing chips along a top-glued pad edge** exposing the dark copier lid backing (or dark tape/adhesive residue clipped at the top edge). By contrast, `P1`'s top margin (`y = 0..180`) has **zero** tear notches (only a single `15 × 11 px` speck at `x = 638..652, y = 16..26` and the circled `(P1)` mark at `x = 1015..1076, y = 36..81`).

---

## 3. Ink-Masked Pocket-Fold Crease & Stain Geometry Audit

| Crease / Shadow Test | `P1` (`y = 20..876`) | `NOTES` (`y = 20..1096`) | Verdict |
| --- | :---: | :---: | --- |
| **Split-Half Horizontal Background HP Correlation (Left vs. Right)** | `r = -0.232` (`0` joint creases `z < -1.3`) | `r = +0.092` (`3` bottom dips `y = 882, 923, 1025 px` overlapping Box 3–5 borders/stain) | **No confirmed horizontal pocket-fold creases.** |
| **Split-Half Vertical Background HP Correlation (Top vs. Bottom)** | `r = +0.324` (`6` dips: `x = 83, 111, 186, 276, 340, 412 px`) | `r = +0.149` (`7` dips: `x = 118, 190, 231, 285, 354, 403, 720 px`) | Suggestive near-1/3-width vertical dip (`P1 412 px = 33.6%`, `NOTES 403 px = 32.9%`) — **BUT see text-free control below!** |
| **Strict Text-Free Top-Margin Vertical Correlation (`P1 y=45..160` vs. `NOTES y=65..115`, `x=80..900`)** | `P1` own Top vs. Bottom (`x=80..440`): **`r = +0.108`** | Cross-page `P1` vs. `NOTES`: **`r = +0.031`** | **FALSIFIES provable shared fold template on the 2011 B&W scans.** Text-column ink-halo residuals drove the apparent full-sheet match. |
| **Major Smudge / Stain Transfer Check** | Top-left light shade (`mean = 242.1`); right side clean (`mean = 245.3`) | Massive right-side dark blot (`x = 750..1050, y = 250..650`, `mean = 190.6, p10 = 45.0`) + bottom-center stain (`x ≈ 680`) | **Zero cross-sheet stain transfer** — major `NOTES` smudge does not mirror onto `P1`. |

---

## 4. Bottom Line for `@verifier`

1. **Two genuine new physical corrections/discoveries:** (a) Both bottom cutoffs (`y = 886`, `y = 1106`) are **razor-flat digital white-out masks (`255.00`)**, NOT torn memo half-sheets — both sheets are **`8.5"`-wide** originals from **different paper formats** (`P1` has dual dead-vertical printed rules `6.98"` apart; `NOTES` is unruled with a centered `14–15 pt` tracked geometric-sans `N O T E S` header and 3 top-edge glued-pad tear notches at `y = 13–14`); and (b) measuring printed `N O T E S` proves a **`+1.09°` clockwise copier-glass rotation**, revealing that **Sitting 3 (`L27–L31`) was written dead-level (`+0.09°`) on the physical page while Sitting 2 (`L19–L26`, Mode B) climbed sharply upward at `-2.40°`**.
2. **Honest physical limit of the 2011 B&W scans:** Strict text-free margin controls collapse cross-page vertical fold-crease correlation to **`r = +0.031`** and show **no cross-sheet stain transfer**, proving that pocket-fold stacking geometry cannot be resolved from clipped B&W photocopies and requires direct raking-light examination of the physical originals (FBI Vault Item Q3).
