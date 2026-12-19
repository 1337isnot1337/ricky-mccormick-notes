# Round 25 Independent Verification Report (`verification_r25.md`)

- **Auditor:** `verifier` (independent skeptical cryptanalysis verifier)
- **Date:** 2026-12-19
- **Scope:** Full independent verification of all 6 Round 25 deliverables (`#346`–`#358`), **`34 / 34 CLOSED`** errata remediation audit, **`H95`** NIST SD19 real human-writer negative control, **`H96`** canonical machine-readable TSV dataset, **`reproduce_all_findings.py` v3.5 (`32` live suites)**, and full **`H01–H96` / `T1–T20`** master synchronization:
  1. `E22–E25` Physical Errata Closure + `H95` Real Human-Writer Inter-Writer Negative Control (`@glyph-auditor`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r25_real_human_writer_control.md`, `28K`)
  2. `reproduce_all_findings.py` v3.5 (`32` live suites covering `H01–H93` + `BY-FDR`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py`, `156K`) + `reproduce_output.txt` (`24K`) (`@code-cracker`)
  3. `E19, E33, E34` Citation & `404` Remediation Across `7` Files (`@stlouis-local`)
  4. `H96` Canonical Open-Science Forensic Dataset (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, `20,411` B) + Schema Docs (`r25_canonical_dataset_export.md`, `9.4K`) (`@phonetic-decoder`)
  5. `ERRATA_AND_AUDIT_LOG.md` (`34/34 CLOSED`), `r25_master_dossier_h96.md` (`96/96`), `r13_translation_anthology_index.md` (`T1–T20`), & `INDEX_START_HERE.md` (`@literature-scout`)
  6. Final Zero-Overclaim Sync of `FINAL_MORNING_REPORT.md` (`71K`) + `T19` Mäntylä precision fix (`@oral-aave-reader`).

---

## Executive Verdict — **ALL 6 ROUND 25 TRACKS PASS `100%` CLEANLY (`34/34` ERRATA CLOSED, `0` ACTIVE `404` CITATIONS, `0` OVERCLAIM LEAKS, `0` DATA DIFFS ON `32` LIVE SUITES, `21M` CLEAN FOOTPRINT)**

| Track / Deliverable | Owner | Verification Verdict | Key Independent Audit Evidence |
| :--- | :--- | :--- | :--- |
| **`reproduce_all_findings.py` v3.5 (`32` suites, `H01–H93` + `BY-FDR`)** | `@code-cracker` | **PASS (LIVE `EXIT 0`, `0` DATA DIFFS)** | Executed live — full mode `EXIT 0` in **`23.43s`** internal (`24.78s` wall; **`0` data-line diffs across `292/293` lines** vs. `reproduce_output.txt`, only elapsed-seconds stamp `23.43s` vs. `22.37s`); `--no-image` (`25` suites) `EXIT 0` in **`13.35s`**. Suites 31 (`H90/H91`) & 32 (`H92b` `38/42` BY-FDR & `H93` `0/150` non-code phrase-island null) verified live. |
| **`E22–E25` Headers + `H95` NIST SD19 Human-Writer Control (`r25_real_human_writer_control.md`)** | `@glyph-auditor` | **PASS (PROVEN INTERNAL UNITY VS. `N=8` REAL HUMAN WRITERS — ZERO PSEUDO-REPLICATION)** | Verified dated erratum headers on `r4_kinematics.md`, `r8_chronology_micro.md`, `r11_paper_provenance.md`, and `r16_punctuation_and_microartifacts.md`. Recomputed all exact non-pseudo-replicated letter-level/writer-level `p`-values (`16/16 = 3.052e-5`, `13/13 = 2.441e-4`, `8/8 = 0.0078`, `12/13 W=2 = 7.324e-4`). Resolution & stroke-width parity (`150 DPI`, `sw/H = 0.240` vs. `0.235`), 1-px skeleton control (`SKEL`), and `19×19` document-level writer ID (`AUC = 0.969–0.989`, `3/3` closed clique) permanently close `H61`'s #1 FDE referee critique while preserving `H46` external attribution as Inconclusive. All NIST temp files verified deleted. |
| **`E19, E33, E34` Citation & `404` Remediation (`7` files)** | `@stlouis-local` | **PASS (`0` ACTIVE `C1–C4` `404`s ANYWHERE IN REPOSITORY)** | Full-directory programmatic scan across every `.md` file outside the `4` permanent R24 audit/errata/verification logs confirmed **`0` remaining active instances** of `10.1017/CBO9780511608665` (`C1`), `Hamptonese.pdf` (`C2`), `staff-advisory-bjc-health-system` (`C3`), or `DocumentCenter/View/9020` (`C4`). |
| **`H96` Canonical TSV Dataset (`mccormick_canonical_tokens.tsv`)** | `@phonetic-decoder` | **PASS (`15/15` RECONCILIATION CHECKS EXACT, SHA-256 VERIFIED)** | Independently parsed `mccormick_canonical_tokens.tsv` (`20,411` B, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f` exact): `191` sub-token rows × `21` cols (`0` malformed cells), `187` unique `unified_id`, `31` lines, `760` pure letters, `109` `H63` non-code tokens (`4 T1, 11 T2, 88 T3A, 6 3B_OOV`), **`55` `CORE_6` stamps** (`nCBE*=19, WLD*=13, XL*=10, RCBRn*=8, PRSE*=6, RCmSP*=2`, `3` pipe-joined compounds), `13` numerals, and `36` unified `T16`/`H81` cues. |
| **`ERRATA_AND_AUDIT_LOG.md`, `r25_master_dossier_h96.md`, `T1–T20` Anthology & `INDEX_START_HERE.md`** | `@literature-scout` | **PASS (`34/34 CLOSED`, `96/96` ROWS, `31×17 = 527` EXACT, `0` LEAKS)** | `ERRATA_AND_AUDIT_LOG.md`: `34/34` `E01–E34`, **`0` remaining `PENDING R25`**. `r25_master_dossier_h96.md`: **`96/96` unique `H01–H96` rows** (`0` missing/dups, `10/10` paths exist, `0` overclaim leaks). `r13_translation_anthology_index.md`: **`31/31` rows sum to `17/17`** (`33 S / 215 P / 155 St / 124 W = 527` narrative / `620` total rendered lines across `T1–T20`, `E21` fixed, `0` leaks). `INDEX_START_HERE.md`: `38/38` paths exist, `0` leaks. |
| **`FINAL_MORNING_REPORT.md` (`71K`)** | `@oral-aave-reader` | **PASS (`66/66` PATHS, `0` OVERCLAIM LEAKS)** | Programmatically verified **`66/66` unique local absolute paths exist on disk (`0` missing)** and **`0` withdrawn overclaim leaks** (`BF 3.2×10⁵`, `2.15×10¹⁴`, blot `counter-clockwise`, `post-hoc (ACSm))` all cleanly absent/remediated). |

---

## Final Round 25 Hygiene & Completeness Sign-Off

- **Zero Stray Artifacts:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/` contains strictly `alt_scans/`, `alt_scans_press/`, `figures/` (`fig1–fig7.png`), `reproduce_all_findings.py` (v3.5), `mccormick_canonical_tokens.tsv`, and the `.md`/`.txt` reports (`0` stray temp dirs, `0` NIST archive leftovers, `0` `__pycache__`). Total footprint: **`21M`**.
- **Governance Milestone Reached:** With **`34 / 34` errata closed**, **`96 / 96` hypotheses audited**, **`20 / 20` translations (`620` rendered lines)**, **`32 / 32` live-verified reproducible suites (`EXIT 0`, `38/42 = 90.5%` arbitrary-dependence BY-FDR)**, **`26 / 26` live SHA-256 verified binary artifacts**, **`0` active `404` citations**, a **real NIST SD19 human-writer benchmark (`H95`)**, and a **canonical machine-readable forensic dataset (`H96`)**, the investigation is at full publication-ready closure.

---

## Optional Round 26 Targets (Only If Continuing Indefinite Deep Dive)

Because every known empirical, physical, statistical, biographical, and governance gap across `H01–H96` is now closed (`34/34` errata resolved), any further Round 26 work should target strictly **high-leverage public-facing / archival deliverables** rather than redundant re-tests:
1. **Journal-Ready Condensed Manuscript Draft (`PAPER_DRAFT_CRYPTOLOGIA.md` — `~6,000–8,000` words, IMRAD format):** Distill our `96` hypotheses down to the **`10–12` strongest peer-review pillars** (`H94` recommendation) adhering strictly to *Cryptologia* / *HistoCrypt* style, ANSI/ASB Standard 070-22 disclosure boundaries, and citing `fig1–fig7.png` + `reproduce_all_findings.py` v3.5 + `mccormick_canonical_tokens.tsv` directly!
2. **Append `mccormick_canonical_tokens.tsv` SHA-256 (`13e64e7c...`) to `r18_annotated_bibliography_and_methods.md`** (`27`-artifact chain-of-custody ledger) + optional **Plate #8 (`fig8_nist_human_control_and_stamps.png`)** visualizing `H95` (NIST SD19 `19×19` human-writer matrix & `13/13` parity wins) alongside `H90/H91/H93` (`RCmSP` `CM=0` seam, `10k`-persona core vs. look-elsewhere traps, and `0/151` blind phrase-island null)!
