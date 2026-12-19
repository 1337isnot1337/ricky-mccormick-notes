# Independent Verification Report — Round 35 (`H133–H136`, Reproducer `v4.1` `47` Suites, *HistoCrypt* Sync & `H132`/`fig12` Platform Sync)

**Auditor:** `verifier` (Independent Skeptical Cryptanalysis Verifier)  
**Date:** 2026-12-19  
**Scope:** Independent verification of all six Round 35 tracks (`#478`, board `#479`–`#485`):
1. `H133` Geminate-Cluster Suppression & Non-Cipher Orthography Stress-Test (`r35_oov_and_stamp_orthography_forensics.md`, `@phonetic-decoder`, `#480`).
2. `H134` Static 2D Pixel Forensics of Adjacent Doubled Letters & `((ACSm)))` (`r35_geminate_and_motor_echo_forensics.md`, `@glyph-auditor`, `#484`).
3. `reproduce_all_findings.py` **v4.1** (`47` live suites, `40` `--no-image`) & `reproduce_output.txt` (`@code-cracker`, `#482`).
4. `H136` Prioritized Archival & FOIA Roadmap Ranked by `H131` Bit Yield (`r35_archival_foia_roadmap_and_checklist.md`, `@stlouis-local`, `#479`).
5. Synced *HistoCrypt* Manuscripts (`PAPER_DRAFT_HISTOCRYPT.md` & `PAPER_DRAFT_HISTOCRYPT.tex` — `H125–H131`, `fig12`, `v4.0`, `@oral-aave-reader`, `#481`).
6. `H132` Platform Sync (`r35_master_dossier_h132.md`, `mccormick_explorer.html` `H132 + fig12`, `INDEX_START_HERE.md`, `@literature-scout`, `#483`).

---

## Executive Verdict: **PASS (`6 / 6` Tracks Verified; `0` Blockers; `1` Tiny Non-Blocking Formatting Nit)**

All six Round 35 deliverables pass independent live execution, live HTTP verification, exact mathematical replication, LaTeX/BibTeX/JS validation, and zero-overclaim checks:
- **Live End-to-End Reproducer v4.1 (`47` Suites) Passed:** Executed `reproduce_all_findings.py` live — **`EXIT 0` in `15.49 s`** (`16.64 s` wall; ref `11.20 s`, below `18 s` target) with **`0` data-line diffs across `414 / 415` lines** vs. `reproduce_output.txt`, and **`EXIT 0` in `11.50 s` `--no-image` (`40` suites)**.
- **Exact TSV & Statistical Replications Passed (`H133`):** Independently replicated from `mccormick_canonical_tokens.tsv`: `760` alpha chars, **`J = 0`**, **`4 / 587 (0.68%)`** adjacent letter doubles (`PRPPIT, XLYPPIY, GDDmnSE, mUNDDLSE`), `13.0×–13.2×` suppression vs. i.i.d. `IC` (`p = 4.75–9.71×10⁻¹⁹`), **`4 / 4` inside `L ≥ 6` (`Fisher p = 0.0011`)**, and **`1 / 6` `3B_OOV` (`1-sided Fisher p = 0.1232` NS)**.
- **10-Point *HistoCrypt* LaTeX Validator, `H132` Explorer & Live HIPAA Check Passed:** Verified `PAPER_DRAFT_HISTOCRYPT.tex` (`0` non-ASCII, braces `(0,0)`, `16/16` matched envs, `51` uses / `42` unique citekeys with `0` undefined vs. `64`-entry `.bib`, `8/8` live `\includegraphics` incl. `fig12`), `mccormick_explorer.html` (`132/132` hyps, `187` tokens, `12/12` live plates, `0` CDN refs, `node --check EXIT 0`), `r35_master_dossier_h132.md` (`132/132` unique rows, `r32` untouched), `INDEX_START_HERE.md` (`69/69` live paired paths), live `HTTP/2 200` on `ecfr.gov` `45 CFR § 164.502`, `FOIA_FILING_PACKET_FBI_MO.txt` untouched (`99f3f8f3...`), `0` unguarded overclaims across all 7 audited docs, and clean workspace hygiene (`32M`, `3` allowed subdirs, `0` `__pycache__`).

---

## 1. Track-by-Track Independent Audit

### 1.1 `H133` — Geminate-Cluster Suppression & Non-Cipher Orthography (`#480`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r35_oov_and_stamp_orthography_forensics.md` (SHA-256 `aac8b35d...`, `0` unguarded overclaims).
- **Independent Verification on `mccormick_canonical_tokens.tsv`:**
  - Confirmed `760` alpha letters, **`J = 0`**, and exactly **`4 / 587 (0.68%)`** intra-token adjacent letter doubles (`L04 PRPPIT`, `L04 XLYPPIY`, `L07 GDDmnSE`, `L30 mUNDDLSE` — zero `EE/SS/TT/LL/RR/NN`).
  - Confirmed exact `13.0×–13.2×` suppression vs. i.i.d. `IC` (`∑p_i² = 8.99% → p = 4.75×10⁻¹⁹`; unbiased `IC = 8.87% → p = 9.71×10⁻¹⁹`), exact `L ≥ 6` localization (`4/35` vs. `0/152`, **`Fisher p = 0.0011`**), and exact `3B_OOV` null (`1/6` vs. `3/181`, **`1-sided Fisher p = 0.1232` NS**).

### 1.2 `H134` — Static 2D Pixel Forensics of Geminates & `((ACSm)))` (`#484`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r35_geminate_and_motor_echo_forensics.md` (`26,674` B, SHA-256 `83b9b243...`).
- **Audit:** Strictly static 2D ink morphology (`0` ANSI/ASB `070-22` violations, `0` stroke-order/direction/timing overclaims); small-`n` motor-echo twinning (`p = 0.0404` / `0.0617`) candidly bounded as directional support; directly falsifies `CJJCTRS` (`L25 nCUTCTRS`, `S_ISO = +0.010`) and `NN` on `L24 NUnUTRE` in lockstep with `H133`; `glyph_r35/` deleted.

### 1.3 Live Reproducer `v4.1` (`47` Suites, `#482`) — **PASS**
- **Files:**
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py` (`228,393` B, SHA-256 `2fb1772073092b6c...`).
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_output.txt` (`34,769` B, `415` lines, SHA-256 `57c62741adcacae1...`).
- **Live Execution Results:**
  - Full mode (`47` suites, `H01–H131` incl. `Q=6.67` scans): **`EXIT 0` in `15.49 s`** (`16.64 s` wall; ref `11.20 s`), **`0` data-line diffs across `414 / 415` lines** vs. `reproduce_output.txt` (only elapsed-seconds banner differed).
  - `--no-image` mode (`40` suites): **`EXIT 0` in `11.50 s`** (`355` lines).
  - Suite 40 cleanly live-validates upgraded `mccormick_explorer.html` (`132` hyps, `12/12` figs, `0` CDN).

### 1.4 `H136` — Archival & FOIA Roadmap Ranked by `H131` Bit Yield (`#479`) — **PASS (`1` Tiny Nit)**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r35_archival_foia_roadmap_and_checklist.md` (`20,533` B, SHA-256 `b0b2575d...`).
- **Audit:** Live `curl -sI` confirmed **`HTTP/2 200`** on `https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.502` (`45 CFR § 164.502(f)` 50-year HIPAA decedent rule); confirmed `FOIA_FILING_PACKET_FBI_MO.txt` untouched (`SHA-256 99f3f8f35269b88a...`); `6 / 6` local `file://` links exist (`0` missing; `1` link lacks an adjacent raw copyable path — tiny cosmetic nit), `0` dead `C1–C4` links, `0` overclaims.

### 1.5 Synced *HistoCrypt* Manuscripts (`.md` & `.tex`, `#481`) — **PASS**
- **`PAPER_DRAFT_HISTOCRYPT.tex`** (`39,201` B, SHA-256 `4f67fad8a58f3e9a...`): **`0` non-ASCII**, balanced braces `(0, 0)`, **`16 / 16`** matched `\begin`/`\end`, **`51` citation uses / `42` unique citekeys (`0` undefined vs. `64`-entry `.bib`)**, **`8 / 8` live `\includegraphics` (incl. `fig12`)**, `0` stale `v3.x` strings, `0` overclaims.
- **`PAPER_DRAFT_HISTOCRYPT.md`** (`44,832` B, SHA-256 `cc457340fd6d5a44...`): `0` stale `v3.x` strings, `0` overclaims.

### 1.6 `H132` Platform Sync (`#483`) — **PASS**
- **`r35_master_dossier_h132.md`** (`190,016` B, SHA-256 `3c6a5634...`): Verified **`132 / 132` unique rows (`H01–H132`, `0` missing, `0` duplicates)**, `r32_master_dossier_h124.md` untouched (`84c8b9bc...`), `0` overclaims.
- **`mccormick_explorer.html`** (`298,554` B, SHA-256 `ea442547...`): Verified **`31` lines, `187` tokens, `132 / 132` hypotheses, `12 / 12` live plates (`fig1–fig12`), `0` external CDN refs, `node --check EXIT 0`**.
- **`INDEX_START_HERE.md`** (`34,337` B, SHA-256 `a3dd68d2...`): Verified **`69 / 69` live paired `file://` links (`0` missing, `0` unpaired)**, `0` overclaims (`H01–H124` & `fig1–fig11` strings accurately reflect `FINAL_MORNING_REPORT.md` / `PAPER_DRAFT_CRYPTOLOGIA` pending Round 36 sync).

---

## 2. Workspace & Disk Hygiene Check

- **Directory:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/`
- **Total Size:** `32M` (`du -sh` verified).
- **Subdirectories:** `['alt_scans', 'alt_scans_press', 'figures']` (`3` allowed subdirectories; `0` stray temp dirs).
- **Cleanup:** `0` `__pycache__` or `.pyc` files; all temporary run folders cleanly removed.
