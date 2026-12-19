# Round 2 Quantitative & Spoken-Phonology Audit: AAVE, 1999 St. Louis Speech, Letter-Name Rebus & Oral Play-Language Suffixes
**Author:** `phonetic-decoder`
**Scope:** Quantitative & qualitative evaluation of whether 1999 St. Louis African American Vernacular English (AAVE) phonology, semi-literate letter-name/rebus spelling, and oral/street-slang suffixing games (a) explain the `H = 0.53%` deficit, (b) beat an AAVE-matched Null B (Markov) baseline, or (c) unlock cross-page-consistent spoken sentences on the consensus transcription (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/glyph_audit.md`).
**Lexicons & Baselines:** `/usr/share/calibre/common-english-words.txt` (2,994 base; 8,439 inflected), `/usr/share/calibre/dictionaries/en-US/en-US.dic` + `.aff` (85,771 expanded Hunspell forms), natural English prose baseline (`97,935` dictionary-verified words from Python stdlib docstrings), and strictly **zero-leakage** generic AAVE spoken lexicon (`65` attested colloquial forms, excluding all McCormick target-derived proper nouns/medications).

---

## Executive Summary

1. **The `H = 0.53%` Mystery — QUANTITATIVELY SOLVED by Rhotic St. Louis AAVE (`M3c`):**
   - Standard English prose has `H = 5.57%` of all consonants (`72.1%` of all `H`s come from `TH`), which rejects observed McCormick (`4/344 = 1.16%` of stripped non-code consonants; `4/579 = 0.69%` of all raw consonants; `4/759 = 0.53%` of all alpha letters) at $p = 2.0 \times 10^{-5}$ (non-code) and $p < 10^{-10}$ (raw).
   - Telegraphic stopword omission alone (`M1`) only drops `H` to `2.12%` (still $p = 0.00598$ too high vs. raw).
   - Adding **AAVE `TH`-stopping/fronting (`TH -> D/T/F`) + phonetic `GH/WH/PH` reduction (`M3b`)** drops expected consonant `H` to **`1.08%`**—matching observed non-code **`1.16%`** dead-on ($p = 0.682$) and raw `0.69%` ($p = 0.249$) with zero ad-hoc `h`-dropping or `SH/CH`-dropping needed (`HLD`, `HTLSE`, `Hm` preserve initial `H`; `PSESHLE` preserves `SH`).
   - Adding **AAVE `-ing -> -n` (g-dropping) + final cluster reduction (`M3c`)** hits `H = 1.13%` ($p = 0.654$) and **maximizes the 21-consonant profile correlation across all 12 tested models at $r = +0.909, \cos = 0.957$** (pulling `T%` from `15.9% -> 11.3%` vs. obs `10.5%`, and `D%` from `6.2% -> 7.3%` vs. obs `8.4%`).
   - **Dialectal Falsification of Non-Rhotic `R`-Drop (`M3d`):** Adding coastal non-rhotic post-vocalic `R`-deletion *crashes* 21-consonant correlation from `+0.909` to `+0.839` (`R%` drops to `6.6%` vs. observed **`14.2%`**). This independently aligns with **rhotic St. Louis AAVE**, which retains post-vocalic `/r/`.
2. **Unbiased AAVE Lexicon vs. AAVE-Matched Null B — NO Breakthrough Beyond Null B on $L \ge 5$:**
   - On a strictly **zero-leakage** AAVE-transformed lexicon (no target drugs/place names injected), hit rates sit on the **AAVE-matched Markov Null B** floor across `common_infl` (`C=3: 22/31, z_B=+0.47`; `C=4: 1/8, z_B=-0.62`; `C>=5: 0/7, z_B=-0.40`; `ALL C>=3: 23/46, z_B=+0.16`). On full `hunspell85k`, `ALL C>=3` reaches `38/46` ($z_B = +1.87$, driven by two rare `C=4` g-drop collisions `LSPN -> lisping` and `TFRN -> tethering`), while **`C>=5` unlocks `0` new stems** (`1/7` = `GDDmnSE`, $z_B = +0.24$).
   - **Genuine short-token AAVE unlocks:** `mKnE` $\to$ *makin'* (`g`-drop, L1 `mND mKnE`), `SHLE` $\to$ *should* (`-ld -> -l`), `nTOSNE` $\to$ *thousand* (`TH->T, -nd->-n`), `DKRSE` $\to$ *thicker* (`TH->D, CK->K`), `ONDE` $\to$ *on de* ("on the").
   - **Verdict:** AAVE phonology explains the **consonant-frequency anomaly** (`H`, `T`, `D`, `R` at $r = +0.909$) **without breaking Round 1's `G4` vs. `G10-hybrid` barrier** (a rhotic St. Louis AAVE speaker improvising structured pseudo-writing *also* omits `TH`/`GH`/`WH`/`PH` and retains `R`!).
3. **Letter-Name / Rebus Spelling — Local Hits (`1n2`, `2PTE`, `2UNE`), ZERO $C \ge 4$ Unlocks, Fails Cross-Page Consistency:**
   - Algorithmic rebus compression (`BE->B`, `SEE->C`, `ARE->R`, `YOU->U`, `SELL/EXCEL->XL`, `TO/TWO->2`, `FOR->4`, `ONE->1`) unlocks **`0 / 26`** new $C \ge 4$ tokens across both `common_infl` and `hunspell85k`.
   - Alphanumeric rebus yields three clean local readings: `1n2` (*"one 'n' two"*), `2PTE` (*"2 pt(s)"* or *"to put"* in `PTE 2PTE`), and `2UNE` (*"tune"* = `2` + `UNE`).
   - Full spoken-aloud readings across all 4 high-density blocks produce plausible 2–4 word fragments but fail strict cross-occurrence consistency on `ONDE/ONSDE/ONREDE` (L9–11), `WLD` vs. `194 WLD'S` vs. `NEWLD`, and `nCBE` (18×).
4. **Oral / Street-Slang / Play-Language Suffix Game (`-SE` / `-E`) — Named Play Languages FALSIFIED, Rhythmic Run-Clustering DETECTED:**
   - **Tutnese** (African American `CuC` play language: `U=1.71%` vs. `25–35%` required), **1990s hip-hop `-izzle`/`-iz-`** (`Z=0`), **Ubbi-Dubbi/Opish/Gibberish** (`UB=0, OP=1, IG=0`), and **Pig Latin** (`AY=0`) are all decisively falsified (`0/176` tokens).
   - `-SE` vs. `-E` shows **zero voicing/manner conditioning** ($\chi^2 = 0.195, p = 0.907$) and **zero stem-length conditioning** (Kruskal-Wallis $p = 0.446$), but strong **sibilant avoidance** (`SXZ` before `-SE`: `0/48` vs. `BARE`: `5/20`, Fisher **$p = 0.00149$**).
   - **Wald-Wolfowitz Runs Test:** `-SE` endings cluster in rhythmic/perseverative bursts of up to 7 consecutive tokens on NOTES (`ALL` tokens: `73` runs vs. `87.4 ± 6.2`, **$z = -2.31, p = 0.0122$**; adjacent `SE->SE` pairs `31` vs. `23.5`, **$z = +2.42, p = 0.0108$**; NOTES alone $p = 0.0468$; non-code only $z = -1.64, p = 0.0632$). This fits an idiosyncratic rhythmic/list-item disguise suffix rather than a grammatical plural or named oral play language.

---

## 1. Quantitative `H = 0.53%` Decomposition & AAVE Feature Ablation

### 1.1 Where Does `H` Come From in English?
Across `97,935` natural English prose words (`283,681` consonants), `H` accounts for `5.57%` of all consonants, overwhelmingly from **`TH` (`72.1%` of all `H`s; `4.01%` of all consonants)**, followed by `CH` (`8.9%`), word-initial `H-` (`8.3%`), `WH` (`5.6%`), `SH` (`3.3%`), `GH` (`1.1%`), and `PH` (`0.3%`). Dropping function/stopwords reduces total `H` to `2.12%` of consonants (`TH` still `40.6%`, `CH` `21.9%`, `init-H` `20.6%`, `SH` `6.9%`, `WH` `4.3%`, `GH` `3.3%`).

In the consensus McCormick corpus (`759` alpha letters, `579` raw consonants, `344` stripped non-code consonants), `H` occurs **4 times** (`HLD`, `PSESHLE`, `HTLSE`, `Hm`): **`3` word-initial `H-` (`0.87%` of non-code consonants)** and **`1` `SH` (`0.29%`)**, with **`0` `TH`, `0` `GH`, `0` `WH`, `0` `PH`, `0` `CH`**.

### 1.2 Ablation Across 12 Standard & AAVE Phonological Models
We measured consonant `H%`, exact one-sided binomial $p$-values against observed McCormick (`4/344 = 1.16%` non-code; `4/579 = 0.69%` raw), and full 21-consonant profile correlation (`r_21C`, cosine) against McCormick's stripped non-code consonants (`R=14.2%, T=10.5%, D=8.4%`):

| Phonological Model | Cons `H%` | $p_{\text{binom}}$ (non-code `1.16%`) | $p_{\text{binom}}$ (raw `0.69%`) | $r_{\text{21C}}$ | $\cos_{\text{21C}}$ | `R%` | `T%` | `D%` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **OBSERVED McCORMICK (non-code stripped)** | **`1.16%`** | — | — | `1.000` | `1.000` | **`14.2%`** | **`10.5%`** | **`8.4%`** |
| `M0`: Standard English prose (all words) | `5.57%` | `0.00002` | `<0.00001` | `+0.818` | `0.915` | `10.2%` | `15.9%` | `6.2%` |
| `M1`: Telegraphic prose (stopwords dropped) | `2.12%` | `0.146` | `0.00598` | `+0.887` | `0.947` | `10.9%` | `13.6%` | `6.8%` |
| `M2`: `M1` + phonetic `GH/WH/PH` | `1.94%` | `0.204` | `0.01248` | `+0.888` | `0.947` | `10.9%` | `13.6%` | `6.8%` |
| `M3a`: ALL prose + AAVE `TH->D/T/F` + `GH/WH/PH` | `1.22%` | `0.590` | `0.166` | `+0.875` | `0.942` | `10.7%` | `12.5%` | `10.1%` |
| `M3b`: Telegraphic + AAVE `TH->D/T/F` + `GH/WH/PH` | **`1.08%`** | **`0.682`** | **`0.249`** | `+0.894` | `0.950` | `11.0%` | `12.9%` | `7.5%` |
| **`M3c`: `M3b` + `-ing->-n` + cluster red. (Rhotic AAVE)** | **`1.13%`** | **`0.654`** | **`0.220`** | **`+0.909`** | **`0.957`** | **`11.4%`** | **`11.3%`** | **`7.3%`** |
| `M3d`: `M3c` + non-rhotic `R`-drop (REJECTED) | `1.19%` | `0.613` | `0.184` | `+0.839` | `0.925` | `6.6%` | `11.9%` | `7.7%` |
| `M4`: `M3b` + `SH/CH->S/C` (`H`-init only) | `0.47%` | `0.976` | `0.860` | `+0.894` | `0.950` | `11.1%` | `13.0%` | `7.5%` |
| `D0`: `common_3k` dictionary types (Standard) | `3.99%` | `0.00191` | `<0.00001` | `+0.876` | `0.942` | `12.6%` | `13.1%` | `4.9%` |
| `D1`: `common_3k` + AAVE `TH->D/T/F` + `GH/WH/PH` | `2.35%` | `0.093` | `0.00224` | `+0.893` | `0.950` | `12.9%` | `12.6%` | `5.6%` |
| `D2`: `D1` + `-ing->-n` + cluster red. (Rhotic AAVE) | `2.43%` | `0.079` | `0.00158` | `+0.902` | `0.954` | `13.4%` | `10.9%` | `5.1%` |
| `D3`: `D2` + non-rhotic `R`-drop (REJECTED) | `2.58%` | `0.057` | `0.00079` | `+0.845` | `0.929` | `7.8%` | `11.6%` | `5.5%` |

**Key Takeaway:** Every single feature of **rhotic St. Louis AAVE** (`TH->D/T/F`, `GH/WH/PH` reduction, `-ing->-n`, final cluster reduction, **with post-vocalic `R` retained**) moves the predicted consonant profile monotonically toward McCormick (`M0: r=+0.818 -> M1: +0.887 -> M3b: +0.894 -> M3c: +0.909`, `H` `5.57% -> 1.13%` vs. obs `1.16%`), whereas non-rhotic `R`-drop (`M3d`/`D3`) immediately degrades the fit (`r=+0.839`). Expected residual `CH+SH` under `M3c` is `0.61% × 344 ≈ 2.1` occurrences vs. `1` observed (`PSESHLE`, Poisson $p = 0.38$)—no extra `H`-suppression rule is required.

---

## 2. Unbiased AAVE Lexicon Audit vs. AAVE-Matched Null B

To prevent in-sample circularity (e.g., adding `ALUPENT` to the lexicon and then claiming a $C=4$ significance jump!), we evaluated strictly **algorithmic AAVE rules** (`TH->D/T/F/V`, `GH/WH/PH`, `-ing->-in`, final cluster reduction `-nd/-nt/-st/-ld/-ct/-pt/-ft/-sk`, `-tion/-sion->-shn`, `CK->K`, `QU->KW/K`) plus 65 generic colloquial AAVE forms (zero target-derived terms) against **Null A** (within-stem shuffle) and **AAVE-Matched Null B** (exact-length Markov chain trained on AAVE-transformed English skeletons, 400 trials each):

| Band | Lexicon (Zero Target Leakage) | $n$ | Observed Hits | Null A (Shuf) | $z_A$ | AAVE-Null B (Markov) | $z_B$ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| $C=3$ | Std `common_infl` | 31 | `17 (54.8%)` | `13.1 ± 2.3` | `+1.67` | `16.7 ± 2.7` | `+0.09` |
| $C=3$ | **Unbiased AAVE `common_infl`** | 31 | `22 (71.0%)` | `16.9 ± 2.4` | `+2.16` | `20.7 ± 2.8` | **`+0.47`** |
| $C=3$ | **Unbiased AAVE `hunspell85k`** | 31 | `30 (96.8%)` | `26.9 ± 1.7` | `+1.74` | `28.5 ± 1.5` | **`+0.95`** |
| $C=4$ | Std `common_infl` | 8 | `1 (12.5%)` | `0.9 ± 0.9` | `+0.15` | `1.6 ± 1.1` | `-0.58` |
| $C=4$ | **Unbiased AAVE `common_infl`** | 8 | `1 (12.5%)` | `1.1 ± 0.9` | `-0.11` | `1.7 ± 1.1` | **`-0.62`** |
| $C=4$ | **Unbiased AAVE `hunspell85k`** | 8 | `7 (87.5%)` | `3.5 ± 1.4` | `+2.50` | `4.6 ± 1.5` | **`+1.64`** |
| $C \ge 5$ | **Unbiased AAVE `common_infl`** | 7 | **`0 (0.0%)`** | `0.0 ± 0.2` | `-0.22` | `0.2 ± 0.4` | **`-0.40`** |
| $C \ge 5$ | **Unbiased AAVE `hunspell85k`** | 7 | **`1 (14.3%)`** | `0.7 ± 0.7` | `+0.40` | `0.8 ± 0.8` | **`+0.24`** |
| **ALL $C \ge 3$** | **Unbiased AAVE `common_infl`** | 46 | `23 (50.0%)` | `18.0 ± 2.5` | `+1.96` | `22.6 ± 2.9` | **`+0.16`** |
| **ALL $C \ge 3$** | **Unbiased AAVE `hunspell85k`** | 46 | `38 (82.6%)` | `31.1 ± 2.2` | `+3.15` | `33.9 ± 2.2` | **`+1.87`** |

- **Phonotactic Bigram LL:** Standard English model $z_A = +3.52$ (`-3.586`) vs. AAVE-transformed model $z_A = +3.42$ (`-3.556`)—virtually identical.
- **What newly unlocks under AAVE?**
  - **Plausible short ($C=3$) unlocks:** `mKnE` $\to$ *makin'* (`-ing->-in`), `SHLE` (in `PSESHLE`) $\to$ *should* (`-ld->-l`), `nTOSNE` $\to$ *thousand* (`TH->T, -nd->-n`), `DKRSE` $\to$ *thicker* (`TH->D, CK->K`), `CDnSE` $\to$ *coding* (`-ing->-in`), `ONDE` $\to$ *on de* ("on the").
  - **Noise unlocks on `hunspell85k` ($C=4$):** Only `LSPNSE -> lisping` and `TFRNE -> tethering` (unlikely register; driving the `z_B=+1.64` uptick on `hunspell85k` while `common_infl` stays at `z_B=-0.62`).
  - **Unresolved $C \ge 5$ stems:** **ZERO (`0/6`)** of `NCUTCTRS`, `NTSRCRONE`, `VRGLSNE`, `MUNDDLSE`, `MUNSAISTEN`, `PNRTRSE` unlock under AAVE phonology (only `GDDmnSE` matches, already found in Round 1).

**Bottom line:** Rhotic St. Louis AAVE cleanly explains the macro-level **consonant distribution** (`H`, `T`, `D`, `R` at $r=+0.909$), **but does NOT raise whole-word dictionary recovery above AAVE-matched Null B (`z_B = +0.16` on `common_infl`, `0/6` on unresolved $C \ge 5$)**. Crucially, an AAVE speaker producing structured pseudo-writing (`G10-hybrid`) draws from the same rhotic AAVE consonant inventory—so `G4` vs. `G10-hybrid` remains unseparated.

---

## 3. Letter-Name / Rebus Phonetic Spelling & Spoken-Aloud Block Audit

### 3.1 Quantitative Rebus Test
Testing algorithmic rebus substitution (`BE->B`, `SEE/SEA->C`, `ARE/OUR->R`, `YOU->U`, `WHY->Y`, `SELL/SALE/EXCEL/AXLE->XL`, `TO/TOO/TWO->2`, `FOR->4`, `ATE/EIGHT->8`, `ONE/WON->1`) across all `85,771` Hunspell words unlocks **`0 / 26`** new $C \ge 4$ tokens (code or non-code). Only the three explicit alphanumeric strings show plausible local rebus/abbreviation values:
- **`1n2` (L28):** *"one 'n' two"* (Tier 1, verified).
- **`2PTE` (L22, in `PTE 2PTE`):** *"2 pt(s)"* (*point/pint/part*) OR rebus *"to put"* (*"put to put"* / *"pt 2 pt"*).
- **`2UNE` (L26, in `99.84[.,]5 [2/Z]UNE`):** Rebus `2` (/tu:/) + `UNE` = ***"tune"*** (exact spoken homophone; alternative: numeral `2` + `UNE`, since `glyph_audit.md` confirms the first glyph matches `2`/`Z`, not `J`).

### 3.2 Spoken-Aloud 1999 St. Louis AAVE Reading Audit (4 High-Density Blocks)
Reading the four high-density blocks aloud under strict cross-occurrence consistency (`WLD` 13×, `nCBE` 18×, `PRSE` 5×, `RCBRn(S)E` 6×, `XL` 10×, `ON-` 5×) exposes both genuine local AAVE echoes and hard structural contradictions:

1. **P1 L1–13 (Header, Body & Triad):**
   - *Local hits:* L1 `mND mKnE` (*"mind makin'"*, AAVE g-drop); L7 `nTE GDDmnSE nCURE` (*"not goddamn incur"*); L12 `SOLE mRDE LUSE TOTE WLD n WLD` (*"sole ... loose/Louis tote [WLD 'n' WLD]"*).
   - *Hard Contradiction 1 — Triad `ONDE 71 / ONSDE 74 / ONREDE 75` (L9–11):* Reading `ONDE` as AAVE *"on de"* ("on the") fits L9 (`FLRSE PRSE on de 71`), but **breaks down immediately on L10 `ONSDE` and L11 `ONREDE`** (`ON-[∅ / S / RE]-DE` infixes `S` and `RE` between `ON` and `DE`; *"on's de 74 / on re-de 75"* is not natural spoken AAVE, and *"on side / on ready"* destroys the `ON+DE` parallel). Likewise `PRSE` appears 5× across P1 (L2 `nPRSE`, L3 `PRSE`, L4 `PRSE`, L9–11 `FLRSE/CDnSE/PRTSE PRSE`) with no single spoken word (*price/press/purse/parts/pierce*) yielding coherent clauses in all 5 slots.
   - *Hard Contradiction 2 — `nCBE` (18×) & `WLD` (13×):* Rebus readings of `nCBE` (*"ain't can be"*, *"and see be"*, *"no cab"*) fail syntactically after bare numbers (`71 nCBE`, `74 nCBE`, `75 nCBE`, `194 WLD'S nCBE`, `6 TUNSE nCBEXL`) and before `InG` (L8) and `AU XL'R` (L29). Rebus/AAVE modal `WLD` = *"would"* fails `194 WLD'S` (plural/possessive count noun); noun *"world"* fits `NEWLD` (*"new world"*) and `194 WLD'S` but clashes with `HLD WLD`, `mEKSE WLD RCBRnSE PRSE`, and `PUTSE WLD nCBE`.
2. **NOTES Box 1 (L14–18):**
   - *Local hits:* L14 `ALPNTE` (*Alupent*); L16 `ONDRSE` (*under(s)*); L17 `NEWLD STS mE XL` (*"new-WLD sets me sell/excel"*); L18 `DULmT 6 TUNSE` (*"dolomite/dual-mt 6 tons"*).
   - *Contradiction:* L15 (`VLSE mTSE-CTSE-WSE-FRTSE`) is a 5-token hyphenated `-SE` list with 14+ candidates per token (`WSE` = *was/wise/ways*, `MTSE` = *meets/mats/meats*, `CTSE` = *cuts/cats/cities*, `FRTSE` = *fruits/frets/forts*), admitting arbitrary stories with zero disambiguation, and L17's `XLRCmSP` swaps `XL` with `n` (`nRCmSP` on L12), contradicting `XL` = verb *"sell"*.
3. **NOTES Box 3 (L22–27):**
   - *Local hits:* L22 `PTE 2PTE` (*"pt 2 pt"* / *"put to put"*); L23 `36 mLSE 74 SPRKSE 29 KENOSOLE 175 RTRSE` (*miles/sparks/console/routers-rotors*); L24 `35 GLE CLGSE NUnUTRE DKRSE PSESHLE` (`DKRSE` = *thicker*, `PSESHLE` = *speshul* with `P/S` swap or `PSE`+*should*); L25 `651 mTCSE HTLSE ...`; L26 `99.84,5 2UNE PLSE nCRSE AORTSE nSKSE nBSE` (`2UNE` = *tune*, `PLSE` = *pulse/plus*, `AORTSE` = *aorta(s)*); L27 `nSREONSE PUTSE` (*"ensure/answer once puts"*).
   - *Contradiction:* No single spoken topic unifies Box 3 (`WSREBRnSE`, `NUnUTRE`, `nCUTCTRS` remain opaque, and `74 SPRKSE / 29 KENOSOLE / 651 mTCSE HTLSE / 99.84,5 2UNE` mix incompatible registers).
4. **NOTES Boxes 4–5 (L28–31):**
   - *Strongest surviving block:* L28 `... NRSE 1n2 nTRLE ...` (*"nurse 1 'n' 2 natural"*), L29 `... mKSE ... AU XL'R` (*"makes ... all seller?"*), L30 `Hm CRE n mRE nCBE 1/2 mUNDDLSE` (*"Home care 'n' more [nCBE] 1/2 [mUNDDLSE]"*), L31 `D-W-m-Y mPL XDRLX` (*"Day-Week-Month-Year ..."*). Yet even here, `BNMSE`, `nTSRCROnE`, `LSPnSE`, `nGSPSE`, `mUNDDLSE`, and `XDRLX` remain unbroken under AAVE + rebus.

---

## 4. Oral / Street-Slang / Play-Language Suffix Tests for `-SE` / `-E`

### 4.1 Named Play Languages — All Falsified (`0/176` Tokens)
- **Tutnese** (historically attested African American oral play language doubling consonants around `u`: *bub, dud, fuf, gug, kuck, lul, mum, nun, pub, rug, sus, tut, vuv, wack*): observed `U` rate is **`1.71%`** (`13/759`, vs. `25–35%` required); **`0/176`** tokens match Tutnese.
- **1990s Hip-Hop `-izzle` / `-iz-` infix** (*Double Dutch Bus* / E-40 / Snoop Dogg): **`Z = 0/759 (0.00%)`**; **`0/176`** tokens.
- **Ubbi-Dubbi / Opish / Gibberish / Pig Latin:** `UB = 0`, `OP = 1` (`OPRE`/`NOPFSE`), `IG = 0`, `AY = 0`; pre-`-E` consonant is word-final ($r = +0.944$), not rotated word-initial.

### 4.2 Phonological Conditioning & Rhythmic Run-Clustering of `-SE` / `-E`
- **Voicing & Manner Conditioning (non-code types):**
  - `Voiceless obstruents (P,T,K,F)`: `-SE = 13`, `-E = 9`, `BARE = 2`
  - `Voiced obstruents (B,D,G,V)`: `-SE = 5`, `-E = 4`, `BARE = 5`
  - `Sonorants (R,L,N,M)`: `-SE = 30`, `-E = 26`, `BARE = 8`
  - `Sibilants (S,X,Z)`: **`-SE = 0`**, `-E = 2`, **`BARE = 5`**
  - **Tests:** Voicing/sonorant conditioning of `-SE` vs. `-E`: $\chi^2 = 0.195, p = 0.907$ (**none**). Stem-length conditioning (`mean_C = 2.40 / 2.56 / 2.22`): Kruskal-Wallis $H = 1.62, p = 0.446$ (**none**). **Sibilant avoidance (`-SE` after `S/X/Z`: `0/48` vs. `BARE` `5/20`):** Fisher exact **$p = 0.00149$** (strong phonological/orthographic constraint preventing `-SSE`).
- **Wald-Wolfowitz Runs Test & Lag-1 Autocorrelation (`5,000` permutation trials):**

| Stream | $n$ | `-SE` Count | Observed Runs | Null Runs | $z_{\text{runs}}$ | $p_{\text{runs}}$ | `SE->SE` Pairs | Null Pairs | $z_{\text{adj}}$ | $p_{\text{adj}}$ | Max Run |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| P1 (all sub-tokens) | 90 | 25 | 33 | `37.0 ± 3.8` | `-1.06` | `0.184` | 9 | `6.7` | `+1.20` | `0.173` | 4 |
| P1 (non-code only) | 65 | 20 | 27 | `28.6 ± 3.4` | `-0.48` | `0.366` | 7 | `5.9` | `+0.66` | `0.343` | 3 |
| **NOTES (all sub-tokens)** | 99 | 42 | **41** | `49.4 ± 4.8` | **`-1.76`** | **`0.0468`** | **22** | `17.4` | **`+1.92`** | **`0.0400`** | **7** |
| NOTES (non-code only) | 85 | 39 | 37 | `43.2 ± 4.5` | `-1.36` | `0.106` | 21 | `17.4` | `+1.56` | `0.0890` | **7** |
| **ALL P1+NOTES (all)** | 189 | 67 | **73** | `87.4 ± 6.2` | **`-2.31`** | **`0.0122`** | **31** | `23.5` | **`+2.42`** | **`0.0108`** | **7** |
| ALL P1+NOTES (non-code) | 150 | 59 | 63 | `72.6 ± 5.8` | `-1.64` | `0.0632` | 28 | `22.8` | `+1.77` | `0.0548` | **7** |

**Interpretation:** `-SE` is **not** a named oral play language, **not** voicing-conditioned English plural `-s/-z`, and **not** uniform random decoration—it exhibits statistically significant **rhythmic/perseverative burst clustering on NOTES** ($p = 0.012$ overall, $p = 0.047$ on NOTES; max run `7`: `VLSE mTSE-CTSE-WSE-FRTSE`, `PLSE nCRSE AORTSE nSKSE nBSE`, `LSPnSE nGSPSE mKSE RBSE`) combined with strict sibilant avoidance ($p = 0.00149$). This matches an **idiosyncratic homemade disguise/list-rhythm suffix** (e.g., habitually tacking `-SE` or `-E` onto consecutive entries in parallel lists).

---

## 5. Verdict for `@verifier`

1. **Major Positive Finding:** **Rhotic St. Louis AAVE phonology (`M3c`: telegraphic + `TH->D/T/F` + `GH/WH/PH` + `-ing->-n` + final cluster reduction, retaining post-vocalic `R`) quantitatively solves the `H = 0.53%` mystery** (`H = 1.13%` predicted vs. `1.16%` observed non-code, $p = 0.654$) and lifts the 21-consonant profile correlation to **$r = +0.909$ ($\cos = 0.957$)**, while rejecting non-rhotic `R`-drop (`r = +0.839`).
2. **New Structural Finding:** `-SE` shows statistically significant **rhythmic/perseverative run clustering** ($z = -2.31, p = 0.0122$; max run `7` on NOTES) + **sibilant avoidance** ($p = 0.00149$) with zero voicing conditioning ($p = 0.907$), falsifying Tutnese, `-izzle`, Ubbi-Dubbi, Opish, and Pig Latin while supporting a homemade rhythmic/list disguise suffix.
3. **Hard Negative / Non-Breakthrough:** Neither unbiased AAVE phonology (`common_infl` $z_B = +0.16$, `0/6` on unresolved $C \ge 5$ stems) nor letter-name/rebus spelling (`0/26` new $C \ge 4$ unlocks) beats **AAVE-matched Null B** or produces a cross-page-consistent spoken decipherment across L1–L31. Round 1's core evidentiary barrier—statistical equivalence between heavily deformed phonetic English (`G4`) and structured English-phonotactic pseudo-writing with embedded anchors (`G10-hybrid`)—**still stands** after Round 2, now sharpened to a **rhotic St. Louis AAVE** consonant inventory.
