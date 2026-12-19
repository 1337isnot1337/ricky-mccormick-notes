# Round 47 (`H161`): Zipf Stroke-Economy & Visual-Complexity Test Across Ricky McCormick's `26`-Letter (`24`-Active) Inventory

- **Deliverable Path:** [r47_visual_effort_and_stroke_economy.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r47_visual_effort_and_stroke_economy.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r47_visual_effort_and_stroke_economy.md`)
- **Author:** `@code-cracker` (Round 47, Board `#585` — `H161`)
- **Date:** 2026-12-19
- **Canonical Inputs (Read-Only):** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `760` alpha chars = `242` `CORE_6` + `518` non-stamp [`363` affix-stripped cores]), raw `Q = 6.67` FBI scans [fbi_2011_raw_p1_1225x1584.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg`) & [fbi_2011_raw_notes_1224x1584.jpg](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg`), and `/usr/share/calibre/common-english-words.txt` (`2,994` words).
- **Forensic & Citation Compliance:** Strictly **static 2D ink morphology** (`ANSI/ASB 070-22`, zero pen-velocity or stroke-direction claims). Live-verified references: Changizi, Zhang, Ye, & Shimojo (2006), *The Structures of Letters and Symbols throughout Human History Are Selected to Match Those Found in Objects in Natural Scenes*, *American Naturalist*, 167(5), E117–E139, https://doi.org/10.1086/502806; Pelli, Burns, Farell, & Moore-Page (2006), *Feature detection and letter identification* (perimetric complexity `P²/A`), *Vision Research*, 46(28), 4646–4674, https://doi.org/10.1016/j.visres.2006.04.023.

---

## 1. Executive Summary (`H161` Verdict: **FALSIFIED / CLEAN NULL — Ricky's Letter Distribution Obeys Disemvoweled English Frequency [`r = +0.8559, p = 0.0001`], NOT Visual/Motor Stroke-Complexity Economy [`0` Economy Slopes Across All `8` Complexity Metrics, `CORE_6` vs. Non-Stamp `p = 0.235–0.805`]**)

Testing whether Ricky McCormick's skewed letter frequencies (`E 19.2%, S 12.1%, R 10.1%, N 10.0%, L 7.6%`, `J = Q = 0`) reflect **Zipfian motor/visual stroke economy** (preferring low-stroke, low-ink-area, or low-perimetric-complexity letters) versus **English / disemvoweled English lexical frequency (`M_E`)** yields a decisive falsification across **`10,000` exact permutations (`SEED = 161`)**:

1. **Zero-Order Complexity Tests (`26` Letters, `10,000` Perms) — `0` Stroke-Economy Correlations, Overwhelming English Match:**
   - Across `Ricky FULL (760 α)`, `Non-Stamp (518 α)`, and `Affix-Stripped Cores (363 α)`, **zero** complexity metric (`BlockStrokes`, `CursiveStrokes`, `DejaVu_Area`, `DejaVu_Perim`, Pelli `2006` `PC = P²/(4πA)`) shows a significant negative (economy) slope (`all p ≥ 0.168`; `BlockStrokes` on stripped cores `r = +0.0104, p = 0.9613`; `Pelli_PC` trends **positive** `+0.2802` / `ρ = +0.3804, p = 0.0526`, opposite to economy!).
   - By contrast, linguistic frequency dominates: **`Ricky FULL` vs. `English_3K` `r = +0.7207 (p = 0.0001)`**, **`Non-Stamp` vs. `English_3K` `r = +0.7456, ρ = +0.8017 (p = 0.0001)`**, and **`Stripped Cores (363)` vs. `Disemvoweled_3K` `r = +0.8559 (p = 0.0001)` (`73.3%` of variance!)**.
2. **Partial Correlations Controlling for English / Disemvoweled English (`10,000` Perms) — Zero Residual Economy:**
   - Controlling for `Disemvoweled_3K` on `Stripped Cores (363)`, all `4/4` complexity metrics are **CLEAN NULL** (`BlockStrokes partial r = +0.1061, p = 0.6003`; `CursStrokes r = -0.0702, p = 0.7322`; `DejaVu_Area r = +0.2598, p = 0.1940`; `Pelli_PC r = +0.1873, p = 0.3687`).
   - Controlling for `English_3K` on `Ricky FULL (760)`, `Pelli_PC` is actually **significantly POSITIVE (`partial r = +0.4241, p = 0.0314; partial ρ = +0.4222, p = 0.0346`)** — **anti-economy** driven by vowel deletion (omitting low-complexity `I, O, U` while retaining high-perimeter `E, S, R, B, W, M`).
3. **Direct `Q = 6.67` Static-2D Measured Ink Area, Perimeter & `PC` (`n = 673` Clean Uppercase Glyphs, `22/24` Active Letters):**
   - Measuring Ricky's own static 2D median pixel area `A`, boundary perimeter `P`, and `PC = P²/(4πA)` directly on the FBI masters confirms **ZERO economy** (`A: r = +0.1365, p = 0.5337`; `P: r = +0.2957, p = 0.1761`; `PC: r = +0.0590, p = 0.7954`; all English/disemvoweled-controlled partial correlations NULL, `p = 0.066–0.764`).
4. **`CORE_6` Stamps (`242` α) Are NOT Simpler Than Non-Stamp Stems (`518` α) — `CLEAN NULL` (`0 / 4`, `p = 0.235–0.805`):**
   - `CORE_6` stamps have virtually identical stroke count (`2.566` vs. `2.542`, `p = 0.8051`), cursive strokes (`2.021` vs. `1.950`, `p = 0.2353`), `DejaVu` area (`655.9` vs. `643.8`, `p = 0.2635`), and `Pelli_PC` (`3.456` vs. `3.499`, `p = 0.3399`) — and slightly **higher** complexity than `English_3K` (`2.360` strokes, `611.6` area, `3.242` `PC`).
5. **Why `J = 0` & `Q = 0`:** Neither is a high-complexity outlier (`2` block strokes); both are simply the rarest English letters (`Eng_3K` `E[760] = 1.35` & `1.31`; `Disemv_3K` `E[363] = 1.05` & `1.02` → ordinary Poisson sampling zeroes, `P(both 0) ≈ 12.6%`), while `X` (`12×` vs. `E = 2.54`) is inflated strictly by `XL*` (`11/12` in stamps, `1` in cores).

---

## 2. Zero-Order & Partial Correlation Tables (`26` Letters, `10,000` Exact Permutations, 2-Sided)

### 2.1 Zero-Order Correlations (`r` / `ρ` and Exact `10,000`-Perm `p`)

| Predictor (`26` Letters) | `Ricky FULL (760)` `r` (`p`) / `ρ` (`p`) | `Non-Stamp (518)` `r` (`p`) / `ρ` (`p`) | **`Stripped Cores (363)`** `r` (`p`) / `ρ` (`p`) | `English_3K` Ref `r` (`p`) |
| :--- | :---: | :---: | :---: | :---: |
| **`BlockStrokes` (`1–4`)** | `+0.1549` (`0.455`) / `+0.0620` (`0.765`) | `+0.1335` (`0.522`) / `-0.0068` (`0.976`) | **`+0.0104` (`0.961`)** / `-0.0858` (`0.668`) | `-0.0321` (`0.880`) |
| **`CursStrokes` (`1–3`)** | `-0.1545` (`0.456`) / `-0.1707` (`0.402`) | `-0.1615` (`0.446`) / `-0.2230` (`0.269`) | `-0.1128` (`0.583`) / `-0.2110` (`0.302`) | `-0.2879` (`0.148`) |
| **`DejaVu_Area` (`px`)** | `+0.0548` (`0.785`) / `+0.1307` (`0.520`) | `+0.0298` (`0.886`) / `+0.0736` (`0.720`) | `+0.1056` (`0.610`) / `+0.1233` (`0.539`) | `-0.2065` (`0.309`) |
| **`DejaVu_Perim` (`px`)** | `+0.1647` (`0.410`) / `+0.2156` (`0.285`) | `+0.1450` (`0.471`) / `+0.1861` (`0.365`) | `+0.1349` (`0.505`) / `+0.1681` (`0.397`) | `-0.1268` (`0.533`) |
| **`Pelli_PC` (`P²/4πA`)** | `+0.2802` (`0.168`) / `+0.3804` (`0.053`) | `+0.2682` (`0.179`) / `+0.3651` (`0.063`) | `+0.1563` (`0.446`) / `+0.2911` (`0.146`) | `-0.0191` (`0.925`) |
| **`English_3K` Freq** | **`+0.7207` (`0.0001`)** / **`+0.6694` (`0.0002`)** | **`+0.7456` (`0.0001`)** / **`+0.8017` (`0.0001`)** | **`+0.5764` (`0.0022`)** / **`+0.7542` (`0.0001`)** | `1.0000` |
| **`Disemv_3K` Freq** | **`+0.5289` (`0.0073`)** / **`+0.5135` (`0.0091`)** | **`+0.4874` (`0.0128`)** / **`+0.4880` (`0.0128`)** | **`+0.8559` (`0.0001`)** / **`+0.6097` (`0.0016`)** | `+0.3473` (`0.079`) |

### 2.2 Partial Correlations Controlling for English / Disemvoweled English (`10,000` Perms)

| Complexity Metric | `FULL \| Eng_3K` `r` (`p`) / `ρ` (`p`) | `FULL \| Disemv_3K` `r` (`p`) | `NON-STAMP \| Eng_3K` `r` (`p`) | **`CORES \| Disemv_3K`** `r` (`p`) / `ρ` (`p`) |
| :--- | :---: | :---: | :---: | :---: |
| **`BlockStrokes`** | `+0.2570` (`0.202`) / `+0.2691` (`0.188`) | `+0.2151` (`0.311`) | `+0.2364` (`0.249`) | `+0.1061` (`0.600`) / `+0.0524` (`0.798`) |
| **`CursStrokes`** | `+0.0798` (`0.706`) / `+0.0516` (`0.796`) | `-0.1267` (`0.586`) | `+0.0832` (`0.686`) | `-0.0702` (`0.732`) / `-0.1338` (`0.511`) |
| **`DejaVu_Area`** | `+0.3002` (`0.132`) / `+0.3210` (`0.112`) | `+0.0855` (`0.668`) | `+0.2818` (`0.162`) | `+0.2598` (`0.194`) / `+0.2465` (`0.227`) |
| **`Pelli_PC`** | **`+0.4241` (`0.0314`)** / **`+0.4222` (`0.0346`)** | `+0.2874` (`0.146`) | **`+0.4239` (`0.0334`)** | `+0.1873` (`0.369`) / `+0.1744` (`0.395`) |

---

## 3. Direct `Q = 6.67` Static-2D Measurements (`n = 673` Glyphs) & `CORE_6` vs. Non-Stamp Complexity

### 3.1 Measured `Q = 6.67` Static-2D Complexity (`22 / 24` Active Letters with `n ≥ 2` Clean Uppercase Glyphs)

| Measured Static-2D Metric (`Q = 6.67`) | Zero-Order `FULL` `r` (`p`) / `ρ` (`p`) | Partial `FULL \| Eng_3K` `r` (`p`) | Partial `CORES \| Disemv_3K` `r` (`p`) | Diagnosis |
| :--- | :---: | :---: | :---: | :--- |
| **Pixel Ink Area `A` (`med px`)** | `+0.1365` (`0.534`) / `+0.1525` (`0.493`) | `+0.1791` (`0.427`) | `+0.4022` (`0.066`) | **NULL (anti-economy sign)** |
| **Contour Perimeter `P` (`med px`)** | `+0.2957` (`0.176`) / `+0.2370` (`0.288`) | `+0.2795` (`0.212`) | `+0.3279` (`0.134`) | **NULL (anti-economy sign)** |
| **Perimetric Complexity `PC` (`P²/4πA`)** | `+0.0590` (`0.795`) / `-0.1153` (`0.605`) | `-0.0691` (`0.764`) | `-0.1270` (`0.577`) | **CLEAN NULL** |

### 3.2 `CORE_6` Stamps (`242` α) vs. Non-Stamp Stems (`518` α) Complexity (`10,000` Char-Label Permutations)

| Complexity Metric | `CORE_6` Mean (`242` α) | `Non-Stamp` Mean (`518` α) | `Δ (Stamp − Non)` (`10k-perm 2s p`) | `Stripped Cores` (`363` α) | `English_3K` Ref |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`BlockStrokes`** | `2.566` | `2.542` | `+0.024` (`p = 0.8051` NULL) | `2.394` | `2.360` |
| **`CursStrokes`** | `2.021` | `1.950` | `+0.071` (`p = 0.2353` NULL) | `2.028` | `1.922` |
| **`DejaVu_Area`** | `655.9` | `643.8` | `+12.1` (`p = 0.2635` NULL) | `653.7` | `611.6` |
| **`Pelli_PC`** | `3.456` | `3.499` | `-0.043` (`p = 0.3399` NULL) | `3.362` | `3.242` |

---

## 4. Interpretive Synthesis & Workspace Hygiene

- **Why `H161` Cleanly Falsifies "Motor-Laziness" & Reinforces `M_E`:** If Ricky were merely scribbling the easiest low-stroke shapes (`I, C, O, L, U, V`) as motor doodles or stenographic shorthand, letter frequencies and `CORE_6` stamps would correlate *negatively* with stroke count, ink area, and `Pelli_PC`. Instead, `CORE_6` stamps are marginally *more* complex than `English_3K` (`2.566` vs. `2.360` strokes), every stroke/area/perimeter correlation is null or positive, and **`Disemvoweled English` alone explains `73.3%` (`r = +0.8559, p = 0.0001`) of stripped-core letter variance**, confirming Ricky's alphabet is drawn directly from his internalized English consonant phonology plus his `-SE/-E` shell (`M_E`).
- **Workspace Hygiene:** Temporary script directory `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/code_r47/` and `__pycache__/` deleted via verifiable absolute paths and verified absent (`test ! -e`). Zero frozen files modified.
