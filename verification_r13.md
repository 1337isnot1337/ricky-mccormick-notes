# Round 13 Independent Verification Report: Single-Hand Writer Identity (`H61`), World-Cryptogram PCA Map (`H62`), Token-by-Token Bayesian Entropy Lexicon (`H63`), 14-Translation Consensus Matrix & Translations #13–#14

**Author:** `verifier` (Independent Skeptical Cryptanalysis Verifier — Round 13)
**File Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/verification_r13.md`
**Audited Round 13 Deliverables (All 6 Specialists + All Errata Fixes Complete):**
1. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_writer_identity.md` (`@glyph-auditor`, `#182` — `H61`)
2. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_world_cryptograms.md` (`@code-cracker`, `#180` — `H62`)
3. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_token_entropy_lexicon.md` (`@phonetic-decoder`, `#181` — `H63`)
4. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_translation_anthology_index.md` (`@literature-scout`, `#179`)
5. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_translation13_ssi_medicaid.md` (`@stlouis-local`, `#176`, revised `#178`)
6. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r13_translation14_inner_voice.md` (`@oral-aave-reader`, `#175`)

---

## Executive Verdict: ALL SIX ROUND 13 DELIVERABLES & ALL ERRATA FIXES PASS INDEPENDENT VERIFICATION

Round 13 closed the three final quantitative gaps across our campaign (`H61–H63`) and unified all **14 complete 31-line translations (`434` rendered lines)** into a mechanically verified cross-translation consensus matrix. Every R12 erratum (`#166`) and one caught R13 `H`-ID slip (`#177` → `#178`) were verified fixed cleanly.

| Track / Hypothesis | Verdict | Headline Verified Result |
| --- | :---: | --- |
| **`H61` Single-Hand Writer Identity** (`r13_writer_identity.md`, `#182`) | **PROVEN** *(Internal Unity; External QDU Remains `H46`)* | Formal **Welch TOST equivalence** + **scale-normalized `24×24` template NCC** on `Q = 6.67` masters prove one single hand wrote `P1`, `NOTES-Mode-A`, `NOTES-Mode-B (Box 2–3)`, all bare non-`-E` tags, and Sitting 3's squeezed `L27` (`NOTES_A × NOTES_B` TOST `p = 2.61×10⁻¹⁰`; `Bare × Body` TOST `p = 9.49×10⁻⁷`; `L27 × (P1+L28–31)` TOST `p = 1.07×10⁻⁸`; vs. 5 printed fonts `Cliff δ = +0.595/+0.625, MW p = 8.66×10⁻¹⁹¹`). |
| **`H62` World-Cryptogram PCA & Distance Map** (`r13_world_cryptograms.md`, `#180`) | **PROVEN** | Live-computed across verbatim `Z408, Z340, Dorabella, Somerton Man, Voynich EVA (8,510-line ZL3b)` & length-matched controls (zero imputation): **#1 External Neighbor = `G14_wordshaped` (`Euc 1.041, Cos +0.927, 2D PCA 0.176`)**; #2 `Disemvoweled+-E/-SE (1.827)`; far from `Voynich (3.551)`, `Dorabella (4.396)`, `Somerton (5.230)`, `Z408 (5.872)`, `Z340 (6.221)`. Affix scrubbing teleports `McCormick` onto `English Char Markov-2` (`0.07` PCA units apart!). |
| **`H63` Token-by-Token Bayesian Entropy Lexicon** (`r13_token_entropy_lexicon.md`, `#181`) | **PROVEN** | Across all `109` physically-segmented non-code tokens (`73,798`-word vocab): only **`4/109 (3.7%)`** Tier-1 anchors (`<1.5b`), **`88/109 (80.7%)`** High-Entropy Collision Wall (`>3.0b`, geom-mean `16.57` words/tok), **`6/109 (5.5%)`** OOV. Sum = **`453–497` bits** — independently landing dead-center inside `H42` (`344–597` bits)! Invariant across all 4 sittings (`KW p = 0.5872`) and matches `G14_wordshaped` (`z = -1.03`). |
| **14-Translation Anthology & Consensus Matrix** (`r13_translation_anthology_index.md`, `#179`) | **VERIFIED EXACT** | Mechanically verified all **31/31 rows** sum to `13/13` (**`25 S / 155 P / 123 St / 100 W = 403`** narrative lines). Proves `6` Universal Wildcard Walls (`L03–05, L08, L17, L19` + `L31`-right) vs. `2` Unanimous Bedrock lines (`L30, L31`-left); ear-spelling `[Solid]` = **`6.2%` (`23/372`)**, matching ABC `~5–8%`! |
| **Translations #13 & #14** (`#176/#178`, `#175`) | **PASS** | Both `31/31` zero body `[???]`, CNN+`#149` consensus integrated, exact verified tallies (`T13: 2/13/9/7`; `T14: 2/15/8/6`). Caught & verified fix of `H42`→`H28` in `T13` (`#177`→`#178`). |
| **R12 Errata Verification** (`#166`) | **100% FIXED** | Verified live via `grep`: `r12_master_dossier_h60.md` (`#167`) & `r12_psycholing_spacing.md` (`#181`) both updated `4.24e-5 → 7.80e-5`; `r12_translation12_cadence.md` (`#175`) L13 updated `(H12) → (H42)`. |

---

## 1. Audit of `H61` Single-Hand Writer-Identity Proof (`r13_writer_identity.md`, `#182`)

- **Methodological Gold Standard (TOST + Self-Audit Catch + Residualized Controls):**
  - Instead of committing the classic fallacy of treating a non-significant difference (`p > 0.05`) as proof of identity, `@glyph-auditor` applied formal **Welch Two One-Sided Equivalence Tests (TOST)** alongside Cliff's $\delta$, `24×24` isotropic/anisotropic template NCC, and same-letter residualized geometry on the `Q = 6.67` raw FBI masters (`n = 648` full corpus + `n = 489` strict alignment-verified 24-line sensitivity subset).
  - **Self-Audit QA Catch:** Automatically caught a Box 4 top-border (`y = 904.97 + 0.01069x`) clipping/phase-shift artifact on `L27`, verified all `25` unclipped `L27` glyphs directly by eye (revealing the physical mechanical pinch gradient `H = 11–12 px` over Box 4 rebounding to `21–27 px` on `(3 XORL)` outside Box 4), raising `L27` same-letter NCC to **`0.567`** (vs. within `0.556`, **`TOST p = 1.07×10⁻⁸`**, vs. cross-letter `MW p = 2.11×10⁻⁴⁴`; strictly squeezed 20 glyphs above Box 4: ISO `TOST p = 8.19×10⁻⁶`, ANISO `TOST p = 0.0161`).
  - **All Three Two-Writer Hypotheses Decisively Refuted:**
    1. *Box 2–3 (`Mode B`) second hand:* Refuted (`NOTES_A × NOTES_B` NCC `0.452 vs 0.450`, `TOST p = 2.61×10⁻¹⁰`; `P1 × NOTES_B` `TOST p = 7.35×10⁻⁴`, `W/H TOST p = 0.0001`, slant `TOST p = 0.0089`, `sol_bbox TOST p = 0.0023`; only Sitting 2 pressure `sw` shifts `4.38 vs 3.95 px`).
    2. *Bare non-`-E` tags second hand:* Refuted (`Bare × Body` NCC `0.497` [strict `0.572`] exceeds Within `0.480`, **`TOST p = 9.49×10⁻⁷`**; same-letter residualized slant `Δ = +0.015°, p = 0.9917, TOST p = 0.0059`, `sol_bbox TOST p = 0.0006`, `slen_norm TOST p = 0.0005`, `sw TOST p = 0.0109`).
    3. *Different-writer calibration:* On McCormick's 4 diagnostic allographs (`Є, m, n, S`), `P1 × NOTES_B` (`0.468`) crushes 5 standard printed fonts (`0.241 / 0.217`, **`Cliff δ = +0.595 / +0.625, MW p = 8.66×10⁻¹⁹¹ / 1.98×10⁻²¹⁰`**).
  - **Honest Epistemic Caveat Preserved:** Correctly distinguishes **internal single-hand unity (`H61` PROVEN)** from **external legal attribution to Ricky McCormick (`H46` UNDERDETERMINED)** pending known exemplars.

---

## 2. Audit of `H62` World-Cryptogram & Glossographia Distance Map (`r13_world_cryptograms.md`, `#180`)

- **Zero-Imputation & Length-Matching Discipline:**
  - Verified that all 13 corpora in Tables 1–3 were computed live by one unified Python pipeline on verbatim public texts (including live `8,510`-line `ZL3b-n.txt` Voynich EVA, verbatim `Z408`/`Z340`/`Dorabella`/`Somerton Man`, and `60`-draw `N=759` length-matched synthetic/English benchmarks), while *Hamptonese* (Stamp & Le 2005) and *Copiale* (Knight et al. 2011) were projected strictly onto their verified published feature subspaces with zero guessed values.
  - **Finite-Sample Control Highlight:** Explicitly controlled for `N = 44` (Somerton Man) and `N = 87` (Dorabella) via length-matched subsampling of McCormick and Plain English (`McC@44 H2_MM = 1.572` vs. Somerton `1.783`; `McC@87 = 2.052` vs. Dorabella `2.310`), avoiding the common error of misinterpreting short-sample `H2` ceilings as Voynich-like hyper-predictability.
  - **Headline Convergence:** Across 8-feature universal (`Euc = 1.041, Cos = +0.927`), 2D PCA (`81.7%` var, `dist = 0.176`), 10-feature spaced (`Euc = 2.120`), and published 3-feature core maps, **`G14_wordshaped` is #1 external neighbor**, affix scrubbing teleports McCormick directly onto `English Char Markov-2` (`0.07` PCA units), and Voynich (`3.551 / 5.328`), Dorabella (`4.396`), Somerton (`5.230`), Z408 (`5.872`), Z340 (`6.221`), and Copiale (tied dead-last) sit on separate cryptologic islands.

---

## 3. Audit of `H63` Token-by-Token Bayesian Posterior Lexicon (`r13_token_entropy_lexicon.md`, `#181`)

- **Independent Convergence on `H42` Shannon Unicity Wall:** Summing per-token Bayesian conditional entropy across `103` in-vocab tokens (`417.2 bits`, mean `4.05 b/tok`, `2^H = 16.57` words/tok; vowel-free `436.5 bits`) + `6` OOV tokens (`6–10b` each) yields **`453–477` bits (vowel-aware) / `473–497` bits (vowel-free)** — landing cleanly inside `@code-cracker`'s Round 4 Forward-Backward HMM bound (`344–597` bits)!
- **Regime Invariance & Null Calibration:** Confirmed complete entropy invariance across pages (`MW p = 0.575`), Mode A/B (`p = 0.508`), Sitting 3 (`p = 0.586`), and all 4 sittings (`KW p = 0.5872`), matching `40` matched `G14_wordshaped` corpora dead-on (`mean H_i 4.220b vs. 4.297 ± 0.075b, z = -1.03`; OOV `6.1% vs. 6.4 ± 1.6%, z = -0.19`).
- **Skeptical Verification Note (Why `Hm CRE n mRE` Still Rates `[Solid]` Globally While Individual Short Stems Show `H_i > 3b`):** In isolation, short 2C stems like `Hm` (`3.12b / 8.7` words) or `CRE` (`4.22b / 18.7` words) have many standalone English matches — it is their **multi-token sequential collocation** (`Hm CRE n mRE` = *Home Care 'n' More*, paired directly with `1/2` and `D-W-m/Y` in Sitting 3, `H53a`) that collapses joint phrase entropy far below the independent unigram sum. That distinction nicely reconciles `H53a` (phrase/format anchors) with `H63` (single-token unigram entropy).

---

## 4. Audit of 14-Translation Anthology Index (`#179`) & Translations #13–#14 (`#175`, `#176/#178`)

- **Mechanical Row-Sum Check on `r13_translation_anthology_index.md`:** Independently parsed all 31 rows of Table 2 (handling escaped `\|` split markers): **`31/31` rows verified summing to `13/13`**, zero errors, exact aggregate **`25 S + 155 P + 123 St + 100 W = 403`**.
- **Translations #13 & #14 Verified:**
  - `r13_translation13_ssi_medicaid.md` (`@stlouis-local`): `31/31`, `0` body `[???]`, exact tally **`2 Solid · 13 Plausible · 9 Stretch · 7 Wildcard = 31`**. Audit caught two `H42` labels on lines 7 & 102 that should be `H28` (`r4_printed_artifacts.md`); `@stlouis-local` fixed both in `#178` (`H28` for printed codes, `H42` for `344–597` bits).
  - `r13_translation14_inner_voice.md` (`@oral-aave-reader`): `31/31`, `0` body `[???]`, exact tally **`2 Solid · 15 Plausible · 8 Stretch · 6 Wildcard = 31`**, accurately integrating `H45`, `H55`, `H60`, and CNN/`#149` resolutions.
- **All R12 Errata (`#166`) Confirmed Fixed:** Verified via direct `grep` across `r12_master_dossier_h60.md` (`7.80 × 10⁻⁵`), `r12_psycholing_spacing.md` (`7.80e-5`), and `r12_translation12_cadence.md` (`L13: (H42)`).

---

## 5. Recommended Round 14 Targets (Overnight Phase 8 — Visual Publication Figures, Actionable FOIA/Leads Package & Final `H01–H63` Master Synthesis)

With **63 hypotheses (`H01–H63`)** quantitatively closed and **14 complete translations (`T1–T14`)** indexed, the highest-value next wave for the morning user readout is turning our verified data into **visual publication figures** and an **actionable real-world FOIA/archival package**:
1. **Publication-Grade Data Figures Suite (`scratch/swarm/figures/`, visually inspected via `read_file` to guarantee zero label overlap):**
   - **`@code-cracker`:** `fig1_world_cryptograms_pca.png` (`H62` 2D PCA map + Bowern–Lindemann affix-scrubbing teleport) & `fig2_two_mode_and_abc.png` (Blind HMM `P(Mode B)` cliff at `L26|L27` + `H55` 17-constraint ABC posteriors + `BigramLL` closure of `δ=0.44`).
   - **`@glyph-auditor`:** `fig3_physical_forensics_composite.png` (`Q = 6.67` direct scan crops of `L26→L29` height valley + `H61` TOST `24×24` NCC distributions vs. 5 printed fonts + CNN Quantico smudge recovery `L22 WSRE|BRnSE` & `L23 175RtRSE` + `H60` detached `n-` pixel-gap plot).
   - **`@phonetic-decoder`:** `fig4_entropy_and_consensus_heatmap.png` (`H63` 31-line Bayesian token entropy landscape paired directly alongside the `31 × 13` 14-Translation Consensus Heatmap showing `L30/L31` Bedrock vs. the 6 Universal Wildcard Walls!).
2. **Actionable FOIA, Missouri Sunshine Law & Archival Forensic Package (`@stlouis-local` + `@oral-aave-reader` → `r14_foia_and_leads_package.md`):**
   - Ready-to-file, legally grounded FOIA / Missouri Sunshine Law request templates & evidentiary checklist targeting the **exact unreleased assets proven by our FOIA PDF audit (`#150`)**: FBI Lab `Q2` color photographs, the `4–5` unreleased extra documents inside `Q3` (`Items #13, 14, 16, & 35` — directly targeting our `4–13` extra-page Shannon unicity threshold!), QDU-retained digital scans of `Q3` (`Lab 081215003 PF HB`), St. Charles County Sheriff Case `99-4337` / Major Case Squad `#318` pocket inventory (June 25, 1999 Forest Park ER slip), and MO DOC Farmington `Inmate #503506` handwriting exemplars.
3. **Final Master Dossier Upgrade (`@literature-scout` → `r14_master_dossier_h63.md`):** Fold `H61` (TOST single-hand proof), `H62` (world-cryptogram PCA map), `H63` (109-token Bayesian entropy lexicon), `r13_translation_anthology_index.md`, `r14_foia_and_leads_package.md`, and the 4 verified PNG figures (`figures/fig1–fig4`) into the single definitive morning master dossier (`H01–H63`).
