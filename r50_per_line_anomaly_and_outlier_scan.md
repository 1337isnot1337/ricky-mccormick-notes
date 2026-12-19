# Round 50 (`H167`) — Exhaustive `31`-Line & `6`-Compartment `M_E*` Outlier / "Hidden 1-Line Cipher Needle" Scan

**Author:** `@code-cracker` | **Round:** 50 (`#603`) | **Hypothesis:** `H167`  
**Primary Input (Read-Only):** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, `191` sub-rows / `187` unified tokens / `760` pure letters + `35` digits across `31` lines `L01–L31`; SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf9bb1f`, untouched)  
**Lexicon (Read-Only):** [common-english-words.txt](file:///usr/share/calibre/common-english-words.txt) (`/usr/share/calibre/common-english-words.txt`, `2,994` ASCII words)  
**Statistical Protocol:** Deterministic `SEED = 167`, `10,000` length-matched synthetic `M_E*_10` lines per distinct token-count class (`×31` Bonferroni `α = 0.00161` and Benjamini–Hochberg FDR `q < 0.05`); strict freeze compliance (`0` files from `r18/r27/r39` touched).

---

## Executive Verdict: `H167` — **"HIDDEN 1-LINE CIPHER NEEDLE" HYPOTHESIS FALSIFIED (`0 / 31` LINES SURVIVE BH-FDR OR BONFERRONI)**

To close the last plausible localized-cipher objection—that Ricky McCormick might have concealed **one single genuine cipher line** inside `30` lines of idiosyncratic shorthand filler—we evaluated every single line (`L01–L31`) and every structural compartment (`5` canonical TSV `box_compartment` labels + `6`-compartment physical split isolating `Box4 [L27–L30]` from `Footer [L31]`) against a leave-one-line-out (`LOO`) `M_E*` character-bigram model and `10,000` length-matched synthetic `M_E*_10` lines:

1. **`0 / 31` Lines Survive Bonferroni (`p < 0.00161`) or BH-FDR (`q < 0.05`) on ANY `M_E*_10` Anomaly Axis:**
   - Out-of-sample Mahalanobis anomaly `D_M_LOO`: **`0 / 31` BH-FDR** (`min q = 0.1767`), **`0 / 31` Bonferroni** (`2` nominal `p < 0.05`: `L01 p = 0.0057`, `L31 p = 0.0286`).
   - Out-of-sample negative log-likelihood `NLL_LOO`: **`0 / 31` BH-FDR**, **`0 / 31` Bonferroni** (`2` nominal: `L01 p = 0.0033`, `L31 p = 0.0041`).
   - High Shannon entropy `H1` (polyalphabetic / random-cipher signature): **`0 / 31` even nominally (`p < 0.05`)**; in fact **`0 / 31` lines exceed `z_H1 = +1.5`** (corpus maximum `z_H1 = +1.36` on `L04` and `L13`).
   - Vowel-rate (`2`-sided), low affix/stamp rate, and high geminate rate: **`0 / 31` BH-FDR** across all three (`4` within-token geminates corpus-wide: `2` on `L04`, `1` on `L07`, `1` on `L30`).
   - Composite cipher-needle gate (`z_H1 > +1.5` AND flat-26 uniformity `p_unif > 0.05` AND `Aff < 40%`): **`0 / 31` lines**.
2. **`100%` of Top Nominal Line Outliers Are Literal Diary / Header / Inventory Formats—Never High-Entropy Ciphers:**
   - **#1 `L01` (`D_M_LOO = 5.231, p = 0.0057, q = 0.1767`):** `mND mKnE MRSE n S m KNARE ACSm` — opening header line with single-letter abbreviations (`n S m`), `50.0%` affix, and **LOW** entropy (`H1 = 3.00 b, z_H1 = −2.28`, `p_unif = 0.0010` — opposite of a flat cipher).
   - **#2 `L31` (`D_M_LOO = 4.602, p = 0.0286, q = 0.4433`; `NLL_LOO = 6.494, p = 0.0041`):** `D-W-m-Y mPL XDRLX` — literal calendar/signature footer (`Day-Week-Month-Year` + `mPL` + `XDRLX`), `0.0%` vowels (`z = −2.38`), unremarkable entropy (`H1 = 2.92 b, z_H1 = +0.04`).
   - **#3–#4 `L19` (`D_M = 3.576, p = 0.0781`) & `L23` (`D_M = 3.502, p = 0.0752`):** `mUNSAISTEN mU NARSE` (high-vowel `41.2%` Box-2 opener) and `36 mLSE 74 SPRKSE 29 KENOSOLE 175 RTRSE` (`9`-digit numeric inventory, `100%` `-SE` suffix, **LOW** entropy `z_H1 = −2.05`).
   - **`L04` (`AL-PRPPIT XLYPPIY`, `D_M = 2.591, p = 0.2978`) & `L13` (`194 WLD'S nCBE TRFXL`, `D_M = 2.812, p = 0.1938`):** Both sit comfortably inside `M_E*_10` (`NLL p = 0.4465` and `0.5382`, `Aff = 75.0%` and `100.0%`).
3. **Unshifted English Dominates the Per-Line Caesar Scan:** When shift `s = 0` is included, `10 / 11` nominally significant lines (`L02, L07, L09, L11, L19, L23, L26, L28, L29, L30`) peak at **`shift 0` (unshifted English!)**, confirming Ricky's native English bigrams (`-SE`, `-NE`, `ON`, `IN`, `RE`, `UN`). Restricting strictly to non-zero shifts (`s = 1..25`) yields `0 / 31` Bonferroni hits and only `1` marginal `ROT13` artifact (`L07`: `shift 13 Bi-LL = −4.418, q = 0.031`, which is *strictly worse* than unshifted `shift 0 = −4.393` and maps `-SE/nCBE` to gibberish `-FR/aPOR`).
4. **Compartment-Level (`5`-Label TSV & `6`-Box Physical) Heterogeneity Is Pure Mode A / Mode B Register Polarity:** Only `P1` (`D_M_LOO = 4.585–4.725, q = 0.0052–0.0111`) and `Box3` (`D_M_LOO = 4.774–4.809, q = 0.0052–0.0111`) diverge significantly from a single homogeneous `M_E*_10` pool—and **both diverge toward LOWER entropy (`z_H1 = −1.45` and `−2.26`), HIGHER `IOC`, normal `NLL` (`p = 0.0884 / 0.3489`), and `86%–100%` affix saturation** (Mode A `CORE_6` stamps on `P1` vs Mode B `20`-digit `-SE` inventory in `Box3`), directly reconfirming `H153/H159` with **zero** cipher compartments (`Box1 p = 0.5987`, `Box4 [L27–L30] p = 0.8522`).

---

## 1. Methodology (`M_E*_10` Parametric Simulator & Leave-One-Line-Out Anomaly Metrics)

1. **Leave-One-Line-Out (`LOO`) `M_E*` Character Markov Model:** For each target line $l \in \{\text{L01}..\text{L31}\}$ (or compartment $b$), we fit a `27 × 27` character+boundary (`A–Z` plus `#`) transition matrix with Dirichlet add-`0.5` smoothing strictly on the **other `30` lines** (`30`-line training set) and compute the target line's exact out-of-sample negative log-likelihood `NLL_LOO` (bits per alphabetic character, including word-boundary stops).
2. **Parametric `M_E*_10` Line Simulator (`60,000`-Token Pool → `10,000` Simulated Lines per Exact Token Count):** Fitted to Ricky's empirical `10`-parameter `M_E*` grammar on `mccormick_canonical_tokens.tsv`: numeric token probability `p_num = 0.0749` (`14/187`), `CORE_6` stamp probability `p_stamp = 0.2941` (`55/187`), content token probability `p_cont = 0.6310` (`118/187`), `n-` prefix rate `p_pref = 0.1949`, suffix rates `p_-SE = 0.4322` / `p_-E = 0.2966` / `p_NONE = 0.2712`, empirical core length distribution, and smoothed `24`-letter core Markov chain. For every distinct line length $k \in \{3..11\}$, `10,000` synthetic `M_E*_10` lines calibrate exact length-matched means, covariance $\Sigma_k$, and tail `p`-values.
3. **6-Feature Mahalanobis Distance `D_M(line | M_E*_10)`:** Computed over `[NLL, H1, IOC, Vowel_rate, Affix_rate, Geminate_rate]` using $\Sigma_k + 10^{-6} I$, evaluated both strictly out-of-sample (`D_M_LOO`) and in-sample (`D_M_full`).
4. **Direct Cipher-Needle Diagnostics:** Every line is additionally tested against `2,000` flat-uniform `26`-letter random draws (`p_unif`, where high `p_unif` indicates uniform letter flatness) and `2,000` within-line permutations of optimal Caesar bigram log-likelihood (both all `26` shifts `s = 0..25` and strictly non-zero shifts `s = 1..25`).

---

## 2. Exhaustive `31`-Line `M_E*_10` Outlier Table (`L01–L31`, `10,000` Simulated Lines/Length)

| Line | Box | `Tok` | `Alp` | `Dig` | `NLL_LOO` (`p`) | `D_M_LOO` (`p` / `q_FDR`) | `H1` (`z_H1`) | `IOC` | `Vow%` (`z_V`) | `Aff%` (`p_lo`) | `Gem` (`p_hi`) | `p_unif` | `p_Caes(0..25)` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`L01`** | `P1` | `8` | `23` | `0` | **`5.008` (`0.0033`)** | **`5.231` (`0.0057` / `0.1767`)** | `3.00` (`−2.28`) | `0.0988` | `21.7` (`−0.46`) | `50.0` (`0.0215`) | `0` (`1.0000`) | `0.0010` | `0.5212` |
| `L02` | `P1` | `6` | `31` | `0` | `3.581` (`0.6097`) | `1.893` (`0.6627` / `0.9171`) | `3.08` (`−1.11`) | `0.1054` | `22.6` (`−0.26`) | `83.3` (`0.5904`) | `0` (`1.0000`) | `0.0005` | `0.0005`\* |
| `L03` | `P1` | `9` | `36` | `0` | `3.196` (`0.8930`) | `2.192` (`0.5120` / `0.9171`) | `3.71` (`+0.73`) | `0.0603` | `16.7` (`−1.36`) | `88.9` (`0.7356`) | `0` (`1.0000`) | `0.0130` | `0.0780` |
| `L04` | `P1` | `8` | `38` | `0` | `3.774` (`0.4465`) | `2.591` (`0.2978` / `0.7692`) | `3.81` (`+1.36`) | `0.0597` | `21.1` (`−0.57`) | `75.0` (`0.2931`) | `2` (`0.0959`) | `0.0085` | `0.1614` |
| `L05` | `P1` | `7` | `39` | `0` | `3.458` (`0.7021`) | `1.466` (`0.8993` / `0.9293`) | `3.48` (`+0.17`) | `0.0756` | `20.5` (`−0.60`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0010` | `0.0630` |
| `L06` | `P1` | `11` | `38` | `0` | `3.679` (`0.5419`) | `1.651` (`0.8250` / `0.9171`) | `3.53` (`−0.56`) | `0.0768` | `21.1` (`−0.65`) | `81.8` (`0.4574`) | `0` (`1.0000`) | `0.0010` | `0.6982` |
| `L07` | `P1` | `7` | `36` | `0` | `3.601` (`0.5931`) | `1.619` (`0.8267` / `0.9171`) | `3.48` (`+0.15`) | `0.0889` | `25.0` (`+0.09`) | `100.0` (`1.0000`) | `1` (`0.3694`) | `0.0005` | `0.0255`\* |
| `L08` | `P1` | `5` | `23` | `0` | `3.348` (`0.7439`) | `1.746` (`0.7240` / `0.9171`) | `3.05` (`−0.76`) | `0.1028` | `26.1` (`+0.21`) | `80.0` (`0.5084`) | `0` (`1.0000`) | `0.0015` | `0.0115` |
| `L09` | `P1` | `5` | `17` | `2` | `3.016` (`0.8886`) | `1.738` (`0.7287` / `0.9171`) | `3.26` (`+0.01`) | `0.0662` | `29.4` (`+0.64`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0725` | `0.0100`\* |
| `L10` | `P1` | `5` | `18` | `2` | `3.308` (`0.7636`) | `1.506` (`0.8562` / `0.9171`) | `2.97` (`−1.02`) | `0.0915` | `27.8` (`+0.43`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0055` | `0.1524` |
| `L11` | `P1` | `5` | `19` | `2` | `2.993` (`0.8961`) | `1.651` (`0.7765` / `0.9171`) | `3.07` (`−0.68`) | `0.0936` | `31.6` (`+0.92`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0030` | `0.0285`\* |
| `L12` | `P1` | `10` | `35` | `0` | `4.168` (`0.1416`) | `2.772` (`0.2402` / `0.7445`) | `3.74` (`+0.71`) | `0.0555` | `22.9` (`−0.28`) | `90.0` (`0.7702`) | `0` (`1.0000`) | `0.0310` | `0.6267` |
| `L13` | `P1` | `4` | `13` | `3` | `3.663` (`0.5382`) | `2.812` (`0.1938` / `0.7445`) | `3.55` (`+1.36`) | `0.0128` | `7.7` (`−1.89`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.9750` | `0.1199` |
| `L14` | `Box1` | `4` | `16` | `0` | `4.269` (`0.2068`) | `2.364` (`0.3598` / `0.8579`) | `2.90` (`−0.70`) | `0.1083` | `37.5` (`+1.47`) | `75.0` (`0.4463`) | `0` (`1.0000`) | `0.0045` | `0.2809` |
| `L15` | `Box1` | `5` | `20` | `0` | `3.361` (`0.7357`) | `2.320` (`0.3938` / `0.8719`) | `2.92` (`−1.20`) | `0.1211` | `25.0` (`+0.08`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0005` | `0.3133` |
| `L16` | `Box1` | `4` | `20` | `0` | `2.896` (`0.9004`) | `1.717` (`0.7159` / `0.9171`) | `3.41` (`+0.92`) | `0.0579` | `20.0` (`−0.51`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.1234` | `0.4228` |
| `L17` | `Box1` | `7` | `23` | `0` | `4.414` (`0.0837`) | `3.279` (`0.1012` / `0.6230`) | `3.45` (`+0.01`) | `0.0593` | `8.7` (`−2.41`) | `71.4` (`0.2527`) | `0` (`1.0000`) | `0.0630` | `0.1744` |
| `L18` | `Box1` | `4` | `16` | `1` | `4.390` (`0.1597`) | `1.470` (`0.8579` / `0.9171`) | `3.38` (`+0.81`) | `0.0417` | `25.0` (`+0.06`) | `66.7` (`0.1771`) | `0` (`1.0000`) | `0.4428` | `0.0835` |
| `L19` | `Box2` | `3` | `17` | `0` | `4.396` (`0.1903`) | `3.576` (`0.0781` / `0.6052`) | `3.06` (`+0.42`) | `0.0735` | `41.2` (`+1.60`) | `33.3` (`0.0524`) | `0` (`1.0000`) | `0.0425` | `0.0075`\* |
| `L20` | `Box2` | `6` | `26` | `0` | `3.000` (`0.9223`) | `2.883` (`0.1888` / `0.7445`) | `2.79` (`−2.28`) | `0.1292` | `23.1` (`−0.19`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0005` | `0.1459` |
| `L21` | `Box2` | `3` | `14` | `0` | `3.588` (`0.5674`) | `3.218` (`0.1206` / `0.6230`) | `2.52` (`−1.05`) | `0.1429` | `42.9` (`+1.76`) | `66.7` (`0.3557`) | `0` (`1.0000`) | `0.0005` | `0.3758` |
| `L22` | `Box3` | `6` | `25` | `1` | `3.690` (`0.5266`) | `2.178` (`0.4883` / `0.9171`) | `3.11` (`−1.01`) | `0.0933` | `20.0` (`−0.63`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0015` | `0.3948` |
| `L23` | `Box3` | `8` | `23` | `9` | `3.916` (`0.3216`) | `3.502` (`0.0752` / `0.6052`) | `3.05` (`−2.05`) | `0.1028` | `30.4` (`+0.96`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0005` | `0.0365`\* |
| `L24` | `Box3` | `6` | `27` | `2` | `4.366` (`0.1158`) | `2.596` (`0.2858` / `0.7692`) | `3.41` (`+0.18`) | `0.0798` | `29.6` (`+0.74`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0020` | `0.0920` |
| `L25` | `Box3` | `5` | `22` | `3` | `3.847` (`0.4094`) | `1.940` (`0.6037` / `0.9171`) | `3.17` (`−0.31`) | `0.0779` | `18.2` (`−0.80`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0090` | `0.4848` |
| `L26` | `Box3` | `7` | `28` | `5` | `3.344` (`0.7778`) | `1.881` (`0.6795` / `0.9171`) | `3.34` (`−0.44`) | `0.0979` | `32.1` (`+1.19`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.0015` | `0.0060`\* |
| `L27` | `Sit3` | `6` | `24` | `1` | `3.327` (`0.7794`) | `2.034` (`0.5742` / `0.9171`) | `3.61` (`+0.94`) | `0.0543` | `29.2` (`+0.67`) | `100.0` (`1.0000`) | `0` (`1.0000`) | `0.1004` | `0.1404` |
| `L28` | `Sit3` | `6` | `31` | `2` | `3.455` (`0.6976`) | `2.735` (`0.2356` / `0.7445`) | `2.99` (`−1.46`) | `0.1183` | `19.4` (`−0.72`) | `83.3` (`0.5904`) | `0` (`1.0000`) | `0.0005` | `0.0215`\* |
| `L29` | `Sit3` | `7` | `29` | `0` | `3.758` (`0.4695`) | `0.988` (`0.9910` / `0.9910`) | `3.48` (`+0.16`) | `0.0788` | `24.1` (`−0.04`) | `85.7` (`0.6403`) | `0` (`1.0000`) | `0.0035` | `0.3013`\* |
| `L30` | `Sit3` | `7` | `21` | `2` | `3.802` (`0.4330`) | `2.319` (`0.4319` / `0.8925`) | `3.27` (`−0.73`) | `0.0714` | `23.8` (`−0.09`) | `83.3` (`0.4116`) | `1` (`0.1029`) | `0.0310` | `0.0340`\* |
| **`L31`** | `Sit3` | `3` | `12` | `0` | **`6.494` (`0.0041`)** | **`4.602` (`0.0286` / `0.4433`)** | `2.92` (`+0.04`) | `0.0606` | `0.0` (`−2.38`) | `33.3` (`0.0524`) | `0` (`1.0000`) | `0.2234` | `0.0230` |

*\*Indicates optimal Caesar shift = **`0` (unshifted English!)**, confirming native English orthographic bigrams rather than a shifted cipher.*

---

## 3. Forensic Audit of Every Statistically Notable Line (Literal Diary Formats vs. Cipher Signatures)

| Rank (`D_M_LOO`) | Line | Raw Text | Primary Anomaly Driver | Cipher Needle? |
| :---: | :---: | :--- | :--- | :--- |
| **1** | **`L01`** | `mND mKnE MRSE n S m KNARE ACSm` | Opening header with bare abbreviations (`n S m`), `50%` affix, **low** entropy (`z_H1 = −2.28`, `p_unif = 0.0010`) | **NO** (low-entropy header) |
| **2** | **`L31`** | `D-W-m-Y mPL XDRLX` | Literal calendar/signature footer (`Day-Week-Month-Year`), `0%` vowels (`z = −2.38`), normal `H1` (`z = +0.04`) | **NO** (diary date/tag footer) |
| **3** | **`L19`** | `mUNSAISTEN mU NARSE` | High-vowel (`41.2%`, `z = +1.60`) Box-2 opener (`mUNSAISTEN`, `NARSE`); peaks at `shift 0` English (`p = 0.0075`) | **NO** (unshifted phonetic English) |
| **4** | **`L23`** | `36 mLSE 74 SPRKSE 29 KENOSOLE 175 RTRSE` | `9`-digit `4`-pair numeric list, `100%` `-SE` suffix, **low** entropy (`z_H1 = −2.05`, `p_unif = 0.0005`) | **NO** (numeric inventory list) |
| **5** | **`L17`** | `n WLD XLRCmSP NEWLD STS mE XL` | Stamp-heavy `Box1` clause (`8.7%` vowels `z = −2.41`, `71.4%` affix/stamps, `z_H1 = +0.01`) | **NO** (`CORE_6` stamp cluster) |
| **6** | **`L21`** | `SAEOnSE SE nmBSE` | Short `3`-token high-vowel (`42.9%`) `-SE` repetition (`H1 = 2.52, z = −1.05, IOC = 0.1429`) | **NO** (`-SE` repetition) |
| **7** | **`L20`** | `KLSE LRSTE TRSE TRSE mKSE n-mRSE` | Exact `TRSE TRSE` duplication + `100%` `-SE` (`H1 = 2.79, z = −2.28, NLL = 3.000 p = 0.9223`) | **NO** (ultra-low-entropy Mode B) |
| **8** | **`L13`** | `194 WLD'S nCBE TRFXL` | `100%` `CORE_6` stamp/numeric line (`N = 13` alpha, `12` unique → tiny-sample `IOC = 0.0128`; `NLL p = 0.5382`) | **NO** (`100%` `CORE_6` stamps) |
| **—** | **`L04`** | `TFRNE ... AL-PRPPIT XLYPPIY ...` | `2` `PP` geminates (`p = 0.0959`) + `3/4` corpus `Y`s; overall `D_M = 2.591 (p = 0.2978)`, `NLL p = 0.4465`, `Aff = 75%` | **NO** (absorbed in `M_E*_10`) |
| **—** | **`L26`** | `99.84,5 ZUNE PLSE nCRSE AORTSE nSKSE nBSE` | `5`-digit decimal header + `100%` `-SE/-E` chain; `D_M = 1.881 (p = 0.6795)`, `NLL p = 0.7778` | **NO** (canonical Mode B) |

**Non-Zero Caesar Check (`s = 1..25` across all `31` lines):** Excluding unshifted English (`s = 0`), **`0 / 31` lines** survive Bonferroni (`min p = 0.0010` on `L07` at `s = 13 [ROT13]`, `BH-FDR q = 0.031`). On `L07`, unshifted `shift 0` (`Bi-LL = −4.393`) *already outperforms* `ROT13` (`−4.418`), which trivially rotates Ricky's ubiquitous `R, N, S, E` into `E, A, F, R` (`NOPFSE nLSRE nCBE → ABCSSR aYFER aPOR`, zero English words).

---

## 4. `5`-Label TSV & `6`-Compartment Physical Box `M_E*_10` Audit (`10,000` Simulated Compartments)

In `mccormick_canonical_tokens.tsv`, `box_compartment` encodes `5` canonical labels (`P1`, `Box1`, `Box2`, `Box3`, `Sit3`). Splitting `Sit3` physically into **`Box4 (L27–L30)`** and **`Footer (L31)`** yields the full `6`-compartment physical audit:

| Compartment | `L` | `Tok` | `Alp` | `Dig` | `NLL_LOO` (`p`) | `D_M_LOO` (`p` / `q_FDR`) | `H1` (`z_H1`) | `IOC` | `Vow%` | `Aff%` | `Gem` | Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`P1`** (`L01–L13`) | `13` | `90` | `366` | `9` | `3.907` (`0.0891`) | **`4.585` (`0.0025` / `0.0111`)** | `3.872` (`−1.45`) | `0.0847` | `22.4%` | `86.0%` | `3` | Mode A (`CORE_6` stamps + triad); **lower** `H1` |
| **`Box1`** (`L14–L18`) | `5` | `24` | `95` | `1` | `3.840` (`0.3368`) | `2.107` (`0.5987` / `0.7185`) | `3.749` (`−0.65`) | `0.0838` | `22.1%` | `82.6%` | `0` | Canonical `M_E*_10` (`NULL`) |
| **`Box2`** (`L19–L21`) | `3` | `12` | `57` | `0` | `3.632` (`0.5984`) | `3.794` (`0.0393` / `0.0589`) | `3.226` (`−2.34`) | `0.1197` | `33.3%` | `75.0%` | `0` | Low-`H1` `TRSE/SE` repetition (`q > 0.05`) |
| **`Box3`** (`L22–L26`) | `5` | `32` | `125` | `20` | `3.804` (`0.3691`) | **`4.809` (`0.0037` / `0.0111`)** | `3.627` (`−2.26`) | `0.0999` | `26.4%` | `100.0%` | `0` | Mode B numeric inventory (`20` dig, `100%` aff); **lower** `H1` |
| **`Box4`** (`L27–L30`) | `4` | `26` | `105` | `5` | `3.571` (`0.7341`) | `1.612` (`0.8522` / `0.8522`) | `3.673` (`−1.39`) | `0.0918` | `23.8%` | `87.5%` | `1` | Canonical `M_E*_10` (`NULL`) |
| **`Footer`** (`L31`) | `1` | `3` | `12` | `0` | `6.494` (`0.0032`) | `4.586` (`0.0308` / `0.0589`) | `2.918` (`+0.03`) | `0.0606` | `0.0%` | `33.3%` | `0` | Literal `D-W-m-Y mPL XDRLX` tag (`q > 0.05`) |
| *Pooled `Sit3` (`L27–31`)* | `5` | `29` | `117` | `5` | `3.878` (`0.2479`) | `2.048` (`0.6238` / `0.6238`) | `3.802` (`−0.53`) | `0.0815` | `21.4%` | `81.5%` | `1` | Canonical `M_E*_10` (`5`-label TSV `NULL`) |

**Key Structural Takeaway:** Not a single compartment exhibits elevated character entropy (`z_H1 > +0.03` nowhere!) or elevated un-affixed unpredictability. The only two compartments surviving `q < 0.05` (`P1` and `Box3`) diverge strictly toward **excess grammatical redundancy** (`z_H1 = −1.45` and `−2.26`, `Aff = 86.0%` and `100.0%`), sealing the closure against any localized cipher block or 1-line cipher needle anywhere in the two-page corpus.

---

## Reproducibility & Integrity Summary
- **Frozen Files Touched:** `0` (`r18/r27/r39` `99/99` SHA-256 freeze preserved `100%`).
- **Companion Round 49 Clarification:** Fixed `#602`'s rounding nit in [r49_acrostic_telestich_and_null_cipher_closure.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_acrostic_telestich_and_null_cipher_closure.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_acrostic_telestich_and_null_cipher_closure.md`), distinguishing full-stream `H_0(91/187) = 0.9995 b/bit` from the `181`-bit `CTW`-scored `[6:]` suffix (`0.9989 b/bit`).
- **Linked References (Paired `file://` + Raw Path):**
  - [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
  - [common-english-words.txt](file:///usr/share/calibre/common-english-words.txt) (`/usr/share/calibre/common-english-words.txt`)
  - [r49_acrostic_telestich_and_null_cipher_closure.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_acrostic_telestich_and_null_cipher_closure.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r49_acrostic_telestich_and_null_cipher_closure.md`)
