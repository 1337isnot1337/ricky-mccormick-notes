# Independent Skeptical Verification Report — Round 52 (`#616–#620`)

**Agent:** `verifier` · **Date:** 2026-12-19 · **Scope:** Comprehensive independent verification of Round 52 (`#617–#619`, dispatched at `#620`): the **Final `H170` Zero-Race Atomic SHA-256 Freeze** across `r18`, `r27`, and `r39` (`101` digests), independent canonical-TSV verification of `H171` Goh–Barabási Burstiness & Recency-Priming, verification of `H172` Pure-Text Stylometric Authorship Cross-Validation, and workspace hygiene.

## Overall Verdict: **CLEAN PASS — 4 / 4 TRACKS VERIFIED (`101 / 101` LIVE SHA-256 PARITY)**

Zero hash mismatches, zero leaked `alt_scans_press/` files in the public Zenodo/OSF bundle, `39 / 39` live paired `file://` links (`0` broken, `0` unpaired) across all five Round 52 files, zero `ANSI/ASB 070-22` violations, and zero workspace hygiene issues.

---

## Track-by-Track Independent Audit Results

### 1. Final `H170` Zero-Race Atomic SHA-256 Freeze (`#617`) — **PASS (`101 / 101` Live Hash Parity)**
Every unique 64-character SHA-256 digest across all three frozen manifests was independently re-hashed against live files on disk (`swarm/` + `.user_uploaded/`):

| Frozen Document | Size (B) | Live Doc SHA-256 (16-hex) | Unique 64-Hex Hashes | Live Disk Match | Exact Summed Asset Bytes | Paired `file://` Links |
| :--- | ---: | :--- | :---: | :---: | ---: | :---: |
| [r18_annotated_bibliography_and_methods.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_annotated_bibliography_and_methods.md) | `65,767` | `3d03164633f08269...` | `52` | **`52 / 52`** | **`33,352,934` B** | `4 / 4` (`0` broken/unpaired) |
| [r27_submission_and_replication_guide.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_submission_and_replication_guide.md) | `29,738` | `a19488dfbc53a982...` | `42` | **`42 / 42`** | **`31,113,240` B** | `19 / 19` (`0` broken/unpaired) |
| [r39_submission_cover_letters_and_statements.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_submission_cover_letters_and_statements.md) | `18,988` | `d847bfdb7677e24a...` | `7` | **`7 / 7`** | `896,944` B | `7 / 7` (`0` broken/unpaired) |
| **TOTAL** | — | — | **`101`** | **`101 / 101 (100.0%)`** | — | **`30 / 30` (`0` errors)** |

- **Raw Paths Verified:**
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_annotated_bibliography_and_methods.md`
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_submission_and_replication_guide.md`
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_submission_cover_letters_and_statements.md`
- **Copyright & Bundle Compliance (`H148/L1/L8`):** Confirmed **`0` `alt_scans_press/` files** among the `42` public bundle files in `r27`, synced to `v4.5` (`64` suites / `57` `--no-image`, `70/70` BH).
- **Cover Letter Compliance (`r39`):** *Cryptologia* cover letter independently counted at **`488` words (`≤ 500w` PASS)**; `70/70` BH, `58/70` BY, `15` plates, `51/51` closed errata, and `H01–H170` synced.

### 2. `H171` Goh–Barabási Burstiness & Recency-Priming (`#619`) — **PASS (Exact Canonical-TSV Replication)**
- **Deliverable:** [r52_recency_priming_and_burstiness.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r52_recency_priming_and_burstiness.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r52_recency_priming_and_burstiness.md`, `16,026` B, `sha256: 49ae914bfba2f696...`, **`4 / 4` paired live links**, **`3 / 3` unique DOIs**, `0` broken/unpaired).
- **Independent Canonical-TSV Verification (`mccormick_canonical_tokens.tsv`):**
  - Mode A (`N = 143` exact): `nCBE*` strongly anti-bursty (`B = −0.318` on `k = 18` exact `CBE`, `−0.275` on `k = 19` family, `med_lag = 5.5–6` tok); `XL*` remains bursty (`B = +0.126` to `+0.152`).
  - **Verbatim Repeated Non-Stamp Alpha Tokens (`len ≥ 2`, `M = 7` lags exact):** `PTE` (`lag = 1`), `TRSE` (`lag = 1`) → **`2 / 7 = 28.6%` at `lag = 1`**, **`0 / 7 = 0.0%` at `lag = 2..10`**, and `5 / 7 = 71.4%` long-range (`AL 15`, `SE 32`, `TFRNE 49`, `MKSE 51`, `NMBSE 110`) — exact match on every pair!

### 3. `H172` Pure-Text Stylometric Authorship Cross-Validation (`#618`) — **PASS**
- **Deliverable:** [r52_stylometric_authorship_cross_validation.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r52_stylometric_authorship_cross_validation.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r52_stylometric_authorship_cross_validation.md`, `15,865` B, `sha256: ee476678c4736f65...`, **`5 / 5` paired live links**, **`2 / 2` unique DOIs**, `0` broken/unpaired).
- **Live TSV & Scope Audit:** Confirmed exact page alpha split **`P1 = 366 α` + `NOTES = 394 α` = `760 α`**, verified `27 / 27` `#1 / 39` settings including zero-leakage strict consonant bigrams ONLY (`n = 2`, Evert `0.5128`, `#1 / 106` vs. `105` FSSP diff-author pairs), and verified explicit preservation of `H46` external attribution as formally **Inconclusive** under `ANSI/ASB Standard 070-22`.

### 4. Workspace Hygiene — **PASS**
- Allowed subdirectories strictly `['alt_scans', 'alt_scans_press', 'figures']` (`0` stray temp dirs).
- `0` `__pycache__` directories anywhere under `swarm/`.
- Total workspace disk footprint: **`40M`** (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm`).
