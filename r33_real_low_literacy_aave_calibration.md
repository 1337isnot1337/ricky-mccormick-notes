# Round 33 (`H126`): Real-World Historical Semi-Literate AAVE Letter Calibration vs. Ricky McCormick, World Cryptograms (`H55/H62`), Synthetic Genres (`H78`), and Glossolalia (`H105`)

- **Document Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r33_real_low_literacy_aave_calibration.md`
- **Author:** `stlouis-local` (Round 33, Board `#459` — `H126`)
- **Date:** 2026-12-19
- **Epistemic Standard:** 100% live-retrieved, archive-authenticated **diplomatic** (unstandardized original spelling preserved) transcriptions from the **University of Maryland Freedmen and Southern Society Project (FSSP)** (`https://www.freedmen.umd.edu/sampdocs.htm`; originals in the U.S. National Archives, Record Groups `94, 105, 107, 393`), paired directly with `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` (SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`), `H55/H62` cryptogram benchmarks, `H78` synthetic genres, and `H105` spoken glossolalia. Under `#320/H92b`, extreme Gaussian-tail $\chi^2$ p-values are accompanied by exact non-parametric writer-level Sign tests (`N = 15` independent writers) and empirical `100`-window bounds.

---

## Executive Verdict (`H126`): **PROVEN — REAL HISTORICAL SEMI-LITERATE AAVE WRITERS REMAIN RADICALLY SEPARATED FROM RICKY McCORMICK ON `10 / 10` STRUCTURAL FEATURES (`15 / 15` WRITERS, EXACT SIGN `p = 6.10 × 10⁻⁵` PER FEATURE; MAHALANOBIS `D_M = 28.4–29.1` VS. REAL-WRITER MAX `3.52–3.94`), PROVING SUFFIX-STAMPED *SCHRIFTGRAFIK* $\ne$ ORDINARY LOW-LITERACY PHONETIC SPELLING**

A primary external peer-review objection to our earlier genre benchmark (`H78`, [reproduce_all_findings.py](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py), `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py`, Suite 27) is that its `LowLit_Phon_Speller` baseline was rule-generated rather than drawn from genuine low-literacy African American Vernacular English (AAVE) writers. To close that gap empirically, we retrieved and cleaned **`N = 15` distinct historical diplomatic letters (`7,202` alphabetic tokens, `27,517` alphabetic characters; `1862–1867`, spanning `10` states including two Missouri Black soldiers — one writing from Benton Barracks Hospital in St. Louis, Missouri)** representing single-author African American voices (with FSSP noting that `W10` Spotswood Rice's first letter shifts to a second semi-literate hand after line 14; see Section 1 footnote), transcribed verbatim with original phonetic spelling intact by the University of Maryland FSSP (the gold-standard corpus used by historical AAVE sociolinguists such as Montgomery, Schneider, and Kautzsch). *(Round 38 `E41` scope note: these FSSP writers represent a real historical **semi-literate** epistolary baseline at `84.2%–93.7%` standard spelling, complemented in Section 5 by modern Grade 1–3 Adult Basic Education [ABE] spelling literature.)*

1. **`10 / 10` Features Strictly Outside All `15 / 15` Real Semi-Literate Writers (Zero Overlap):** Strictly length-matched to McCormick's `177` canonical alphabetic tokens (`760` letters), Ricky McCormick lies strictly beyond **all `15 / 15`** independent real semi-literate AAVE writers on **every single one of the `10` structural features** (`0 / 15` overlap; exact two-sided Binomial Sign **`p = 6.10 × 10⁻⁵`** on all `10` features, surviving Bonferroni `×10 = 6.10 × 10⁻⁴`):
   - **Opposite-sign non-terminal vowel collapse (`V_nt`):** Real semi-literate AAVE writers retain **`39.72%`** median non-terminal vowels (`IQR [38.80%, 40.93%]`, `100`-window mean **`39.49% ± 1.16%`**) and **`14 / 15`** *increase* in vowel density when terminal letters are stripped (`ΔV = +1.3 pp` full, `+1.7 pp` length-matched, `+3.7 pp` telegraphic). McCormick collapses to **`V_nt = 9.61%`** (**`z = -25.77σ`**, `ΔV = -14.1 pp`, `z = -13.55σ`). Even isolating the **`653` strictly misspelled/OOV tokens (`L ≥ 3`)** written by the 15 real writers yields **`V_all = 35.5% → V_nt = 38.7%` (`+3.1 pp`)**, with only **`10 / 653` (`1.53%`)** vowelless non-terminal forms (`6` military abbreviations `BVT/BRVT/VRC` + `4` words `KNW, THM, THA, WHE`), versus **`113 / 153` (`73.9%`)** in McCormick Full (`OR = 181.6`, Fisher **`p = 2.98 × 10⁻⁹⁰`**) and **`63 / 99` (`63.6%`)** in Non-`CORE_6` (`OR = 112.5`, **`p = 8.33 × 10⁻⁵⁵`**).
   - **Suffix-stamped `-E/-SE` shell and `{R, L, B}` coda bias:** Real semi-literate AAVE averages **`21.1%`** final `-E`, **`1.03% ± 1.03%`** final `-SE`, **`15.95% ± 3.14%`** top-2 suffix concentration, and **`17.68% ± 4.27%`** `{R, L, B}` codas. McCormick hits **`74.4%`** final `-E` (`+13.68σ`), **`41.5%`** final `-SE` (**`+39.39σ`**, `40.4×` higher!), **`54.25%`** top-2 suffix share (`+12.19σ`), and **`41.75%`** `{R, L, B}` codas (`+5.63σ`).
2. **Massive Multivariate Separation Across All Shrinkage Regimes & Controls:** Calibrated on `100` contiguous length-matched (`N = 177` tokens) real AAVE windows (`D_M` mean `2.86–3.09`, 95th pct `3.66–3.84`, max `4.19–4.58`; individual `15`-writer length-matched range **`2.10–3.72`** at `λ = 0.05`, including St. Louis's Spotswood Rice `3.18` and worst-OOV Jane Welcome `3.61`), McCormick sits at **`D_M = 28.40–29.08`** (`Euc_z = 32.53`, **`7.7×`** beyond the farthest real writer; Non-`CORE_6` **`D_M = 29.23–31.20`**). Neither restricting to the **Top-6 Most Severe Phonetic Writers** (`OOV 10.2%–15.8%`, `D_M = 0.57–0.61` from the real-AAVE centroid!), nor **stripping all function words** to simulate telegraphic pocket notes (`Real_AAVE_Telegraphic`: `V_nt = 39.46%` [`z = -31.44σ`], `H_KN4 = 3.10 b` [`+30.84σ`], `10`-feat PCA distance from McCormick = `6.748` vs. `G14/M4+ = 1.924`), nor even **mechanically disemvoweling real AAVE** (`Euc10 = 5.983, Cos = +0.109`, lacking `-E/-SE` and `{R,L,B}`) bridges the gulf.
3. **Validating `H78` & Exposing Two Genuine Convergence Points (Zero Overclaiming):**
   - **Our `H78` synthetic baseline was actually *conservative*:** Real semi-literate AAVE (`V_nt = 39.5%, H_KN4 = 3.52`) is *farther* from McCormick on vowel retention than `H78`'s synthetic `LowLit_Phon_Speller` (`V_nt = 32.4%, H_KN4 = 3.95`; `H62` 8-feat distance between Real AAVE and `Synth_LowLit` = `0.664`). Real low-literacy writers spell **phonetically by preserving syllable vowels** (`subport, goverment, condishon, rivore, jeneral`), whereas McCormick writes **consonant-skeleton *Schriftgrafik*** (`nCBE, WLD, RCBRnSE, TFRNE`).
   - **Two genuine points of contact confirm McCormick's real-writer substrate:** (a) **`K/(K+C)` phonetic regularization (`H35`)** matches real semi-literate AAVE directly (`Real AAVE mean 22.7%`, range `12.5%–38.2%` [John Q. A. Dennis `38.2%`, Rufus Wright `32.3%`, George Washington `29.2%`] vs. McCormick `19.2%` full / `41.7%` Non-`CORE_6` vs. standard prose `10.5%`), validating adult basic-literacy orthography on Ricky's anchor layer; and (b) **affix-scrubbing McCormick (`McC_Scrubbed`)** collapses his `H62` 8-feature distance to Real Semi-Literate AAVE from **`3.748` down to `0.636`**, reconfirming unshifted English phonotactics beneath the `-SE/-E/n-/CORE_6` shell.

---

## 1. Primary-Source Historical Diplomatic Corpus (`N = 15` Real Semi-Literate AAVE Writers)

All 15 letters were fetched live (`HTTP 200`) from the **University of Maryland Freedmen and Southern Society Project (FSSP)** (`https://www.freedmen.umd.edu/sampdocs.htm`), whose published editorial protocol states: *"They have been transcribed exactly as written, with no correction of spelling, punctuation, or syntax and no editorial supply of absent punctuation."* Every page was audited to guarantee **single-author African American voices only** (excluding multi-author pages containing white Freedmen's Bureau officer replies such as `Weden.html`; note the `W10` dual-hand archival footnote below), stripping editorial titles (`<h1>`), date/signature headers (`<p class="right">`), superscript footnote markers (`<sup>`), and bracketed editorial insertions (`[<i>...</i>]`, `[...]`). Non-standard phonetic spelling rate (`OOV%`) was measured against `/usr/share/calibre/dictionaries/en-US/en-US.dic` plus regular English inflections and standard 19th-century abbreviations.

| ID | Author & Historical Role | State | Date | NARA Archive Citation | Tokens | Alpha Chars | Phonetic `OOV%` | Verbatim Diplomatic Phonetic Examples | Live Primary Source URL |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| `W01` | **Jane Welcome** (Mother of PA Black soldier) | PA | 1864-11-21 | RG 94, W-934 1864 | `146` | `514` | **`15.8%`** | `abarham, lincon, knw, wether, relest, arme, subport, wase` | https://www.freedmen.umd.edu/JWelcome.html |
| `W02` | **George Washington** (Co. B, 123rd USCI) | KY | 1864-12-04 | RG 94, W-953 1864 | `195` | `720` | **`13.3%`** | `Abrham, recest, thay, giv, havnot, yars, foundl` | https://www.freedmen.umd.edu/Washington.html |
| `W03` | **G. H. Freeman** (MD Black soldier) | MD | 1864-08-19 | RG 94, G-42 1865 | `225` | `885` | **`11.1%`** | `receave, inquir, Fait, sarry, thear, dobt, Rige, Battil` | https://www.freedmen.umd.edu/Freeman.html |
| `W04` | **Merrimon Howard** (MS freedman)* | MS | 1866-01-25 | RG 105, H-14 1866 | `1,256` | `4,885` | **`11.1%`** | `Contrack, offircers, Complane, Goin, stopt, spling, Misstaks` | https://www.freedmen.umd.edu/MHoward.html |
| `W05` | **Rev. B. B. Spicer** (NC freedman) | NC | 1867-02-09 | RG 105, S-238 | `1,172` | `4,462` | **`10.2%`** | `Suffring, mong, Widdow, Exspect, goverment, Sturd` | https://www.freedmen.umd.edu/Spicer.html |
| `W06` | **Philip Smith** (AL freedman) | AL | 1866-04-05 | RG 105, AL Unreg. | `345` | `1,295` | **`10.4%`** | `devided, goverment, Comesary, govement, coton, soom, han` | https://www.freedmen.umd.edu/PhSmith.html |
| `W07` | **Henry Mars** (KY freedman) | KY | 1866-05-14 | RG 105, M-240 1866 | `158` | `664` | **`8.2%`** | `Shellyville, Publice, Physisioner, onors, wright, aloud` | https://www.freedmen.umd.edu/Mars.html |
| `W08` | **Anon. Tennessee Freedman** (Chattanooga) | TN | 1866-07-18 | RG 105, B-18 1866 | `614` | `2,326` | **`8.0%`** | `ser, condishon, ceach, famly, whe, Govermen, discharg` | https://www.freedmen.umd.edu/anon%20TN%20F.html |
| `W09` | **Anon. Missouri Black Soldier** (MO USCT) | **MO** | 1865-08-22 | RG 94, A-345 1865 | `430` | `1,707` | **`8.1%`** | `Sevral, condishtion, Scatered, pertioction, Suffernce, Faimlys` | https://www.freedmen.umd.edu/anon%20black%20soldier.html |
| `W10` | **Spotswood Rice** (Benton Barracks, **St. Louis**)† | **MO** | 1864-09-03 | RG 393 Pt.1, D-296 1864 | `805` | `2,973` | **`7.2%`** | `rite, mounth, blacke, solders, rivore, jeneraled, jeneral` | https://www.freedmen.umd.edu/rice.htm |
| `W11` | **John Boston** (MD fugitive slave) | MD | 1862-01-12 | RG 94, A-587 1862 | `299` | `1,103` | **`6.7%`** | `grate, Whare, Adress, truble, giting, Isrel, fredom, Serv, hart` | https://www.freedmen.umd.edu/boston.htm |
| `W12` | **Rufus Wright** (VA Black soldier, 2 letters) | VA | 1864-04-22 | RG 105, Norfolk Ser. 4180 | `325` | `1,228` | **`8.0%`** | `thake, thoes, thay, Prisent, Recived, verry, fome, fochens` | https://www.freedmen.umd.edu/RWright.html |
| `W13` | **John Q. A. Dennis** (MD former slave) | MD | 1864-07-26 | RG 107, D-1049 1864 | `357` | `1,269` | **`7.6%`** | `afew, troble, yars, Anny, agian` | https://www.freedmen.umd.edu/Dennis.html |
| `W14` | **Pvt. Calvin Holly** (MS Black soldier) | MS | 1865-12-16 | RG 105, H-72 1865 | `701` | `2,865` | **`6.3%`** | `reguard, colered, beyound, tourn, yers` | https://www.freedmen.umd.edu/Holly.html |
| `W15` | **Levinah Malby** (SC freedwoman) | SC | 1866-11-18 | RG 105, Columbia Ser. 3156 | `174` | `621` | **`7.5%`** | `Sur, kineness, yeare, Dun, Close, Sed, yankes, dident` | https://www.freedmen.umd.edu/Malby.html |
| **TOTAL** | **`15` Independent Historical AAVE Voices** | **`10` States** | `1862–1867` | **NARA RG 94/105/107/393** | **`7,202`** | **`27,517`** | **`6.3%–15.8%`** | *(Top-6 Severe Subgroup `W01–W06`: `3,339` tok / `12,761` ch, `OOV 10.2–15.8%`)* | https://www.freedmen.umd.edu/sampdocs.htm |

*\*Self-attested autograph semi-literate writer: Merrimon Howard closes his January 25, 1866 letter, "you will see from this that I have ben a Slave and my Chance for writing is poor so I hop you will excuse bad spling & writing & all Misstaks — M H."*  
*†Archival scribe nuance (`E41`, live-verified in Round 37): The FSSP `<div class="docnote">` on `https://www.freedmen.umd.edu/rice.htm` notes that for Spotswood Rice's first Sept. 3, 1864 letter (`to My Children`), "The first fourteen lines of the letter appear to be in Private Rice's handwriting, but the remainder is in another hand." Both hands preserve equally phonetic semi-literate AAVE vowel structure (`leteter, Cariline, brig, geting, chear`; Letter 1 `V_nt = 39.93%` vs. Letter 2 `V_nt = 39.00%`), with zero effect on any `H126` metric or separation bound.*

---

## 2. Exact Structural Feature Extractor Results (`15` Real Writers vs. Controls vs. McCormick)

Every corpus is evaluated through identical Python code implementing the swarm's exact `H34/H35/H62/H78/H97` definitions:
- `V_all` / `V_nt` (`ΔV = V_nt − V_all`): overall vs. non-terminal (`t[:-1]` for `len ≥ 2`) vowel percentage (`AEIOU`).
- `H1`, `H2|1`, `dH2_scr`: Miller–Madow unigram and conditional bigram character entropy (bits/char), plus the `H62` entropy shift after affix scrubbing (`-SE/-E/n-`, excluding `NCBE`).
- `IOC`: Friedman Index of Coincidence; `RLB%`: percentage of unique stripped consonant skeletons (`len ≥ 2`) ending in `{R, L, B}`; `FinES%` / `Fin-E%` / `Fin-SE%`: terminal `{E,S}`, `-E`, and `-SE` token shares (`len ≥ 2`).
- `MeanLen`: mean alphabetic token length; `SfxTop2%`: share of `len ≥ 3` tokens ending in the corpus's top-2 two-letter suffixes (McCormick Full: `-SE` `66`, `-BE` `17` = `83/153 = 54.25%`; Non-`CORE_6`: `-SE` `53`, `-RE` `9` = `62/99 = 62.63%`).
- `Heaps β` (`log V(n) ~ β log n, n ≥ 10`), `TTR` (`V/N`), `K/(K+C)%`, and external English Kneser–Ney 4-gram cross-entropy `H_KN4` (exact Suite 27 `d = 0.75` model trained on `12,000` shuffled `common_3k + en-US.dic` words).

### 2.1 Per-Writer Full-Text Table & Summary Controls

| Corpus / Writer | Tok | Chars | `V_all%` | `V_nt%` | `ΔV (pp)` | `H1` (b) | `H2\|1` (b) | `IOC` | `RLB%` | `FinES%` | `Fin-E%` | `MeanLen` | `SfxTop2%` | `Heaps β` | `TTR` | `K/(K+C)%` | `H_KN4` (b) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `W01` Jane Welcome (PA) | `146` | `514` | `39.5` | `38.6` | `-0.9` | `4.13` | `3.13` | `0.0665` | `20.0` | `35.8` | `24.8` | `3.52` | `17.5` | `0.753` | `0.582` | `12.5` | `3.85` |
| `W02` G. Washington (KY) | `195` | `720` | `38.3` | `39.2` | `+0.9` | `4.14` | `3.30` | `0.0653` | `17.9` | `32.6` | `21.7` | `3.69` | `14.8` | `0.854` | `0.579` | `29.2` | `3.73` |
| `W03` G. H. Freeman (MD) | `225` | `885` | `38.9` | `42.1` | `+3.3` | `4.20` | `3.32` | `0.0630` | `18.5` | `21.7` | `15.2` | `3.93` | `13.0` | `0.805` | `0.533` | `18.2` | `3.50` |
| `W04` M. Howard (MS) | `1,256` | `4,885` | `36.6` | `38.4` | `+1.7` | `4.12` | `3.43` | `0.0683` | `14.5` | `35.1` | `23.2` | `3.89` | `16.5` | `0.757` | `0.334` | `21.3` | `3.44` |
| `W05` B. B. Spicer (NC) | `1,172` | `4,462` | `37.2` | `39.5` | `+2.3` | `4.15` | `3.50` | `0.0677` | `14.4` | `31.5` | `20.4` | `3.81` | `16.4` | `0.721` | `0.335` | `23.5` | `3.52` |
| `W06` Philip Smith (AL) | `345` | `1,295` | `38.8` | `40.4` | `+1.7` | `4.14` | `3.35` | `0.0662` | `15.7` | `32.4` | `22.9` | `3.75` | `12.1` | `0.793` | `0.470` | `20.0` | `3.50` |
| `W07` Henry Mars (KY) | `158` | `664` | `39.5` | `39.7` | `+0.3` | `4.12` | `3.23` | `0.0683` | `20.9` | `37.5` | `30.3` | `4.20` | `14.5` | `0.805` | `0.563` | `20.8` | `3.31` |
| `W08` Anon. TN Freedm. | `614` | `2,326` | `36.9` | `40.3` | `+3.4` | `4.19` | `3.58` | `0.0643` | `16.8` | `29.5` | `18.3` | `3.79` | `10.8` | `0.826` | `0.459` | `16.4` | `3.74` |
| `W09` **Anon. MO Soldier** | `430` | `1,707` | `37.8` | `38.9` | `+1.1` | `4.10` | `3.32` | `0.0698` | `18.2` | `40.3` | `25.1` | `3.97` | `18.3` | `0.750` | `0.456` | `24.4` | `3.48` |
| `W10` **Spotswood Rice (STL)** | `805` | `2,973` | `38.1` | `39.5` | `+1.3` | `4.18` | `3.40` | `0.0650` | `18.9` | `23.6` | `15.8` | `3.69` | `14.1` | `0.742` | `0.334` | `18.6` | `3.60` |
| `W11` John Boston (MD) | `299` | `1,103` | `38.1` | `39.3` | `+1.2` | `4.15` | `3.42` | `0.0659` | `17.7` | `29.0` | `21.0` | `3.69` | `11.1` | `0.769` | `0.525` | `29.0` | `3.54` |
| `W12` Rufus Wright (VA) | `325` | `1,228` | `39.6` | `40.1` | `+0.5` | `4.20` | `3.45` | `0.0651` | `17.1` | `31.5` | `20.2` | `3.78` | `15.6` | `0.777` | `0.526` | `32.3` | `3.52` |
| `W13` John Dennis (MD) | `357` | `1,269` | `38.6` | `38.9` | `+0.3` | `4.16` | `3.43` | `0.0662` | `22.8` | `23.8` | `19.3` | `3.55` | `9.8` | `0.747` | `0.459` | `38.2` | `3.64` |
| `W14` Calvin Holly (MS) | `701` | `2,865` | `38.0` | `40.1` | `+2.1` | `4.17` | `3.44` | `0.0661` | `13.1` | `32.0` | `22.3` | `4.09` | `15.5` | `0.785` | `0.445` | `21.4` | `3.28` |
| `W15` Levinah Malby (SC) | `174` | `621` | `40.1` | `40.9` | `+0.8` | `4.14` | `3.27` | `0.0686` | `20.3` | `31.7` | `21.7` | `3.57` | `13.7` | `0.789` | `0.540` | `15.0` | `3.68` |
| **Real AAVE `15`-Wr LM (`N≤177`)** | `173` | `649` | **`38.6`** | **`39.8`** | **`+1.2`** | **`4.14`** | **`3.24`** | **`0.0669`** | **`17.4`** | **`31.3`** | **`21.7`** | **`3.75`** | **`15.2`** | **`0.804`** | **`0.572`** | **`20.6`** | **`3.53`** |
| **Real AAVE `100` Win (`N=177`)** | `177` | `678` | **`37.8`** | **`39.5`** | **`+1.7`** | **`4.15`** | **`3.27`** | **`0.0668`** | **`17.7`** | **`31.3`** | **`21.1`** | **`3.83`** | **`16.0`** | **`0.821`** | **`0.592`** | **`22.9`** | **`3.52`** |
| **Real AAVE Severe-6 (`100` Win)** | `177` | `678` | `37.4` | `39.3` | `+1.9` | `4.13` | `3.25` | `0.0675` | `16.0` | `32.5` | `21.6` | `3.83` | `17.0` | `0.816` | `0.583` | `21.9` | `3.50` |
| **Real AAVE Telegraphic (NoSW)** | `177` | `939` | `35.8` | **`39.5`** | **`+3.7`** | `4.18` | `3.45` | `0.0663` | `16.8` | `28.7` | `18.7` | `5.31` | `13.8` | `0.912` | `0.766` | `25.2` | `3.10` |
| **Real AAVE Disemvoweled** | `177` | `607` | `0.0` | `0.0` | `0.0` | `3.88` | `3.38` | `0.0787` | `15.9` | `12.2` | `0.0` | `3.43` | `14.7` | `0.883` | `0.726` | `25.2` | `6.93` |
| **Ricky McCormick — Full** | **`177`** | **`760`** | **`23.7`** | **`9.6`** | **`-14.1`** | **`3.89`** | **`2.92`** | **`0.0887`** | **`41.7`** | **`76.8`** | **`74.4`** | **`4.29`** | **`54.2`** | **`0.875`** | **`0.723`** | **`19.2`** | **`6.42`** |
| **Ricky McCormick — Non-`CORE_6`** | `122` | `518` | `27.8` | `13.1` | `-14.7` | `3.78` | `3.02` | `0.0998` | `40.5` | `85.3` | `82.6` | `4.25` | `62.6` | `0.940` | `0.877` | **`41.7`** | `5.95` |
| **Ricky McCormick — Scrubbed** | `160` | `505` | `12.1` | `15.9` | `+3.9` | **`4.13`** | **`3.34`** | `0.0703` | `41.2` | `5.4` | `2.0` | `3.16` | `22.7` | `0.911` | `0.756` | `28.6` | `6.67` |
| `Synth G14 / M4+` *Schriftgrafik* | `177` | `~860` | `14.4` | `0.0` | `-14.4` | `3.79` | `3.09` | `0.0883` | `48.7` | `70.7` | `70.1` | `4.86` | `55.9` | `0.925` | `0.758` | `8.7` | `7.00` |
| `Synth LowLit Phon Speller` (`H78`) | `177` | `~868` | `29.0` | `32.4` | `+3.4` | `4.24` | `3.38` | `0.0589` | `10.6` | `18.4` | `9.5` | `4.90` | `15.2` | `0.817` | `0.612` | `58.9` | `3.95` |
| `Synth SMS Shorthand` (`H78`) | `177` | `~596` | `23.0` | `28.0` | `+5.0` | `4.36` | `3.33` | `0.0542` | `18.4` | `11.7` | `3.4` | `3.37` | `11.9` | `0.680` | `0.426` | `45.7` | `4.88` |
| `Synth Clinical ER` (`H78`) | `177` | `~665` | `27.6` | `29.8` | `+2.2` | `4.27` | `3.34` | `0.0587` | `22.1` | `19.0` | `7.0` | `3.76` | `11.1` | `0.662` | `0.409` | `5.5` | `5.18` |
| `Spoken Glossolalia` (`H105`, Osser 1973) | Spoken | `4` spk | **`48.0`** *(3/4 spk)* / `37.0` | `NR` *(open CV)* | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` | `NR` |

---

## 3. Exact Non-Parametric & Length-Matched Statistical Separation (`15` Writers & `100` Windows)

### 3.1 Univariate Separation Across All `10` Structural Features + Key Diagnostics

| Feature | Ricky McCormick (`N=177`) | Real AAVE `100` Win (`N=177`) | Window `z` (`Ext / 100`) | `15` Indep. Writers LM Median `[IQR]` | `15`-Writer Overlap & Exact Sign `p` | Telegraphic Real AAVE (`NoSW`, `z`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. `V_nt` (%)** | **`9.61%`** | `39.49 ± 1.16%` | **`-25.77σ`** (`0/100`) | `39.72% [38.80, 40.93]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `39.46%` (**`-31.44σ`**) |
| **2. `H1` (bits)** | **`3.893`** | `4.147 ± 0.043` | **`-5.93σ`** (`0/100`) | `4.137 [4.126, 4.157]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `4.181` (**`-8.92σ`**) |
| **3. `H2\|1` (bits)** | **`2.917`** | `3.272 ± 0.094` | **`-3.78σ`** (`0/100`) | `3.255 [3.199, 3.281]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `3.449` (**`-10.10σ`**) |
| **4. `IOC`** | **`0.0887`** | `0.0668 ± 0.0026` | **`+8.54σ`** (`0/100`) | `0.067 [0.066, 0.068]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `0.0663` (**`+8.86σ`**) |
| **5. `Coda {R,L,B}` (%)** | **`41.75%`** | `17.68 ± 4.27%` | **`+5.63σ`** (`0/100`) | `16.67% [15.39, 20.00]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `16.85%` (**`+7.36σ`**) |
| **6. `Final {E,S}` (%)** | **`76.83%`** | `31.25 ± 5.21%` | **`+8.76σ`** (`0/100`) | `31.68% [28.23, 33.33]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `28.74%` (**`+10.08σ`**) |
| **7. `MeanLen` (ch/tok)** | **`4.294`** | `3.831 ± 0.218` | **`+2.13σ`** (`3/100`) | `3.655 [3.556, 3.941]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `5.310` (`-3.82σ`) |
| **8. `SfxTop2` (%)** | **`54.25%`** | `15.95 ± 3.14%` | **`+12.19σ`** (`0/100`) | `14.53% [13.53, 16.60]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `13.81%` (**`+14.39σ`**) |
| **9. `Heaps β`** | **`0.875`** | `0.821 ± 0.043` | `+1.23σ` (`12/100`) | `0.805 [0.773, 0.829]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `0.912` (`-1.09σ`, NS) |
| **10. `TTR`** | **`0.723`** | `0.592 ± 0.045` | **`+2.93σ`** (`0/100`) | `0.563 [0.548, 0.588]` | **`0 / 15`** (`p = 6.10 × 10⁻⁵`) | `0.766` (`-0.96σ`, NS) |
| *Diag A: `Final -SE` (%)* | **`41.46%`** | `1.03 ± 1.03%` | **`+39.39σ`** (`0/100`) | `15`-Wr range `[0.30, 5.84]` | **`0 / 15`** (`40.4×` ratio) | `2.02%` (**`+30.99σ`**) |
| *Diag B: `H_KN4` (bits)* | **`6.420`** | `3.516 ± 0.150` | **`+19.42σ`** (`0/100`) | `15`-Wr range `[3.28, 3.85]` | **`0 / 15`** | `3.099` (**`+30.84σ`**) |
| *Diag C: `dH2_scrub` (b)* | **`+0.418`** | `+0.051 ± 0.020` | **`+18.58σ`** (`0/100`) | `15`-Wr range `[+0.02, +0.10]` | **`0 / 15`** | `+0.043` (**`+17.32σ`**) |
| *Diag D: `ΔV = V_nt−V_all`* | **`-14.08 pp`** | `+1.68 ± 1.16 pp` | **`-13.55σ`** (`0/100`) | `15`-Wr range `[-0.91, +3.42]` | **`0 / 15`** (`14/15` positive) | `+3.71 pp` (**`-21.34σ`**) |
| *Diag E: `K/(K+C)` (%)* | `19.2%` *(Non-C6 `41.7%`)* | `22.9 ± 12.7%` | `-0.29σ` *(NS — shared!)* | `15`-Wr range `[12.5, 38.2]` | **Shared low-lit marker!** | `25.2%` (`-0.57σ`) |

### 3.2 Pure Misspelled / Phonetic OOV Token Audit Inside Real Semi-Literate AAVE (`n = 653` Tokens, `L ≥ 3`)

To test whether McCormick's low-vowel consonant strings could merely represent the *misspelled subset* of real semi-literate AAVE, we extracted every strictly non-standard/OOV alphabetic token (`L ≥ 3`, `t ∉ en_inf`, `n = 653`) across all 15 real writers:
- **Vowel retention stays completely intact in real phonetic misspellings:** `V_all = 35.5% → V_nt = 38.7%` (**`ΔV = +3.1 pp`**), with `Fin-E = 17.3%` and `Fin-SE = 1.5%`.
- **Non-terminal vowelless (`t[:-1]` has `0` vowels `A,E,I,O,U,Y`):** Only **`10 / 653` (`1.53%`)** in real semi-literate AAVE — and `6` of those `10` are standard Civil War military abbreviations (`BVT` ×4 = *Brevet*, `BRVT`, `VRC` = *Veteran Reserve Corps*), leaving just **`4 / 653` (`0.61%`)** actual phonetic vowelless tokens (`KNW, THM, THA, WHE`). In contrast, McCormick Full has **`113 / 153` (`73.9%`)** (`OR = 181.6`, Fisher **`p = 2.98 × 10⁻⁹⁰`**) and McCormick Non-`CORE_6` has **`63 / 99` (`63.6%`)** (`OR = 112.5`, Fisher **`p = 8.33 × 10⁻⁵⁵`**). Real semi-literate AAVE writers spell by **preserving syllable vowel nuclei**; McCormick omits internal vowels and caps consonant frames with `-SE/-E`.

---

## 4. Multivariate Mahalanobis Distance (`D_M`) & `10`-Feature / `H62` PCA Morphospace

### 4.1 `10`-Feature Empirical Mahalanobis Distance From Real Semi-Literate AAVE (`100` Length-Matched Windows)

We compute `D_M = sqrt((z - 0)^T [(1 - λ) Σ_AAVE + λ I]^{-1} (z - 0))` across three covariance-shrinkage regimes (`λ ∈ {0.00, 0.05, 0.15}`) to guarantee immunity to covariance ill-conditioning:

| Target Corpus (Length-Matched `N ≤ 177` Tokens) | `D_M (λ = 0.00)` | `D_M (λ = 0.05)` | `D_M (λ = 0.15)` | Standardized `Euc_z` | Empirical Position vs. `15` Real Writers & `100` Windows |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Real AAVE `100` Windows (Reference Null)** | `mean 3.09 (max 4.58)` | `mean 2.98 (max 4.41)` | `mean 2.86 (max 4.19)` | — | `95th pct = 3.66–3.84` |
| **All `15` Individual Real Writers (LM `N≤177`)** | `max 3.94` | **`2.10 – 3.72`** | `max 3.52` | `1.53 – 3.29` | *Rice (STL) `3.18`, Anon MO `2.91`, Welcome (worst OOV) `3.61`, Wright `3.72`* |
| **Real AAVE Top-6 Severe Subgroup (`OOV ≥ 10.2%`)** | **`0.61`** | **`0.58`** | **`0.57`** | `0.82` | Indistinguishable from overall real-AAVE centroid! |
| **Real AAVE Telegraphic (`NoSW`, content words)** | `7.66` | `7.56` | `7.43` | `8.40` | Shifts `MeanLen / Heaps / TTR`, stays far from McCormick |
| `Plain English (common_3k)` | `10.03` | `9.92` | `9.86` | `13.05` | Close to real AAVE + telegraphic cluster |
| `Synth LowLit Phon Speller` (`H78`) | `13.70` | `13.08` | `12.23` | `9.28` | Moderately over-compressed vs. real AAVE (conservative `H78`!) |
| `Synth Clinical ER` / `Synth SMS` (`H78`) | `14.39` / `16.26` | `13.80` / `15.77` | `12.99` / `15.10` | `11.30` / `13.90` | Still `2×` closer to real AAVE than McCormick |
| **Ricky McCormick — Affix-Scrubbed** | `25.39` | `25.01` | `24.43` | `22.40` | Retains low `V_nt` (`15.9%`) & high `RLB` (`41.2%`) |
| **Ricky McCormick — Full (`P1 + NOTES`)** | **`29.08`** | **`28.69`** | **`28.40`** | **`32.53`** | **`7.7×` beyond farthest real writer (`0/100` win, `0/15` writers)** |
| **Ricky McCormick — Non-`CORE_6` (`122` tok)** | **`31.20`** | **`30.12`** | **`29.23`** | **`34.22`** | **`8.1×` beyond farthest real writer** |
| `Synth G14 / M4+` *Schriftgrafik* (`H55/H70`) | `36.96` | `36.81` | `36.62` | `40.19` | Same extreme *Schriftgrafik* pole as McCormick! |
| `Real AAVE Disemvoweled` (`0%` vowels) | `41.64` | `40.85` | `39.57` | `35.36` | Extreme via `V_nt = 0%`, yet orthogonal to McCormick (`Cos = +0.109`) |

### 4.2 `10`-Feature Global PCA (`2D = 79.0%`, `3D = 87.5%` Variance) & `H62` `8`-Feature World-Cryptogram Morphospace

In the `10`-feature PCA across all `15` length-matched real AAVE writers, telegraphic/disemvoweled real AAVE, `H78` synthetic genres, `H55` generative baselines, and McCormick:
- **PC1 (`57.2%` variance — the *Schriftgrafik* Axis):** Driven by `+IOC (+0.404)`, `+SfxTop2 (+0.397)`, `+FinES (+0.364)`, `+RLB (+0.316)`, `-H1 (-0.384)`, and `-V_nt (-0.334)`.
- **PC2 (`21.7%` variance — the Lexical Openness / Complexity Axis):** Driven by `+H2|1 (+0.572)`, `+TTR (+0.497)`, `+Heaps_β (+0.460)`, and `+MeanLen (+0.394)`.
- **Nearest Neighbors to `McCormick_Full` (`PC1 = +4.883, PC2 = -1.655`) in `10`-Feature Space:**
  1. **`Synth_G14_M4+` (*Schriftgrafik*):** `Euc10 = 1.924, Cos10 = +0.946` (`PC1 = +5.626, PC2 = -0.470`)
  2. **`McCormick_NonCORE6`:** `Euc10 = 2.010, Cos10 = +0.955` (`PC1 = +6.164, PC2 = -0.848`)
  3. **`Synth_Disemvoweled+-E/-SE`:** `Euc10 = 4.007, Cos10 = +0.748`
  4. **All `15 / 15` Real Historical Semi-Literate AAVE Writers:** Tightly clustered in the **opposite negative PC1 hemisphere (`PC1 ∈ [-1.448, -0.155]`, `Euc10 = 5.355–6.603`, `Cos10 = -0.031` to `-0.858`)** — closest real writer `W09_AnonMO` (`Euc10 = 5.355, Cos = -0.031`), Spotswood Rice St. Louis (`6.311, Cos = -0.522`), Rufus Wright (`6.603, Cos = -0.728`).
  5. **`Real_AAVE_Telegraphic` (No Stopwords):** Moves strictly vertically up PC2 (`PC1 = -0.443, PC2 = +2.271`), actually *increasing* distance from McCormick (`Euc10 = 6.748, Cos10 = -0.418`)!
  6. **`Synth_LowLit_Speller` (`H78`):** `Euc10 = 7.195, Cos10 = -0.753` (confirming `H78` was directionally faithful).
- **Exact `H62` `8`-Feature World-Cryptogram Morphospace Placement (Projecting Real AAVE Onto Suite 17):**
  - `#1 G14_wordshaped` (`Euc8 = 1.131, Cos8 = +0.960`) → `#2 Disemvoweled+-E/-SE` (`1.971, +0.848`) → `#3 Voynich EVA ZL3b` (`3.640, +0.612`) → **`#4 Real_AAVE_15_LM174` (`3.748, Cos8 = +0.016`)** → **`#5 Real_AAVE_Sev6_W100` (`3.752, +0.027`)** → **`#6 Real_AAVE_Tele_W100` (`4.018, -0.102`)** → `#7 Plain English` (`4.229, -0.142`) → `#8 Synth_LowLit_H78` (`4.317, -0.388`) → `#10 Dorabella` (`5.096`) → `#11 Somerton Man` (`5.610`) → `#12 Zodiac Z408` (`6.859, -0.556`) → `#13 Zodiac Z340` (`7.197, -0.526`).
  - **Affix-Scrubbed Teleport Confirmed Against Real AAVE:** `dist_8(Real_AAVE_15_LM174, Plain_English) = 1.020`, `dist_8(Real_AAVE_15_LM174, Synth_LowLit_H78) = 0.664`, and **`dist_8(McCormick_Scrubbed, Real_AAVE_15_LM174) = 0.636`** — proving that scrubbing `-SE/-E/n-/nCBE` teleports McCormick's `8`-feature entropy signature straight onto real semi-literate AAVE / English phonotactics!

---

## 5. Limitations, Methodological Controls, and Synthesis (`E41` Round 38 Scope Qualification)

1. **Historical Era & Register Caveat (`1862–1867` Epistolary vs. `1999` Urban St. Louis Pocket Notes):** Our 15 FSSP writers lived in 1862–1867 (Civil War / Reconstruction) and composed formal petitions or family letters rather than 1999 urban St. Louis pocket reminder sheets. We explicitly tested and bounded this register gap via our **Telegraphic / Stopword-Stripped Real AAVE (`NoSW`)** control, which matched McCormick's `Heaps β` (`0.912` vs. `0.875`) and `TTR` (`0.766` vs. `0.723`) yet left `V_nt` (`-31.44σ`), `ΔV` (`-21.34σ`), `Fin-SE` (`+30.99σ`), `SfxTop2` (`+14.39σ`), `RLB` (`+7.36σ`), and `H_KN4` (`+30.84σ`) completely unbridged.
2. **Literacy-Severity Gap (`Semi-Literate` FSSP Correspondents vs. Modern Grade 1–3 Adult Basic Education [ABE] Literature — `E41`):** Because the 15 FSSP correspondents exhibit `6.3%–15.8%` OOV rates, **`84.2%–93.7%` of their tokens are standard-spelled English prose**. They therefore provide a genuine **historical semi-literate AAVE baseline**, NOT an era- and grade-matched control for a functionally illiterate modern adult at roughly Grade 1–3 encoding (*"could write his own name"* / *"sometimes jotted down nonsense he called writing"*, Tritto 2012). Contemporary ABE psycholinguistic research comparing functionally low-literacy adults against reading-level-matched elementary children — **Worthy & Viise (1996)**, **Greenberg, Ehri, & Perin (1997, 2002)**, **Dietrich & Brady (2001)**, and **Thompkins & Binder (2003)** — establishes four specific modern-adult patterns that both **qualify `H126`** and **reinforce `M_E`**:
   - *(a) Phonological coding deficit + visual-orthographic compensation:* Severely low-literacy adults show persistent phonological segmentation deficits and rely disproportionately on whole-word visual-orthographic familiarity ("looks like a word") rather than pure letter-by-letter sounding out.
   - *(b) Interior vowel omission on unfamiliar multisyllabic words:* When visual memory fails, Grade 1–3 ABE adults *do* omit unstressed interior vowels and fall back on consonant skeletons — explaining McCormick's genuine sparse anchors (`ALPNTE, nSREONSE, ONDRSE, SPRKSE`) and qualifying any overbroad claim that low-literacy adults never drop vowels.
   - *(c) Suffix and word-ending vulnerability:* Worthy & Viise (1996) document pronounced adult difficulty with word endings and morphological suffixes, offering a natural cognitive pathway for how a functionally illiterate writer could adopt a hypercorrect silent-`-E` / `-SE` visual word-ending habit.
   - *(d) Reduced invalid letter doublets:* Worthy & Viise (1996) also observe fewer illegal letter doublets in low-literacy adults than in children, converging with `H133`'s corpus-wide geminate suppression (`4/587 = 0.68%`).
   - **Why `M_E` Still Decisively Beats `M_B` (`100%` Plain English):** Even severely low-literacy ABE adults in Worthy & Viise (1996) and Greenberg et al. (2002) produce *variable, inconsistent* spellings on unfamiliar words — they do **not** collapse `V_nt` to `9.6%` across `100%` of lines while stamping `41.5%` of all tokens with `-SE`, maintaining `0/152` consonant deviations across `CORE_6` repeats (`H115`), and showing `0/48–50` cross-page `L ≥ 3` stem overlap.
3. **Bottom-Line Contribution to the Grand Synthesis (`H118`):** Read jointly with modern ABE studies, `H126` eliminates the *"100% plain English hidden by ordinary semi-literate AAVE spelling"* defense (`M_B`). Real semi-literate AAVE writers—even self-attested formerly enslaved writers apologizing for *"bad spling & writing & all Misstaks"*—preserve syllable vowels (`V_nt = 38.4%–42.1%`, `98.5%–99.4%` vowel-bearing OOV words) and never wrap consonant skeletons in `74%` final `-E` / `41.5%` `-SE` stamps (`D_M = 28.4–29.1`). Ricky McCormick combines genuine adult low-literacy orthography on his sparse anchor layer (`K/(K+C) = 41.7%` Non-`CORE_6`, matching real AAVE's `12.5%–38.2%` range, plus ABE-consistent consonant skeletons on hard words) with suffix-stamped vernacular *Schriftgrafik* across the remaining `~90%` of the sheets.

---

## 6. Verified Local Campaign Files & Primary External References

- **Local Canonical Corpus & Scripts:**
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv` ([mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv))
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py` ([reproduce_all_findings.py](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py))
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_cross_corpus_cognitive_benchmarks.md` ([r27_cross_corpus_cognitive_benchmarks.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_cross_corpus_cognitive_benchmarks.md))
- **Primary External Sources (All `HTTP 200` Verified):**
  - Freedmen and Southern Society Project (University of Maryland), *Selected Documents from Freedom: A Documentary History of Emancipation, 1861–1867*: https://www.freedmen.umd.edu/sampdocs.htm (15 individual diplomatic letter URLs listed in Section 1).
  - Osser, H. A., Ostwald, P. F., MacWhinney, B., & Casey, R. L. (1973). Glossolalic speech from a psycholinguistic perspective. *Journal of Psycholinguistic Research*, 2(1), 9–19. https://doi.org/10.1007/bf01067109 | https://pubmed.ncbi.nlm.nih.gov/24197793/
  - Worthy, J., & Viise, N. M. (1996). Morphological, phonological, and orthographic differences between the spelling of normally achieving children and basic literacy adults. *Reading and Writing*, 8(2), 139–159. https://doi.org/10.1007/BF00555366
  - Greenberg, D., Ehri, L. C., & Perin, D. (1997). Are word-reading processes the same or different in adult literacy students and third–fifth graders matched for reading level? *Journal of Educational Psychology*, 89(2), 262–275. https://doi.org/10.1037/0022-0663.89.2.262
  - Greenberg, D., Ehri, L. C., & Perin, D. (2002). Do adult literacy students make the same word-reading and spelling errors as children matched for word-reading age? *Scientific Studies of Reading*, 6(3), 221–243. https://doi.org/10.1207/S1532799XSSR0603_2
  - Dietrich, J. A., & Brady, S. A. (2001). Phonological representations of adult poor readers: An investigation of specificity and stability. *Applied Psycholinguistics*, 22(3), 383–418. https://doi.org/10.1017/S014271640100306X
  - Thompkins, A. C., & Binder, K. S. (2003). A comparison of the factors affecting reading performance of functionally illiterate adults and children matched by reading level. *Reading Research Quarterly*, 38(2), 236–258. https://doi.org/10.1598/RRQ.38.2.4
