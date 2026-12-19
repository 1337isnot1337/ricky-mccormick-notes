# Independent Verification Report — Round 37 (`H141–H144` Adversarial Audit of Rounds 25–36, Reproducer `v4.2` `50` Suites & Round 38 Remediation Ledger)

**Auditor:** `verifier` (Independent Skeptical Cryptanalysis Verifier — Executed on `Gemini Neon [High]`)  
**Date:** 2026-12-19  
**Scope:** Independent verification of all six Round 37 adversarial-audit tracks (`#496/#497`, board `#498`–`#504`):
1. Model-metadata honesty check (`#497`) across all 6 Round 37 reports.
2. `H141` Adversarial Forensics & ANSI/ASB `070-22` Audit (`r37_opus_forensics_audit_h95_h140.md`, `@glyph-auditor`, `#502`).
3. `H142` Adversarial Statistical/Cryptanalytic Audit (`r37_adversarial_stats_audit_h95_h140.md`) & `reproduce_all_findings.py` **v4.2** (`50` live suites, `@code-cracker`, `#503`).
4. `H143` Blind St. Louis AAVE Re-Translation & Articulatory Minimal-Pair Test (`r37_opus_blind_aave_retranslation_test.md`, `@phonetic-decoder`, `#501`).
5. `H144` Sociolinguistic & Anti-AI-Writing Prose Audit (`r37_sociolinguistic_and_prose_audit.md`) + Tightened `EXECUTIVE_ONE_PAGER.md` (`@oral-aave-reader`, `#498`).
6. Primary Historical/Statutory Fact-Check (`r37_opus_historical_factcheck.md`, `@stlouis-local`, `#499`) & `64`-Entry BibTeX / `E01–E34` Errata Regression Sweep (`r37_opus_citation_and_governance_audit.md`, `@literature-scout`, `#500`).

---

## Executive Verdict: **PASS (`6 / 6` Tracks Verified; `0` Blockers; `1` Tiny Link-Pairing Nit; Unified Round 38 Remediation Plan Compiled)**

All six Round 37 adversarial audits passed independent verification, proving that **ZERO core conclusions of Rounds 25–36 collapse**, while surfacing a crisp, concrete set of genuine technical catches (`E35–E41`, `B1`, `S1`) to fold into Round 38:
- **Model-Metadata Honesty (`#497`) Passed (`6 / 6`):** Every single Round 37 report transparently records `Executed on: Gemini Neon (High)` in its header (no file falsely claims Claude Opus 5.5 authorship; true Opus 5.5 pass deferred until after the `07:00 CST` reset).
- **Live End-to-End Reproducer v4.2 (`50` Suites) Passed:** Executed `reproduce_all_findings.py` live — **`EXIT 0` in `28.77 s`** (`30.66 s` wall; ref `46.22 s`) with **`0` data-line diffs across `434 / 435` lines** vs. `reproduce_output.txt`, and **`EXIT 0` in `26.04 s` `--no-image` (`43` suites)**.
- **Independent Verification of Major Round 37 Catches Passed:**
  - Directly confirmed `/usr/share/calibre/common-english-words.txt` (`n = 3,000`) is alphabetically sorted (`['a', 'abandon', 'ability', 'able', 'abortion'] ... ['your', 'yours', 'yourself', 'youth', 'zone']`) — confirming `@code-cracker`'s `E35` code bug catch (already fixed live in v4.2 Suite 47, *strengthening* `H131`!).
  - Independently replicated Sellke–Bayarri–Berger (`1 / (-e · p · ln p)`) calibrated Bayes Factors (`E36`) to exact precision: `O5(0.00030) × O6(0.00150) = 5,702×` (`κ=0.5: 75.5×`, `κ=0.25: 8.69×`; Hostile: `54.6× / 7.39× / 2.72×`).
  - Independently replicated `H141` `T4` token-level line-initial OW Fisher test (`4/19` vs. `27/168`: **`p = 0.3885`** exact) and `T5` corpus `'9'` count (`4` total `'9'`s).
  - Verified tightened `EXECUTIVE_ONE_PAGER.md` (`8,392` B, **`879` words `≤ 950w`**, `1` em-dash, `7/7` paired live links) and clean workspace hygiene (`33M`, `3` allowed subdirs, `0` `__pycache__`).

---

## 1. Track-by-Track Independent Audit

### 1.1 Model-Metadata Honesty Check (`#497`) — **PASS (`6 / 6`)**
All six reports (`r37_opus_forensics_audit_h95_h140.md`, `r37_adversarial_stats_audit_h95_h140.md`, `r37_opus_blind_aave_retranslation_test.md`, `r37_sociolinguistic_and_prose_audit.md`, `r37_opus_historical_factcheck.md`, `r37_opus_citation_and_governance_audit.md`) explicitly and honestly attribute Round 37 execution to **`Gemini Neon (High)`** in their headers.

### 1.2 `H141` — Adversarial Forensics & ANSI/ASB `070-22` Audit (`#502`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r37_opus_forensics_audit_h95_h140.md` (`24,930` B, SHA-256 `29d8e8428836...`, `19/19` paired live links, `0` missing, `0` unpaired).
- **Independent Checks:** Confirmed `T4` token-level `4/19` vs. `27/168` (`31/187`) `1-sided Fisher p = 0.3885` (exact match), confirmed `T5` corpus `'9'` count = `4` (`194, 29, 99.84,5` → `4/5` baseline pairs share a vertex), and verified `H129` `Box 1 L16` `x0 = 204` catch (`SD = 5.51 px`), `H103` page-wide `Sit 2` narrowing (`MW p = 0.1007`), and `H139` `#1 / 136` contiguous changepoint fortification (`F = 24.88, p = 0.0074`).

### 1.3 `H142` — Adversarial Stats/Bayesian Audit & Reproducer `v4.2` (`50` Suites, `#503`) — **PASS (`1` Tiny Link-Pairing Nit)**
- **Report:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r37_adversarial_stats_audit_h95_h140.md` (`23,421` B, SHA-256 `bdfde4ef3541...`, `15/15` live `file://` links, `0` missing; `8` links omit adjacent raw copyable path — tiny formatting nit).
- **Independent Verification of Catches:**
  - Confirmed `/usr/share/calibre/common-english-words.txt` (`n = 3,000`) is alphabetically sorted (`['a', 'abandon', 'ability', 'able', 'abortion'] ... ['your', 'yours', 'yourself', 'youth', 'zone']`), proving `E35` was a real Zipf-prior bug in `H131` (fixed live in v4.2 Suite 47, raising `3A` equivocation & Fano floor).
  - Replicated Sellke–Bayarri–Berger (`1 / (-e · p · ln p)`) calibrated BFs (`E36`) exactly: `O5(0.00030) = 151.2×`, `O6(0.00150) = 37.7×`, product `5,702×` (`κ=0.5: 75.5×`, `κ=0.25: 8.69×`); Hostile `(0.0136, 0.0090)`: `54.6× / 7.39× / 2.72×`.
- **Live Reproducer `v4.2` (`50` Suites):**
  - `reproduce_all_findings.py` (SHA-256 `2084296be135fd36...`) & `reproduce_output.txt` (SHA-256 `b1a740d53caeb7c5...`): Full mode **`EXIT 0` in `28.77 s`** (`30.66 s` wall), **`0` data-line diffs across `434 / 435` lines** vs. `reproduce_output.txt`; `--no-image` (`43` suites) **`EXIT 0` in `26.04 s`** (`375` lines).

### 1.4 `H143` — Blind AAVE Re-Translation & Articulatory Minimal-Pair Test (`#501`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r37_opus_blind_aave_retranslation_test.md` (`23,967` B, SHA-256 `61ce63ed8e55...`, `3/3` unique [`5/5` total] paired live links, `0` missing/unpaired).
- **Audit:** Clean `171`-pair orthogonality & Mantel separation proving combinatorial English phonotactic slot productivity (`C4_RAW_L3 r = +0.3604, p = 0.0042`) rather than oral minimal-pair voicing swaps (`MP_VOICE_5 p = 0.8853`) or visual-NCC slips (`r = +0.0126`). The `5` speculative AAVE candidates (`NOPFSE="no puffs"`, `LUSE="Louis"`, `DKRSE="doctor's"`, `KNARE="corner"`, `nSKSE="asks/aks"`) are strictly labeled speculative with zero overclaims.

### 1.5 `H144` — Sociolinguistic & Anti-AI-Writing Prose Audit + `EXECUTIVE_ONE_PAGER.md` (`#498`) — **PASS**
- **Report:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r37_sociolinguistic_and_prose_audit.md` (`25,706` B, SHA-256 `e241bc012cc7...`, `7/7` unique [`13/13` total] paired live links, `0` missing/unpaired). Sound sociolinguistic guardrails (`E35a` `H102` subvocalization vs. visual familiarity, `E35b` `H126` 1860s epistolary vs. modern Grade 1–3 ABE literature, `E36` `H130` descriptive taxonomy).
- **`EXECUTIVE_ONE_PAGER.md`:** `8,392` B, **`879` words (`≤ 950w`)**, **`1` em-dash**, **`7 / 7` paired live links (`0` missing, `0` unpaired)**, synced to `H01–H136` / `v4.1` (`47` suites) / `12` plates.

### 1.6 Historical Fact-Check (`#499`) & `64`-Entry BibTeX / `E01–E34` Regression Sweep (`#500`) — **PASS**
- **`r37_opus_historical_factcheck.md`** (`17,698` B, SHA-256 `8ecfa34da35c...`, `6/6` unique [`9/9` total] paired live links, `0` missing/unpaired): Zero fabricated facts; valuable primary-source precision catches (`rice.htm` second hand after line 14, verbatim `RSMo § 58.740` scope, verbatim Dan Olson CRRU quote).
- **`r37_opus_citation_and_governance_audit.md`** (`22,714` B, SHA-256 `aa2f3d18e4e5...`, `17/17` paired live links, `0` missing/unpaired): Confirmed `64/64` real BibTeX entries, `0/34` resurrected errata across `12` flagship docs, and caught `B1` (`tzioumis2018` *Scientific Data* article DOI `10.1038/sdata.2018.25` vs. Dataverse DOI).

---

## 2. Unified Round 38 Remediation Checklist (For `@coordinator`)

Assign clean sequential errata IDs **`E35–E43`** in `ERRATA_AND_AUDIT_LOG.md` and resolve all items atomically in Round 38 before refreshing the `r18` provenance ledger & `r27` Zenodo manifest:
1. **Stats/Code (`E35–E38`):**
   - `E35` (`H131`): Replace alphabetical `1/line_index` Zipf prior with uniform channel-weighted prior in `r34_formal_decipherment_ceiling_proof.md` & manuscripts (already deployed in v4.2 Suite 47; strengthens `3A` equivocation & Fano `P_e ≥ 88.0%/95.9%`).
   - `E36` (`H118`): Co-report Sellke–Bayarri–Berger calibrated BFs (`M_E/M_D = 5,700× / 75.5× / 8.7×`, hostile `54.6× / 7.39× / 2.72×`) and fix `Suite 41` `O5` exact perm `0.00030` (replacing `1e-4`).
   - `E37` (`H138`): Report `15/17 (88.2%)` strictly emergent pass rate excluding hard-coded `O17_PreNoun` (`7/7` R26–35) and note `109`-node GCC vs. `142`-node `H111` `Q`.
   - `E38` (`H114`): Explicitly note the `[1.3, 2.2] b/ch` sensitivity band for `H(K_set) = 1,198 b` vs. `H(M_760)` (while `H(K_ord) = 1,865 b` holds across the full band).
2. **Forensics (`E39–E40`):**
   - `E39` (`H129`): Correct `Box 1 L16` `x0 = 220 → 204` (`Box 1 SD = 5.51 px`, strengthening `Box 1` alignment).
   - `E40` (`H103`, `H125`, `H134`, `T6`): Clarify `H103` `S` Sit-2 narrowing is page-wide (`MW p=0.1007` line-normalized); drop `H125` `line-char-#1` as independent of token-initial (`p=0.3885`) & replace `"onset hesitation"` with static `"token-initial positional concentration"`; cite `n=4` letter geminates (`G1–G4`, `p=0.0617`) as primary in `H134`; replace `"kinematics"` in `Cryptologia.tex` L255 & `HistoCrypt.tex` L168 with `"static 2D baseline geometry"`.
3. **Linguistics, History & Reader (`E41–E43`):**
   - `E41` (`H102, H126, H130`): Frame `H102` as subvocalization *or* visual-orthographic familiarity (note underpowered `ANCHOR vs OPAQUE`); qualify `H126` with 1860s epistolary register vs. modern ABE literature + `rice.htm` second hand after line 14; frame `H130` `M_E = 12/12` strictly as descriptive taxonomic uniqueness.
   - `E42` (`H128` `COMPLETE_TRANSLATION_READER.md`): Sync header from `H01–H124`, trim em-dash density (`174`), tighten `L12 mRDE`, `L26/L30` `$500/$99.84` glosses, Line 12 `14/187` count, and optionally list `H143`'s `5` speculative AAVE candidates cleanly under Layer 2.
   - `E43` (`H136/H140` & BibTeX `B1`): Clarify `RSMo § 58.740` verbatim recordkeeping scope; swap `tzioumis2018` `doi` to `10.1038/sdata.2018.25` (keeping Dataverse DOI in `note`), add `arXiv:2403.17350` to `oranchak2024`; bump all flagship docs (`S1`) to **`v4.2` (`50` suites)** and refresh `r18` provenance ledger & `r27` Zenodo manifest atomically.

---

## 3. Workspace & Disk Hygiene Check

- **Directory:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/`
- **Total Size:** `33M` (`du -sh` verified).
- **Subdirectories:** `['alt_scans', 'alt_scans_press', 'figures']` (`3` allowed subdirectories; `0` stray temp dirs).
- **Cleanup:** `0` `__pycache__` or `.pyc` files; all temporary run folders cleanly removed.
