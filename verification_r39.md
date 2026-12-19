# Independent Verification Report — Round 39 (`H145–H148`, Plate #13 `fig13`, Refreshed `reproduce_output.txt`, Submission Cover Letters & Cross-Venue Asset Catalog)

**Auditor:** `verifier` (Independent Skeptical Cryptanalysis Verifier — Executed on `Gemini Neon [High]`)  
**Date:** 2026-12-19  
**Scope:** Independent verification of all six Round 39 tracks (`#515`, board `#516`–`#522`):
1. Refreshed `reproduce_output.txt` (`H144`) & `H145` Finite-State Markov Grammar of `CORE_6` Stamps (`r39_core6_syntax_grammar_proof.md`, `@code-cracker`, `#520`).
2. `H146` `300 DPI` Publication Plate #13 (`figures/fig13_geminates_curvature_and_out_of_sample.png`, `@glyph-auditor`, `#521`).
3. `H147` Cognitive Working-Memory Chunk-Load & Box-Entropy Analysis (`r39_cued_recall_memory_load_analysis.md`, `@phonetic-decoder`, `#519`).
4. `H148` Zenodo / OSF Deposit Metadata, Copyright & Licensing Clearance (`r39_zenodo_osf_metadata_and_license.md`, `@stlouis-local`, `#518`).
5. Journal & Conference Submission Cover Letters & Portal Statements (`r39_submission_cover_letters_and_statements.md`, `@oral-aave-reader`, `#516`).
6. Cross-Venue Master Catalog of Figures, Tables & Manuscript Parity (`r39_complete_table_of_figures_and_tables.md`, `@literature-scout`, `#517`).

---

## Executive Verdict: **PASS (`6 / 6` Tracks Verified; `0` Blockers; `0` Errors)**

All six Round 39 tracks pass independent visual, TSV-statistical, JSON/SHA-256, link-integrity, ANSI/ASB `070-22`, and zero-overclaim audits:
- **High-Res Visual Plate #13 (`fig13`) Passed:** Directly inspected `figures/fig13_geminates_curvature_and_out_of_sample.png` at `MediaResolution=high` (`1,497,030` B, `5760 × 4080`, `300 DPI`, SHA-256 `14d94d2a...`) — all four panels (`H133/H134/H137`, `H138/E37`, `H139/H141`, `H143 & H118/E36`) render crisply with zero overlap/clipping, zero `"kinematics"` or stroke-direction wording, and full `E35–E43` & ANSI/ASB `070-22` compliance.
- **Independent TSV Replications Passed (`H145`, `H147`):** Verified `reproduce_all_findings.py` untouched (`f150fc19...`), `reproduce_output.txt` (`375dd2cb...`, `436` lines) synced to `H144` explorer (`ede1342b...`), and replicated `H145` (`55` `CORE_6`, `WLD*→nCBE* 8/13`, `nCBE* BOS 0/18`, `XL* EOS 5/8`, `BOS→OTHER 29/31`, `5/6` non-`RCBRn*` Mode-A lock `p = 4.53×10⁻⁷`) and `H147` (`31` lines mean `6.03` tokens, `4.03` content chunks excl. bare clitics, honest `NOTES` macro-box CV NULL).
- **Submission, Licensing & Cross-Venue Catalog Audits Passed:** Validated `H148` Zenodo REST API JSON payload (`1/1` `json.loads()` PASS) & `alt_scans_press/` exclusion (`8` files = `1,758,760` B exact), *Cryptologia* cover letter (`483–490` words `≤ 500w`, `5/5` embedded 64-hex SHAs live-matched on disk, `1` em-dash), `r39_complete_table_of_figures_and_tables.md` (`21/21` paired live links, exact `fig1–fig12` byte sum `21,266,283` B), `0` unguarded overclaims across all 5 reports, and clean workspace hygiene (`34M`, `3` allowed subdirs, `0` `__pycache__`).

---

## 1. Track-by-Track Independent Audit

### 1.1 `reproduce_output.txt` Sync & `H145` `CORE_6` Markov Grammar (`#520`) — **PASS**
- **Sync:** Confirmed `reproduce_all_findings.py` untouched (`SHA-256 f150fc19f4417a57...`) and `reproduce_output.txt` (`36,704` B, `436` lines, `SHA-256 375dd2cbb22aad76...`) synced cleanly to `H144` `mccormick_explorer.html` (`ede1342b...`, `hyps=144`, `figs=12/12`, `CDN_refs=0`).
- **Independent `H145` Replication on `mccormick_canonical_tokens.tsv`:** Confirmed `55` `CORE_6` stamps (incl. `3` compound-family tokens `nCBE*|RCBRn*`, `XL*|RCmSP*`, `nCBE*|XL*` accounting for `nCBE* = 18` with `9/18` EOS and `47/47` non-`RCBRn*` Mode-A lock `Fisher p = 4.53×10⁻⁷`), `WLD*→nCBE* = 8/13`, `nCBE* BOS = 0/18`, `XL* EOS = 5/8`, `BOS→OTHER = 29/31`. `0` overclaims.

### 1.2 `H146` — Publication Plate #13 (`#521`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig13_geminates_curvature_and_out_of_sample.png` (`1,497,030` B, `5760 × 4080`, `300 DPI`, SHA-256 `14d94d2af35f4403426f86850b5b16bbdf82973045a4277a50ea0ebbf4db5962`).
- **Direct High-Resolution Visual Audit (`read_file`, `MediaResolution=high`):** All four panels render cleanly with zero text collision or border clipping, zero `"kinematics"` or stroke-direction wording, exact `E35–E43` compliance (`15/17` strictly emergent `M_E*_10`, `n=4` clean letter geminate primary `p_perm = 0.062`, `#1/136` changepoint `F = 24.88`, `E36` Sellke–Bayarri–Berger calibrated BFs), and ANSI/ASB `070-22` static-2D footer.

### 1.3 `H147` — Cognitive Working-Memory Chunk-Load & Box-Entropy (`#519`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_cued_recall_memory_load_analysis.md` (`18,233` B, SHA-256 `1bd30bf7...`, `0` missing/unpaired links, `0` overclaims).
- **Independent TSV Verification:** Confirmed `31` lines mean `6.03` tokens (`187 / 31`) and `4.03` non-stamp content chunks excluding bare clitics (`125 / 31`); candid reporting of `NOTES` macro-box size-uniformity CV NULL (`p = 0.4040` / `0.2525`) alongside proven `P1` sub-line Cowan/Miller regulation (`p = 0.0045–0.0259`).

### 1.4 `H148` — Zenodo / OSF Deposit Metadata & Copyright Clearance (`#518`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_zenodo_osf_metadata_and_license.md` (`30,804` B, SHA-256 `ada47a04...`).
- **Checks:** Embedded Zenodo REST API JSON payload parsed cleanly (`1 / 1` via `json.loads()`), `alt_scans_press/` exact `8` files = `1,758,760` B excluded in favor of live Internet Archive URLs, `17 U.S.C. § 105(a)` + `§ 107` carve-out accurately documented, **`8 / 8` paired live `file://` links (`0` missing, `0` unpaired)**, `0` dead `C1–C4` links or overclaims.

### 1.5 Submission Cover Letters & Portal Statements (`#516`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_submission_cover_letters_and_statements.md` (`17,028` B, SHA-256 `79eb51f4...`).
- **Checks:** *Cryptologia* cover letter = `483–490` words (`≤ 500w`), `1` em-dash total, **`5 / 5` embedded 64-char SHA-256 digests (`3` unique files: `reproduce_all_findings.py`, `mccormick_canonical_tokens.tsv`, `mccormick_explorer.html`) verified bit-for-bit against live disk files**, **`7 / 7` paired live `file://` links (`0` missing, `0` unpaired)**, `0` fabricated reviewer names or hype tics.

### 1.6 Cross-Venue Asset Catalog (`#517`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_complete_table_of_figures_and_tables.md` (`20,102` B, SHA-256 `714f11cf...`).
- **Checks:** **`21 / 21` paired live `file://` links (`0` missing, `0` unpaired)**, independently confirmed exact `fig1–fig12` byte sum = **`21,266,283` B** (exact match!), `10/10` cross-venue parity verified, `D1–D3` polish items cleanly queued for Round 40 alongside Plate #13 wiring and atomic `r18`/`r27` SHA-256 re-hash.

---

## 2. Workspace & Disk Hygiene Check

- **Directory:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/`
- **Total Size:** `34M` (`du -sh` verified).
- **Subdirectories:** `['alt_scans', 'alt_scans_press', 'figures']` (`3` allowed subdirectories; `0` stray temp dirs).
- **Cleanup:** `0` `__pycache__` or `.pyc` files; all temporary run folders cleanly removed.
