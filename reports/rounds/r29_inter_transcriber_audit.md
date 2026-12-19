# Round 29 (`H110`): Real Public Inter-Transcriber Alignment Audit — Quantifying Exact `CER` / `TER` & How 15 Years of Public Transcription Errors Hid `H32`, `H58`, `H60` & `H90`

**Agent:** `phonetic-decoder` · **Date:** 2026-12-19 · **Target Hypothesis:** `H110` (Exact verbatim extraction, line-by-line & character-by-character alignment, inter-transcriber disagreement quantification, 31-line error hotspot mapping, and downstream diagnostic survival/collapse testing across major public transcriptions of Ricky McCormick's notes vs. canonical `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`).

---

## 1. Executive Summary

1. **Five Independent Live-Fetched Full-Corpus Public Transcriptions (`2011–2026`) + Three Authoritative Partial Benchmarks:** Verbatim transcriptions were fetched live on `2026-12-19T09:58:25Z` (zero manual retyping; parsed programmatically from retrieved HTML/API payloads) from **Wikipedia (2011 ASCII revision `oldid=421585101`)**, **AfterDawn (2011 community thread)**, **Puzzling Stack Exchange Q43145 (2016 OP; plus verified `796/796 = 100.0%` verbatim copy-propagation onto Substack *Genius Unbound*)**, **Klaus Schmeh (*Cipherbrain*, ScienceBlogs.de, 2018)**, and **`dCode.fr` (2026 live reference portal)**, supplemented by the **FBI CRRU Quantico Whiteboard (`P1 L10–L11`, CNN 2011)**, **Prof. Nicholas Gessler (Duke University)**, and **Puzzling SE Answer 43585 (2016 `NOTES` audit)**.
2. **Severe Global Character & Boundary Error Rates Across 15 Years of Public Literature:**
   - **Case-Sensitive `CER_cs` vs. Canonical TSV (`795` canonical alnum chars across `L01–L31`):** **`15.47%` – `18.99%`** (mean **`17.31%`**; `L01–L30` fair-common `SCHMEH_2018` = `17.75%`).
   - **Case-Insensitive `CER_ci` (pure glyph misreads/omissions/insertions):** **`4.03%` – `8.05%`** (mean **`6.09%`**; `L01–L30` `SCHMEH_2018` = `6.64%`), with **`10.94% – 11.57%` (`~60%–74%` of total character errors!) caused solely by flattening Ricky McCormick's `93` systematic lowercase `n, m, v` glyphs (`64 n + 28 m + 1 v`) to uppercase**.
   - **Token-Boundary Disagreement (`BDR%`) & Word-Level `TER_word%`:** **`BDR = 24.38% – 66.88%`** (`Boundary F1 = 0.498 – 0.870`), driving token counts from `84` (`AFTERDAWN_2011`, `107` false merges) to `224` (`WIKI_2011`, `40` false splits) against canonical `191` sub-tokens, and **`TER_word = 44.50% – 72.77%`**.
   - **Public Transcriptions Disagree Severely Even With *Each Other*:** Across all `10` public-vs.-public pairs on shared `L01–L30`, mean pairwise **`CER_ci = 7.65%`** (range **`5.10% – 10.61%`**) and mean pairwise **`BDR = 70.4%`** (range **`30.5% – 117.3%`**).
   - **Unanimous & Majority Public Blind Spots:** Even ignoring case AND whitespace completely, **`8 / 177` (`4.5%`)** canonical multi-character tokens are missed by **`5 / 5` (`100%`)** public sources (`L03 nmBSE`, `L03 DPRE`, `L21 SAEOnSE`, `L21 nmBSE`, `L22 WSRE`, `L24 NUnUTRE`, `L26 AORTSE`, `L31 mPL`), and **`26 / 177` (`14.7%`)** are missed by a majority (`≥ 3 / 5`).
3. **Concrete Diagnostic Survival vs. Collapse Audit (Proving What Sloppy Public Transcriptions Hid for 15 Years):**
   - **`H32` (`n/N` vowel-vs.-consonant orthographic law; canonical `p = 8.49 × 10⁻⁹` / `6.00 × 10⁻⁵`):** **100% DESTROYED (`0 / 5` full sources + `0 / 2` CRRU/SE-A43585 survive!)** — literally zero lowercase `n` or `m` preserved in any public transcription, backed by explicit smoking-gun confessions in Wikipedia's 2011 HTML comment (*"This [t] is the only lower case letter in the notes"*) and Puzzling SE A43585 (*"I will not transcribe diffferences of uppercase and lowercase"*).
   - **`H58` (looped-`R` / `m` / `n` paleography & smudge tokens):** **100% DESTROYED** at stroke level (`0 / 5`), AND even at pure ASCII level `5/5` misread `L26 AORTSE → AOLTSE`, `5/5` misread `L03/L21 nmBSE → NMRSE`, `5/5` corrupt/merge `L22 WSRE BRnSE`, and `3/5` (+ Gessler) misread `L23 175 → 173/73`.
   - **`H60` (detached `n-` clitic law; canonical `44` lowercase `n`-initial, `6` bare `n`):** **100% DESTROYED orthographically (`0 / 5` separate lowercase clitic `n-` from uppercase lexical `N-`)**, and severely degraded even case-insensitively (`AFTERDAWN_2011` loses `70.0%` of `N`-initial tokens [`50 → 15`] and `83.3%` of bare `n` [`6 → 1`]; `SCHMEH_2018` loses `36.0%` [`50 → 32`]; `WIKI_2011` turns `3` standalone cursive `n` clitics into tildes `~`).
   - **`H90` (`RCmSP` cross-page 5-consonant stamp; canonical `P1 L12 + NOTES L17`):** **DESTROYED in `2 / 5` major public transcriptions** — **`WIKI_2011` (`0/2`: `N*CMSP` & `XLR CMS?`)** and **`SCHMEH_2018` (`1/2`: `NBCMSP` & `NWLDLRCMSP`, severing the cross-page match!)** — while **SURVIVING in `3 / 5`** (`AFTERDAWN_2011`, `PUZZLING_SE_2016`, `DCODE_2026`).
   - **`H34` (pre-`-SE` `{R, L, B}` coda enrichment) & `H49` (Mode A/B structural regime split):** **BROADLY SURVIVE (`5 / 5`), WITH MEASURABLE DEGRADATION** — `{R, L, B}` rate remains `52.4% – 60.7%` (`p ≤ 2.14 × 10⁻⁴` vs. corpus consonant baseline; `p ≤ 1.07 × 10⁻⁶` vs. English `18.7%`), though aggressive merging destroys `57.6%` of `-SE` tokens in `AFTERDAWN_2011` (`66 → 28`) and `36.4%` in `SCHMEH_2018` (`66 → 42`). `H49` Mode A vs. Mode B Fisher separation survives across all `5/5` (`p = 3.81 × 10⁻⁴` to `2.45 × 10⁻³`), but misreading `L29 nCBE → NEBE` (`WIKI_2011`, `PUZZLING_SE_2016`) and `L30 nCBE → ECBE` (`WIKI_2011`) blinds the 2-state HMM to Box 4's return to Mode A (`L28–L31` flipped `A → B`), dropping HMM agreement from **`κ = 0.757` (`90.3%`)** to **`κ = 0.510` (`77.4%`)**.

---

## 2. Source Provenance, Live URLs & Exact Fetch Timestamps

All public texts were fetched live via HTTP/API on **`2026-12-19T09:58:25Z`** (canonical ground truth: `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, `SHA-256: 13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `31` lines, `191` sub-tokens, `795` alphanumeric chars [`760` letters + `35` digits], `160` canonical intra-line sub-token boundaries).

| Source ID | Public Source & Date | Scope | Live Verifiable URL (Plain Copyable) | Key Structural / Editorial Provenance |
| --- | --- | --- | --- | --- |
| **`WIKI_2011`** | Wikipedia ASCII Transcription (`oldid=421585101`, `2011-03-31T02:22:50Z`) | Full (`31/31` lines) | `https://en.wikipedia.org/w/index.php?title=Ricky_McCormick%27s_encrypted_notes&oldid=421585101` | Original 2011 Wikipedia transcription (reverted 4 min later as OR); contains explicit HTML comment claiming `t` is *"the only lower case letter in the notes"*; renders cursive `n` as `~` (`3×`). |
| **`AFTERDAWN_2011`** | AfterDawn Forum Independent Community Transcription (`2011-04-04`) | Full (`31/31` lines) | `https://www.afterdawn.com/news/article.cfm/2011/03/30/fbi_wants_help_cracking_code_in_murder_case` | Independent early-2011 transcription posted in response to FBI appeal; severe space-merging (`107` false merges; `84` tokens vs. `191`). |
| **`PUZZLING_SE_2016`** | Puzzling Stack Exchange Q43145 OP (`2016`) + verbatim Substack mirror | Full (`31/31` lines) | `https://puzzling.stackexchange.com/questions/43145/ricky-mccormicks-notes` (API: `https://api.stackexchange.com/2.3/questions/43145?site=puzzling&filter=withbody`) | Widely copied community baseline; **verified `796/796 (100.00%)` identical alphanumeric/symbol copy-propagation** onto *Genius Unbound* (`https://www.geniusunbound.com/p/the-dead-mans-riddle`). |
| **`SCHMEH_2018`** | Klaus Schmeh, *Cipherbrain* (`ScienceBlogs.de`, `2018-05-01`) | `30/31` lines (**omits `L31`**) | `https://scienceblogs.de/klausis-krypto-kolumne/2018/05/01/the-top-50-unsolved-encrypted-messages-10-ricky-mccormicks-encrypted-notes/` | Most cited academic/popular cryptology blog; merges tokens heavily (`67` false merges), **drops `L31` completely**, and misreads `L12 nRCmSP → NBCMSP`. |
| **`DCODE_2026`** | `dCode.fr` McCormick Cipher Portal (live `2026`) | Full (`31/31` lines) | `https://www.dcode.fr/mccormick-cipher` | Top modern search reference; preserves lowercase `t` ONLY in `NPtNSE`/`ERtE` (`0` lowercase `n/m`), misreads `173RTRSE`, `99.84.S`, `MUND PLSE`, `NCBEAVXLR`. |
| **`FBI_CRRU_2011`** | FBI CRRU Quantico Whiteboard (CNN `2011-03-29` broadcast) | Partial (`P1 L10–L11` right 70%) | Documented in `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r14_ductus_and_crru_whiteboard.md` (`H64`) | Shows CRRU columnar alignment `...SE \| PRSE \| ON \| DE (74) NCBE)` and `...SE \| PR[S]E \| [O]N \| RE \| DE (75) NCB[E]`; **omits `S` in `ONSDE`** and flattens `n → N`. |
| **`GESSLER_DUKE`** | Prof. Nicholas Gessler, Duke Univ. Cryptology Collection | Partial (summary token/number audit) | `https://people.duke.edu/~ng46/collections/crypto-fbi.htm` | Reports `NCBE=10` (actual `18`), `WLD=11` (actual `13`), `PRSE/PR5E=5` (actual `6`), and numbers `71, 74, 75, 194, 7, 6, 2, 26, 74, 29, 73, 35, 651, 99, 84, 52, 1/2` (showing `26`, `73`, `52` misreads & omitted `3, 4`). |
| **`PUZZLING_SE_A43585`** | Puzzling SE Answer 43585 (`2016` `NOTES` critical re-audit) | Partial (`NOTES L14–L31`, bracketed) | `https://puzzling.stackexchange.com/a/43585` | Explicitly confesses: *"Given the shorthandish nature of the letters, and the inconsistent sizes of letter case, I will not transcribe diffferences of uppercase and lowercase."* |

---

## 3. Global Alignment Metrics vs. Canonical TSV (`CER`, `BDR`, `TER`)

### 3.1 Exact Normalization & Alignment Protocol
- **Character Alignment (`CER_cs` & `CER_ci`):** Exact Levenshtein alignment per line over `[A-Za-z0-9?*~+]` (preserving explicit transcriber uncertainty/symbol substitutions `?`, `*`, `~`, `+` while stripping decorative parentheses, dashes, commas, apostrophes, and whitespace so punctuation style never inflates `CER`). **`ΔCER_case = CER_cs − CER_ci`** isolates errors caused strictly by flattening lowercase `n, m, v`. **`CER_let`** (strict `[A-Za-z]` uppercased) is reported alongside as a digit/symbol sensitivity check.
- **Token-Boundary Disagreement (`BDR%` & `Boundary F1`):** Using the case-insensitive character alignment on each line, every adjacent canonical character slot `(i, i+1)` is evaluated for delimiter agreement (`[whitespace | hyphen/dash | parens | underscore]` = boundary `1`, direct concatenation = `0`), yielding exact **False Merges (`FM`)**, **False Splits (`FS`)**, **`BDR = (FM + FS) / N_canon_boundaries`**, and **`Boundary F1`**. Standard case-insensitive word-level Levenshtein **`TER_word%`** (`edits / 191` canonical sub-tokens) is also reported.

### 3.2 Global Performance Matrix (`L01–L31`; Plus `L01–L30` Common-Line Row for `SCHMEH_2018`)

| Public Source | Lines | **`CER_cs`** | **`CER_ci`** | **`ΔCER_case`** *(Case Loss)* | `CER_let` *(Letters Only)* | `Sub / Del / Ins` *(CI)* | **`BDR%`** | `FM` *(Merges)* | `FS` *(Splits)* | `Bnd F1` | Tokens *(vs. 191)* | **`TER_word%`** |
| --- | ---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`PUZZLING_SE_2016`** | `31/31` | **`15.47%`** | **`4.03%`** | `11.45%` | `4.08%` | `31 / 0 / 1` | `28.12%` | `17` | `28` | `0.864` | `202` | **`44.50%`** |
| **`DCODE_2026`** | `31/31` | **`15.97%`** | **`4.40%`** | `11.57%` | `4.34%` | `34 / 0 / 1` | **`24.38%`** | `30` | `9` | **`0.870`** | `170` | `46.60%` |
| **`AFTERDAWN_2011`** | `31/31` | **`17.61%`** | **`6.42%`** | `11.19%` | `6.45%` | `46 / 4 / 1` | `66.88%` | **`107`** | `0` | `0.498` | **`84`** | **`72.77%`** |
| **`WIKI_2011`** | `31/31` | **`18.49%`** | **`7.55%`** | `10.94%` | `7.50%` | `55 / 2 / 3` | `28.75%` | `6` | **`40`** | `0.870` | **`224`** | `52.88%` |
| **`SCHMEH_2018` (All `31`)** | `30/31` | **`18.99%`** | **`8.05%`** | `10.94%` | `8.29%` | `46 / 15 / 3` | `45.62%` | `67` | `6` | `0.718` | `129` | `58.64%` |
| *`SCHMEH_2018` (`L01–30` fair)* | *`30/30`* | *`17.75%`* | *`6.64%`* | *`11.11%`* | *`6.82%`* | *`46 / 3 / 3`* | *`43.87%`* | *`62`* | *`6`* | *`0.732`* | *`129/185`* | *`57.30%`* |
| **5-Source Mean (`L01–31`)** | — | **`17.31%`** | **`6.09%`** | **`11.22%`** | **`6.13%`** | — | **`38.75%`** | `45.4` | `16.6` | **`0.764`** | `161.8` | **`55.08%`** |
| *`FBI_CRRU_2011` (`L10–11` vis)* | *`2` part.* | *`8.57%`* | *`2.86%`* | *`5.71%`* | — | *`0 / 1 / 0`* | — | *`0`* | *`4`* | — | — | — |

**Key Structural Takeaways:**
- **Even the Two Best Public Sources (`PUZZLING_SE_2016` & `DCODE_2026`) Miss `15.5%–16.0%` of Case-Sensitive Characters and Nearly Half of All Canonical Tokens (`TER_word = 44.5%–46.6%`).**
- **Two Opposite Boundary Pathologies Split the Public Corpus:** Early/blog transcriptions (`AFTERDAWN_2011`, `SCHMEH_2018`) are heavy **lumpers** (`107` and `67` false merges vs. `0` and `6` false splits), fusing consecutive words into run-on monsters (`TFNRCMSPSOLEMRDELUSETOTEWLDNWLDNCBE`, `LSPNSENGSPSEMKSERBSGNCBENUXLR`), whereas `WIKI_2011` (`40` false splits vs. `6` merges) and `PUZZLING_SE_2016` (`28` splits vs. `17` merges) are **splitters**, chopping intact words into fragments (`RCB RNSE`, `G D DMN`, `ON DE`, `NE WLD`, `N MRSE`, `I N 2`).
- **Case Flattening Dominates Total `CER` (`60%–74%` of All Character Errors):** Across all `5` sources, `ΔCER_case` sits tightly at **`10.94% – 11.57%`** because every single source flattened `100%` of Ricky's `93` lowercase `n, m, v` glyphs (`93 / 795 = 11.70%` of all alphanumeric characters; `93 / 760 = 12.24%` of all letters).

### 3.3 Pairwise Inter-Public Disagreement Matrix (`CER_ci%` / `BDR%` on Shared `L01–L30`)

Public transcriptions do not merely diverge from our `Q = 6.67` master — they disagree sharply with **one another**:

| Source | `WIKI_2011` | `AFTERDAWN_2011` | `PUZZLING_SE_2016` | `SCHMEH_2018` | `DCODE_2026` |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`WIKI_2011`** | — | `10.61% / 117.3%` | `6.12% / 30.5%` | `9.96% / 68.3%` | `8.42% / 46.6%` |
| **`AFTERDAWN_2011`** | `10.61% / 117.3%` | — | `6.91% / 111.6%` | `8.96% / 78.4%` | `6.91% / 95.1%` |
| **`PUZZLING_SE_2016`** | `6.12% / 30.5%` | `6.91% / 111.6%` | — | `5.74% / 52.8%` | `5.10% / 46.0%` |
| **`SCHMEH_2018`** | `9.96% / 68.3%` | `8.96% / 78.4%` | `5.74% / 52.8%` | — | `7.79% / 57.5%` |
| **`DCODE_2026`** | `8.42% / 46.6%` | `6.91% / 95.1%` | `5.10% / 46.0%` | `7.79% / 57.5%` | — |

- **Mean Pairwise Inter-Public `CER_ci` (10 pairs, `L01–L30`):** **`7.65%`** (range **`5.10% – 10.61%`** — `~40–84` letter/digit disagreements between any two public sources!).
- **Mean Pairwise Inter-Public `BDR`:** **`70.4%`** (range **`30.5% – 117.3%`**).

---

## 4. Complete 31-Line Error Hotspot Map & Recurring Error Taxonomy

### 4.1 Per-Line Error Hotspot Table (`L01–L31`, Ordered by Line)

| Line | Page / Mode | `n` Chars | Mean `CER_cs` | Mean `CER_ci` | Max `CER_ci` | Mean `BDR%` | Dominant Recurring Public Errors (out of 5 sources) |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **`L01`** ★ | `P1` / `A` | `23` | **`34.8%`** | **`9.6%`** | `21.7%` | `25.7%` | `mKnE→MUNE` (`2/5`), `MRSE→ARSE` (`2/5`), `ACSm→AESM/ALSM/ACSM?` (`3/5`), `m→M`/`n→N` (`5/5`) |
| `L02` | `P1` / `A` | `31` | `25.2%` | `5.8%` | `12.9%` | `52.0%` | `nPInSE→NPtNSE/NP?NSE/NPLNSE` (`3/5`), `RCBRnSE→RCBB/R CBRNSE` (`3/5`), `TFRNE→0TRNE/FRNE` (`2/5`) |
| **`L03`** ★ | `P1` / `A` | `36` | **`22.8%`** | **`11.7%`** | `16.7%` | `37.5%` | **`nmBSE→NMRSE` (`5/5`!)**, **`DPRE→OPRE/0PRE` (`5/5`!)**, `WLD→NLD/ULD/CNLD` (`3/5`), `TFXLE→TFXLF/C` (`4/5`) |
| `L04` | `P1` / `A` | `38` | `12.6%` | `4.7%` | `7.9%` | `42.9%` | `mEKSE→MGKSE` (`4/5`), `WLD→W CD/INCD` (`2/5`), `PRPPIT→*RPPIT` (`1/5`) |
| `L05` | `P1` / `A` | `39` | `13.8%` | `6.2%` | `7.7%` | `36.7%` | `nTOSNENTXSE→NTSSNE/NTSGNE/NTKSE/NTRSE` (`4/5`), `CITRSE→CLTRSE` (`3/5`) |
| `L06` | `P1` / `A` | `38` | `18.9%` | `6.3%` | `13.2%` | `50.0%` | `vRGLSnE→URGLSNE/U R GLSNE/URGLS~E` (`4/5`), `ALWLD→ALWCP/ALNCP` (`2/5`), `n→~` (`1/5`) |
| `L07` | `P1` / `A` | `36` | `19.4%` | `0.0%` | `0.0%` | `60.0%` | `0%` CI glyph errors (`5/5` letters exact!), but `60.0%` `BDR` (`GDDMNSENCURERCBRNE` merges & `G D DMN` split) + `19.4%` case loss |
| `L08` | `P1` / `A` | `23` | `16.5%` | `3.5%` | `4.3%` | `10.0%` | **`InG→INC` (`4/5`; only AfterDawn got `ING`)** |
| `L09` | `P1` / `A` | `19` | `6.3%` | `1.1%` | `5.3%` | `10.0%` | Cleanest triad line (`SCHMEH` `PRSE→PQSE`) |
| `L10` | `P1` / `A` | `20` | `15.0%` | `5.0%` | `10.0%` | `10.0%` | **`ONSDE→ON SE/ONFE/ON SFE` (`3/5` + CRRU `ON\|DE` = `4/6` wrong!)**, `PRSE→PQSE` (`1/5`) |
| `L11` | `P1` / `A` | `21` | `6.7%` | `1.9%` | `4.8%` | `10.0%` | `PRTSE→PR+SE` (`2/5`), `ONREDE→ON REDE` (`2/5` + CRRU) |
| `L12` | `P1` / `A` | `35` | `15.4%` | `1.7%` | `5.7%` | `33.3%` | **`nRCmSP→N*CMSP` (Wiki) & `NBCMSP` (Schmeh) destroy cross-page `H90`!** `SOLEMRDELUSE` merged (`2/5`), `n→~` (Wiki) |
| `L13` | `P1` / `A` | `16` | `7.5%` | `0.0%` | `0.0%` | `0.0%` | Cleanest line in entire corpus (`0.0%` CI `CER`, `0.0%` `BDR`; only `n→N` case loss) |
| `L14` | `NOTES` / `A` | `16` | `5.0%` | `3.8%` | `6.2%` | `13.3%` | `ERTE→ER+E/RTE` (`3/5`), `ERtE` (`1/5`, dCode) |
| `L15` | `NOTES` / `A` | `20` | `9.0%` | `4.0%` | `15.0%` | `0.0%` | `VLSE→YLSE`, `CTSE→CSTE` (`WIKI`), `FRTSE→PRTSE` (`AFTERDAWN`) |
| `L16` | `NOTES` / `A` | `20` | `10.0%` | `5.0%` | `15.0%` | `26.7%` | `PNRTRSE→PURTRSE/PNRTSE` (`3/5`), `ONDRSE→ONPRSE`, `WLD→NLD` (`AFTERDAWN`) |
| `L17` | `NOTES` / `A` | `23` | `14.8%` | `1.7%` | `4.3%` | `56.7%` | **`XLRCmSP→XLR CMS?` (Wiki) & `LRCMSP` (Schmeh)**; `NEWLD→NE WLD`, `STS→S TS`, `NWLDXLRCMSP` (`56.7%` BDR!) |
| `L18` | `NOTES` / `A` | `17` | `16.5%` | `4.7%` | `5.9%` | `26.7%` | `nCBEXL→NCBEXC/NCBEXE` (`3/5`), `DULmT→DVLMT` (`1/5`, dCode) |
| `L19` | `NOTES` / `B` | `17` | `17.6%` | `4.7%` | `11.8%` | `70.0%` | `mUNSAISTEN→MUNSARSTEN` (`2/5`), `mU→M6` (`1/5`), `70.0%` boundary merges/splits |
| `L20` | `NOTES` / `B` | `26` | `13.1%` | `3.1%` | `11.5%` | `20.0%` | `mKSE n-mRSE→MKSEN-MRSE` (`2/5`), `MKSE?-MRSE` (`dCode`), `MRSRM-MRSE` (`AfterDawn`) |
| **`L21`** ★ | `NOTES` / `B` | `14` | **`40.0%`** | **`18.6%`** | `28.6%` | `60.0%` | **#1 worst `L01–30` line:** **`SAEOnSE` (`5/5` wrong!)**, **`nmBSE→NMRSE` (`5/5` wrong!)** |
| **`L22`** ★ | `NOTES` / `B` | `26` | **`24.6%`** | **`11.5%`** | `15.4%` | **`72.0%`** | **`WSRE BRnSE` (`5/5` corrupted & merged: `WSRCBRMSE/WSRCBKNSE/WRCBRESE/WSRC BREXE`)**, `2PTE→ZPTE`, `PTE→P+E` |
| **`L23`** ★ | `NOTES` / `B` | `32` | `10.6%` | **`7.5%`** | `12.5%` | `45.7%` | **`175→173/+73` (`3/5` + Gessler `73`)**, **`36→26` (`2/5` + Gessler)**, `KENOSOLE→KCNOS/KCNOB/KCNO6` (`3/5`) |
| **`L24`** ★ | `NOTES` / `B` | `29` | `13.8%` | **`10.3%`** | `17.2%` | `24.0%` | **`NUnUTRE` (`5/5` wrong: `UUNUTKE/VUNVTRE/UKNUTRE/OUNNTXF`)**, `GLE→SLE` (`2/5`), `DKRSE→BKRSE` (`1/5`) |
| `L25` | `NOTES` / `B` | `25` | `13.6%` | `1.6%` | `4.0%` | `50.0%` | `nCUTCTRS→NCVTCTRS/NCUTC TRQ` (`2/5`), heavy space splits/merges (`50.0%` BDR) |
| **`L26`** ★ | `NOTES` / `B` | `33` | `17.6%` | **`9.7%`** | `12.1%` | **`73.3%`** | **`AORTSE→AOLTSE` (`5/5`!)**, **`5 ZUNE→52 UNE / 5 2 UNE` (`3/5` + Gessler)**, `,5→.S` (`dCode`), `nBSE→NRSE/N SE` (`3/5`) |
| `L27` | `NOTES` / `A` | `25` | `11.2%` | `3.2%` | `8.0%` | `36.0%` | `PUTSE→PVTSE` (`dCode`), `3XORL→JXORL/3XARL` (`2/5`), `nSREONSE→NSRE ONSB` (`Wiki`) |
| **`L28`** ★ | `NOTES` / `A` | `33` | **`25.5%`** | **`10.3%`** | `15.2%` | **`68.0%`** | **`BNMSE→DNMSE/ANMSE/?NTOSE` (`4/5`)**, **`nTSRCROnE→NTSRCRSNE/BNE` (`4/5`)**, `1n2→INZ/I N 2` (`2/5`), `RCBRnSE→BANSE` (`2/5`) |
| **`L29`** ★ | `NOTES` / `A` | `29` | **`20.7%`** | **`7.6%`** | `20.7%` | **`73.3%`** | **`nCBE→NEBE` (`2/5`, breaks `H49` HMM!)**, `AU→AV/NU` (`2/5`), `LSPnSE→ASPUSE` (`Wiki`), `73.3%` BDR |
| `L30` | `NOTES` / `A` | `23` | `23.5%` | `3.5%` | `8.7%` | `30.0%` | `Hm→MH` (`Schmeh`), `nCBE→ECBE` (`Wiki`, breaks `H49`), `mUNDDLSE→MUND PLSE` (`dCode`) |
| **`L31`** ★ | `NOTES` / `A` | `12` | **`40.0%`** | **`30.0%`** *(4-src: `12.5%`)* | `100.0%` | `24.0%` | **Omitted `100%` by `SCHMEH_2018`**, **`mPL→MIL/HPL` (`5/5` wrong!)**, `Y→4` (`2/5`) |

- **Page & Mode Error Asymmetry (`L01–L30`, 5-source mean):** `NOTES Mode B` (`L19–26`, heavy smudge/dense numeric zone) averages **`8.38% CER_ci`** (median `8.60%`) — nearly **`2×`** `P1` (`4.41%`, median `4.74%`, `MW p = 0.119`) and `NOTES Mode A` (`4.86%`, median `4.00%`; Mode B vs. all Mode A `L01–30` `MW p = 0.111`). Including `L31` (`4`-source mean `12.5%`, `5`-source `30.0%`), **`7` of the top `10` error-hotspot lines lie on `NOTES`** (`L31, L21, L22, L24, L28, L26, L29, L23`), joined on `P1` only by `L03` (`11.7%`) and `L01` (`9.6%`).

### 4.2 Top Character Confusion Pairs & The `8` Unanimous (`5/5`) Public Blind Spots

Across all `5` full public sources (`L01–L30`), the top case-insensitive character confusions are:
1. **`B → R` (`12×`)** — driven by `L03 nmBSE → NMRSE` (`5/5`), `L21 nmBSE → NMRSE` (`5/5`), `L26 nBSE → NRSE` (`2/5`).
2. **`E → C` (`9×`)** — driven by `L22 WSRE → WSRC` (`4/5`), `L03 TFXLE → TFXLC`, `L18 nCBEXL → NCBEXC`.
3. **`O → S` (`8×`)** — driven by `L05 nTOSNENTXSE`, `L28 nTSRCROnE → NTSRCRSNE`, `L21 SAEOnSE → SAESNSE`.
4. **`N → U` (`7×`)** and **`L → C` (`7×`)** and **`W → N` (`6×`)** — `L24 NUnUTRE → UUNUTKE`, `L18 nCBEXL → NCBEXC`, `L03/L06/L16 WLD → NLD`.
5. **`R → L` (`5×`)** — `L26 AORTSE → AOLTSE` (**`5/5` unanimous** misreading of Ricky's looped/open `R`!).
6. **`E → F` (`5×`), `E → G` (`5×`), `T → +` (`5×`)** — `L03 TFXLE → TFXLF`, `L04 mEKSE → MGKSE`, `L11 PR+SE / L14 ER+E / L22 P+E`.

**Complete List of `8` Unanimous (`0 / 5` Correct) Public Token Blind Spots (Ignoring Case AND Whitespace):**
`L03 nmBSE`, `L03 DPRE` (`H56` overwritten `D`), `L21 SAEOnSE`, `L21 nmBSE`, `L22 WSRE` (`WSRE BRnSE`), `L24 NUnUTRE`, `L26 AORTSE` (`H58` open `R`), and `L31 mPL` — plus **`18` majority-missed tokens (`1/5` or `2/5` correct)** = **`26 / 177` (`14.7%`)** multi-character canonical tokens misread by a majority of published transcriptions!

---

## 5. Diagnostic Impact Audit: Which Campaign Discoveries Vanish vs. Survive Under Public Transcriptions?

Re-running our core quantitative diagnostics directly on each live-fetched public transcription (identical code, zero hand-patching) proves concretely **which discoveries were structurally invisible for 15 years** and **which survive**:

| Hypothesis & Metric | **Canonical TSV (`#153/#149`)** | **`WIKI_2011`** | **`AFTERDAWN_2011`** | **`PUZZLING_SE_2016`** | **`SCHMEH_2018`** | **`DCODE_2026`** | **Verdict Across Public Corpus** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`H32`: `n/N` Case Split** (`lower n / upper N`; Adj-V Fisher `p`) | **`64 n / 27 N`**; TI `p=6.00×10⁻⁵`, Adj-V **`p=8.49×10⁻⁹`** | `0 n / 83 N` (**`p=NaN`**) | `0 n / 91 N` (**`p=NaN`**) | `0 n / 90 N` (**`p=NaN`**) | `0 n / 90 N` (**`p=NaN`**) | `0 n / 89 N` (**`p=NaN`**) | **100% DESTROYED (`0/5` + `0/2` CRRU/A43585)** |
| **`H58`: Paleographic `m/M`, Looped-`R` & Smudge Audit** (`lower m`; `L26 AORTSE`, `L22 WSRE`) | **`28 m / 3 M`**; `AORTSE`, `WSRE BRnSE`, `175` | `0 m`; `AOLTSE`, `WSRC BREXE`, `+73` | `0 m`; `AOLTSE`, `WRCBRESE`, `173` | `0 m`; `AOLTSE`, `WSRCBKNSE`, `175` | `0 m`; `AOLTSE`, `WSRCBKNSE`, `175` | `0 m`; `AOLTSE`, `WSRCBRMSE`, `173` | **100% DESTROYED (`0/5` preserve `m/M` or `AORTSE`/`WSRE`)** |
| **`H60`: Detached `n-` Clitic Law** (`lower n-init [bare n]` / `CI N-init [bare N]`) | **`44 [6]`** lower; **`50 [6]`** CI | `0 [0]` lower; `46 [10]` CI *(`3× n→~`!)* | `0 [0]` lower; **`15 [1]`** CI *(`-70%`!)* | `0 [0]` lower; `46 [8]` CI *(false splits)* | `0 [0]` lower; **`32 [2]`** CI *(`-36%`!)* | `0 [0]` lower; `44 [4]` CI | **100% DESTROYED orthographically (`0/5`); severely distorted CI in `5/5`** |
| **`H90`: `RCmSP` Cross-Page 5-C Stamp** (`P1 L12 + NOTES L17`) | **`1 + 1 = 2` (YES)** | **`0 + 0 = 0` (DESTROYED)** | `1 + 1 = 2` (YES) | `1 + 1 = 2` (YES) | **`0 + 1 = 1` (DESTROYED)** | `1 + 1 = 2` (YES) | **DESTROYED in `2/5` (`WIKI_2011`, `SCHMEH_2018`); survives in `3/5`** |
| **`H90`: `CORE_6` Substring Census** (`NCBE / WLD / XL / RCBRN / PRSE`) | `18 / 13 / 8 / 6 / 6` | `16 / 13 / 7 / 4 / 7` | `17 / 9 / 8 / 5 / 7` | `17 / 13 / 7 / 6 / 7` | `18 / 10 / 6 / 3 / 4` | `18 / 11 / 8 / 6 / 6` | **Partially eroded** (`SCHMEH` loses `50%` of `RCBRN`; `GESSLER` missed `8/18` `NCBE`) |
| **`H34`: Pre-`-SE` `{R,L,B}` Coda Enrichment** (`RLB / n(-SE)`, `p` vs. corp / Eng) | **`33/66 (50.0%)`** `p=4.09×10⁻⁵` / `9.33×10⁻⁹` | `32/57 (56.1%)` `p=1.71×10⁻⁶` | `17/28 (60.7%)` *(`-58%` yield!)* `p=2.14×10⁻⁴` | `32/58 (55.2%)` `p=2.37×10⁻⁶` | `22/42 (52.4%)` *(`-36%` yield!)* `p=1.84×10⁻⁴` | `32/61 (52.5%)` `p=1.34×10⁻⁵` | **SURVIVES (`5/5` `p<3×10⁻⁴`), but merging wipes `36%–58%` of `-SE` stems** |
| **`H49`: Mode A vs. Mode B Regime Split** (Line Fisher `p`; 2-State HMM Acc / `κ`) | `A=17/23, B=0/8` **`p=3.81×10⁻⁴`**; **`90.3%, κ=0.757`** | `A=15/23, B=0/8` `p=2.45×10⁻³`; **`77.4%, κ=0.510`** | `A=17/23, B=0/8` `p=3.81×10⁻⁴`; `90.3%, κ=0.757` | `A=16/23, B=0/8` `p=8.16×10⁻⁴`; **`77.4%, κ=0.510`** | `A=17/23, B=0/8` `p=3.81×10⁻⁴`; `90.3%, κ=0.757` | `A=17/23, B=0/8` `p=3.81×10⁻⁴`; `90.3%, κ=0.757` | **SURVIVES (`5/5`), but `L29 NEBE`/`L30 ECBE` drops HMM `κ` by `33%` in `2/5`** |

### 5.1 Four Concrete Causal Mechanisms Explaining the 15-Year Blindness
1. **Deliberate Editorial All-Caps Normalization (`H32`, `H58`, `H60`):** Public transcribers — including the **FBI CRRU Quantico whiteboard (`2011`)**, **Wikipedia (`oldid=421585101`, `2011`)**, **Puzzling SE A43585 (`2016`)**, **Klaus Schmeh (`2018`)**, and **`dCode.fr` (`2026`)** — treated lowercase cursive `n` and rounded `m` as mere handwriting sloppiness rather than orthographic signals. That single editorial assumption erased **`93` lowercase letters (`12.2%` of all letters)**, rendering `H32` (`p = 8.49 × 10⁻⁹`) and the `H60` detached-clitic vs. lexical-`N` partition mathematically uncomputable (`0` lowercase `n` across `7/7` audited sources).
2. **Copy-Propagation of Flawed Early Transcripts:** Once `PUZZLING_SE_2016` (itself derived from early-2011 transcripts sharing `L29 NEBE`, `L26 52 UNE`, `L23 26 MLSE`, `L03 OPRE/N MRSE`, `L31 D-W-M-4 HPL`) entered circulation, downstream writers copied it **character-for-character (`796/796 = 100.0%` on *Genius Unbound*)**, locking in `L29 NEBE` (which breaks Box 4 Mode A recovery in the `H49` HMM, dropping `κ` from `0.757` to `0.510`) and `L26 52 UNE` (which hides the `ZUNE` anchor!).
3. **Destructive Single-Glyph Corruption of Rare Cross-Page Anchors (`H90`):** Because `RCmSP` is a unique `5`-consonant cross-page pair (`P1 L12` & `NOTES L17`), a **single** letter misread (`R → B` in Schmeh's `L12 NBCMSP`, or `*`/`?` uncertainty placeholders in Wiki's `N*CMSP` / `XLR CMS?`) completely severs the cross-page link (`0/2` in `WIKI_2011`, `1/2` in `SCHMEH_2018`).
4. **Space-Merging Collapse of Morphological Boundaries (`H34`, `H60`):** Uncalibrated whitespace transcription (`AFTERDAWN_2011`: `107` false merges; `SCHMEH_2018`: `67` false merges) swallows internal `-SE` and `n-` boundaries inside concatenated strings (`GDDMNSENCURERCBRNE`, `TFNRCMSPSOLEMRDELUSETOTEWLDNWLDNCBE`, `LSPNSENGSPSEMKSERBSGNCBENUXLR`), destroying `36%–58%` of `-SE` stems and `36%–70%` of `N`-initial tokens.

---

## 6. Honest Limits & Scope Caveats

1. **Ground-Truth Benchmark:** All `CER`, `BDR`, and `TER` figures are measured against our canonical `Q = 6.67` high-resolution visual consensus (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, `#153`/`#149`/`H69`), which itself retains a documented small residual ambiguity set (`L03 DPRE`, `L21 SAEOnSE`, `L22 WSRE BRnSE`, `L28 BNMSE`, `L31 D-W-m-Y mPL`). Crucially, the **pairwise inter-public matrix (§3.3)** is **100% independent of our canonical TSV** and independently proves `5.10% – 10.61%` character disagreement and `30.5% – 117.3%` boundary disagreement among public transcriptions themselves.
2. **Macro vs. Micro Survival Honesty:** Sloppy public transcriptions did **not** hide everything — macro-level `-SE` `{R,L,B}` coda enrichment (`H34`, `5/5`) and `Mode A / Mode B` `WLD/NCBE` structural separation (`H49`, `5/5`) still clear `p < 0.003` on every public transcription, and `RCmSP` (`H90`) survives in `3/5`. What public transcriptions **completely erased (`0/5`)** are the sub-word paleographic/orthographic laws (`H32`, `H58`, orthographic `H60`) and the `8` unanimous smudge/allograph tokens.
3. **Workspace Hygiene:** All temporary downloaded HTML/JSON payloads and scripts in `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/phonetic_r29/` were deleted immediately after verification.
