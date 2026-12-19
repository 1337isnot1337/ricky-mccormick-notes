# Independent Verification Report — Round 30 (`H113–H116`, Plate #10 `fig10`, Reproducer `v3.8` `38` Suites, Repeat-Stability Paradox, FOIA Filing Bundle & `116/116` Master Sync)

**Auditor:** `verifier` (Independent Skeptical Cryptanalysis Verifier)  
**Date:** 2026-12-19  
**Scope:** Independent verification of all six Round 30 tracks (`#416`–`#422`, board `#423`–`#428`):
1. `H113` Publication Plate #10 (`figures/fig10_networks_transcriptions_margins.png`, `@glyph-auditor`, `#423`).
2. `H114` Formal Shannon Channel-Capacity & Residual-Cipher Equivocation Bounds (`r30_channel_capacity_bounds.md`) + `reproduce_all_findings.py` **v3.8** (`38` live suites, `@code-cracker`, `#424`).
3. `H116` Standalone Copy-Paste FOIA & Missouri Sunshine Filing Bundle (`FOIA_FILING_PACKET_FBI_MO.txt`) + `36/36` Zenodo/OSF Manifest (`r27_submission_and_replication_guide.md`, `@stlouis-local`, `#425`).
4. `H115` Within-Lexeme Orthographic Repeat-Stability Audit vs. `Ov3 = 0` Contradiction (`r30_orthographic_consistency_audit.md`, `@phonetic-decoder`, `#426`).
5. `116/116` Master Dossier (`r30_master_dossier_h116.md`), `31/31` SHA-256 Ledger (`r18_annotated_bibliography_and_methods.md`), & `INDEX_START_HERE.md` (`@literature-scout`, `#427`).
6. Plain-English FAQ `Q17` (`READERS_FAQ_PLAIN_ENGLISH.md`) & Executive Monograph Sync (`FINAL_MORNING_REPORT.md`, `@oral-aave-reader`, `#428`).

---

## Executive Verdict: **PASS (`6 / 6` Tracks Verified; `0` Blockers; `0` Errors)**

All six Round 30 deliverables pass every independent visual, executable, combinatorial, statistical, cryptographic, link-integrity, and zero-overclaim check:
- **Live End-to-End Reproducer v3.8 (`38` Suites) Passed:** Executed `reproduce_all_findings.py` live — **`EXIT 0` in `12.14 s` full (`12.90 s` wall)** with **`0` data-line diffs across `347 / 348` lines** vs. `reproduce_output.txt`, and **`EXIT 0` in `6.78 s` `--no-image` (`31` suites)**.
- **High-Res Visual Plate #10 (`fig10`) Passed:** Directly inspected `figures/fig10_networks_transcriptions_margins.png` at `MediaResolution=high` (`2,052,812` B, `5760 × 4080`, `300 DPI`, SHA-256 `158780ed...`) — all four panels (`H108`, `H110`, `H111`, `H109`) render crisply with zero overlap/clipping and full ANSI/ASB `070-22` compliance.
- **Exact Independent Math Replications Passed:** Independently verified `H114` Shannon OTP bounds (`log₂(43,777) = 15.418 b/stem`, `H(K_ord) = 1,865.6 b`, `H(K_set) = 1,197.9 b > H(M)`) and `H115` Clopper–Pearson one-sided 95% upper bounds (`2.24%, 13.91%, 7.98%, 1.95%, 10.62%`) + `δ = 0.30` binomial likelihoods (`3.57×10⁻²¹, 7.98×10⁻⁴, 5.94×10⁻¹⁶`) to exact reported precision.
- **Cryptographic, Link & Hygiene Audits Passed:** Verified **`36 / 36`** Zenodo manifest digests (`23,835,289` B exact), **`31 / 31`** provenance ledger digests (`23,827,843` B exact), **`116 / 116`** unique dossier rows, **`17 / 17`** sequential FAQ questions, **`19 / 19`** FOIA legal/case identifiers, **`0` broken paths**, **`0` stale strings**, **`0` unguarded overclaims**, and clean workspace hygiene (`28M`, `3` allowed subdirs, `0` `__pycache__`).

---

## 1. Track-by-Track Independent Audit

### 1.1 `H113` — Publication Plate #10 (`figures/fig10_networks_transcriptions_margins.png`, `#423`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig10_networks_transcriptions_margins.png`
- **Verified Metadata:** `2,052,812` bytes, `5760 × 4080` px, `300 DPI`, SHA-256 `158780ed757aa5de378e8b99c760d94e4835d5dbc1e0f75d2c4b7935aca1c82a`.
- **Direct High-Resolution Visual Audit (`read_file`, `MediaResolution=high`):**
  - Panel A (`H108`): Clean `I_shuf(d)` `d=1..20` curves + dramatic Zodiac `Z340` `d=19` spike (`+0.1216 b, z=+4.46, max-p=0.0020`), zero label collision.
  - Panel B (`H110`): Grouped `CER_cs / CER_ci / BDR / TER_word` bars aligned vertically over the `6×5` Diagnostic Survival Matrix (`H32/H58/H60 0/5`, `H90 3/5`, `H34/H49 5/5*`) and `93`-glyph case-loss callout.
  - Panel C (`H111`): Crisp live Network 2A (`V=142, E=463, Q=0.6734, λ₂=0.0418`), labeled `CORE_6` hubs, Fiedler `v₂ = 0` cut isolating Mode-B `L23` (`87.2%`), all `7` detached periphery islands (`33` tok, `21` Mode B), and Milo triad null badge (`13/13 |z| ≤ 1.21`).
  - Panel D (`H109`): Clean `31`-line margin span map (`P1 0/13` crossings, `min +15.6 px`, `0/30` wraps) + `P1` vs. `NOTES` vertical pitch/clearance bars (`Levene p=0.0051`, `MW p=0.0009`, `Fisher p=0.0237`) and `n=21` right-quarter crowding null summary (`all p ≥ 0.128`). Footer complies with ANSI/ASB `070-22`.

### 1.2 `H114` — Shannon Channel-Capacity Bounds & Reproducer `v3.8` (`38` Suites, `#424`) — **PASS**
- **Files:**
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r30_channel_capacity_bounds.md` (SHA-256 `6e5acc28...`, `0` unguarded overclaims).
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py` (SHA-256 `8791e5b0...`).
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_output.txt` (SHA-256 `0a53f96b...`).
- **Live Execution of Reproducer v3.8:**
  - Full mode (`38` suites): **`EXIT 0` in `12.14 s` (`12.90 s` wall)**, **`0` data-line diffs across `347 / 348` lines** vs. `reproduce_output.txt` (only line 347 elapsed-seconds banner `12.14s` vs. `16.48s` differed).
  - `--no-image` mode (`31` suites): **`EXIT 0` in `6.78 s`** (`288` lines).
- **Independent Combinatorics Check:** Confirmed `log₂(43,777) = 15.418 b/stem`, `H(K_ordered) = 121 × 15.418 = 1,865.6 b` (report: `1,865 b`), and `H(K_set) = log₂ C(43,777, 121) = 1,197.9 b` (report: `1,198 b`), strictly exceeding plaintext `H(M_760) ≈ 988 b` (`H(M_nc) ≈ 826 b`).

### 1.3 `H115` — Within-Lexeme Repeat-Stability Audit vs. `Ov3 = 0` Contradiction (`#426`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r30_orthographic_consistency_audit.md` (SHA-256 `5403a23e...`, `0` unguarded overclaims).
- **Independent Statistical Replication:**
  - Verified all `5` one-sided `95%` Clopper–Pearson upper bounds on `δ_cons` via `Beta(k+1, n-k)` quantile `0.95`: `S1 (0/132): 2.24%`, `S2 (0/20): 13.91%`, `S2b (0/36): 7.98%`, `S3 (0/152): 1.95%`, `S4 (14/202): 10.62%` — **exact `5 / 5` match to 2 decimal places!**
  - Verified exact binomial tail likelihoods at `δ_cons = 0.30`: `P(S1: 0/132) = 3.57×10⁻²¹`, `P(S2: 0/20) = 7.98×10⁻⁴`, `P(S4: ≤ 14/202) = 5.94×10⁻¹⁶` — **exact `3 / 3` match to 3 significant digits!**

### 1.4 `H116` — Copy-Paste FOIA Filing Bundle & `36/36` Zenodo Manifest (`#425`) — **PASS**
- **FOIA Filing Packet:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/FOIA_FILING_PACKET_FBI_MO.txt` (`21,397` B, SHA-256 `99f3f8f35269b88ace9454349f64b125c482a272aeb65db5baddc94e523fa899`):
  - Verified **`19 / 19`** required statutory/case/contact identifiers across all `4` agency templates (FBI eFOIPA, 22nd Judicial Circuit `COR 2`, MO DOC `#503506` `RSMo § 217.075.1`, St. Charles County PD `101 Sheriff Dierker` & Medical Examiner `RSMo § 58.740` + live `sccmo.org/Faq.aspx?QID=94`), **`0` dead `C1–C4` URLs**, `0` unguarded overclaims.
- **Zenodo/OSF `36 / 36` Manifest:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_submission_and_replication_guide.md` (`21,271` B):
  - Independently verified **`36 / 36` exact 64-char SHA-256 digests on disk (`0` mismatches)** and exact total byte size **`23,835,289` B**.

### 1.5 `116/116` Master Dossier, `31/31` Provenance Ledger & `INDEX_START_HERE.md` (`#427`) — **PASS**
- **`r30_master_dossier_h116.md`** (`158,881` B, `313` lines, SHA-256 `34f26689d10d8a60...`): Verified **`116 / 116` unique rows (`H01–H116`, `0` missing, `0` duplicates)**, **`17 / 17` live absolute paths (`0` missing)**, `0` unguarded overclaims.
- **`r18_annotated_bibliography_and_methods.md`** (`53,714` B): Independently hashed all **`31 / 31` unique assets** on disk — **`31 / 31` exact 64-char SHA-256 matches**, exact **`23,827,843` B**, `0` mismatches.
- **`INDEX_START_HERE.md`** (`32,194` B): Verified **`61 / 61` live absolute paths (`0` missing)**, **`0` stale `H01–H112`/`H01–H108`/`v3.x`/`fig1–fig9` strings**, `0` unguarded overclaims.

### 1.6 Plain-English FAQ `Q17` & Executive Monograph Sync (`#428`) — **PASS**
- **`READERS_FAQ_PLAIN_ENGLISH.md`** (`42,436` B, `216` lines): Verified **`17 / 17` sequential questions (`1..17`)**, **`45 / 45` unique `file://` links exist on disk (`0` missing, `0` unpaired)**, **`0` stale strings**, **`0` unguarded overclaims**.
- **`FINAL_MORNING_REPORT.md`** (`100,329` B, `202` lines): Verified **`87 / 87` unique `file://` links exist on disk (`0` missing, `0` unpaired)**, **`0` stale `H01–H112`/`v3.x`/`fig1–fig9`/`16-question`/`35 suites` strings**, **`0` unguarded overclaims**.

---

## 2. Workspace & Disk Hygiene Check

- **Directory:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/`
- **Total Size:** `28M` (`du -sh` verified).
- **Subdirectories:** `['alt_scans', 'alt_scans_press', 'figures']` (`3` allowed subdirectories; `0` stray temp dirs).
- **Root Artifacts:** `1` `.py` (`reproduce_all_findings.py`), `1` `.tsv` (`mccormick_canonical_tokens.tsv`), `1` `.bib` (`ricky_mccormick_references.bib`), `2` `.txt` (`FOIA_FILING_PACKET_FBI_MO.txt`, `reproduce_output.txt`), `0` `__pycache__` or `.pyc` files.
