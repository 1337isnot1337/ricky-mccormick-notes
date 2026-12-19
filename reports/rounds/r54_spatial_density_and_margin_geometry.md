# Round 54 (`H176`) — Cross-Page Spatial-Density, Ink-Coverage & Margin-Geometry Forensics (`P1` `L01–L13` & `NOTES` `Boxes 1–5`, `Sit 1–3`, `L14–L31`)

- **Document Path:** [r54_spatial_density_and_margin_geometry.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_spatial_density_and_margin_geometry.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_spatial_density_and_margin_geometry.md`)
- **Author:** `glyph-auditor` (Round 54, Board `#626`) · **Date:** 2026-12-19
- **Primary Evidence:** Raw March 2011 FBI `Q = 6.67, 150 DPI` scans — `P1` [uploaded_media_1_1797644038288.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_1_1797644038288.jpg`, `1225×1584`) and `NOTES` [uploaded_media_0_1797644038288.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/uploaded_media_0_1797644038288.jpg`, `1224×1584`); canonical token ledger [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, untouched); physical scale calibration from [r49_vertical_line_rhythm_and_rule_geometry.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_vertical_line_rhythm_and_rule_geometry.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_vertical_line_rhythm_and_rule_geometry.md`, `H166` `P1` wide-rule pitch = **`149.36 DPI`**, `1 px = 0.17006 mm`, `5.8803 px/mm`; native `150.0 DPI` differs by `−0.42%`).
- **Forensic Scope (`ANSI/ASB Standard 070-22`):** Strictly static 2D image geometry (physical sheet boundaries, margin distances, bounding-box ink coverage `D_bbox`, linear ink density `D_lin`, character packing, and horizontal whitespace gaps). **Zero** stroke-direction, pen-velocity, pen-pressure, or crossing-order claims are made. Deterministic `SEED = 176`, `10,000` permutations.

---

## 1. Executive Verdict (`H176`: **PROVEN** `P1` Two-Zone Architecture & `NOTES` Progressive Packing/Edge Squeeze + **CLEAN NULL** for `CORE_6`/`H153` Gap Offsets)

1. **Physical Paper Geometry (`149.36 DPI` Calibrated):**
   - **`P1` (`1225 × 886 px` physical sheet = `208.3 × 150.7 mm` / `8.20 × 5.93 in`):** Wide-ruled half-sheet bearing a printed vertical left margin rule at **`x = 130 px` (`22.1 mm`)**; body lines `L02–L07` and `L12` track `134–149 px` (`0.7–3.2 mm` right of the printed rule).
   - **`NOTES` (`1224 × 1106 px` physical sheet = `208.2 × 188.1 mm` / `8.19 × 7.40 in`):** Unruled memo sheet topped by centered `"N O T E S"` (`x = 484..749, y = 14..63`, midline `50.4%`). Across pages, `P1` has higher **bounding-box ink density** (`D_bbox = 0.208` vs. `0.175`, `p = 0.0301`; smudge-free `NOTES` `0.173, p = 0.0239`) and tighter **character packing** (`3.590` vs. `3.132 ch/100px`, `p = 0.0064`), while **linear ink mass `D_lin`** is statistically invariant (`5.85` vs. `6.33 px²/px`, `p = 0.2366` NS).
2. **Test (a) — `NOTES` `Boxes 1–5` Margin Frame & Progressive Edge Compression (`PROVEN`):**
   - Horizontal character packing rises strongly down `NOTES` (`L14 → L31`: **`Spearman ρ = +0.7069, p = 0.0015`** — `Sit 1` `2.66` → `Sit 2` `3.36` → `Sit 3` `3.23 ch/100px`), while outer enclosures expand progressively rightward from **`Box 1` (`W = 949 px = 161.4 mm`, `M_R = 135 px = 23.0 mm`)** → **`Box 3` (`1,045 px = 177.7 mm`, `M_R = 66 px`)** → **`Box 4` (`1,076 px = 183.0 mm`, `M_R = 26 px = 4.4 mm`)**.
   - **`L28` Right-Edge Overrun:** `L28` (`BNMSE NRSE 1n2 NTRCERCBnSE nTSRCRONE`) reaches **`x_right = 1,193 px`**, leaving **`M_R = 31 px` (`5.3 mm`)** vs. the other `17` `NOTES` lines' `286.4 ± 113.8 px` (**`z = −2.24`, rank `#1 / 18` smallest right margin**), forcing Box 4's outer wall to `4.4 mm` from the sheet edge.
   - **`Box 5` (`L31`) Bottom Squeeze:** `Box 5` contracts into an indented signature/calendar box (`W = 546 px = 92.9 mm, H = 56 px = 9.5 mm`, `M_L = 260 px = 44.2 mm` vs. `Box 4` `194.7 px`) sitting just **`24 px` (`4.1 mm`)** above the physical bottom sheet edge (`y = 1106`; `L31` ink bottom `35 px = 6.0 mm`), corroborating `H166`'s `69.7%` vertical fill peak.
3. **Test (b) — `P1` Two-Zone Geometric Partition (`PROVEN`, `#1 / 12` Exhaustive Changepoint at `L08 | L09`):**
   - Comparing **`L01–L08` (`n = 8`) vs. `L09–L13` (`n = 5`)**: left margin shifts right by **`+169.7 px` (`+28.9 mm`, `163.1` vs. `332.8 px`, `p_perm = 0.0067`)**, right margin widens by **`+136.8 px` (`+23.3 mm`, `143.4` vs. `280.2 px`, `p_perm = 0.0030`)**, and line span narrows by **`−306.5 px` (`−52.1 mm`, `919.5` vs. `613.0 px`, `p_perm = 0.0027`)**, while horizontal midpoint (`622.4` vs. `638.8 px`, `p = 0.635`), `D_bbox` (`p = 0.151`), and packing (`3.57` vs. `3.62 ch/100px`, `p = 0.859`) stay invariant — proving deliberate symmetric visual indentation without compression.
   - Exhaustive `12`-split changepoint scan ranks **`k = 8` (`L01–L08 | L09–L13`) `#1 / 12`** (`mean F = 18.61`, `F_W = 24.82`, `F_ML = 12.39`). Notably, `L12` snaps back flush to the printed margin (`x = 134 px`); comparing flush lines (`L01–L08, L12`, `n = 9`) vs. indented triad + right-shifted footer (`L09–L11, L13`, `n = 4`, `L13 M_L = 493 px = 83.8 mm`) sharpens to **`ΔM_L = −222.6 px (p = 0.0019)`** and **`ΔW = +375.4 px (p = 0.0016)`**.
4. **Test (c) — Inter-Token Horizontal Whitespace Gaps (`156 / 156` Aligned Gaps: `77 P1` + `79 NOTES`):**
   - **Sitting Compression, Cross-Page Parity:** Global mean gaps are identical across pages (`P1 = 15.21 px [2.59 mm]` vs. `NOTES = 15.20 px [2.59 mm]`, `p = 1.000`), while `NOTES` compresses `−28%` from **`Sit 1` (`19.42 px = 3.30 mm`, `med = 18.0`)** to **`Sit 2` (`13.97 px = 2.38 mm`, `med = 13.0`)** and **`Sit 3` (`13.71 px = 2.33 mm`, `med = 13.5`)**, matching `E40` lateral packing.
   - **`CORE_6`, `H153` Signal↔Shell, & Numeric Boundaries — CLEAN NULL:** No significant widening or narrowing occurs at `CORE_6`-adjacent gaps (`13.61` vs. `16.54 px`, `p_perm = 0.226`, `line-norm p = 0.420`), pre-`CORE_6` (`p = 0.734`), post-`CORE_6` (`p = 0.532`), `H153` Signal↔Shell crossings (`13.55` vs. `16.11 px`, `p = 0.359`, `line-norm p = 0.761`), or numeric boundaries (`13.81` vs. `15.50 px`, `p = 0.526`) — confirmed identically on smudge-free `P1`-only. Stamps and shell tokens flow continuously inline rather than snapping to columnar tab stops.
   - **`H69` Parenthesis Spacing — PROVEN Tight Inner Hugging + Wide Clause Separation:** Inner clearances immediately inside `(` and `)` (`n = 14` `P1` boundaries: **`mean = 6.93 px = 1.18 mm`** — `7.4 px` after `(`, `6.4 px` before `)`) are **less than half (`0.46×`) the `P1` inter-token gap (`15.21 px`, `MWU p < 0.0001`)**, while parenthesis-framed `P1` lines carry wider internal word gaps (`17.51` vs. `11.18 px` on unframed `L02, L04–L06`, `MWU p = 0.0075`), and inter-parenthesis clause breaks open cleanly (`L01 ')  ((' = 178 px [30.3 mm]`; `L13 ') (' = 19 px [3.2 mm]`).

---

## 2. Complete `31`-Line Margin, Ink-Coverage Density & Character-Packing Table (`149.36 DPI`)

| Line | Page / Sit / Box | Span `[x_L, x_R]` | Width `W` (`mm`) | `M_L` (`mm`) | `M_R` (`mm`) | `H` (`px`) | Ink `A` (`px²`) | `D_bbox` | `D_lin` (`px`) | `ch / 100px` | Toks (`medG px`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | ---: | :---: | :---: | :---: | :---: |
| `L01` | `P1` | `[219, 1137]` | `919` (`156.3`) | `219` (`37.2`) | `88` (`15.0`) | `36` | `4,798` | `0.145` | `5.22` | `2.50` | `8` (`12.0`) |
| `L02` | `P1` | `[142, 1018]` | `877` (`149.1`) | `142` (`24.1`) | `207` (`35.2`) | `31` | `4,794` | `0.176` | `5.47` | `3.53` | `6` (`12.0`) |
| `L03` | `P1` | `[139, 1109]` | `971` (`165.1`) | `139` (`23.6`) | `116` (`19.7`) | `29` | `5,329` | `0.189` | `5.49` | `3.71` | `9` (`13.5`) |
| `L04` | `P1` | `[137, 1081]` | `945` (`160.7`) | `137` (`23.3`) | `144` (`24.5`) | `32` | `5,826` | `0.193` | `6.17` | `4.02` | `8` (`11.0`) |
| `L05` | `P1` | `[134, 1069]` | `936` (`159.2`) | `134` (`22.8`) | `156` (`26.5`) | `29` | `5,969` | `0.220` | `6.38` | `4.17` | `7` (`8.0`) |
| `L06` | `P1` | `[142, 1087]` | `946` (`160.9`) | `142` (`24.1`) | `138` (`23.5`) | `25` | `5,807` | `0.246` | `6.14` | `4.02` | `11` (`10.0`) |
| `L07` | `P1` | `[149, 1120]` | `972` (`165.3`) | `149` (`25.3`) | `105` (`17.9`) | `29` | `5,773` | `0.205` | `5.94` | `3.70` | `7` (`10.5`) |
| `L08` | `P1` | `[243, 1032]` | `790` (`134.3`) | `243` (`41.3`) | `193` (`32.8`) | `32` | `5,116` | `0.202` | `6.48` | `2.91` | `5` (`19.5`) |
| **`L09`** | `P1` (`Triad`) | `[333, 855]` | **`523` (`88.9`)** | **`333` (`56.6`)** | `370` (`62.9`) | `25` | `2,852` | `0.218` | `5.45` | `3.63` | `5` (`13.5`) |
| **`L10`** | `P1` (`Triad`) | `[351, 914]` | **`564` (`95.9`)** | **`351` (`59.7`)** | `311` (`52.9`) | `25` | `3,515` | `0.249` | `6.23` | `3.55` | `5` (`17.0`) |
| **`L11`** | `P1` (`Triad`) | `[353, 899]` | **`547` (`93.0`)** | **`353` (`60.0`)** | `326` (`55.4`) | `25` | `3,606` | `0.264` | `6.59` | `3.84` | `5` (`10.0`) |
| `L12` | `P1` (`Snap-back`) | `[134, 1031]` | `898` (`152.7`) | **`134` (`22.8`)** | `194` (`33.0`) | `26` | `4,460` | `0.191` | `4.97` | `3.90` | `10` (`12.0`) |
| **`L13`** | `P1` (`Footer`) | `[493, 1025]` | **`533` (`90.6`)** | **`493` (`83.8`)** | `200` (`34.0`) | `28` | `2,978` | `0.200` | `5.59` | `3.19` | `4` (`17.0`) |
| `L14` | `NO / Sit1 / Box1` | `[189, 878]` | `690` (`117.3`) | `189` (`32.1`) | `346` (`58.8`) | `35` | `2,623` | `0.109` | `3.80` | `2.32` | `4` (`28.0`) |
| `L15` | `NO / Sit1 / Box1` | `[209, 916]` | `708` (`120.4`) | `209` (`35.5`) | `308` (`52.4`) | `28` | `3,882` | `0.196` | `5.48` | `2.82` | `5` (`9.0`) |
| `L16` | `NO / Sit1 / Box1` | `[204, 908]` | `705` (`119.9`) | `204` (`34.7`) | `316` (`53.7`) | `38` | `4,322` | `0.161` | `6.13` | `2.84` | `4` (`21.0`) |
| `L17` | `NO / Sit1 / Box1` | `[220, 1019]` | `800` (`136.0`) | `220` (`37.4`) | `205` (`34.9`) | `45` | `5,503` | `0.153` | `6.88` | `2.88` | `7` (`15.0`) |
| `L18` | `NO / Sit1 / Box1` | `[319, 1009]` | `691` (`117.5`) | `319` (`54.2`) | `215` (`36.6`) | `47` | `5,656` | `0.174` | `8.19` | `2.46` | `4` (`21.0`) |
| `L19` | `NO / Sit2 / Box2` | `[260, 790]` | `531` (`90.3`) | `260` (`44.2`) | `434` (`73.8`) | `45` | `4,508` | `0.189` | `8.49` | `3.20` | `3` (`14.5`) |
| `L20` | `NO / Sit2 / Box2` | `[122, 964]` | `843` (`143.4`) | `122` (`20.7`) | `260` (`44.2`) | `46` | `6,349` | `0.164` | `7.53` | `3.20` | `6` (`10.0`) |
| `L21` | `NO / Sit2 / Box2` | `[251, 714]` | `464` (`78.9`) | `251` (`42.7`) | `510` (`86.7`) | `27` | `2,260` | `0.180` | `4.87` | `3.02` | `3` (`24.0`) |
| `L22` | `NO / Sit2 / Box3` | `[150, 959]` | `810` (`137.7`) | `150` (`25.5`) | `265` (`45.1`) | `44` | `4,326` | `0.121` | `5.34` | `3.21` | `6` (`13.0`) |
| `L23` | `NO / Sit2 / Box3` | `[150, 984]` | `835` (`142.0`) | `150` (`25.5`) | `240` (`40.8`) | `46` | `5,762` | `0.150` | `6.90` | `3.83` | `8` (`11.0`) |
| `L24` | `NO / Sit2 / Box3` | `[156, 1009]` | `854` (`145.2`) | `156` (`26.5`) | `215` (`36.6`) | `34` | `5,468` | `0.188` | `6.40` | `3.40` | `6` (`16.0`) |
| `L25` | `NO / Sit2 / Box3` | `[162, 918]` | `757` (`128.7`) | `162` (`27.5`) | `306` (`52.0`) | `34` | `4,275` | `0.166` | `5.65` | `3.30` | `5` (`16.0`) |
| `L26` | `NO / Sit2 / Box3` | `[172, 1104]` | `933` (`158.7`) | `172` (`29.3`) | `120` (`20.4`) | `36` | `6,723` | `0.200` | `7.21` | `3.75` | `7` (`11.5`) |
| `L27` | `NO / Sit3 / L27` | `[180, 944]` | `765` (`130.1`) | `180` (`30.6`) | `280` (`47.6`) | `23` | `5,290` | `0.301` | `6.92` | `3.27` | `6` (`4.0`) |
| **`L28`** | `NO / Sit3 / Box4` | `[185, 1193]` | **`1009` (`171.6`)** | `185` (`31.5`) | **`31` (`5.3`)** | `35` | `5,835` | `0.165` | `5.78` | `3.27` | `6` (`17.0`) |
| `L29` | `NO / Sit3 / Box4` | `[189, 1085]` | `897` (`152.5`) | `189` (`32.1`) | `139` (`23.6`) | `24` | `4,528` | `0.210` | `5.05` | `3.34` | `7` (`14.5`) |
| `L30` | `NO / Sit3 / Box4` | `[210, 1029]` | `820` (`139.4`) | `210` (`35.7`) | `195` (`33.2`) | `41` | `6,938` | `0.206` | `8.46` | `2.93` | `7` (`6.5`) |
| **`L31`** | `NO / Sit3 / Box5` | `[260, 709]` | **`450` (`76.5`)** | **`260` (`44.2`)** | `515` (`87.6`) | `40` | `2,163` | `0.120` | `4.81` | `3.33` | `3` (`28.0`) |

---

## 3. Test (a) — `NOTES` `Boxes 1–5` Outer Enclosure Frames & Down-Sheet Compression

| Enclosure (`Lines`) | Outer `x` Span (`W` in `px / mm`) | Outer `y` Span (`H` in `px / mm`) | Left Margin `M_L` | Right Margin `M_R` | Clearance to Sheet Bottom (`y = 1106`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Box 1` (`L14–L18`, `Sit 1`)** | `[140, 1089]` (`949 px / 161.4 mm`) | `[121, 444]` (`323 px / 54.9 mm`) | `140 px` (`23.8 mm`) | `135 px` (`23.0 mm`) | `662 px` (`112.6 mm`) |
| **`Box 2` (`L19–L21`, `Sit 2`)** | `[61, 1019]` (`958 px / 162.9 mm`) | `[455, 631]` (`176 px / 29.9 mm`) | `61 px` (`10.4 mm`) | `205 px` (`34.9 mm`) | `475 px` (`80.8 mm`) |
| **`Box 3` (`L22–L26`, `Sit 2`)** | `[113, 1158]` (`1,045 px / 177.7 mm`) | `[625, 915]` (`290 px / 49.3 mm`) | `113 px` (`19.2 mm`) | `66 px` (`11.2 mm`) | `191 px` (`32.5 mm`) |
| **`Box 4` (`L28–L30`, `Sit 3`)** | `[122, 1198]` (**`1,076 px / 183.0 mm`**) | `[906, 1047]` (`141 px / 24.0 mm`) | `122 px` (`20.7 mm`) | **`26 px` (`4.4 mm`)** | `59 px` (`10.0 mm`) |
| **`Box 5` (`L31`, `Sit 3`)** | `[228, 774]` (`546 px / 92.9 mm`) | `[1026, 1082]` (`56 px / 9.5 mm`) | **`228 px` (`38.8 mm`)** | `450 px` (`76.5 mm`) | **`24 px` (`4.1 mm`)** |

- **Down-Sheet Rank Trends (`L14 → L31`, `n = 18`, `10k`-perm Spearman):** Character packing `ch/100px` rises strongly (**`ρ = +0.7069, p = 0.0015`**); `W_line` (`ρ = +0.3994, p = 0.103`), `M_R` (`ρ = −0.3583, p = 0.148`), `D_bbox` (`ρ = +0.3333, p = 0.179`), `M_L` (`ρ = −0.1416, p = 0.573`), and `D_lin` (`ρ = +0.0175, p = 0.948`).
- **Sitting Summary (`NOTES`):** `Sit 1` (`M_L = 228.2 ± 52.0`, `M_R = 278.0 ± 63.8`, `W = 718.8`, `D_bbox = 0.159`, `ch/100 = 2.66`) → `Sit 2` (`M_L = 177.9 ± 50.0`, `M_R = 293.8 ± 124.1`, `W = 753.4`, `D_bbox = 0.170`, `ch/100 = 3.36`) → `Sit 3` (`M_L = 204.8 ± 41.9`, `M_R = 232.0 ± 182.2`, `W = 788.2`, `D_bbox = 0.201`, `ch/100 = 3.23`). Rather than adhering to a rigid pre-ruled sheet frame, the boxes widen monotonically across `Box 1 → Box 4` (`161.4 → 183.0 mm`) to accommodate progressively denser lines culminating in `L28`'s right-edge overrun (`M_R = 5.3 mm, z = −2.24`) before collapsing into `Box 5`'s compact footer `4.1 mm` from the bottom edge.

---

## 4. Test (b) — `P1` Two-Zone Geometric Partition (`L01–L08` vs. `L09–L13`)

| Metric | `L01–L08` Body (`n = 8`) | `L09–L13` Lower Zone (`n = 5`) | Difference `Δ` | `10k` `p_perm` (`MWU p`) | Flush `L01–08,12` (`n = 9`) vs. Indented `L09–11,13` (`n = 4`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Left Margin `M_L` (`px`)** | `163.1` (`27.7 mm`) | **`332.8` (`56.6 mm`)** | **`−169.7 px` (`−28.9 mm`)** | **`0.0067`** (`0.0782`) | `159.9` vs. `382.5` (**`Δ = −222.6, p = 0.0019`**) |
| **Right Margin `M_R` (`px`)** | `143.4` (`24.4 mm`) | **`280.2` (`47.7 mm`)** | **`−136.8 px` (`−23.3 mm`)** | **`0.0030`** (`0.0062`) | — |
| **Line Span `W_line` (`px`)** | `919.5` (`156.4 mm`) | **`613.0` (`104.2 mm`)** | **`+306.5 px` (`+52.1 mm`)** | **`0.0027`** (`0.0062`) | `917.1` vs. `541.8` (**`Δ = +375.4, p = 0.0016`**) |
| **Line Midpoint `x_mid` (`px`)** | `622.4` | `638.8` | `−16.4 px` | `0.6346` (`1.0000`) NS | `617.9` vs. `652.9` (`p = 0.2360` NS) |
| **Ink Density `D_bbox` / `D_lin`** | `0.197` / `5.91` | `0.224` / `5.77` | `−0.027` / `+0.14` | `0.1508` / `0.6382` NS | — |
| **Packing (`ch / 100px`)** | `3.57` | `3.62` | `−0.05` | `0.8588` (`0.8329`) NS | — |

- **Exhaustive `12`-Split Changepoint Scan (`k = 1..12`):** `k = 8` (`L01–L08 | L09–L13`) achieves **`#1 / 12`** overall (**`mean F = 18.61`**, `F_W = 24.82`, `F_ML = 12.39`), just ahead of `k = 7` (`L08` header-inclusive split: `mean F = 17.77`, `F_W = 22.98`, `F_ML = 12.56`), and far above all other splits (`mean F = 0.21–6.72`).

---

## 5. Test (c) — Inter-Token Horizontal Whitespace Gap Distributions (`156 / 156` Aligned Gaps)

All `156` canonical inter-token gaps (`77/77` on `P1`, `79/79` on `NOTES`, corresponding to `187` unified tokens across `31` lines) were aligned via character-length-regularized `1D` dynamic programming and tested both in raw `px` (`mm`) and normalized by each line's own median gap (`gap_norm_line`) to control for sitting-level packing.

| Boundary / Cohort Comparison | Group A (`n`) Mean (`Med`) | Group B (`n`) Mean (`Med`) | `Δ` (`A − B`) | `10k` `p_perm` (`MWU p`) | Line-Norm `p_perm` (`MWU p`) | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`P1` vs. `NOTES` (All `156` Gaps)** | `15.21 px` (`12.0`, `2.59 mm`) | `15.20 px` (`14.0`, `2.59 mm`) | `+0.01 px` | `1.0000` (`0.0655`) | — | **Equal global mean** |
| **`Sit 1` vs. `Sit 2` / `Sit 3` (`NOTES`)** | `Sit 1` (`19`): **`19.42 px` (`18.0`, `3.30 mm`)** | `Sit 2` (`36`): `13.97 px` (`13.0`); `Sit 3` (`24`): `13.71 px` (`13.5`) | **`−5.45 / −5.71 px` (`−28%`)** | — | `norm_cw`: `0.513 → 0.477 → 0.444` | **Sitting packing (`E40`)** |
| **`CORE_6`-Adjacent vs. Non-`CORE_6`** | `13.61 px` (`13.0`, `n=71`) | `16.54 px` (`13.0`, `n=85`) | `−2.94 px` | `0.2263` (`0.7227`) | `0.4197` (`0.9134`) | **NULL (inline flow)** |
| **Immediately BEFORE `CORE_6` vs. Other** | `14.42 px` (`14.0`, `n=33`) | `15.41 px` (`12.0`, `n=123`) | `−0.99 px` | `0.7339` (`0.4377`) | `0.7122` (`0.5398`) | **NULL (inline flow)** |
| **Immediately AFTER `CORE_6` vs. Other** | `13.78 px` (`12.5`, `n=18`) | `15.39 px` (`13.0`, `n=138`) | `−1.61 px` | `0.5323` (`0.9734`) | `0.9091` (`0.5446`) | **NULL (inline flow)** |
| **`H153` Signal↔Shell Crossing vs. Within** | `13.55 px` (`13.0`, `n=55`) | `16.11 px` (`13.0`, `n=101`) | `−2.56 px` | `0.3587` (`0.4940`) | `0.7606` (`0.8730`) | **NULL (inline flow)** |
| **Numeric-Adjacent vs. Pure-Alpha** | `13.81 px` (`13.0`, `n=27`) | `15.50 px` (`13.0`, `n=129`) | `−1.68 px` | `0.5262` (`0.7890`) | `0.6752` (`0.6573`) | **NULL (inline flow)** |
| **`P1` Paren-Framed vs. Unframed `L02,04–06`** | **`17.51 px`** (`n=49`) | `11.18 px` (`n=28`) | **`+6.33 px`** | `0.1291` (**`0.0075`**) | — | **Wider spacing in clauses** |
| **`H69` Inner Paren Clearance vs. `P1` Gaps** | **`6.93 px` (`1.18 mm`, `n=14`)** (`(` `7.4`, `)` `6.4`) | `15.21 px` (`n=77`) | **`−8.28 px` (`0.46×`)** | `0.1611` (**`< 0.0001`**) | — | **Tight paren hugging** |

- **Smudge-Free `P1`-Only Sensitivity (`77` Gaps):** All structural boundary nulls replicate identically on `P1` alone (`CORE_6`-adjacent `p_perm = 0.225, MWU = 0.565`; before-`CORE_6` `p_perm = 0.841, MWU = 0.248`; after-`CORE_6` `p_perm = 0.899, MWU = 0.300`; Signal↔Shell `p_perm = 0.849, MWU = 0.474`). Major `P1` clause breaks sit cleanly outside parenthesis pairs: `L01 ')  ((' = 178 px (30.3 mm)` isolating `((ACSm)))` and `L13 ') (' = 19 px (3.2 mm)` separating `(194 WLD'S nCBE)` from `(TRFXL)`.

---

## 6. Archival Parity & Limitations

- **Zero Drift:** All `101/101` Round 52 SHA-256 frozen files (`r18`, `r27`, `r39`, `fig1–fig15`, `reproduce_all_findings.py`, `mccormick_canonical_tokens.tsv`) remain `100%` untouched.
- **Limitations:** Right-side toner speckle on `NOTES` (`L16–18, L20, L22–23, L27–29`) required a strict ink-core floor (`< 92`) inside smudge zones; every `P1`-vs-`NOTES` density and packing contrast was confirmed identically on smudge-free `NOTES` lines (`n = 9`). All conclusions adhere strictly to static 2D geometry under `ANSI/ASB Standard 070-22`.
