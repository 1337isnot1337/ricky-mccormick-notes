# Independent Skeptical Verification Report — Round 43 (`#559–#564`)

**Agent:** `verifier` · **Date:** 2026-12-19 · **Scope:** Comprehensive independent audit of Round 43 (`#560–#563`, dispatched at `#564`): the **Final Zero-Race Atomic SHA-256 Freeze** across `r18`, `r27`, and `r39`, three new frontier investigations (`H153`, `H154`, `H155`), independent canonical-TSV recomputation checks, and workspace hygiene.

## Overall Verdict: **CLEAN PASS — 5 / 5 AUDIT TRACKS VERIFIED (`97 / 97` LIVE SHA-256 PARITY)**

Zero hash mismatches, zero leaked `alt_scans_press/` files in the public Zenodo/OSF bundle, zero broken or unpaired `file://` links, zero `ANSI/ASB 070-22` violations, and zero workspace hygiene issues were detected.

---

## Track-by-Track Independent Audit Results

### 1. Final Zero-Race Atomic SHA-256 Freeze (`#562`) — **PASS (`97 / 97` Live Hash Parity)**
Every single unique 64-character SHA-256 digest across all three frozen manifests was independently re-hashed against the live filesystem (`swarm/` + `.user_uploaded/`):

| Frozen Document | Size (B) | Live Doc SHA-256 (16-hex) | Unique 64-Hex Hashes | Live Disk Match | Exact Summed Asset Bytes | Paired `file://` Links |
| :--- | ---: | :--- | :---: | :---: | ---: | :---: |
| [r18_annotated_bibliography_and_methods.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_annotated_bibliography_and_methods.md) | `63,859` | `1b6799cfc1dcef9e...` | `50` | **`50 / 50`** | **`29,869,538` B** | `4 / 4` (`0` broken/unpaired) |
| [r27_submission_and_replication_guide.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_submission_and_replication_guide.md) | `29,038` | `f845af977b2b6f98...` | `40` | **`40 / 40`** | **`27,629,844` B** | `19 / 19` (`0` broken/unpaired) |
| [r39_submission_cover_letters_and_statements.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_submission_cover_letters_and_statements.md) | `18,712` | `4acbcfb6095468a1...` | `7` (`12` occ.) | **`7 / 7`** | `811,304` B | `7 / 7` (`0` broken/unpaired) |
| **TOTAL** | — | — | **`97`** | **`97 / 97 (100.0%)`** | — | **`30 / 30` (`0` errors)** |

- **Raw Paths Verified:**
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_annotated_bibliography_and_methods.md`
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_submission_and_replication_guide.md`
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_submission_cover_letters_and_statements.md`
- **Copyright & Metadata Compliance (`H148/L1/L8`):** Confirmed **`0` `alt_scans_press/` files** among the `40` live-hashed public bundle files in `r27_submission_and_replication_guide.md`, explicit link to `r39_zenodo_osf_metadata_and_license.md`, and sync to `v4.3.1` (`53` suites / `46` `--no-image`).
- **Cover Letter Compliance (`r39`):** *Cryptologia* cover letter independently counted at **`486` words (`≤ 500w` PASS)**; `v4.3.1`, `53` suites, `50/50` closed errata (`E01–E50`), and `H152` all synchronized.

### 2. `H153` `5`-Bucket Bit-Budget Decomposition (`#560`) — **PASS**
- **Deliverable:** [r43_line_by_line_bit_budget_decomposition.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_line_by_line_bit_budget_decomposition.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_line_by_line_bit_budget_decomposition.md`, `15,293` B, `sha256: bd3e38388b1a0d3c...`, **`3 / 3` paired live links**, `0` broken/unpaired).
- **Independent TSV Recomputation (`mccormick_canonical_tokens.tsv` + `r40` `E50` tiers):**
  - Confirmed `187` unified / `191` sub-tokens, `760` alpha (`3,572.33 b` at `log₂ 26`) + `35` digits (`116.27 b` at `log₂ 10`) = **`3,688.60 b`** exact raw capacity.
  - Exact tier-level alpha totals: `T1 = 33`, `T2 = 21` (`T1+T2 = 54`, comprising `44` core signal letters `B3` + `10` Tier 2 affix-shell letters), `T3 = 242` (`B1` `CORE_6` stamps), `T4 = 53`, `T5 = 411` (`T4+T5 = 464`, comprising `145` affix-shell letters + `319` opaque stem letters `B45`).
  - Exact additive partition verified: **`242 (B1) + 155 (B2 = 10 T2 + 145 T4/T5) + 44 (B3) + 319 (B45) = 760` alpha**; combined shell **`397 / 760 = 52.24%`**; `B5` irreducible `E35` `H_3` equivocation **`521.7 b` (`3K`) / `880.7 b` (`en-US`)** matches `E50` verbatim; Mode A vs. Mode B compensatory affix-shell inversion (`p = 0.00270` total shell, `p = 0.01490` non-stamp `B2` surge) verified.

### 3. `H154` Cross-Sitting Static 2D Execution Stability / Duress-Null (`#563`) — **PASS**
- **Deliverable:** [r43_cross_sitting_graphomotor_stability_index.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_cross_sitting_graphomotor_stability_index.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_cross_sitting_graphomotor_stability_index.md`, `19,027` B, `sha256: 461473ceb3584a3e...`, **`5 / 5` paired live links**, `0` broken/unpaired).
- **Forensic Scope Audit (`ANSI/ASB Standard 070-22`):** Strictly compliant — **`0` clinical diagnoses, `0` pen-velocity/pen-pressure claims**; the word `"kinematic"` appears solely in explicit scope-boundary disclaimers stating static `150 DPI` JPEG ink geometry cannot diagnose medical, neurological, or kinematic states.
- **Sample & Statistical Verification:** Confirmed `n = 646` clean isolated glyphs (`323 P1 + 71 Sit 1 + 158 Sit 2 + 94 Sit 3 [71 ex-L27 + 23 L27] = 646`), formal Welch TOST equivalence bounds (`R_norm` `p = 1.07×10⁻⁵`, `S_ANI` `p = 0.0265`, `sw CV` `p = 1.32×10⁻³`), `All NOTES vs. P1` composite `ESI_3 p = 0.5385`, and `0` chronological or within-line fatigue.

### 4. `H155` `5` Parallel Triads & Local Copy-and-Mutate Engine (`#561`) — **PASS**
- **Deliverable:** [r43_parallel_triads_and_motif_anatomy.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_parallel_triads_and_motif_anatomy.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_parallel_triads_and_motif_anatomy.md`, `19,880` B, `sha256: 24d41df2332cd7fd...`, **`5 / 5` paired live links**, `0` broken/unpaired).
- **Independent Exact Combinatorial & TSV Checks:**
  - `M1`: Exhaustive 3-line triples `C(31, 3) = 4,495`, rank `#1 / 4,495` → exact **`p = 0.000222`** verified.
  - `M2`: Live TSV confirms `P1` has `86` alpha tokens, `9` `T`-initial (`10.47%`), `4` `XL`-bearing tokens (`TFXLE, TCXL, XLYPPIY, TRFXL`, `3/4` `T_*_XL`), exact binomial `P(X ≥ 3 | n=4, p=9/86) = 0.00422` verified to `5` decimal places.
  - `M3`: Exact linear adjacency `P = 2 / 187 = 0.01070` verified.
  - `M6`: Honest localization of `P1` line-level copying to `L09–L11` (non-triad `8` pairs `p = 0.1190` NS) verified; independent TSV permutation test across all non-Tier-3 alpha tokens (`n = 88` line-sequential pairs: `obs nsim = 0.2889` vs. `0.2399 ± 0.0152, z = +3.22, p = 0.00150`) independently corroborates the report's directly-adjacent non-stamp pair result (`n = 69`, `obs = 0.3117` vs. `0.2382 ± 0.0199, z = +3.69, p = 0.00040`; affix-stripped `p = 0.04220`).

### 5. Workspace Hygiene — **PASS**
- Allowed subdirectories strictly `['alt_scans', 'alt_scans_press', 'figures']` (`0` stray temp dirs).
- `0` `__pycache__` directories anywhere under `swarm/`.
- Total workspace disk footprint: **`36M`** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm`).
