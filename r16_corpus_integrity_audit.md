# Round 16 Automated Cross-Document Integrity, Errata-Sweep & Deliverable Inventory Audit

**Author:** `literature-scout` (Round 16 — Pre-Monograph Corpus Integrity Gate)
**File Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r16_corpus_integrity_audit.md`
**Audit Scope:** Full programmatic sweep across `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/` (`114` pre-Round-16 files across `5` subdirectories: `90` `.md`/`.py`/`.txt` text files + `21` binary `.jpg`/`.png`/`.pdf` assets + `3` root baseline files; `13.56 MB` exact payload / `15M` disk allocation).

---

## Executive Integrity Verdict: **CLEAN — PUBLICATION-READY FOR ROUND 17 MONOGRAPH**

| Integrity Check | Scope Audited | Result | Actionable Issues Found |
| --- | --- | :---: | --- |
| **1. Active Local Reference & File-Link Integrity** | All `90` `.md` & `.py` files (URLs stripped) | **PASS** | **`0` broken active links** in any Round 12–15 synthesis/master doc (`13` benign historical/roadmap filenames cataloged in §1). |
| **2. Stale-Statistic, Errata & `H`-ID Sweep** | All `90` `.md` & `.py` files + deep R12–R15 check | **PASS** | **`0` active stale stats or semantic `H`-ID mixups** (`4.24e-5`, `r13_token_entropy_ceiling`, `11/13`, `H42/H28`, `(H12)` all cleared; `1` historical R11 snapshot in `verification_r11.md:L83` noted; `2` minor file-size drifts in our own R13/R15 index fixed). |
| **3. Disk Hygiene & Stray Temp Artifacts** | Full `os.walk` of `scratch/` | **PASS** | **`0` `__pycache__`**, **`0` stray temp dirs**, **`0` leftover scripts**. |
| **4. Binary Asset SHA-256 Deduplication** | All `21` `.jpg`/`.png`/`.pdf` files in `scratch/` | **PASS** | **`21 / 21` unique SHA-256 hashes (`0` byte-identical duplicates)**. |

---

## 1. Automated Reference & File-Link Audit (All `90` `.md` & `.py` Files)

Stripping external `http(s)://` URLs and checking every local file path against `scratch/` and `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/.user_uploaded/` confirmed **`0` broken links** in every active Round 12–15 master/synthesis file (`r15_master_dossier_h67.md`, `r13_translation_anthology_index.md`, `r14_foia_and_archival_leads.md`, `r14_clinical_comparative_literature.md`, `r15_minimalist_core_and_voice.md`, `r15_layout_document_models.md`, `reproduce_all_findings.py`).

All `13` non-existing local filenames surfaced across earlier rounds fall cleanly into **three benign historical/roadmap categories** (no edits needed to preserve historical audit trails):

| Category | Referenced Name(s) | Exact Location(s) | Disposition |
| --- | :--- | :--- | :--- |
| **A. Intentionally Purged Duplicates / R1 Temp Crops** | `alt_scans_press/dcode_p1_hq.jpg`, `dcode_p2_hq.jpg` | `r11_alt_press_media.md:L59–61, L114–115`; `verification_r11.md:L99`; `verification_r12.md:L27` | **Benign Historical:** Byte-identical duplicates of `alt_scans/fbi_2011_raw_*.jpg`, intentionally deleted in Round 12 (`#164`, verified in `verification_r12.md:L27`). |
| **A. Intentionally Purged Duplicates / R1 Temp Crops** | `swarm/glyph_crops/fable_crosscheck.png` | `glyph_audit.md:L172` | **Benign Historical:** Round 1 temporary zoom crop cleaned up per disk-hygiene rules. |
| **B. Historical Errata-Log Citation** | `r13_token_entropy_ceiling.md` | `verification_r14.md:L37` | **Benign Historical:** Explicitly documents the now-fixed Round 14 typo (`→ r13_token_entropy_lexicon.md`, verified fixed in `#207`). |
| **C. Prospective / Superseded Verifier Roadmap Filenames** | `r12_master_dossier.md` (`→ r12_master_dossier_h60.md`); `fig2_two_mode_and_abc.png` / `fig2_hmm_abc_and_bootstrap.png` (`→ fig2_hmm_abc_sensitivity.png`); `fig3_physical_forensics_composite.png` (`→ fig3_physical_forensics_panel.png`); `fig4_entropy_and_consensus_heatmap.png` / `fig4_entropy_mutation_and_anthology.png` (`→ fig4_entropy_mutation_consensus.png`); `r14_foia_and_leads_package.md` (`→ r14_foia_and_archival_leads.md`); `r14_master_dossier_h63.md` (`→ r15_master_dossier_h67.md`); `r16_punctuation_syntax.md`, `r16_master_dossier_h69.md`, `FINAL_MORNING_REPORT.md` | `verification_r11.md:L114`; `verification_r13.md:L74–79`; `verification_r14.md:L52–54`; `verification_r15.md:L52–54` | **Benign Roadmap Notes:** Proposed next-round filenames in prior verifier recommendations; actual deliverables landed under cleaner final names (`r16_*` / `FINAL_MORNING_REPORT.md` are active Round 16–17 targets). |

---

## 2. Stale-Statistic, Superseded-Reading & `H`-ID Consistency Sweep

### 2.1 Verification of All Previously Logged Errata (Rounds 12–15)
| Erratum Pattern Checked | Active R12–R15 Synthesis Hits | Historical / Benign Hits | Status |
| --- | :---: | :--- | :---: |
| **`4.24e-5` / `4.24 × 10⁻⁵`** *(stale CNN looped-`R` Fisher `p` → exact two-sided `7.80 × 10⁻⁵`)* | **`0`** | `verification_r11.md:L83` (original R11 snapshot before R12 `verification_r12.md:L77` tightening); `r13_token_entropy_lexicon.md:L4` (logs fix `4.24e-5 → 7.80e-5`; `L17/L42` are unrelated entropy values `4.24` bits). | **CLEAN** *(historical R11 preserved untouched)* |
| **`r13_token_entropy_ceiling.md`** *(typo → `r13_token_entropy_lexicon.md`)* | **`0`** | `verification_r14.md:L37` (logs fix). | **CLEAN** |
| **`11/13` BULLETPROOF** *(old `H65` count → `12/14`)* | **`0`** | `verification_r14.md:L36` (logs fix). | **CLEAN** |
| **`H42` printed-codes mixup** *(→ `H28`)* | **`0`** | `verification_r13.md:L64` (logs fix). | **CLEAN** |
| **`(H12)` unicity mixup** *(→ `H42`)* | **`0`** | `verification_r12.md:L78`, `verification_r13.md:L26` (log fix). | **CLEAN** |
| **Semantic `H`-ID cross-checks** (`H48/H49`, `H56/H58`, `H60/H61`, `H62/H63`) | **`0`** | `0` genuine mixups across all R12–R15 reports (verified all regex hits were multi-ID headers like `H56, H58`). | **CLEAN** |
| **`Pending` tags in master dossiers** | **`0`** | Only phrases reading `"Zero Pending"` (`r12_master_dossier_h60.md:L33`, `r15_master_dossier_h67.md:L41`). | **CLEAN** |

### 2.2 Minor Own-File Size Drifts Caught & Fixed During This Audit
Running an automated `ls -lh` comparison against every cited file size in our own Round 13/15 synthesis docs caught two minor stale sizes (reflecting slight Round 12/13 edits) plus newly finalized Round 15 sizes — **all fixed cleanly in our own files** (zero edits made to any other worker's report):
1. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_translation_anthology_index.md` (`L28–L29`): updated `r12_translation11_survival.md` (`12K → 15K`) and `r12_translation12_cadence.md` (`20K → 21K`).
2. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r15_master_dossier_h67.md` (`L188, L202, L209, L223, L226`): updated `r12_translation11_survival.md` (`12K → 15K`), `r12_translation12_cadence.md` (`20K → 21K`), `figures/fig1–fig4.png` (`7.0M`), `r15_layout_document_models.md` (`19K`), and `verification_r15.md` (`11K`).

---

## 3. Complete Deliverable Inventory, Disk-Hygiene & Binary SHA-256 Manifest

### 3.1 Subdirectory Disk Usage (`du -sh`, Pre-Round-16 Snapshot)
| Path under `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/` | File Count | Exact Payload | `du -sh` Disk | Contents & Hygiene Verdict |
| --- | ---: | ---: | ---: | :--- |
| `(root baselines)` (`REPORT.md`, `fable_reply.md`, `lane_b_report.md`) | `3` | `25.6 KB` | *(incl. below)* | Clean baseline reports (Lane B + Claude Fable 5.2). |
| `lane_a/` (`lane_a_report.md`) | `1` | `10.2 KB` | `16K` | Clean Lane A baseline report. |
| `swarm/` *(top-level `.md`, `.py`, `.txt` reports & suite)* | `89` | `1.69 MB` | *(incl. in `15M`)* | `15` verification audits (`R1–R15`), `3` master dossiers (`R9, R12, R15`), `16` translations (`T1–T16` across `11` files) + anthology index, `reproduce_all_findings.py` + `reproduce_output.txt`, and `57` specialist technical reports. **Zero `__pycache__`, zero stray scripts.** |
| `swarm/alt_scans/` | `9` | `3.23 MB` | `3.3M` | Curated official/archival scans (`150 DPI, Q=6.67` FBI raw masters, 11-pp. FBI Vault FOIA PDF, inline/repo/Wikimedia comparanda). |
| `swarm/alt_scans_press/` | `8` | `1.68 MB` | `1.7M` | Curated April 2011 CNN & Fox 5 Quantico broadcast stills, continuous-tone smudge comparisons & CRRU whiteboard (`dcode_p*_hq.jpg` duplicates purged). |
| `swarm/figures/` | `4` | `6.92 MB` | `7.0M` | All four `300 DPI` publication-grade visual figures (`fig1–fig4`, visually verified in `verification_r15.md`). |
| **TOTAL `scratch/`** | **`114`** | **`13.56 MB`** | **`15M`** | **Zero stray temp dirs (`[]`), zero `__pycache__`, zero duplicate binaries.** |

### 3.2 Complete SHA-256 Binary Asset Verification (`21 / 21` Unique — `0` Duplicates)
| SHA-256 (12-hex) | Exact Bytes | Relative Path under `scratch/` | Role |
| :---: | ---: | :--- | :--- |
| `bfeabf3b4d04` | `280,718` | `swarm/alt_scans/fbi_2011_raw_p1_1225x1584.jpg` | Highest-fidelity March 2011 FBI raw master (`P1`, `150 DPI, Q=6.67`) |
| `712a841b0563` | `493,058` | `swarm/alt_scans/fbi_2011_raw_notes_1224x1584.jpg` | Highest-fidelity March 2011 FBI raw master (`NOTES`, `150 DPI, Q=6.67`) |
| `4117e40b4ff9` | `461,101` | `swarm/alt_scans/fbi_vault_ricky_mccormick_part01.pdf` | Official 11-page FBI Vault FOIA release (proves `Q2` color + extra `Q3` docs) |
| `bf427717ee92` | `55,076` | `swarm/alt_scans/fbi_2011_inline_p1_500x400.jpg` | March 2011 FBI article inline preview (`P1`) |
| `d0e10bf8f34f` | `83,375` | `swarm/alt_scans/fbi_2011_inline_notes_500x482.jpg` | March 2011 FBI article inline preview (`NOTES`) |
| `db355befd91f` | `716,855` | `swarm/alt_scans/fbi_repo_cyphered_note_1308x944.png` | Live `fbi.gov` blurred `1.065×` PNG upscale (`P1`, forensic comparison) |
| `d90cf08516f3` | `1,118,163` | `swarm/alt_scans/fbi_repo_encyphered_note_1312x1208.png` | Live `fbi.gov` blurred `1.065×` PNG upscale (`NOTES`, forensic comparison) |
| `da9cafdc9b99` | `68,535` | `swarm/alt_scans/wiki_note1_20110329_593x768.jpg` | March 29, 2011 Wikimedia `note_1` derivative |
| `10ce28c6f6f0` | `111,277` | `swarm/alt_scans/wiki_note2_20110329_593x768.jpg` | March 29, 2011 Wikimedia `note_2` derivative |
| `a2a9eb3f530d` | `84,047` | `swarm/alt_scans_press/cnn_2011_t1larg_notes_quantico.jpg` | April 8, 2011 CNN Quantico un-clipped continuous-tone `NOTES` still |
| `d50577858c15` | `712,582` | `swarm/alt_scans_press/compare_smudge_base_vs_cnn.png` | Side-by-side smudge breakthrough (`L22 WSRE\|BRnSE`, `L23 175 RtRSE`) |
| `b62d7cd5c5a2` | `408,984` | `swarm/alt_scans_press/compare_bottom_base_vs_cnn.png` | Side-by-side `y=1108` sheet-edge shadow proof |
| `9209c8085ab1` | `49,217` | `swarm/alt_scans_press/cnn_2011_crru_whiteboard.jpg` | FBI CRRU Quantico whiteboard (`L10 ONSDE 74` omitted-`S` proof, `H64`) |
| `73fa42cb2958` | `197,945` | `swarm/alt_scans_press/cnn_2011_olson_holding_notes.png` | Dan Olson holding full `8.5"×11"` working printout on CNN Newsroom |
| `455d28e73d8b` | `251,000` | `swarm/alt_scans_press/fox5_2011_notes_smudge_pan.png` | April 4, 2011 Fox 5 DC Quantico continuous-tone `NOTES` smudge pan |
| `7f52e567c5da` | `24,782` | `swarm/alt_scans_press/fox5_2011_p1_halftone.jpg` | Fox 5 Quantico close-up of `P1` working laser-printer halftone (`L10–L11`) |
| `952fec3931f2` | `30,203` | `swarm/alt_scans_press/fox5_2011_top10_board.jpg` | CRRU Quantico "Top 10 Unsolved Ciphers" wall board (McCormick Slot #3) |
| `ed34a07fb637` | `910,628` | `swarm/figures/fig1_world_cryptograms_pca.png` | Publication Figure 1 (`300 DPI`: `H62` 2D PCA & 8-feature distance map) |
| `da74ed542c77` | `1,270,710` | `swarm/figures/fig2_hmm_abc_sensitivity.png` | Publication Figure 2 (`300 DPI`: 3-class HMM, `H55` ABC/`BigramLL`, `H65` scorecard) |
| `ac9856d3c618` | `3,809,917` | `swarm/figures/fig3_physical_forensics_panel.png` | Publication Figure 3 (`300 DPI`: `L26–29` squeeze, `H61` TOST, CNN/CRRU, `H60` `n-`) |
| `958cff845898` | `1,267,070` | `swarm/figures/fig4_entropy_mutation_consensus.png` | Publication Figure 4 (`300 DPI`: `H63` entropy, `H66` self-mutation, `31×14` heatmap) |

**Conclusion:** The entire `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/` archive is clean, deduplicated, free of broken active links, and free of stale synthesis statistics — ready for Round 17 final monograph compilation.
