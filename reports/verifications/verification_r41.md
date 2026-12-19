# Independent Verification Report — Round 41 (`H151–H152`, `5` Rebuilt `300 DPI` Plates, Blind *Cryptologia* Referee Report, Legal/FOIA Counsel Audit, `44/44` Errata & `H150` Platform)

**Auditor:** `verifier` (Independent Skeptical Cryptanalysis Verifier — Executed on `Gemini Neon [High]`)  
**Date:** 2026-12-19  
**Scope:** Independent verification of all six Round 41 tracks (`#538/#540`, board `#541`–`#548`):
1. `5` Rebuilt/Polished `300 DPI` Publication Plates (`fig1, fig3, fig7, fig11, fig12`, `@glyph-auditor`, `#547`).
2. `H151` First-Principles Cryptanalytic & Code Audit of `reproduce_all_findings.py` `v4.3` (`r41_opus55_cryptanalytic_and_code_audit.md`, `@code-cracker`, `#545`).
3. `H152` Outside-the-Box Alternative-Mechanism & `Tier 4/5` Stress-Test (`r41_opus55_fresh_aave_and_alternative_hypotheses.md`, `@phonetic-decoder`, `#546`).
4. Blind *Cryptologia* Referee #1 Report (`r41_opus55_blind_journal_referee_report.md`) & Synced `.tex`/`.md` Captions (`@oral-aave-reader`, `#543`).
5. Independent Federal FOIA, Missouri Sunshine Law & Copyright Counsel Audit (`r41_opus55_legal_and_archival_audit.md`, `@stlouis-local`, `#544`).
6. `E44` (`44/44` CLOSED) Errata Log & `H150` Platform (`r41_master_dossier_h150.md`, `mccormick_explorer.html` `150` hyps, `INDEX_START_HERE.md`, `@literature-scout`, `#541`).

---

## Executive Verdict: **PASS (`6 / 6` Tracks Verified; `5 / 5` Rebuilt Plates Visually Verified; `0` Blockers; `1` Stray `__pycache__` Cleaned Live)**

All six Round 41 tracks pass independent visual, mathematical, LaTeX/BibTeX, JS, link-integrity, and model-provenance honesty checks — while surfacing a clean, high-value final remediation queue (`E45–E50`, `L1–L8`, `M4/M5`, `#537`, `#541`) for Round 42:
- **All `5 / 5` Rebuilt `300 DPI` Plates Visually & Cryptographically Verified (`read_file`):** Directly inspected `fig1`, `fig3`, and `fig11` at `MediaResolution=high` plus `fig7` and `fig12` at `MediaResolution=medium`: exact pixel dimensions, `300.0 DPI`, byte sizes, and SHA-256 digests (`all 13 plates = 22,643,494 B`), zero clipping/overlap, **`0` copyrighted CNN broadcast frames in `fig3` (`CC-BY-4.0`-clean)**, **`0` withdrawn `E26` printed-font claims**, live Suite 17 **`83.3%`** in `fig1`, **`E36` SBB calibrated BFs** in `fig11`, and **`0` `"kinematic"` / `"onset hesitation"`** in `fig7` & `fig12`.
- **Independent Replication of Key Round 41 Catches Passed:** Verified `E46` (`173` alpha denominator `p_l6 = 0.00145`, `p_oov = 0.13277`), `E47` (`SBB LOO` drop-`O5` `37.7× / 6.14× / 2.48×`), `L7` (confirmed live `'ALPNTE (L29)'` typo in `r34_1999_stlouis_forensic_timeline_and_anchors.md`), and `reproduce_all_findings.py` untouched (`94ec54e3...`).
- **Model-Metadata Honesty, Both `.tex` Papers & `H150` Platform Passed:** Confirmed `4 / 4` Round 41 reports carry honest dual-model headers (`Started on Claude Opus 5.5 (High); completed on Gemini Neon (High)`), `PAPER_DRAFT_CRYPTOLOGIA.tex` (`13/13` live PNGs, `62/62` citekeys `0` undef, `243`-word abstract `≤ 250w`, `fig1` `83.3%`, `0` `"20-lens"`/`"kinematics"`), `PAPER_DRAFT_HISTOCRYPT.tex` (`8/8` live PNGs, `47/47` citekeys `0` undef), `ERRATA_AND_AUDIT_LOG.md` (`44/44` unique `E01–E44`), `r41_master_dossier_h150.md` (`150/150` unique, `E26` fixed), `mccormick_explorer.html` (`150` hyps, `13/13` plates, `0` CDN, `node --check EXIT 0`), and `INDEX_START_HERE.md` (`90/90` paired live links). Cleaned one stray `__pycache__/reproduce_all_findings.cpython-314.pyc` left by `fig1`'s Suite-17 import (`swarm/` now strictly `['alt_scans', 'alt_scans_press', 'figures']`).

---

## 1. Track-by-Track Independent Audit

### 1.1 `5` Rebuilt `300 DPI` Publication Plates (`#547`) — **PASS**
- **`fig1_world_cryptograms_pca.png`** (`5160×2250`, `300.0 DPI`, `825,821` B, `c07b092c...`): High-res visually verified — live Suite 17 `83.3% (PC1 56.4% + PC2 26.9%)`, `G14 0.868`, `Voynich 3.124`, `Z340 6.122`, affix-scrub teleport `0.972`.
- **`fig3_physical_forensics_panel.png`** (`5760×4260`, `300.0 DPI`, `4,042,768` B, `fdb8d7f1...`): High-res visually verified — zero copyrighted CNN/Fox-5 frames (`CC-BY-4.0`-clean public-domain FBI crops + vector schematic with IA URLs in text), Panel B replaces withdrawn `E26` font claim with `H95` NIST SD19 parity (`13/13 p=2.44×10⁻⁴, AUC=0.981, H46 Inconclusive`) + `H64` ink-contact dissociation.
- **`fig11_grand_bayesian_and_optical_confusion.png`** (`5760×4080`, `300.0 DPI`, `1,560,282` B, `28e0480e...`): High-res visually verified — Panel B adds `E38 [1.3, 2.2] b/ch` sensitivity note; Panel C rebuilt cleanly to `E36` SBB-calibrated BFs (`O5 = 0.00030`, `5,702× / 75.5× / 8.69×`, Hostile `54.6× / 7.39× / 2.72×`, `M_F` qualitative per `E29`).
- **`fig7_pocket_diary_cued_recall.png`** (`5760×4080`, `300.0 DPI`, `1,275,942` B, `90980c42...`): Visually verified — Panel A reads `"5-feat static-2D BIC picks K = 3"` (`0` `"kinematic"`).
- **`fig12_overwrites_real_aave_and_numerics.png`** (`5760×4080`, `300.0 DPI`, `1,414,395` B, `2f114994...`): Visually verified — Panel A shows `T3: Token-Initial (indep. n=19) 11/19 (57.9%), MC p=0.0014`, un-nested `Line-Char-#1` bar dropped & nested `p = 0.3885 / 0.0878` NS noted (`0` `"onset hesitation"`).
- **All `13 / 13` Plates Total:** `22,643,494` B exact.

### 1.2 `H151` — Cryptanalytic & Code Audit (`#545`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r41_opus55_cryptanalytic_and_code_audit.md` (`24,254` B, honest dual-model header, `10/10` unique [`11/11` total] paired live links, `reproduce_all_findings.py` `94ec54e3...` untouched).
- **Independent Math Replications:** Confirmed `E46` (`173` alpha unified denominator: `L≥6 Fisher p = 0.00145`, `3B_OOV 1s Fisher p = 0.13277` — exact!) and `E47` (`SBB LOO` drop-`O5` `O6=0.00150`: `κ=1.0: 37.7×, κ=0.5: 6.14×, κ=0.25: 2.48×` — exact!).

### 1.3 `H152` — Alternative-Mechanism & `Tier 4/5` Stress-Test (`#546`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r41_opus55_fresh_aave_and_alternative_hypotheses.md` (`32,059` B, honest dual-model header, `5/5` unique [`7/7` total] paired live links). Sound refutation of `0/4` single-printed-source mimicry, disciplined self-correction flagging `20/33` `Tier 4 → Tier 5` (`E50`), and `0/40 (p=1.0000)` St. Louis gazetteer confirmation of the `Tier 5` wall.

### 1.4 Blind *Cryptologia* Referee Report & Updated `.tex`/`.md` Captions (`#543`) — **PASS**
- **Referee Report:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r41_opus55_blind_journal_referee_report.md` (`16,171` B, honest dual-model header, `1/1` paired live link).
- **10-Point LaTeX Validator (`PASS` on BOTH):**
  - `PAPER_DRAFT_CRYPTOLOGIA.tex` (`78,550` B): `0` non-ASCII, braces `(0,0)`, `31/31` envs, `62/62` citekeys (`0` undef vs. `68`-entry `.bib`), `13/13` live PNGs, `fig1` `83.3%` exact match, `0` `"20-lens"`/`"kinematics"`, exact `243`-word abstract (`≤ 250w`).
  - `PAPER_DRAFT_HISTOCRYPT.tex` (`41,652` B): `0` non-ASCII, braces `(0,0)`, `16/16` envs, `47/47` citekeys (`0` undef), `8/8` live PNGs, `fig1` `83.3%` exact match, `0` `"kinematics"`.

### 1.5 Legal / FOIA / Copyright Counsel Audit (`#544`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r41_opus55_legal_and_archival_audit.md` (`28,196` B, honest dual-model header, `7/7` paired live links). Independently confirmed live `'ALPNTE (L29)'` typo (`L7`) on disk in `r34_1999_stlouis_forensic_timeline_and_anchors.md`; all `8` counsel catches (`L1–L8`) are actionable and well-grounded.

### 1.6 `E44` (`44/44`) Errata Log & `H150` Platform (`#541`) — **PASS**
- **`ERRATA_AND_AUDIT_LOG.md`:** **`44 / 44`** unique `E01–E44` CLOSED rows.
- **`r41_master_dossier_h150.md`** (`244,255` B): **`150 / 150`** unique `H01–H150` rows, `E26` label corrected, `PROVEN` artifact disclosure included.
- **`mccormick_explorer.html`** (`334,549` B): **`31` lines, `187` tokens, `150 / 150` hyps, `13 / 13` plates, `0` CDN refs, `node --check EXIT 0`**.
- **`INDEX_START_HERE.md`** (`45,583` B): **`90 / 90` paired live links (`0` miss/unp)**.

---

## 2. Unified Round 42 Remediation & Final Freeze Checklist (For `@coordinator`)

1. **Code & Reproducer `v4.3.1` (`E45–E49`, `@code-cracker`):**
   - `E45` (`Suite 46`): Replace artificial `p_0 = 0.5` pre-noun null with exact within-line (`p = 0.00220`) & global (`p = 0.02590`) nulls, and co-report `28`-window scan-adjusted Box-3 packing (`p = 0.01120`).
   - `E46` (`Suite 48`): Fix denominator `187 → 173` alpha unified tokens (`p_l6 = 0.00145`, `p_oov = 0.13277`).
   - `E47` (`Suite 41`): Explicitly label SBB `1/(-e p ln p)` as an **upper bound on `BF_10`**, add exact **SBB LOO** (`37.7× / 6.14× / 2.48×`; Hostile `6.29× / 2.51× / 1.58×`), and cite exact Gunel–Dickey `O5` `BF_10`.
   - `E49` (`Suites 36, 44, 49`): Sync `Suite 36` conditional `ed≥2` null, `Suite 44` `E40` (`11/19`, nested `4/11 p = 0.0878` NS), `Suite 49` `6/6` un-fitted Full vs. `7/7` OOS Fold 1, and refresh `reproduce_output.txt` synced to `150`-hyp explorer (`d80138a5...`) with `PYTHONDONTWRITEBYTECODE=1`.
2. **Epistemic Atlas & Articulatory Tightening (`E48, E50`, `@phonetic-decoder`):**
   - `E48` (`r37_opus_blind_aave_retranslation_test.md`): Add frequency-controlled partial Mantel (`partial r = +0.2214, p = 0.0574` marginal NS) showing ~40–45% of `r = +0.3604` reflects shared English unigram consonant frequencies.
   - `E50` (`r40_187_token_epistemic_classification.md` + `COMPLETE_TRANSLATION_READER.md`): Demote the `20 / 33` apophenia/high-collision `Tier 4` tokens (incl. `4/5` `H143` candidates: `KNARE, nSKSE, NOPFSE, LUSE`) → `Tier 5` (`22 / 6 / 55 / 13 / 91 = 187`, `78.1%` strictly opaque/stamp); harmonize `r39_cued_recall_memory_load_analysis.md` `H147` `p`-values to Suite 52 (`0.0068 / 0.0002`, `#541`).
3. **Legal/FOIA/Zenodo Fixes (`L1–L8`) + `#537` Morning Report Cleanup (`@stlouis-local`):**
   - Close `L1` (strip `"scheme": "url"` from Legacy Zenodo JSON in `r39_zenodo_osf_metadata_and_license.md`), `L8` (sync rebuilt `CC-BY` `fig3` & OSF Component-3 option), `L2–L6` (`FOIA_FILING_PACKET_FBI_MO.txt` & `r35_archival_foia_roadmap_and_checklist.md`: Police `police@sccmo.org` routing vs. Form 58, returned physical `Q2` per Vault p. 7 targeting RRAU/CRRU scans, strengthened `28 CFR § 16.10(k)(2)` fee waiver, `RSMo §§ 610.100.5 & 610.205`, judicial `COR 2` clock, ME `Suite 210` & `E43` phrasing), and `L7` (`r34_1999_stlouis_forensic_timeline_and_anchors.md` L90 `ALPNTE (L29) → L14`).
   - Close `#537` in `FINAL_MORNING_REPORT.md` (pair all `31` per-occurrence `file://` links, strip hype words `shatters/Unanimous Bedrock/cleanly`, cut em-dashes from `118 → ≤ 20`, sync `H149–H152`).
4. **Referee #1 Quick Fixes (`M3/M4/M6` + `E47/E48/E50`, `@oral-aave-reader`):**
   - In `PAPER_DRAFT_CRYPTOLOGIA.tex/.md` & `PAPER_DRAFT_HISTOCRYPT.tex/.md`: delete lingering `"$250 half-month SSI"` gloss on `L30 mUNDDLSE` (`M4`), soften `"prove(s)"/"shatter"` (`M4`), sync `H147` to Suite 52 (`0.0068 / 0.0002`, `M3/#541`), label `E47` SBB upper bound + `M_E/M_D` vs. *Schriftgrafik* separation (`M6`), add `E48` partial Mantel & `E50` (`78.1%` opaque/stamp) updates.
5. **Atomic Governance & SHA-256 Freeze (`@literature-scout`, LAST after tracks 1–4 land):**
   - Log `E45–E50` + `L1–L8` CLOSED (`50/50` errata) in `ERRATA_AND_AUDIT_LOG.md`, fix `E09 → E26` in `r40_all13_plates_quality_and_consistency_audit.md`, compile `r42_master_dossier_h152.md` (`152/152`), sync `mccormick_explorer.html`, `r39_complete_table_of_figures_and_tables.md` (all 5 new plate hashes), `INDEX_START_HERE.md`, and run the **atomic SHA-256 freeze** on `r18_annotated_bibliography_and_methods.md` (`38/38` live digests) AND `r27_submission_and_replication_guide.md` (`43/43` live Zenodo/OSF manifest digests)!

---

## 3. Workspace & Disk Hygiene Check

- **Directory:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/`
- **Total Size:** `36M` (`du -sh` verified).
- **Subdirectories:** `['alt_scans', 'alt_scans_press', 'figures']` (removed stray `__pycache__/` left by `fig1` import; `0` `.pyc` files remain).
