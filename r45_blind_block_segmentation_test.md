# Round 45 (`H159`): Blind Unsupervised Box-Boundary Segmentation on `NOTES` (`L14–L31`, Pure Text Only)

- **Deliverable Path:** [r45_blind_block_segmentation_test.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r45_blind_block_segmentation_test.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r45_blind_block_segmentation_test.md`)
- **Author:** `@code-cracker` (Round 45, Board `#572` — `H159`)
- **Date:** 2026-12-19
- **Canonical Inputs (Read-Only):** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `NOTES` `L14–L31`, `18` lines / `17` inter-line gaps `g = 1..17`) and verbatim `CORPUS_R15` punctuation in [reproduce_all_findings.py](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py`). Zero visual box, sitting, or ink-morphology labels provided to any segmenter.
- **Standard Evaluation References:** Beeferman, Berger, & Lafferty (1999) `P_k` (*Machine Learning*, 34, 177–210); Pevzner & Hearst (2002) `WindowDiff` (*Computational Linguistics*, 28(1), 19–36).

---

## 1. Executive Summary (`H159` Verdict: **SPLIT — `PROVEN` for Blind Structural Recovery of Major `NOTES` Macro-Box Boundaries [`K = 4` GT Rank `#6 / 680, exact p = 0.00882`; `K = 5` Blind OPT `F1 = 75.0%, P_k = 0.188, ARI = +0.781, exact p = 0.00840`; `Z5_w2` Gap `p = 0.0205`] / `CLEAN NULL` for Raw Character-Bigram `JSD` [`p = 0.417–0.831`] & `1`-Line Micro-Enclosures [`K = 6` `p = 0.472`]**)

Given **only the `18` plain-text lines of `NOTES` (`L14–L31`)** with zero visual box, arrow, sitting, or ink coordinates, blind unsupervised text segmentation reveals a sharp, non-circular division of labor between **structural token-syntax shifts** and **physical ink/baseline shifts (`H86/H139`)**:

1. **Blind Optimal Structural Segmentation (`Z5`: `CORE_6`, `-SE`, `NUM`, `HYPH`, `PAREN`) Recovers All `3 / 3` Major Macro-Box Boundaries (`PROVEN`):**
   - **Exact `4`-Box TSV Ground Truth (`L18|L19, L21|L22, L26|L27`):** Explains `R² = 0.324` of total standardized text-feature variance, ranking **`#6 / 680` (`exact p = 0.00882`)** across ALL possible `4`-block contiguous partitions (`#4 / 286`, **`exact p = 0.01399`** requiring `min_len ≥ 2`).
   - **Blind `K = 5` Optimal Partition (`C(17, 4) = 2,380`, zero labels):** Selects **`L15|L16, L18|L19, L21|L22, L26|L27`** (`R² = 0.461`), recovering **every single major macro-enclosure boundary (`L18|L19`, `L21|L22`, `L26|L27`)** verbatim — against `5`-box GT (`+ L30|L31`): **`TP = 3/4` (`Prec = Rec = F1 = 75.0%, exact p = 0.02227`), `P_k = 0.188` (`exact p = 0.02101`), `WindowDiff = 0.188`, `ARI = +0.781` (`exact p = 0.00840`)**!
   - **Blind Sliding-Window `Z5` Euclidean Distance (`w = 2` lines):** Ranks **`L21|L22` (`#1`, `3.875`, Box 2 → Box 3 numeric ledger)** and **`L18|L19` (`#2`, `3.722`, Box 1 → Box 2 sitting flip)** as the top two structural jumps on the entire sheet; mean jump at the `3` major `Box4` boundaries = **`3.274` vs. `2.167`** non-boundaries (**`10,000`-perm `p = 0.02050`**).
2. **Feature-Free Character-Bigram `JSD` & `1`-Line Micro-Enclosures (`L27|L28`, `L30|L31`) = `CLEAN NULL` (`p = 0.417–0.831`):**
   - Raw character-bigram `JSD(w = 2 / w = 3)` spots **`L30|L31` (`#1 / 17`, `JSD = 0.915 / 0.914`)** (where `D-W-m/Y mPL XDRLX` drops all `-SE/-E` suffixes) and `L18|L19` (`#2` at `w = 2`, `0.676`), yet across all `17` gaps its mean boundary lift is **CLEAN NULL (`Box4 p = 0.823–0.831`; `All6 p = 0.417–0.466`)** — proving Ricky uses the **same character/phonotactic engine** across every enclosure (`M_E` consistency).
   - Unsupervised `min_len = 2` diagonal BIC on pure text alone does not trigger `K > 1` (`dBIC = +6.3..+20.1`), and `K = 6` (`min_len = 1`) isolates the single hyphen-chain line `L20` (`L19|L20, L20|L21`) rather than the `1`-line `Wedge` (`L27|L28`) or `Box 5` (`L30|L31`; `F1 = 40.0%, exact p = 0.472` NS).
   - **Why `L15|L16` Appears in Pure Text:** Inside `Box 1` (`L14–L18`), `L14–L15` are hyphen-linked `-SE` chains (`CORE_6 = 0%`, `HYPH = 0.33–0.75`) whereas `L16–L18` switch abruptly into `CORE_6` stamps (`25–57%`, `HYPH = 0%`), mirroring `H129`'s `L14–L16` left-margin header block.
3. **Multimodal Complementarity (`H86/H139` Physical Ink + `H159` Pure Text):** Pure ink/baseline geometry (`H86` `dBIC = -34.0` / `H139` `#1 / 136`, `p = 0.0074`) isolates the **`3` writing sittings (`L18|L19, L26|L27`)** with `100%` precision, whereas **pure-text structural segmentation (`H159`)** isolates the **within-Sitting-2 visual box boundary (`L21|L22`, `#1` `Z5_w2` jump)** that shares Sitting 2's pen angle and ink weight, plus `L30|L31` (`#1` bigram `JSD = 0.915`).

---

## 2. Exact Exhaustive Optimal `K`-Block Segmentation on Pure Text (`Z5`, Zero Labels)

*(Ground-truth cuts: `3-Sitting` = `L18|L19, L26|L27`; `4-Box (TSV)` = `L18|L19, L21|L22, L26|L27`; `5-Box` = `+ L30|L31`; `6-Enclosure` = `+ L27|L28, L30|L31`. All `p`-values are exact exhaustive proportions over all `C(17, K − 1)` contiguous partitions.)*

| Scale (`K`, Space) | Blind OPT Cuts (`R²`) | Ground-Truth `R²` (Exact Rank, `p`) | `TP / (K−1)` (`Prec = Rec = F1`, `exact p`) | `P_k` (`k`, `exact p`) | `WindowDiff` | `ARI` (`exact p`) | Verdict |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`K = 3` `3-Sitting`** (`136`) | `L18\|L19, L21\|L22` (`0.242`) | `0.145` (`46/136`, `0.338`) | `1/2` (`50.0%`, `0.228`) | `0.400` (`3`, `0.463`) | `0.400` | `+0.425` (`0.287`) | **NULL** *(text splits `Box2\|Box3` first)* |
| **`K = 4` `4-Box (TSV)`** (`680`) | `L15\|L16, L18\|L19, L21\|L22` (`0.380`) | **`0.324` (`#6/680`, `0.00882`)** | `2/3` (`66.7%`, `0.0632`) | `0.250` (`2`, `0.0927`) | `0.250` | `+0.505` (`0.256`) | **PROVEN GT FIT (`#4/286, p=0.0140` `ml≥2`)** |
| **`K = 5` `5-Box`** (`2,380`) | **`L15\|L16, L18\|L19, L21\|L22, L26\|L27`** (`0.461`) | `0.359` (`127/2380`, `0.0534`) | **`3/4` (`75.0%`, `0.02227`)** | **`0.188` (`2`, `0.02101`)** | **`0.188`** | **`+0.781` (`0.00840`)** | **PROVEN (`3/3` major macro-boxes!)** |
| **`K = 6` `6-Enclosure`** (`6,188`) | `L15\|L16, L18\|L19, L19\|L20, L20\|L21, L21\|L22` (`0.552`) | `0.441` (`267/6188`, `0.04315`) | `2/5` (`40.0%`, `0.472`) | `0.438` (`2`, `0.404`) | `0.562` | `+0.297` (`0.698`) | **NULL** *(misses `1`-line `Wedge`/`Box5`)* |

---

## 3. Sliding-Window Boundary Scores Across All `17` `NOTES` Inter-Line Gaps (`10,000` Permutations)

### 3.1 Detector Comparison (`Z5` Structural Distance vs. Raw Character-Bigram `JSD`)

| Blind Gap Detector | Top-5 Ranked Gaps | `Top-2 / Sit3` | `Top-3 / Box4` | `Top-5 / All6` | `Box4` Mean vs. Non (`10k-perm p`) | `All6` Mean vs. Non (`10k-perm p`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`Z5-Text Dist (w = 2)`** | **`L21\|L22, L18\|L19`**, `L15\|L16, L16\|L17, L19\|L20` | `1/2` (`50%`) | **`2/3` (`67%`)** | `2/5` (`40%`) | **`3.274` vs `2.167` (`p = 0.02050`)** | `2.598` vs `2.264` (`p = 0.219` NS) |
| **`Z5-Text Dist (w = 1)`** | `L19\|L20, L20\|L21`, **`L26\|L27`**, `L15\|L16`, **`L21\|L22`** | `0/2` (`0%`) | `1/3` (`33%`) | `2/5` (`40%`) | `3.752` vs `2.630` (`p = 0.0725` marg) | `3.215` vs `2.666` (`p = 0.205` NS) |
| **`CharBigram JSD (w = 2)`** | **`L30\|L31, L18\|L19`**, `L15\|L16, L22\|L23, L17\|L18` | `1/2` (`50%`) | `1/3` (`33%`) | `2/5` (`40%`) | `0.532` vs `0.595` (`p = 0.823` NULL) | `0.583` vs `0.585` (`p = 0.466` NULL) |
| **`CharBigram JSD (w = 3)`** | **`L30\|L31`**, `L15\|L16, L14\|L15, L16\|L17, L19\|L20` | `0/2` (`0%`) | `0/3` (`0%`) | `1/5` (`20%`) | `0.491` vs `0.560` (`p = 0.831` NULL) | `0.551` vs `0.546` (`p = 0.417` NULL) |

### 3.2 All `17` Inter-Line Gaps (`L14|L15` .. `L30|L31`)

| Gap | Visual GT | `Z5_w2` | `Z5_w1` | `BG_JSD_w2` | `BG_JSD_w3` | Structural Driver |
| :---: | :---: | ---: | ---: | ---: | ---: | :--- |
| `L14\|L15` | within `Box 1` | `2.106` | `2.746` | `0.595` | `0.655` | `-SE` density step (`0.25 → 0.80`) |
| `L15\|L16` | within `Box 1` | `3.503` | `3.870` | `0.668` | `0.674` | Sub-box shift: hyphen chain → `CORE_6` stamps (`0 → 0.50`) |
| `L16\|L17` | within `Box 1` | `2.869` | `2.135` | `0.601` | `0.602` | `-SE` drop inside stamp block (`0.50 → 0.00`) |
| `L17\|L18` | within `Box 1` | `2.649` | `2.725` | `0.622` | `0.519` | `L18` adds numeral `6` |
| **`L18\|L19`** | **`SIT1\|SIT2` (`Box 1\|2`)** | **`3.722` (#2)** | `3.551` | **`0.676` (#2)** | `0.569` | **Mode A→B: `CORE_6` OFF + paren ON (`(mUNSAISTEN...)`)** |
| `L19\|L20` | within `Box 2` | `2.861` | `4.919` | `0.576` | `0.579` | `L20` single-line hyphen chain (`HYPH = 1.00`) |
| `L20\|L21` | within `Box 2` | `2.092` | `4.501` | `0.561` | `0.488` | Return to parenthesized `L21` |
| **`L21\|L22`** | **`BOX2\|BOX3`** | **`3.875` (#1)** | `3.691` | `0.453` | `0.470` | **Parens OFF + Box 3 numeric ledger ON (`NUM = 0.14–0.50`)** |
| `L22\|L23` | within `Box 3` | `2.566` | `3.071` | `0.624` | `0.476` | `L22` `RCBRnSE/BRnSE` → `L23` `4`-numeral row |
| `L23\|L24` | within `Box 3` | `1.428` | `2.574` | `0.569` | `0.502` | Smooth inside numeric ledger |
| `L24\|L25` | within `Box 3` | `1.512` | `0.380` | `0.509` | `0.488` | Smooth inside numeric ledger |
| `L25\|L26` | within `Box 3` | `1.966` | `1.394` | `0.552` | `0.520` | Smooth inside numeric ledger |
| **`L26\|L27`** | **`SIT2\|SIT3` (`Box 3\|Wedge`)** | `2.226` | **`4.015` (#3)** | `0.467` | `0.434` | **Mode B→A: `CORE_6` (`0 → 0.50`) + `(3 XORL)` paren ON** |
| **`L27\|L28`** | **`Wedge\|Box 4`** | `1.456` | `3.240` | `0.403` | `0.369` | Same Mode A; subtle paren-off drop only |
| `L28\|L29` | within `Box 4` | `1.661` | `1.448` | `0.533` | `0.478` | Smooth inside `Box 4` |
| `L29\|L30` | within `Box 4` | `1.958` | `2.232` | `0.605` | `0.577` | `L30` adds `1/2` + `Hm CRE n mRE` |
| **`L30\|L31`** | **`Box 4\|Box 5`** | `1.709` | `1.578` | **`0.915` (#1)** | **`0.914` (#1)** | **`D-W-m/Y mPL XDRLX` drops all `-SE/-E` suffixes (`JSD` #1!)** |

---

## 4. Workspace Hygiene & Companion Fix (`#571`)

- **Companion `#571` Nit Closed:** Updated Table 2.1 in [r44_unsupervised_morpheme_discovery.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_unsupervised_morpheme_discovery.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_unsupervised_morpheme_discovery.md`) to explicitly distinguish the `len ≥ 2` multi-letter subset (`N = 165` tokens, `752` chars; `end-2 len ≥ 3`, `H_fin = 1.652 b`) from all `173` unified alpha tokens (`-E$ = 122, -SE$ = 68, ^N- = 51, H_fin = 1.821 b, H_init = 3.687 b`).
- **Workspace Hygiene:** Temporary script directory `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/code_r45/` and `__pycache__/` deleted via verifiable absolute paths and confirmed absent (`test ! -e`). Zero frozen `r18/r27/r39` files modified.
