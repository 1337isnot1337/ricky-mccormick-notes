# Independent Skeptical Cryptanalysis Verification Report — Round 3 (Deep Untested Mechanisms, Medical/Prison/Street Forensics, `R = 16.7%` Discovery & Round 4 Roadmap)

**Author:** `verifier` (Independent Cryptanalysis Auditor)
**Audited Round 3 Reports:**
- `@oral-aave-reader` (`#39`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r3_street_courier.md`
- `@stlouis-local` (`#40`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r3_medical_forensics.md`
- `@code-cracker` (`#41`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r3_partial_cipher.md`
- `@literature-scout` (`#42`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r3_prison_and_alignment.md`
- `@phonetic-decoder` (`#43`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r3_compression_models.md`
- Prior verified baselines: `verification_report.md` (Round 1) & `verification_r2.md` (Round 2).

**Bottom-Line Round 3 Verdict:** **ONE MAJOR NEW STRUCTURAL DISCOVERY (the `R = 16.7%` excess is 100% localized in stem-final `-RE`/`-RSE`, $p = 8.32 \times 10^{-7}$ vs. `common_3k`, paired with secondary `-L` and `-B` coda enrichment), ZERO DECIPHERMENT BREAKTHROUGHS, AND FIVE MAJOR HYPOTHESIS CLASSES DECISIVELY FALSIFIED.** Partial-alphabet/vowel-as-consonant ciphers, sparse `k = 2..5` substitutions, metathesis, stressed-syllable IPA clipping, 1999 ER/pharmacology/`-XL`-drug records, 1990s Missouri prison kites, `NOTES ↔ P1` draft-to-clean-copy alignment, and all three 1999 street-life genres (marijuana courier, Fairmount `TOTE`/MO Lottery, route instructions) all failed matched controls and positive-control calibrations. In the 9-constraint minimal generative competition, **structured rhotic-AAVE pseudo-writing with motor echo + `{-E,-SE,-RE,-RSE}` (`G14`, `RMS_z = 0.74`)** now achieves the tightest overall fit, followed closely by the **50/50 hybrid (`G13`, `0.89`)** and **topic-split deformed rhotic AAVE with `-R` bias (`G15`, `1.06`)**.

---

## 1. Independent Verification & Tightening of Round 3 Findings

### Audit 1 — The `R = 16.7%` Excess Mystery (`#43`): **MAJOR DISCOVERY CONFIRMED + TWO TIGHTENINGS**
Independent replication on consensus non-code $C \ge 2$ tokens and unique types against everyday `common_3k` (eliminating any Python-stdlib technical-vocabulary bias) and `en-US.dic` (`48,574` base words) **confirms `@phonetic-decoder`'s discovery completely**:

- **Non-final `R` (initial + onset + medial combined):** Observed **`19/161 (11.80%)`** vs. `common_3k` **`12.97%`** (**two-sided $p = 0.726$** — literally ZERO non-final `R` excess, independently confirming `@code-cracker`'s falsification of `R`-as-vowel).
- **Stem-final `-R` (immediately before `-SE`/`-E`):** Observed **`29/95 (30.53%)`** of non-code tokens vs. `common_3k` **`11.74%`** (**one-sided $p = 8.32 \times 10^{-7}$**; `en-US.dic` base = `11.04%`) and **`24/85 (28.2%)`** of unique types (**two-sided $p = 3.03 \times 10^{-5}$**; `2.40×` enrichment).
- **Independent Discovery During Audit — Full Stem-Final Coda Enrichment Profile (Non-Code $C \ge 2$ Types vs. `common_3k`):**

| Stem-Final C | Observed Types | `common_3k` Rate | Ratio | Exact 2-Sided `p` | Structural Pattern |
| --- | ---: | ---: | ---: | ---: | --- |
| **`-R`** | **`24/85 (28.2%)`** | `11.7%` | **`2.40×`** | **`3.03 × 10⁻⁵`** | `-RE` (`11/33 = 33.3%`), `-RSE` (`13/45 = 28.9%`) |
| **`-L`** | **`14/85 (16.5%)`** | `9.2%` | **`1.78×`** | **`0.0361`** | `-LE` / `-LSE` (liquids `-R` + `-L` = **`38/85 = 44.7%`** vs. `20.9%`, **$p = 1.0 \times 10^{-6}$**) |
| **`-B`** | **`4/85 (4.7%)`** | `0.4%` | **`10.61×`** | **`5.89 × 10⁻⁴`** | `nMBSE`, `nPBSE`, `nBSE`, `RBSE` — echoing `nCBE` (18×) |
| `-T`, `-N`, `-D`, `-M`, `-K` | `15.3%, 12.9%, 5.9%, 3.5%, 3.5%` | `16.6%, 12.5%, 6.7%, 2.8%, 2.8%` | `0.88–1.26×` | `0.52–1.00` | Completely normal English word-final rates |

- **Two Skeptical Tightenings on `#43`:**
  1. **`BARE` vs. `-SE/-E` Fisher test:** On strict non-code $C \ge 2$ bare types (`n = 7`: `HLD, HM, MND, NCUTCTRS, NMN, STS, TF`), `24/78` vs. `0/7` yields Fisher **`p = 0.1834`** (directionally consistent, not independently significant at `n = 7`; `#43`'s `p = 0.0314` relied on adding 5 extra bare units).
  2. **`-RE/-RSE` is NOT a simple deletable dummy suffix:** On the `11` unique $C \ge 3$ `R`-final types, `9/11` already match English `-er/-or/-r` skeletons **with `R` kept** (`CITRSE`, `DPRE`, `FLRSE`, `NLSRE`, `NUNUTRE`, `ONDRSE`, `RTRSE`, plus `CRE n mRE`), while stripping `R` from the two non-matching $C \ge 3$ stems (`PNRTRSE`→`PNRT`, `DKRSE`→`DK`) unlocks **zero** new common words. What is proven is a **massive coda preference for liquids (`-R` 2.4×, `-L` 1.8× → `44.7%`) plus `-B` (`10.6×`) before `-E`/`-SE`** — consistent with both coda-rhyme perseveration (`G14`) and `-er/-le` lexical bias (`G15`).

### Audit 2 — `NOTES ↔ P1` Alignment & Architectural Contrast (`#42`): **INDEPENDENTLY VERIFIED**
- Independent exact-token LCS replication confirms **zero draft-to-clean-copy alignment**: literal order `obs = 11` vs. line-permutation null `12.42 ± 0.95` (`z = -1.49`); `↑`-arrow reordered `obs = 13` (`z = +0.61`).
- Architectural differentiation between the two companion sheets is independently verified: `P1` has lower TTR (`67.0%` vs. `80.0%` on E-split tokens, Fisher `p = 0.0487`; `67.8%` vs. `88.1%` raw, `p = 0.00075`), mutually exclusive `PRSE+TFRNE` (`8/91` vs. `0/100`, Fisher `p = 0.00224`), more parenthesized clauses (`69.2%` vs. `16.7%`, `p = 0.0075`), higher `nCBE` density (`14.4%` vs. `5.0%`), and *more* live overwrites (`12.2%` vs. `5.9%`), whereas `NOTES` is `3×` more numeric (`13.9%` vs. `4.4%`).

### Audit 3 — Round 3 Falsification Quality Checks (`#39`, `#40`, `#41`, `#42`, `#43`)
All five Round 3 negative verdicts passed independent rubric scrutiny (matched controls, positive-control calibration, Bonferroni correction, and primary-fact verification):
- **`#41` (Partial/Vowel-as-Consonant/Sparse `k=2..5`/Metathesis Ciphers):** Exemplary positive-control calibration (`100/100` homophonic positive control vs. `4.2%` observed; `+58.1..+92.2` sparse-SA positive control vs. `+12.2..+23.5` observed = Null B `z = +0.51..+1.59`; `45/45` `Swap(0,1)` positive control vs. Null B `z = -0.12` free metathesis; clean `C→C` `J1` safeguard against vowel-shrinkage artifacts). Also proves `J2` negative theorem: **0/6** recurring anchors can consistently act as finite `VERB`, `MODAL`, `PREP`, or `CONJ`.
- **`#40` (1999 ER/Pharmacology/`-XL` Drugs/Vitals):** Decisive matched-control kill (`MED1999` `4.36±0.75` ties `VET_BOTANY` `3.90±0.31` and loses `P = 0.000` to `AUTO_MACHINERY` `8.00` precisely because `AUTO_MACHINERY` is packed with short `R`-final English stems!). Also exposes lethal clinical/arithmetic kills: `99.84,5` has only 5 digits (reusing `8` and `4` twice for `99.8°F + 84 + 4.5` is illegal), `35`/`651` glucose = fatal coma, SpO2 `71–75%` = acute respiratory failure, `0/8` 1999 `-XL` drug matches, and `0` standard ER Sig/abbreviations (`BID/TID/PRN/MDI/EKG/BJC/MC+`). Sole verified hospital-form artifact: **`D-W-m[/,-]Y` = 1990s ER triage/UB-92 symptom-duration selector** alongside `Hm CRE n mRE` (1999 BJC Home Care) + isolated `ALPNTE` (*Alupent*) + `nSREONSE` (*insurance*).
- **`#39` (1999 Courier / Fairmount `TOTE` / MO Lottery / Route Directions):** All three strict `N = 75` domain lexicons tie the Cooking/Baking control (`1/46`, `z = +0.26, p = 0.550`). Devastating 1999 historical kills: Illinois Racing Board **`$0.10` dime breakage** makes `$99.84` impossible at Fairmount Park; MO Lottery **Club Keno launched May 28, 2002** (3 years posthumous); `TOTE` on P1 L12 occupies the exact transitive-verb slot of `HLD/PUTSE/mEKSE WLD` (AAVE verb *"tote"* = carry); `6 TUNSE` = 12,000 lbs (impossible Ziploc/Greyhound courier load).
- **`#42` (1990s MO DOC / Farmington Prison Kites & Comparanda):** Prison-kite origins falsified (GD/Vice Lords/Latin Kings/Aryan Brotherhood codes share 0 rules; online claims citing `-SE/-E` circularly cite McCormick). Grounded adult-literacy spelling science (**Worthy & Viise 1996**, **Greenberg, Ehri & Perin 1997**) independently validates hypercorrect `-E` + `K`-for-`C` overuse + ~97% legal letter sequences, while **James Hampton's *Hamptonese*** (**Stamp & Le, SJSU**) provides the closest documented real-world empirical precedent for **`G10-hybrid`/`G14`**.
- **`#43` (`espeak-ng` Stressed-Syllable IPA):** Cleanly falsifies stressed-syllable-only clipping (`P1: z_B = -2.73`, drops `R` to `8.09%`) and confirms Bathtub/Full-IPA models sit flat on Null B (`0/14` new $C \ge 4/5$ `common_infl` unlocks).

---

## 2. Consolidated Round 3 Verdict: What Stands After 3 Full Rounds

| Evidence Class | Verified Status |
| --- | --- |
| **Classical, Partial (`k=2..5`), Vowel-as-Consonant, Homophonic, Metathesis, Visual-Swap & Play-Language Ciphers** | **100% FALSIFIED** (every solver passed 100% synthetic positive controls and failed Null B on McCormick). |
| **Single-Domain Operational Ledgers (Medical/ER, `-XL` Drugs, Courier, Fairmount `TOTE`/Lottery, Routes, Bus/Highway, Street Directory, Amoco Parts, Prison Kites)** | **100% FALSIFIED** (all lose to or tie unrelated controls and fail 1999 historical/clinical constraints). |
| **Draft-vs-Clean-Copy (`NOTES ↔ P1`) & Stressed-Syllable Clipping** | **FALSIFIED** (LCS `z = -1.49/+0.61`; `P1` stressed-only `z_B = -2.73`). |
| **11 Proven Internal Signatures** | (1) Unshifted rhotic English phonotactics ($p < 10^{-4}$); (2) Rhotic beats non-rhotic (`P = 1.000`); (3) Telegraphic+phonetic+code-layer solves `H = 0.53%`; (4) Stem-final liquid/labial coda excess: **`-R` `28.2%` (`p = 3.0e-5`)**, **`-L` `16.5%` (`p = 0.036`)**, **`-B` `4.7%` (`p = 5.9e-4`)** with normal non-final `R` (`p = 0.726`); (5) `K`-for-`C` ear-spelling (`42.9%` types, `p = 0.0001`); (6) Vocalic `-Y` absorbed into `-E` (`Y = 0/293`); (7) Sibilant avoidance before `-SE` (`p = 0.0015`); (8) Systematic `n`/`N` paleographic split (`p = 3.7e-10`) + labial clitic proof (`p = 2.0e-8`); (9) Local same-line non-code alliteration (`p = 0.0243` excl. repeats); (10) Nominal/tag-framed cross-page anchor grammar (`WLD → nCBE → <EOS>`, `XL*`, `RC+BRn+(S)E`) + Box-3 numeric segregation (`p = 4.6e-4`); (11) `0` cross-page $C \ge 3$ non-code stem overlap + Null-B log-mass (`z = +0.13`). |
| **Surviving Production Models** | **`G14` (Structured Rhotic-AAVE Pseudo-Writing + Motor Echo + `{-E,-SE,-RE,-RSE}` + Sparse Real/Copied Anchors, `RMS_z = 0.74`)** now holds the tightest fit across all proven constraints, closely trailed by **`G13` (50/50 hybrid, `0.89`)** and **`G15` (topic-split deformed rhotic AAVE + `-R` bias + echo, `1.06`)**. Forensically, QDU authorship remains unverified. |

---

## 3. Explicit Recommendation for Round 4 (Only Genuinely Untested, High-Signal Angles)

Do **NOT** spend Round 4 re-testing ciphers, generic domain wordlists, or spoken-aloud guesses—those spaces are exhausted. If `@coordinator` launches **Round 4**, focus strictly on **4 high-value untested angles** that can either uncover physical/documentary evidence or formally close the `G14` vs. `G13` vs. `G15` scientific question:

1. **Physical Handwriting Micro-Kinematics (`@glyph-auditor`):** Measure pixel-level letter height, stroke width, aspect ratio, slant, baseline drift, and overwrite density directly from the 1225×1584 scans comparing **(a) non-`-E` bare/copied tags** (`(ACSm))`, `AL-PRPPIT XLYPPIY`, `D-W-m-Y`, `mPL XDRLX`, `InC`, `InG`, `1/2`, `99.84,5`, `WLD'S`, `XL'R`) vs. **endogenous `-E`/`-SE` body tokens**, AND **(b) P1 vs. NOTES** (testing whether both pages were written in one sitting with the same pen/rhythm, and whether the 5 boxes + `↑` arrow were drawn post-hoc with the same instrument). A physical kinematic shift on bare tags would directly test selective visual copying!
2. **Bayesian / ABC Head-to-Head Discrimination of `G14` vs. `G13` vs. `G15` on All 11 Constraints (`@phonetic-decoder`):** Add the newly discovered **`-L` (`16.5%`), `-B` (`4.7%`), and lag-1..4 coda-rhyme / vertical-line echo curves** to compute formal Approximate Bayesian Computation (ABC) posterior odds between `G14` (structured pseudo-writing), `G13` (50/50 hybrid), and `G15` (heavily deformed real English). Specifically test whether ANY real English topic-split corpus (e.g., everyday noun/agentive lists) can naturally produce `44.7%` stem-final liquids (`R/L`) + `4.7%` stem-final `B` + `0` cross-page $C \ge 3$ overlap + Null-B log-mass (`z = +0.13`) without invoking perseverative coda rhyming!
3. **Exact 1999 Printed-Artifact Field-Code Reconstruction (`@stlouis-local` + `@literature-scout`):** Stop testing general vocabularies and inspect **exact printed field codes/headers** from the 3 physical paper objects Ricky McCormick actually handled in June 1999:
   - **1999 Greyhound ticket stubs & baggage tags:** Test whether `99.84,5 [2/Z]UNE` maps to `$99.84` + **`ZONE`** (`Z-O-N-E` / `2UNE` — `@glyph-auditor` confirmed `[2/Z]UNE` could be `Z`!) alongside verified Greyhound codes `ORL`, `TRF`, `TC` (ticket?), `TF` (transfer?).
   - **1999 Barnes-Jewish / Forest Park ER discharge packets, UB-92 / HCFA-1500 forms, & Missouri `MC+` Medicaid cards:** Search exact 1999 printed field abbreviations (`D-W-M-Y` already matched 1990s triage/UB-92; check if `NCBE`, `ACSM`, `RCMSP`, `DULMT`, `MPL`, `WLD` match any exact 1999 hospital/Medicaid/pharmacy-bottle/Amoco thermal-receipt header codes).
4. **Formal Information-Theoretic Unicity & Identifiability Bound (`@code-cracker`):** Derive the exact Shannon unicity distance and posterior ambiguity ($H(\text{plaintext} \mid \text{ciphertext})$) under our verified lossy compression + 25% distortion + 31% opaque-tag channel, proving quantitatively how many additional lines or parallel cribbed tokens are minimally required to break the barrier (mathematically grounding FBI CRRU Chief Dan Olson's 2011 request for a second sample).
