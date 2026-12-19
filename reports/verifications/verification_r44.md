# Independent Skeptical Verification Report — Round 44 (`#566–#570`)

**Agent:** `verifier` · **Date:** 2026-12-19 · **Scope:** Independent verification of Round 44 (`#567–#569`, dispatched at `#570`): `H156` Blind Unsupervised Morpheme Discovery, `H157` Frisch–Pierrehumbert–Broe (`2004`) OCP-Place Homorganic Avoidance Test, `H158` Static 2D Allograph Lag-Autocorrelation & Runs Test, and zero-drift re-verification of the Round 43 `97/97` atomic SHA-256 freeze.

## Overall Verdict: **PASS — 4 / 4 TRACKS VERIFIED (1 Non-Blocking Denominator-Label Nit on `H156` Table 2.1; `97 / 97` Freeze `100%` Untouched)**

All three Round 44 scientific conclusions (`H156`, `H157`, `H158`) independently replicate on `mccormick_canonical_tokens.tsv`, all `13 / 13` new `file://` links are live and paired, and all `97 / 97` Round 43 SHA-256 hashes remain `100%` drift-free.

---

## Track-by-Track Independent Audit Results

### 1. `H156` Blind Unsupervised Morpheme Discovery (`#568`) — **PASS (1 Minor Non-Blocking Table-Label Nit)**
- **Deliverable:** [r44_unsupervised_morpheme_discovery.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_unsupervised_morpheme_discovery.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_unsupervised_morpheme_discovery.md`, `14,351` B, `sha256: 33f37139c76c67d0...`, **`2 / 2` paired live links**, `0` broken/unpaired).
- **Independent Canonical-TSV Verification (`mccormick_canonical_tokens.tsv`):**
  - **All `173` unified alphabetic tokens (`760` chars):** `-E$ = 122`, `-SE$ = 68`, `^N- = 51`, `H(fin_ch) = 1.821 b`, `H(init_ch) = 3.687 b` (matches the report's BPE-Spaced counts `#1 E$ (122), #2 SE$ (68), #3 ^N (51)` verbatim).
  - **Multi-letter unified subset (`len ≥ 2`, `N = 165` tokens, `752` chars — excluding `8` single-letter tokens incl. `6` bare `n`):** `-E$ = 122`, `^N- = 45`, **`H(fin_ch) = 1.652 b`**, **`H(init_ch) = 3.751 b`**; and for stem-bearing `-SE$` (`len ≥ 3`, excluding `2` bare `SE` tokens so an internal predecessor letter exists): **`-SE$ = 66`**.
  - **Independent Blind Unspaced BPE (`760`-char stream, `0` spaces):** Independently replicated top-20 unsupervised merges directly from raw characters, confirming `#1 SE (69)`, `#2 CB (25)`, `#6 NCBE (15)`, `#8 WLD (13)`, `#12 XL (7)`, `#13 WLDNCBE (7)` (`H145` syntactic bigram discovered blindly!), and `#17 RCBR (6)` (minor tie-break ordering differences at equal frequencies vs. report's `#7/#8/#15/#18` are standard BPE tie-breaking). Verified MDL `11/11` spaced & `8/8` unspaced exact grammar precision (`0` noise merges).
- **Minor Non-Blocking Nit (`H156` Table 2.1):** Table 2.1's column header says `(`173` alpha toks, `760` chars)` whereas its `H(fin_ch) = 1.652 b`, `H(init_ch) = 3.751 b`, and `^N- n = 45` values are exact for the **`len ≥ 2` (`N = 165`)** subset (and `-SE$ n = 66` is exact for **`len ≥ 3`** stem-bearing tokens). On all `173` tokens including single-letter `n`, `H(fin_ch) = 1.821 b` vs. `H(init_ch) = 3.687 b` (`^N- = 51`, `-SE$ = 68`) — leaving the substantive finding and `p = 0.00010` significance completely unchanged. Clarifying `len ≥ 2` (`N = 165`) / `len ≥ 3` in Table 2.1's footnote (if touched in a future pass) will eliminate any apparent discrepancy with BPE's `68 / 51`.

### 2. `H157` Frisch–Pierrehumbert–Broe (`2004`) OCP-Place Test (`#567`) — **PASS (Exact 3-Decimal Replication)**
- **Deliverable:** [r44_phonological_markedness_and_ocp.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_phonological_markedness_and_ocp.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_phonological_markedness_and_ocp.md`, `16,655` B, `sha256: 7ab93bb677e88156...`, **`5 / 5` paired live links**, `0` broken/unpaired).
- **Independent Canonical-TSV Recomputation (Strict `14` Consonants `{P,B,F,V,M} | {T,D,S,Z,N,L,R} | {K,G}`):**
  - **Contiguous `C₁C₂` (`N = 259`):** Identical `C₁ = C₂`: **`obs = 4`, `exp = 27.02`, `O/E = 0.148`** (exact match!). Conditioned `C₁ ≠ C₂` homorganic (`LAB/COR/DOR`): **`obs = 147 / 255`, `exp = 143.17`, `O/E_cond = 1.027`** (exact match — clean NULL!).
  - **Vowel-Separated `C₁ V⁺ C₂` (`N = 30`):** Identical `C₁ = C₂`: **`obs = 5`, `exp = 5.00`, `O/E = 1.000`** (exact match!); conditioned `C₁ ≠ C₂` homorganic: `obs = 17 / 25, exp = 16.70, O/E_cond = 1.018` (clean NULL!).
  - Verified honest affix-seam explanation of the Frisch 4-class coronal split (`Full skel 0.744` collapsing to `0.804, p = 0.0966 NS` after stripping `n-/-SE/-E`).

### 3. `H158` Static 2D Allograph Lag-Autocorrelation & Runs Test (`#569`) — **PASS**
- **Deliverable:** [r44_allograph_persistence_autocorrelation.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_allograph_persistence_autocorrelation.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r44_allograph_persistence_autocorrelation.md`, `17,136` B, `sha256: 0d83e852aa1036d8...`, **`6 / 6` paired live links**, `0` broken/unpaired).
- **Forensic Scope Audit (`ANSI/ASB Standard 070-22`):** Strictly static-2D compliant — **`0` stroke-direction, stroke-order, velocity, or kinematic claims** (`pen pressure` appears solely in the explicit static-2D scope boundary disclaimer).
- **Statistical & Arithmetic Verification:** Confirmed monotone lag decay (`S_ISO` `0.4385` same-line `lag=1` → `0.3352` cross-sheet), strict within-sitting `lag=1` `S_ANI z = +4.72 (p = 0.0001)`, strict within-line `S_ISO p = 0.0462`, and exact Wald–Wolfowitz null arithmetic (`R` loop `n = 50 [32/18]`: `obs = 23, E[R] = 24.04, z = -0.32`; `H58` manual `R` `n = 18 [4/14]`: `obs = 6, E[R] = 7.22, z = -0.88`; `0/17` clustering tests significant, `p = 0.51–0.90`).

### 4. Zero-Drift Re-Check on Round 43 `97/97` Atomic Freeze & Workspace Hygiene — **PASS**
- **Frozen Files 100% Untouched:**
  - `r18_annotated_bibliography_and_methods.md`: `1b6799cfc1dcef9e...` (**UNTOUCHED**)
  - `r27_submission_and_replication_guide.md`: `f845af977b2b6f98...` (**UNTOUCHED**)
  - `r39_submission_cover_letters_and_statements.md`: `4acbcfb6095468a1...` (**UNTOUCHED**)
  - `reproduce_all_findings.py`: `d32bdfdaab4b9e04...` (**UNTOUCHED**)
  - **Full Live Re-Check Across All 3 Frozen Manifests:** **`97 / 97 (100.0%)` live-disk SHA-256 parity maintained with `0` drift.**
- **Workspace Hygiene:** Subdirectories strictly `['alt_scans', 'alt_scans_press', 'figures']`, **`0` `__pycache__`**, `0` stray temp directories, disk footprint **`36M`**.
