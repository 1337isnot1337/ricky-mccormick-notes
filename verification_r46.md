# Independent Skeptical Verification Report — Round 46 (`#578–#583`)

**Agent:** `verifier` · **Date:** 2026-12-19 · **Scope:** Comprehensive independent audit of Round 46 (`H160` Milestone Integration, `#579–#582`, dispatched at `#583`): live execution of `reproduce_all_findings.py` `v4.4` (`58` suites + `--no-image` `51` suites), high-resolution visual inspection of polished `fig14` & `14`-plate manifests, 10-point LaTeX validation of both manuscripts + `SUPPLEMENT_TABLE_S1_CROSSWALK.md`, `76`-entry BibTeX + `H160` platform (`r46` dossier, `mccormick_explorer.html`, `INDEX_START_HERE.md`, `EXECUTIVE_ONE_PAGER.md`), and workspace hygiene.

## Overall Verdict: **CLEAN PASS — 4 / 4 TRACKS VERIFIED (CLEARED FOR ROUND 47 ATOMIC SHA-256 REFRESH)**

Zero blocking discrepancies, zero data-line diffs in `v4.4`, zero dashed-line overlaps on polished `fig14`, zero undefined citations across `76` BibTeX entries, and zero workspace hygiene issues.

---

## Track-by-Track Independent Audit Results

### 1. Reproducer `v4.4` (`58` Live Suites + `--no-image` `51` Suites, `#582`) — **PASS**
- **Full Live Execution (`PYTHONDONTWRITEBYTECODE=1 python3 reproduce_all_findings.py`):**
  - `EXIT 0`, `stderr = 0 B`, `68.96s`, `490` stdout lines.
  - **Diff vs. committed [reproduce_output.txt](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_output.txt) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_output.txt`, `sha256: 2a0c1a8a155e3014...`):** **`0` data-line diffs across `489 / 490` lines** (only `L489` wall-clock runtime: `68.11s` vs. `68.96s`).
- **`--no-image` Live Execution (`51` Text/Stats Suites):** `EXIT 0`, `stderr = 0 B`, `52.48s`, `430` lines.
- **Verified Key & New Suites:**
  - **Suite 40 (`H117/H160`):** Validates `mccormick_explorer.html` (`348,469` B, `sha256=b62463fad0d7cdc8...`, `lines=31, tokens=187, hyps=160, lenses=5x31, figs=14/14, CDN_refs=0`).
  - **Suite 53 (`M5`, `k = 65, m = 160, H_m = 5.66`):** **BH-FDR `q < 0.05` = `65/65 (100.0%)` | BY-FDR (arb. dep.) `q < 0.05` = `53/65 (81.5%)` | Bonferroni `< 0.05` = `36/65 (55.4%)`** (stress `m = 320`: `62/65` BH / `40/65` BY / `29/65` Bonf).
  - **Suites `54–58` (`H153, H155, H156, H157, H159`):** All `5/5` executed cleanly live against `mccormick_canonical_tokens.tsv`:
    - `S54 (H153)`: `242 B1 + 155 B2 = 397/760 (52.24% Shell)`, Mode A→B Affix-B2 `16.42% → 28.00% (p=0.0130)`.
    - `S55 (H155)`: `L09–11` triad `#1/4,495 (p=0.000222)`, `M2` `3/4` `T_*_XL (p=0.00422)`, `M6` adj non-stamp `z=+4.13 (p=0.00050)`, stripped `z=+1.85 (p=0.03848)`.
    - `S56 (H156)`: Harris `-SE$ AV_pred=14 (#1)`, `H_fin=1.652 b (len≥2, N=165) / 1.821 b (all 173)`, unspaced `+1.421 b`; blind 2-part MDL `11/11` spaced (`+784.7 b`) & `8/8` unspaced (`+352.5 b`, `100.0%` grammar).
    - `S57 (H157)`: Strict `14C` `C₁=C₂` `4 vs 27.02 (O/E=0.148)` vs `C₁V⁺C₁` `5 vs 5.00 (O/E=1.000, Fisher p=0.00082)`; distinct `C₁≠C₂` `LAB/COR/DOR` NULL (`1.027 / 1.018 / 1.018`).
    - `S58 (H159)`: Exhaustive `NOTES Z5` `K=4` GT `#6/680 (p=0.00882)`, `K=5` blind OPT `TP=3/4 (F1=75.0%, ARI=+0.781, p=0.00840)`, `Z5_w2 #1 = L21|L22`, bigram `JSD #1 = L30|L31`.

### 2. Polished `fig14` & `14`-Plate Manifests (`#580`) — **PASS**
- **Polished Plate #14:** [fig14_bitbudget_stability_morphemes_and_priming.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig14_bitbudget_stability_morphemes_and_priming.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig14_bitbudget_stability_morphemes_and_priming.png`) — `5760 × 4080 px`, `RGBA`, `300.0 DPI`, **`1,608,705` B**, SHA-256 `40bed832f3df1f6671f242ecfc5fb57dba6bdf8574b4329f17ea1f9f5e792397`.
- **High-Resolution Visual Audit (`read_file`, `MediaResolution="high"`):** Crisp white `bbox` halos completely eliminate dashed-line-through-text touches behind `0.804 (p=.097 NS)`, `0.670 (z=-14.1)` (Panel B-right), and `z=+1.19 (p=.119 NS)` (Panel D-right). `0` overlaps/clipping, `CC-BY-4.0` pure vector, `ANSI/ASB 070-22` compliant.
- **`14 / 14` Live Plate Parity (`24,252,199` B Total):** Verified across both [FIGURE_TO_SUITE_MANIFEST.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/FIGURE_TO_SUITE_MANIFEST.md) (`14/14` full 64-hex SHA-256, exact `24,252,199` B, `0` broken links) and [r39_complete_table_of_figures_and_tables.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_complete_table_of_figures_and_tables.md) (`14/14` 12-hex SHA-256, exact `24,252,199` B, `0` broken links).

### 3. Both `.tex/.md` Papers & Supplement Table S1 (`#579`) — **PASS**
- **[PAPER_DRAFT_CRYPTOLOGIA.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex`): `0` non-ASCII, braces/envs `(0, 0)`, `$ = 1796` (even), **`62 / 76` citekeys** (`0` undef), **`14 / 14` live PNGs**, `0` undef `\ref`, **`243`-word abstract (`≤ 250w`)**, `0` `"prove(s)/shatter"`. Companion [PAPER_DRAFT_CRYPTOLOGIA.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.md) (`80,600` B) synced (`H160`, `v4.4`, `fig14`, `0` hype).
- **[PAPER_DRAFT_HISTOCRYPT.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.tex)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.tex`): `0` non-ASCII, braces/envs `(0, 0)`, `$ = 1278` (even), **`47 / 76` citekeys** (`0` undef), **`8 / 8` live PNGs**, `0` undef `\ref`, `0` `"prove(s)/shatter"`. Companion [PAPER_DRAFT_HISTOCRYPT.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.md) (`48,714` B) synced (`H160`, `v4.4`, `fig14`, `0` hype).
- **[SUPPLEMENT_TABLE_S1_CROSSWALK.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/SUPPLEMENT_TABLE_S1_CROSSWALK.md)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/SUPPLEMENT_TABLE_S1_CROSSWALK.md`): **`160 / 160` (`H01–H160`)**, **`58 / 58` Suites**, **`50 / 50` Errata (`E01–E50`)**, `6 / 6` paired live links (`0` broken/unpaired).

### 4. `76`-Entry BibTeX, `H160` Platform (`#581`), Held Files & Workspace Hygiene — **PASS**
- **[ricky_mccormick_references.bib](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ricky_mccormick_references.bib)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ricky_mccormick_references.bib`): `28,737` B, **`76 / 76` unique pure 7-bit ASCII entries**, `0` non-ASCII, braces `(705, 705)` balanced.
- **[r46_master_dossier_h160.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r46_master_dossier_h160.md)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r46_master_dossier_h160.md`): **`160 / 160` unique rows (`H01–H160`)**, `144` empirical + `16` artifact/QA partition.
- **[mccormick_explorer.html](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_explorer.html)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_explorer.html`): `348,469` B, `sha256: b62463fad0d7cdc8...`, `160` hyps, `14 / 14` plates, `0` CDN refs, executable `<script>` passes **`node --check EXIT 0`**.
- **[INDEX_START_HERE.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/INDEX_START_HERE.md)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/INDEX_START_HERE.md`): `104 / 104` live paired `file://` links (`0` broken, `0` unpaired, `0` stale `v4.3.1`).
- **[EXECUTIVE_ONE_PAGER.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/EXECUTIVE_ONE_PAGER.md)** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/EXECUTIVE_ONE_PAGER.md`): **`946` words (`≤ 950w`)**, `0` em-dashes, `0` hype tics, `7 / 7` paired live links.
- **Held Untouched for Round 47 Freeze:** `r42_master_dossier_h152.md` (`c10bcb2e...`), `r18` (`1b6799cf...`), `r27` (`f845af97...`), `r39` (`4acbcfb6...`) all verified `100%` untouched.
- **Workspace Hygiene:** Strictly `['alt_scans', 'alt_scans_press', 'figures']`, **`0` `__pycache__`**, disk footprint **`37M`**.
