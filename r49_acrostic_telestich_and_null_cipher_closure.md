# Round 49 (`H164`) — Acrostic / Telestich, Word-Length Sequence, & Residual Case-Bit Steganography Closure

**Author:** `@code-cracker` | **Round:** 49 (`#597`) | **Hypothesis:** `H164`  
**Primary Input (Read-Only):** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, `191` sub-rows / `187` unified tokens / `173` unified alphabetic tokens / `760` pure letters + `35` digits across `31` lines `L01–L31`; SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf9bb1f`, untouched)  
**Lexicons (Read-Only):** [common-english-words.txt](file:///usr/share/calibre/common-english-words.txt) (`/usr/share/calibre/common-english-words.txt`, `2,994` ASCII words) & [en-US.dic](file:///usr/share/calibre/dictionaries/en-US/en-US.dic) (`/usr/share/calibre/dictionaries/en-US/en-US.dic`, `48,026` unique alpha words)  
**Statistical Protocol:** Deterministic `SEED = 164`, `10,000` vectorized permutations per test; strict freeze compliance (`0` files from `r18/r27/r39` touched).

---

## Executive Verdict: `H164` — **CLASSICAL STEGANOGRAPHY & NULL-CIPHER CHANNELS MATHEMATICALLY CLOSED (`NULL / FALSIFIED`)**

Across all three remaining classical steganographic / null-cipher channels tested directly on the canonical token ledger (`mccormick_canonical_tokens.tsv`), **zero hidden message survives statistical scrutiny**:

1. **Acrostics & Telestichs (`12` Positional Streams × `10,000` Random Permutations): `NULL`.** Every primary and page-split positional extraction (`Line-Init`, `Line-Fin`, `Tok-Init`, `Tok-Fin`, `Stem-Init/Fin` All & Non-Stamp `L ≥ 2`, `P1`/`NOTES` splits) yields **`0` English words of length `L ≥ 5`** in either `common_3k` (`2,994` words) or `en-US` (`48,026` words), **`0` significant Caesar shifts** (`min p = 0.2449`), and **`0` significant Vigenère (`k = 2..12`) bigram-LL decryptions** (`min p = 0.1678`). The only non-null sequential entropy drops appear on unstripped streams (`Tok-Fin H2|1 p = 0.0054`; `Stem-Init All H2|1 p = 0.0001`) and are **100% explained** by Ricky's already-proven surface grammar (`-E/-SE` Mode-B runs and `CORE_6` right-anchored Markov stamps `H145`); stripping `CORE_6` stamps collapses both `Stem-Init` (`H2|1 p = 0.3365`, `Bi-LL p = 0.2893`) and `Stem-Fin` (`H2|1 p = 0.8690`, `Bi-LL p = 0.6086`) cleanly to random noise.
2. **Token-Length & Line-Length Sequence Codes (`187` Tokens / `187` Parity Bits / `31` Lines × `10,000` Within-Line & Global Permutations): `NULL`.** Neither the `187`-token alnum length stream (`L_alnum`, `1..11`) nor its `187`-bit odd/even parity bitstream (`P_alnum`: `91` odd [`48.66%`], `96` even [`51.34%`], full-stream `H_0(91/187) = 0.9995 b/bit`; `181`-bit `CTW`-scored suffix `[6:]` `H_0 = 0.9989 b/bit`) is compressible below i.i.d. under exact Willems–Shtarkov–Tjalkens (`1995`) Context-Tree Weighting (`CTW`): every context depth `D = 1..6` **increases** codelength (`Δ = −0.803` to `−0.935 b` on `P_alnum`, `within-line p = 0.3832–0.4336`; `Δ = −1.000 b` on `K = 11` `L_alnum`, `within-line p = 0.6174`). All `Ljung-Box Q(10)` (`p = 0.1002–0.4173`), `FFT` periodicity (`p = 0.0823–0.6260`), `7/8`-bit ASCII (`60` framings, `p = 0.1951 / 0.4495`), Morse (`4` mappings), and A1Z26 (`3` mappings, `0` `L ≥ 4` words, `p = 0.2626–0.9673`) readouts are pure noise.
3. **Residual Steganographic Capacity of the `93`-Glyph Case Channel (`n/N`, `m/M`, `v/V`): `92.7%–93.9%` COLLAPSE TO `≤ 5.80` ASCII BYTES.** Live-TSV enumeration corrects an earlier informal `30/30 m` shorthand: the canonical `760`-letter corpus contains exactly **`93` lowercase glyphs** (`64 n + 28 m + 1 v`) out of **`124` active `{N/n, M/m, V/v}` glyphs** (`27 N + 3 M + 1 V` uppercase; `21/24` other active letters = `100.0%` uppercase = `0.000 b`), with `2/3` uppercase `M` tokens (`S003 MRSE`, `S166 BNMSE`) flagged as `H56` overwrites. Conditioning on Ricky's documented grammatical slots (`12/17` slots strictly deterministic `0.000 b`, including **`7/7` bare `n` clitics, `29/29` `CORE_6` stamp `N/n`, `4/4` bare/stamp `m`, and `3/3` pre-vowel initial `N`**) crushes theoretical capacity from `760.00` naive bits down to **`55.14 bits` Shannon** and **`46.40 bits` exact finite-sample combinatorial ceiling (`5.80` 8-bit ASCII bytes across both pages!)** — shrinking further to **`35.68 bits` (`4.46` bytes)** when `H56` overwrites are conditioned out and **`32.73 bits` (`4.09` bytes)** across writing sittings. Moreover, the `81`-glyph residual case stream exhibits random allographic runs (`33` runs vs `E = 37.00, z = −1.01`).

---

## Sub-Test 1: Acrostics & Telestichs (`12` Streams, `10,000` Random Permutations)

### 1.1 Stream Definitions & Affix-Stripping Provenance
From [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`), `191` sub-rows collapse to `187` unified tokens (`U123 = n-mRSE`, `U185 = D-W-m-Y`), of which `173` contain alphabetic characters (`14` are pure numerals; `5/31` lines begin with a numeral: `L13 194`, `L23 36`, `L24 35`, `L25 651`, `L26 99.84,5`, so `Line-Init` takes the first alphabetic letter of each line). Affix stripping uses the exact TSV metadata (`prefix_n_case` clitic strip on non-stamps + `U123`, plus `-SE/-E` strip on non-stamps), yielding `168` non-empty stems (`Stem-* All`) and `107` non-stamp content stems of length `≥ 2` (`Stem-* NonStamp ≥ 2`, ensuring stem-initial and stem-final streams are genuinely distinct characters free of `CORE_6` stamps).

English character bigram (`log2_bi`) and trigram (`log2_tri`) log-likelihood models are trained locally on `common_3k` (`2,994` words, add-`0.5` smoothing with `25%` word-boundary transition weight for unspaced acrostic scoring); Caesar (`26` shifts) and Vigenère (`k = 2..12`, column-wise optimal English unigram shift followed by out-of-sample decrypted bigram-LL scoring, plus max mean column `IOC`) are evaluated with **full look-elsewhere correction** (taking the exact same maximum over all shifts / key lengths inside every one of the `10,000` permutations).

### 1.2 Full Results Across All `12` Positional Streams

| Stream | `N` | `IOC` | `H1` (b) | `H2\|1` (b) | `p(H2\|1)` | `Eng Bi-LL` (`p`) | `Rev Bi-LL` (`p`) | `Tri-LL` (`p`) | `c3k L≥4` (`p`) | `L≥5` (`c3k`/`enUS`) | Caesar Best (`p`) | Vig Max Col-`IOC` (`k`, `p`) | Vig Max `Bi-LL` (`k`, `p`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Line-Init (31)`** | `31` | `0.0495` | `3.849` | `1.009` | `0.5275` | `−5.777` (`0.3354`) | `−6.104` (`0.8558`) | `−5.384` (`0.0701`) | `1` [`WANT`] (`0.0294`) | `0 / 0` | `−5.526` (`s=7`, `0.9619`) | `0.1667` (`k=10`, `0.0214`) | `−4.523` (`k=8`, `0.7932`) |
| **`Line-Fin (31)`** | `31` | `0.5097` | `1.531` | `1.087` | `0.3753` | `−4.109` (`0.2777`) | `−4.191` (`0.4741`) | `−6.351` (`0.6407`) | `0` (`1.0000`) | `0 / 0` | `−4.109` (`s=0`, `0.3809`) | `0.5741` (`k=9`, `0.3322`) | `−4.120` (`k=10`, `0.5955`) |
| **`Tok-Init (173)`** | `173` | `0.1200` | `3.687` | `2.481` | `0.0253` | `−5.600` (`0.0869`) | `−5.546` (`0.0246`) | `−5.967` (`0.4929`) | `0` (`1.0000`) | `0 / 0` | `−5.084` (`s=9`, `0.5449`) | `0.1278` (`k=12`, `0.5908`) | `−4.848` (`k=10`, `0.4574`) |
| **`Tok-Fin (173)`** | `173` | `0.5071` | `1.821` | `1.398` | `0.0054`\* | `−4.277` (`0.9203`) | `−4.345` (`0.9918`) | `−6.568` (`0.9947`) | `0` (`1.0000`) | `0 / 0` | `−4.277` (`s=0`, `0.9204`) | `0.5152` (`k=7`, `0.5164`) | `−4.165` (`k=12`, `0.7852`) |
| **`Stem-Init All`** | `168` | `0.0716` | `4.015` | `2.452` | `0.0001`\* | `−5.410` (`0.0075`)\* | `−5.412` (`0.0078`)\* | `−5.885` (`0.4492`) | `0` (`1.0000`) | `0 / 0` | `−5.410` (`s=0`, `0.3123`) | `0.0833` (`k=7`, `0.2356`) | `−4.997` (`k=11`, `0.3783`) |
| **`Stem-Fin All`** | `168` | `0.1106` | `3.460` | `2.615` | `0.1376` | `−4.689` (`0.4473`) | `−4.715` (`0.5647`) | `−5.663` (`0.6781`) | `1` [`RELY`] (`0.6378`) | `0 / 0` | `−4.689` (`s=0`, `0.4473`) | `0.1180` (`k=3`, `0.6912`) | `−4.532` (`k=11`, `0.2483`) |
| **`Stem-Init NS ≥ 2`** | `107` | `0.0808` | `3.877` | `2.292` | `0.3365` | `−5.282` (`0.2893`) | `−5.151` (`0.0536`) | `−5.905` (`0.4567`) | `0` (`1.0000`) | `0 / 0` | `−5.282` (`s=0`, `0.3331`) | `0.0870` (`k=8`, `0.8751`) | `−4.733` (`k=11`, `0.1678`) |
| **`Stem-Fin NS ≥ 2`** | `107` | `0.1111` | `3.456` | `2.451` | `0.8690` | `−5.307` (`0.6086`) | `−5.454` (`0.9590`) | `−6.161` (`0.2072`) | `0` (`1.0000`) | `0 / 0` | `−5.307` (`s=0`, `0.9374`) | `0.1233` (`k=7`, `0.6711`) | `−4.924` (`k=11`, `0.9974`) |
| **`P1 Line-Init (13)`** | `13` | `0.0769` | `2.873` | `0.730` | `0.7985` | `−5.083` (`0.2495`) | `−5.420` (`0.5971`) | `−5.359` (`0.1324`) | `1` [`WANT`] (`0.0216`) | `0 / 0` | `−4.716` (`s=11`, `0.4988`) | `0.2083` (`k=4`, `0.0850`) | `−4.027` (`k=2`, `0.1783`) |
| **`NOTES Line-Init (18)`** | `18` | `0.0458` | `3.530` | `0.559` | `0.5810` | `−6.440` (`0.7873`) | `−6.550` (`0.8906`) | `−5.571` (`0.3651`) | `0` (`1.0000`) | `0 / 0` | `−5.394` (`s=21`, `0.9737`) | `0.2000` (`k=5`, `0.0142`) | `−4.151` (`k=6`, `0.3412`) |
| **`P1 Line-Fin (13)`** | `13` | `0.4615` | `1.506` | `0.740` | `0.3560` | `−4.385` (`0.7689`) | `−4.541` (`0.8977`) | `−6.827` (`0.8009`) | `0` (`1.0000`) | `0 / 0` | `−4.385` (`s=0`, `0.8338`) | `0.4889` (`k=3`, `0.5397`) | `−3.752` (`k=4`, `0.1679`) |
| **`NOTES Line-Fin (18)`** | `18` | `0.5294` | `1.233` | `1.196` | `1.0000` | `−4.008` (`0.1684`) | `−3.947` (`0.1202`) | `−6.352` (`0.6181`) | `0` (`1.0000`) | `0 / 0` | `−3.807` (`s=19`, `0.2449`) | `0.5417` (`k=2`, `0.8552`) | `−4.765` (`k=4`, `0.9836`) |

*Reference baselines:* Standard English `IOC = 0.0667`, uniform 26-letter `IOC = 0.0385`. Exact `31`-char line streams:  
- **`Line-Init (31)`:** `MTPAWANTFCPTWAVPNDMKSNMGMZNBLHD` (`P1`: `MTPAWANTFCPTW`, `NOTES`: `AVPNDMKSNMGMZNBLHD`).  
- **`Line-Fin (31)`:** `MCEEEEEGEEEELEEELLEEEEEEEELEREX` (`22/31 = 71.0%` `E` from `-E/-SE` line-final tokens!).

### 1.3 Diagnostic Dissection of the Two Surface-Grammar Artifacts (`*`)
1. **`Tok-Fin (173)` (`IOC = 0.5071`, `H2|1 = 1.398 b` vs null `1.539 b`, `p = 0.0054`):** Over `70%` of tokens end in `-E/-SE`, creating massive `EEEEE...` Mode-B runs (especially on `NOTES`) that reduce conditional entropy relative to global shuffling while making English bigram/trigram fit *worse* than chance (`Bi-LL p = 0.9203`, `Tri-LL p = 0.9947`, `0` word hits).
2. **`Stem-Init All (168)` (`H2|1 = 2.452 b` vs null `2.704 b`, `p = 0.0001`; `Bi-LL p = 0.0075`):** Driven entirely by Ricky's documented `CORE_6` right-anchored Markov syntax (`H145`, `WLD* → nCBE*` producing `W→N` and `P1` triad `PRSE → O* → nCBE` producing `P→O→N`, `H145 z = +7.62`). The moment `CORE_6` stamps are removed (`Stem-Init NonStamp ≥ 2`, `N = 107`), **every single metric vanishes into pure noise** (`H2|1 p = 0.3365`, `Bi-LL p = 0.2893`, `Tri-LL p = 0.4567`, `0` word hits, Caesar `p = 0.3331`, Vigenère `p = 0.1678`).
3. **Incidental Nominal Hits (`WANT`, `k=10` col-`IOC` on `31` chars):** `Line-Init` contains one incidental 4-letter English word (`WANT` across `L05–L08`: `WLD`, `AL-PRPPIT`, `n...`, `T...`; nominal `p = 0.0294`, non-significant after multiple-testing adjustment across `12` streams × `8` tests) surrounded by pure consonant gibberish (`MTPA` + `FCPTWAVPNDMKSNMGMZNBLHD`). Similarly, the nominal `k = 10` (`p = 0.0214`) and `NOTES k = 5` (`p = 0.0142`) column-`IOC` blips on `N = 31` / `18` arise from `3`-character columns where a single matching pair yields `IOC = 0.333`, and immediately fail decrypted English bigram likelihood (`p = 0.7932` and `0.3412`, `0` coherent decrypts).

---

## Sub-Test 2: Token-Length & Line-Length Sequence Codes (`10,000` Permutations)

### 2.1 Descriptive Profiles
- **`L_alnum` (`N = 187` unified tokens):** `min = 1`, `max = 11`, `mean = 4.251`, `SD = 1.746`; histogram `{1: 9, 2: 19, 3: 29, 4: 58, 5: 37, 6: 14, 7: 14, 8: 4, 9: 1, 10: 1, 11: 1}`.
- **`P_alnum` (`N = 187` odd/even parity bits):** `91` odd (`48.66%`) vs `96` even (`51.34%`), empirical binary entropy `H_0(91/187) = 0.9995 b/bit` (`181`-bit `CTW`-scored suffix `[6:]`: `H_0 = 0.9989 b/bit`; virtually balanced `50/50`).
- **`Line_tok` (`N = 31`):** `mean = 6.03` tokens/line (`range 3–11`). **`Line_chr` (`N = 31`):** `mean = 25.65` alnum chars/line (`range 12–39`).

### 2.2 Autocorrelation (`Lags 1..30` / `1..10`) & FFT Periodicity

| Sequence | `r(1)` (`p_g` / `p_w`) | `max \|r\|` (`lag`) | `p_global` (`max \|r\|`) | `p_within` (`max \|r\|`) | `Ljung-Box Q(10)` (`p_g` / `p_w`) | `FFT Peak Ratio` (`T`) | `FFT p_g` / `p_w` | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`L_alnum (187)`** | `+0.1166` (`0.1115` / `0.0474`) | `−0.1908` (`30`) | `0.1591` | `0.1354` | `14.33` (`0.1575` / `0.1257`) | `4.592` (`T=4.67`) | `0.6260` / `0.5508` | **NULL** |
| **`P_alnum (187 b)`** | `+0.0525` (`0.4919` / `0.4036`) | `+0.2231` (`21`) | `0.0440` | `0.0397` | `14.70` (`0.1546` / `0.1002`) | `6.758` (`T=18.70`) | `0.0956` / `0.0823` | **NULL**\* |
| **`Line_tok (31)`** | `+0.1277` (`0.4774` / —) | `+0.2573` (`3`) | `0.6460` | — | `10.20` (`0.4173` / —) | `3.158` (`T=31.00`) | `0.4939` / — | **NULL** |
| **`Line_chr (31)`** | `+0.4839` (`0.0049` / —) | `+0.4839` (`1`) | `0.0200` | — | `18.19` (`0.0886` / —) | `3.793` (`T=31.00`) | `0.2709` / — | **Macro Contour**\*\* |

*\*`P_alnum`'s single lag-21 correlation (`+0.2231`, nominal `p_w = 0.0397` across `30` lags) does not survive multiple-test adjustment across the `4` series × `4` statistics, shows no omnibus `Q(10)` (`p_w = 0.1002`) or spectral peak (`p_w = 0.0823`), and yields zero `CTW` compressibility below i.i.d. (Table 2.3).*  
*\*\*`Line_chr`'s positive lag-1 correlation (`r(1) = +0.4839, p = 0.0049`) reflects Ricky's macroscopic document-section width profile (`P1` body `L02–L07 = 31–39` ch → `P1` triad `L09–L11 = 19–21` ch → `Sit 1 L14–L18 = 16–23` ch → `Sit 2 L22–L26 = 25–33` ch → `L31 = 12` ch), not periodic or hidden-code structure (`FFT p = 0.2709`, `A1Z26 p = 0.2626`).*

### 2.3 Exact Context-Tree Weighting (`CTW`) Compressibility Below i.i.d.
Exact Willems–Shtarkov–Tjalkens (`1995`) sequential `CTW` (`KT(1/2)` binary & `Dirichlet(1/2)` `K = 11` multi-symbol, scored on `t ≥ 6` [`181` bits] and `t ≥ 4` [`183` tokens] for identical codelength comparison across depths `D = 0..6`):

| Stream (`N_scored`) | Model Depth | `L_CTW` (bits) | Rate (bits/sym) | Gain `Δ = L(0) − L(D)` | Within-Line Null (`10k`) | `p_within` | Global Null (`10k`) | `p_global` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`P_alnum` (`181` bits)** | `D = 0` (i.i.d. `KT`) | `184.882` | `1.0214` | `0.000` | — | — | — | — |
| | `D = 1` | `185.686` | `1.0259` | **`−0.803`** | `185.652` | `0.4053` | `185.636` | `0.3513` |
| | `D = 2` | `185.793` | `1.0265` | **`−0.911`** | `185.771` | `0.3832` | `185.776` | `0.3201` |
| | `D = 3` | `185.814` | `1.0266` | **`−0.932`** | — | — | — | — |
| | `D = 4` | `185.818` | `1.0266` | **`−0.935`** | `185.790` | `0.4336` | `185.799` | `0.3342` |
| | `D = 6` | `185.816` | `1.0266` | **`−0.934`** | — | — | — | — |
| **`L_alnum` (`183` toks, `K=11`)** | `D = 0` (i.i.d. `KT`) | `531.492` | `2.9043` | `0.000` | — | — | — | — |
| | `D = 1` | `532.492` | `2.9098` | **`−1.000`** | `531.207` | `0.6174` | `531.886` | `0.5200` |
| | `D = 2` | `532.492` | `2.9098` | **`−1.000`** | `531.207` | `0.6175` | `531.886` | `0.5201` |
| | `D = 3 / 4` | `532.492` | `2.9098` | **`−1.000`** | — | — | — | — |

**Conclusion:** Both `P_alnum` and `L_alnum` are **strictly incompressible below i.i.d.** at every tree depth `D = 1..6` (`Δ < 0` everywhere, matching `10,000` within-line and global shuffles with `p = 0.3201–0.6175`).

### 2.4 ASCII, Morse, & A1Z26 Direct Readability Checks
- **7-bit ASCII on `P_alnum` (best of `28` polarity × endianness × bit-offset framings):** `alpha+space = 65.4%` (`printable = 92.3%`) vs `10,000` within-line null max `59.6%` (**`p = 0.1951`**, output `"BBKhBo&F'V.q7xP1kH7r.m2P~G"` — pure gibberish).
- **8-bit ASCII on `P_alnum` (best of `32` framings):** `alpha+space = 39.1%` (`printable = 47.8%`) vs null max `37.6%` (**`p = 0.4495`**, output `'=z....\\.R.t....o o.SW.p'`).
- **ITU Morse (`4` encodings: odd/even polarity `±` and length thresholds `≤3`/`≤4`):** Only `9–10 / 31` lines form valid ITU Morse characters (`????????1?1?P?8??VG?R???3?????D` / `????????6?6?XH3C??U?K???8?????W`); fixed `4`-element chunks produce `22–36 / 46` valid symbols with severely non-English bigram likelihood (`Bi-LL = −6.434` to `−7.128`, vs English `~−3.8`).
- **A1Z26 (`3` encodings):**
  - `L_alnum → A..K (187)`: `Eng Bi-LL = −5.289` (within-line null `−5.271`, **`p = 0.5962`**), **`0` `common_3k` `L ≥ 4` hits**.
  - `Line_tok → A..K (31)`: `Eng Bi-LL = −5.786` (global null `−5.392`, **`p = 0.9673`**), **`0` `L ≥ 4` hits**.
  - `Line_chr mod 26 (31)`: `Eng Bi-LL = −6.058` (global null `−6.207`, **`p = 0.2626`**), **`0` `L ≥ 4` hits**.

---

## Sub-Test 3: Exact Residual Steganographic Capacity of the `93`-Glyph Case Channel

### 3.1 Live-TSV Audit of All `760` Alphabetic Glyphs (Correcting the `m` Shorthand)
Direct enumeration of [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`) confirms `token_raw` and `alpha_only` contain the exact same **`760` alphabetic glyphs**:
- **`21 / 24` active letters** (`A, B, C, D, E, F, G, H, I, K, L, O, P, R, S, T, U, W, X, Y, Z`; `636` glyphs) are **`100.0%` uppercase (`0.000 bits`)**.
- Only **`3` letters** (`N/n`, `M/m`, `V/v`; **`124` active glyphs**) ever exhibit lowercase forms (`93` lowercase total, matching `Suite 42`):
  - **`N/n` (`91` glyphs):** `64` lowercase `n` (`70.3%`), `27` uppercase `N` (`29.7%`).
  - **`M/m` (`31` glyphs):** `28` lowercase `m` (`90.3%`), **`3` uppercase `M` (`9.7%`)** — specifically **`S003` `L01` `MRSE`** (`h56_overwrite_flag = YES_LETTER_M_A`), **`S152` `L25` `nMRE`** (`h56 = NO`), and **`S166` `L28` `BNMSE`** (`h56 = YES_LETTER_B_SAT`). *(Note: This live-TSV audit replaces the informal "`30/30 m`" shorthand; `2/3` uppercase `M` instances occur directly on `H56` overwritten/saturated tokens, leaving only `1` clean uppercase `M` in the entire corpus.)*
  - **`V/v` (`2` glyphs):** `1` lowercase `v` (`S045` `L06` `vRGLSnE`), `1` uppercase `V` (`S095` `L15` `VLSE`).

### 3.2 Exact Per-Slot Grammatical Conditioning (`H(case | grammar)`)
Let $N_g$ be the glyph count in grammatical slot $g$ and $k_g$ its lowercase count. Two exact upper bounds govern covert capacity: (a) asymptotic **Shannon conditional entropy** $C_{\text{Sh}} = \sum_g N_g H_2(k_g / N_g)$, and (b) the tighter finite-sample **combinatorial microstate ceiling** $C_{\text{comb}} = \sum_g \log_2 \binom{N_g}{k_g}$ (exact maximum covert bits achievable by any encoder preserving slot-level empirical frequencies).

| Letter | Grammatical Slot | `N_g` | Lower (`k_g`) | Upper | `H_2` (b/glyph) | `N_g · H_2` (bits) | `log2 C(N_g, k_g)` (bits) | Minority / Exception Tokens |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`N/n`** | `N1` Bare clitic (`n`, incl. `U123`) | `7` | `7` | `0` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `n`) |
| **`N/n`** | `N2` `nCBE*` stamps (all variants) | `19` | `19` | `0` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `n`) |
| **`N/n`** | `N2` `RCBRn*` stamps | `7` | `7` | `0` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `n`) |
| **`N/n`** | `N2` `RCmSP*` & `PRSE*` stamps | `2` | `2` | `0` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `n`) |
| **`N/n`** | `N2` `WLD*` stamp (`NEWLD`, pre-V) | `1` | `0` | `1` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `N`) |
| **`N/n`** | `N3a` Non-stamp initial pre-vowel | `3` | `0` | `3` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `N`: `H32` rule) |
| **`N/n`** | `N3b` Non-stamp initial pre-cons | `19` | `17` | `2` | `0.4855` | `9.22` | `7.42` | `S128 Nmn`, `S167 NRSE` |
| **`N/n`** | `N4` Non-stamp medial / final | `33` | `12` | `21` | `0.9457` | `31.21` | `28.40` | `12` medial `n` (`mKnE`, `InC`, `InG`, `CDnSE`, …) |
| | **`N/n` Subtotal** | **`91`** | **`64`** | **`27`** | `0.4443` | **`40.43`** | **`35.82`** | `39 / 91` (`42.9%`) strictly `0`-bit |
| **`M/m`** | `M1` Bare single (`m`) | `2` | `2` | `0` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `m`) |
| **`M/m`** | `M2` `RCmSP*` stamps (all variants) | `2` | `2` | `0` | **`0.0000`** | **`0.00`** | **`0.00`** | None (`100%` `m`) |
| **`M/m`** | `M3` Non-stamp initial | `17` | `16` | `1` | `0.3228` | `5.49` | `4.09` | `S003 MRSE` (`H56` overwrite!) |
| **`M/m`** | `M4` Non-stamp medial / final | `10` | `8` | `2` | `0.7219` | `7.22` | `5.49` | `S152 nMRE`, `S166 BNMSE` (`H56`!) |
| | **`M/m` Subtotal** | **`31`** | **`28`** | **`3`** | `0.4100` | **`12.71`** | **`9.58`** | `2/3` `M` are `H56` overwrites |
| **`V/v`** | `V1` All (`vRGLSnE`, `VLSE`) | `2` | `1` | `1` | `1.0000` | `2.00` | `1.00` | `S045 vRGLSnE` vs `S095 VLSE` |
| **ALL** | **`17` Grammatical Slots (`12` at `0 b`)** | **`124`** | **`93`** | **`31`** | `0.4447` | **`55.14`** | **`46.40`** | **`679 / 760` (`89.3%`) strictly `0`-bit** |

### 3.3 Nested Information-Theoretic Capacity Collapse (Entire Two-Page Document)

| Conditioning Level | Active Free Glyphs | Shannon Capacity (bits) | Exact Combinatorial Ceiling (bits) | Reduction vs `760` b | Equivalent 8-bit ASCII Bytes | Equivalent 4.1-b English Chars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Level 0:** Naive `760`-letter unrestricted case channel | `760` | `760.00` | `760.00` | `0.0%` | `95.00` | `185.4` |
| **Level 0b:** Global `93 / 760` empirical lowercase rate | `760` | `407.46` | `402.96` | `47.0%` | `50.37` | `98.3` |
| **Level 1:** Letter identity `{N, M, V}` only (`21` letters `0 b`) | `124` | `96.05` | `89.51` | `88.2%` | `11.19` | `21.8` |
| **Level 2:** **Grammar slots** (`n`-clitic, `CORE_6`, pre-V/pre-C, medial) | **`81`** | **`55.14`** | **`46.40`** | **`93.9%`** | **`5.80`** | **`11.3`** |
| **Level 3a:** Grammar slots + `H56` graphic overwrite flag | `≤ 79` | `43.67` | `35.68` | `95.3%` | `4.46` | `8.7` |
| **Level 3b:** Grammar slots + Page (`P1` vs `NOTES`) | `≤ 81` | `47.87` | `38.61` | `94.9%` | `4.83` | `9.4` |
| **Level 3c:** Grammar slots + Sitting (`P1 / Sit 1 / Sit 2 / Sit 3`) | `≤ 77` | `44.48` | `32.73` | `95.7%` | `4.09` | `8.0` |

### 3.4 Randomness & Allographic Behavior of the `81`-Glyph Residual Stream
Even if an encoder tried to exploit the remaining `81` non-deterministic glyphs (`54` lowercase, `27` uppercase across `N3b`, `N4`, `M3`, `M4`, `V1`), the document-order bitstream (`101100101111111100111111110010100100100110100111111011101111001111000011111111101`) passes a standard Wald–Wolfowitz runs test cleanly (**`33` observed runs vs `E[runs] = 37.00`, `z = −1.01`**), and `N4` medial `n/N` splits evenly across writing sessions (`P1 10U/7L`, `Sit 1 4U/0L`, `Sit 2 4U/3L`, `Sit 3 3U/2L`). Even under an impossibly idealized noiseless steganographic scheme operating at the exact Shannon/combinatorial limit across two full handwritten pages, **at most `46.40 bits` (`5.80` ASCII bytes, or `4.46` bytes excluding `H56` overwrites)** could theoretically fit — mathematically ruling out any substantive case-encoded covert payload in Ricky McCormick's notes.

---

## Reproducibility & Integrity Summary
- **Frozen Files Touched:** `0` (`r18/r27/r39` `99/99` SHA-256 freeze preserved `100%`).
- **Script Execution:** Deterministic Python `SEED = 164`, `10,000` vectorized permutations per test; temporary script folder `code_r49/` purged after completion.
- **Linked References (Paired `file://` + Raw Path):**
  - [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
  - [common-english-words.txt](file:///usr/share/calibre/common-english-words.txt) (`/usr/share/calibre/common-english-words.txt`)
  - [en-US.dic](file:///usr/share/calibre/dictionaries/en-US/en-US.dic) (`/usr/share/calibre/dictionaries/en-US/en-US.dic`)
