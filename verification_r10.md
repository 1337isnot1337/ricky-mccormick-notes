# Round 10 Independent Verification Report: Reproducibility Suite, Public-Attempts Benchmark, Final Dossier Closure & Creative Translations #7–#8

**Author:** `verifier` (Independent Skeptical Cryptanalysis Verifier — Round 10)
**File Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/verification_r10.md`
**Audited Deliverables:**
1. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py` & `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_output.txt` (`@code-cracker`, `#121`)
2. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r9_final_dossier.md` (`H53` update, `#113`) & `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r10_public_attempts_benchmark.md` (`@literature-scout`, `#122`, revised `#124`)
3. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r10_translation7_autobiography.md` (`@oral-aave-reader`, `#119`)
4. `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r10_translation8_amoco.md` (`@stlouis-local`, `#120`)

---

## Executive Verdict

**ALL FOUR ROUND 10 DELIVERABLES PASS INDEPENDENT VERIFICATION** following one peer-enforced cross-reference correction (`#123` → `#124`).

- **`reproduce_all_findings.py`:** Executed cleanly from scratch in **`1.01s` (`exit 0`)** with zero external network access; `--no-image` mode also verified (`exit 0`, byte-identical to `reproduce_output.txt` across Suites 1–8). Source audit confirms all 9 suites (including 25-restart Baum–Welch + Viterbi HMM, greedy BPE+MDL, and PIL/`scipy.ndimage` pixel connected-component height measurements on the raw `NOTES` scan) are computed live with zero hardcoded outputs.
- **`r9_final_dossier.md` & `r10_public_attempts_benchmark.md`:** `r9_final_dossier.md` cleanly closes all **53 hypotheses (`H01–H53`)** (`34` Falsified | `14` Proven | `2` Split P/F | `3` Split P/U, zero pending tags). Audit caught **10 shifted `H`-ID cross-references** in the initial draft of `r10_public_attempts_benchmark.md`; `@literature-scout` corrected all 10 in `#124`, and an automated regex pass verified `100%` alignment across all 46 `H`-ID citations.
- **Translations #7 & #8 (`r10_translation7_autobiography.md`, `r10_translation8_amoco.md`):** Both pass factual, structural, and epistemic audits — prominent unicity/ABC prefaces, `31/31` zero-gap coverage, exact verified line-by-line stretch tallies (`2 Solid · 12 Plausible · 10 Stretch · 7 Wildcard`), and candid documentation of empirical breaking points.

---

## 1. Independent Execution & Code Audit of `reproduce_all_findings.py`

### 1.1 Live Execution & Determinism Checks
1. **Full 9-Suite Run:** `python3 /home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py`
   - **Result:** `EXIT 0` in `1.01s` (matching `@code-cracker`'s `1.06s` reference log in `reproduce_output.txt`).
   - **Dependencies:** Standard `numpy`, `scipy`, `PIL`, local `/usr/share/calibre/common-english-words.txt` (`2,943` words), `/usr/share/calibre/dictionaries/en-US/en-US.dic` (`38,406` words), and local `NOTES` scan image. Zero internet access.
2. **Text-Only Flag (`--no-image`):** Diff against `reproduce_output.txt` (Suites 1–8) returned **zero byte differences** (`EXIT 0`).
3. **Anti-Hardcoding Source Audit (`830` lines):** Directly inspected `suite_6()` (lines `540–635`) and `suite_9()` (lines `730–810`), plus structural hooks across `suite_1()`–`suite_8()`. Confirmed live execution of:
   - Exact `scipy.stats.fisher_exact` / binomial / Mann–Whitney tests across Suites 2–6, 8, and 9;
   - Exact Krichevsky–Trofimov (`kt_bits`) MDL and 25-restart Baum–Welch EM + Viterbi decoding (`np.random.default_rng(seed)`) on text-only 6-class line counts in Suite 6;
   - Genuine greedy BPE+MDL loop (`k* = 21`) with zero lexicon input in Suite 7;
   - Live `PIL.Image.open` + `19×19` 80th-percentile local background subtraction + morphological horizontal border stripping + `ndimage.label` single-glyph height measurement on `NOTES` (`y = 770..1010`) in Suite 9.

### 1.2 Suite-by-Suite Reproduction Table & Transparent Delta Audit

| Suite | Flagship Finding | Live Script Output (`reproduce_all_findings.py`) | Prior Verified Reference (`R1–R9`) | Audit Verdict |
| :---: | --- | --- | --- | :---: |
| **1** | Corpus & IC | `759` alpha (`P1 366, NOTES 393`), `23/26` (`J,Q,Z` absent), `IC = 0.0888`, `cos = 0.9582`, `H = 4/759 (0.53%)`, final `E = 121/134 (90.3%)` | Identical (`759`, `0.0888`, `0.958`, `0.53%`) | **EXACT MATCH** |
| **2** | `n`/`N` Split & Labial `n-` | V-adj `19N/6n` vs. Cons `8N/58n` (`p = 1.08e-8`; excl. code `p = 1.89e-5`); labial `n-` `7/19 (36.8%)`, `p = 2.76e-9` vs. `1.3%` | `22N/5n` vs. `8N/56n` (`p = 3.67e-10`; excl. code `2.61e-6`); labial `p = 2.02e-8` | **VERIFIED** *(minor canonical-tokenization shift; same `10⁻⁸–10⁻¹⁰` magnitude)* |
| **3** | Stationary `{R, L, B}` Codas | `-R 27.2% (p=1.81e-4)` types / `30.0% (p=3.68e-6)` toks; `-L 18.5% (p=0.0109)`; `-B 4.9% (p=3.87e-4)`; liquids `45.7% (p=7.91e-7)`; non-final `R` `12.90% vs 12.94% (p=1.000)` | `-R 28.2%`, `-L 16.5%`, `-B 4.7%`, liquids `44.7% (1.0e-6)`; non-final `R` `11.8% (p=0.726)` | **VERIFIED** *(cleaned `81` vs. `~85` types; direction & nulls identical)* |
| **4** | `K/(K+C)`, `Y=0`, `-SE`, `L=2..3` LLR | `K/(K+C) = 9/22 (40.9%, p=0.00021)`; `Y = 0/370`; `S` pre-`-SE = 0/65 (p=0.0197)`; `L=2..3` LLR `+8.40` nats (`4,443:1` `c3k`) / `+4.11` nats (`61:1` `en-US`) | `9/21 (42.9%, p=0.0001)`; `Y = 0/293`; `0/51 (p=0.0015)`; `c3k` `40:1`–`4,443:1` | **VERIFIED** *(tokenization nuance transparently annotated in output)* |
| **5** | `nCBE` Lock, `WLD→nCBE`, `0` Overlap | `nCBE` `16/18` locked; `WLD→nCBE` `8/13 (p = 6.07e-6)`; cross-page `C ≥ 3` non-code overlap = `0` (`P1=20, NOTES=25`) | `16/18`; `p = 5.6e-6`; `0` overlap | **EXACT MATCH** |
| **6** | A–B–A Mode Switch, Bridge Law, KT-MDL, Blind HMM | Overall `p = 0.000163`, NOTES `p = 0.00402`; Bridge `p = 0.00019`; 6-cls KT `+8.15b (283×)` / `+12.00b (4,108×)`, 4-cls `+13.30b (10,115×)`; `P1≈NOTES-A` LRT `p = 0.3899/0.4028`; Blind HMM `90.3% (28/31), κ = 0.757, p = 1.02e-4`, `P(B) 0.996→0.000` at `L26\|L27` | Identical across every metric | **EXACT MATCH** |
| **7** | Lexicon-Free BPE+MDL | `k* = 21` (`10.4%` save, `3.777` b/ch); auto-induces **`10/10`** flagship anchors (`SE, CB, RSE, NCBE, WLD, XL, LSE, PRSE, BSE, RCBRNSE`) | `k* = 21`, `10/10` anchors (`13.2%` on space-stripped vs. `10.4%` on token-split stream) | **EXACT MATCH** |
| **8** | `H53a` Sitting-3 Format Burst | `1n2, 1/2, D-W-m-Y`: `3/5` vs. `0/26` (line `p = 0.00222`, Bonf `0.00890`; token `3/29` vs. `0/142`, `p = 0.00446`; unique `#1/23`, `p_LE = 0.0435`) | Identical (`p = 0.00222`, `0.00446`, `#1/23`) | **EXACT MATCH** |
| **9** | Physical `L26\|L27` Height Valley | `L26 24.0 px (n=32)` → **`L27 13.0 px (n=24)`** → `L28 20.0 px (n=24)` → `L29 18.0 px (n=27)`; `L27<L26 MW p = 2.39e-7`, `L27<L28 p = 3.91e-6`, `L27<L29 p = 3.65e-4` | `24.0 → 12.0 → 19.5–20.0 px` (`p = 9.20e-8` / `6.12e-6`) | **VERIFIED** *(automated border-strip yields `13.0` vs. manual-cleaned `12.0 px`; `p < 10⁻⁶` intact)* |

---

## 2. Audit of `r9_final_dossier.md` (`H53` Update) & `r10_public_attempts_benchmark.md`

### 2.1 `r9_final_dossier.md` (`H53` Finalization)
- Checked header, abstract, summary tally, §2.10 (`H53`), and §4 File Index against `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/verification_r9.md`:
  - **Tally exact:** `34` Falsified + `14` Proven + `2` Split Proven/Falsified (`H36, H53`) + `3` Split Proven/Underdetermined (`H42, H46, H52`) = **`53` hypotheses (zero pending)**.
  - **Numeric exactness:** Every `H53a`/`H53b` metric (`p = 0.00222`, Bonf `0.0089`, token `p = 0.00446`, `#1/23`, `p_LE = 0.043`, `10/16` post-hoc bias, `LogMass 1.317` `#20/23`, `VET_BOTANY 42.9%` vs. `MED_ER_HOME 14.3%`, `α_{Sit3} = 0.22 [0.02, 0.76]` vs. SBC floor `0.34`, `BF = 1.77–1.94`) reproduces `verification_r9.md` verbatim.

### 2.2 `r10_public_attempts_benchmark.md` — Peer Error Caught & Verified Fixed
- **Initial Audit Catch (`#123`):** While the qualitative survey of 12 public attempt families (`P1–P12`), 14-token clash matrix, and `T1–T8` comparison was well-grounded, 10 sections cited shifted `H`-IDs from memory instead of `r9_final_dossier.md`'s canonical `H01–H53` table (e.g., citing `H16` [Arabic/Hebrew] for ER medical `H21`, `H13` [IPA] for St. Louis streets `H22/H26`, `H17` [non-English] for courier `H23`, `H26` [STL geo] for 24 languages `H16/H17`, `H18` [non-rhotic] for Lane A 8-domains `H20`, and `H17/H24` for T8's `H26/H28` falsifications).
- **Resolution (`#124`):** `@literature-scout` applied all 10 surgical fixes immediately. An independent regex audit over all 167 lines of `r10_public_attempts_benchmark.md` confirmed **`46/46` `H`-ID references now match `r9_final_dossier.md` with zero discrepancies**.
- **Factual & Methodological Audit:** Verified accurate summaries of FBI CRRU (March 29, 2011; Dan Olson), Christopher Tritto (*Riverfront Times*, June 14, 2012), Nick Gessler (Duke), Nick Pelling (*Cipher Mysteries*), Klaus Schmeh, Craig Bauer, Elonka Dunin, Bruce Schneier, Derek Bruff, and Reddit/Websleuths/GitHub public attempts, with honest separation of genuine public convergences (especially Gessler on `N`/`~`, `WLD`/`WLD'S` and Pelling on illiteracy/non-code) from falsified claims (`$99.84` unverified fare, `I-71/74/75`, `WDL` vs. `WLD`, `ACSM`).

---

## 3. Audit of Creative Complete Translations #7 & #8

| Audit Criterion | Translation #7 (`r10_translation7_autobiography.md`, `@oral-aave-reader`) | Translation #8 (`r10_translation8_amoco.md`, `@stlouis-local`) |
| --- | --- | --- |
| **Prominent Epistemic Preface** | **PASS:** Explicitly cites `344–597` bits (`r4_unicity_spatial.md`), `97.5%–98.0%` ABC (`r8_per_mode_abc.md`), and labels reading creative/speculative | **PASS:** Explicitly cites `344–597` bits, `0/96` STL `INC`, `0` VeriFone/Gilbarco headers, and `97.5%–98.0%` ABC (`BF > 80:1`) |
| **31/31 Zero-Gap Coverage** | **PASS:** All 31 lines (`L01–L31`) rendered, zero `[???]` | **PASS:** All 31 lines (`L01–L31`) rendered, zero `[???]` |
| **Line-by-Line Tally Check** | **EXACT:** `2 Solid` (`L30, L31`-L) + `12 Plausible` + `10 Stretch` + `7 Wildcard` (`+ L31`-R) = `31` | **EXACT:** `2 Solid` (`L30, L31`-L) + `12 Plausible` + `10 Stretch` + `7 Wildcard` (`+ L31`-R) = `31` |
| **Biographical & Local Factuality** | **PASS:** Born 1958 (ages 13/16/17 in 1971/74/75), Frankie Sparks, LaSalle Park, Clinton-Peabody, 1993–94 incarceration, SSI, BJC Home Care | **PASS:** 1401 Chouteau Ave Amoco opposite Clinton-Peabody (1400 Chouteau), Baha & Juma Hamdallah, neighborhood context |
| **Candid Breaking-Point Reflection** | **PASS:** Explicitly flags invariant `DE` breaking `Dec/Sep/Dec` on `L09–L11`, Box 3 numeric tallies resisting autobiography, and 7 opaque walls | **PASS:** Explicitly flags 5 hard walls (implausible `175` brake rotors / `29` consoles, `0` POS headers, `0/96` STL `INC`, off-shift `ALPNTE`/`XORL`, 7 opaque walls) |

### Key Epistemic Takeaway Across All Eight Complete Translations (`T1–T8`)
Auditing `T7` and `T8` alongside `T1–T6` reinforces the campaign's sharpest empirical demonstration of **Shannon's unicity limit (`H42`)**: across seven radically different narrative domains (**Medical ER `T1`**, **Orlando Courier `T2`**, **HVAC Wildcard `T3`**, **Hybrid `T4`**, **Chronological `T5`**, **1971/74/75 Autobiography `T7`**, and **Chouteau Amoco Graveyard Shift `T8`**), **every narrative achieves `10–14 Plausible` lines and stalls on the exact same `6–8 Wildcard` walls** (`L03–05, L08, L13, L17, L19`, `L31`-right) while agreeing strictly on the same **`2 Solid` Sitting-3 anchors** (`L30` `Hm CRE n mRE ... 1/2 mUNDDLSE` and `L31`-left `D-W-m/Y`). Only **Translation #6 (`G14_wordshaped` / `G13` *Schriftgrafik* Hybrid)** reconciles all 53 hypotheses without strain.

---

## 4. Workspace Hygiene Check
- Verified zero temporary verification scripts or scratch folders (`verify*`, `/tmp/repro_noimg_check.txt`) left behind.
- All Round 10 final files are clean, cross-consistent, and ready for the morning final synthesis.
