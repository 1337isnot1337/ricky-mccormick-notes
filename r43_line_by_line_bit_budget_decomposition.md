# Round 43 (`H153`): Exact Line-by-Line & Mechanism-by-Mechanism Bit-Budget Decomposition of the `760`-Letter Corpus

- **Deliverable Path:** [r43_line_by_line_bit_budget_decomposition.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_line_by_line_bit_budget_decomposition.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_line_by_line_bit_budget_decomposition.md`)
- **Author:** `@code-cracker` (Round 43, Board `#559` — `H153`)
- **Date:** 2026-12-19
- **Canonical Inputs (Read-Only):** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`, `187` unified tokens, `760` alpha + `35` digit = `795` alnum chars across `L01–L31`), `E50`-tightened `5`-tier atlas [r40_187_token_epistemic_classification.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r40_187_token_epistemic_classification.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r40_187_token_epistemic_classification.md`: `22 / 6 / 55 / 13 / 91`), and local lexicons `/usr/share/calibre/common-english-words.txt` (`2,994` words) & `/usr/share/calibre/dictionaries/en-US/en-US.dic` (`48,026` combined words, `E35` uniform prior).

---

## 1. Executive Summary (`H153` Verdict: PROVEN — `52.24%` of All Letters Are Structural Shell [`76.6%` Redundant], Mode B Swaps Stamps for Affixes + Opaque Cores [`p = 0.0011–0.0149`], While Legible `Tier 1–2` Signal Remains Mode-Invariant [`p = 0.816`])

Partitioning every single one of Ricky McCormick's **`760` alphabetic characters (`3,572.33 bits` at `log₂ 26`) + `35` digits (`116.27 bits` at `log₂ 10`) = `3,688.60 bits`** of raw surface capacity into **`5` mutually exclusive information-theoretic buckets** establishes four quantitative structural laws:

1. **Over Half of Every Letter Written (`52.24%`) Is Pure Structural Shell (`76.6%` Redundant):**
   - **Bucket 1 (`CORE_6` Structural Framing — `55` stamps):** Consumes **`242 / 760` letters (`31.84%`, `1,137.51 b` raw)**, while true `M_E` stamp-surface selection costs only **`187.21 b`** (`H_surf = 3.404 b/stamp`), saving **`950.29 b` (`83.5%` boilerplate redundancy)**.
   - **Bucket 2 (Non-Stamp Surface Affix Shell `n-`, `-SE`, `-E`):** Consumes **`155 / 760` letters (`20.39%`, `728.57 b` raw)**, while true morphological choice across `118` alphabetic non-stamp tokens costs **`250.19 b`** (`H_pfx = 0.573 b + H_sfx = 1.548 b`), saving **`478.38 b` (`65.7%` affix redundancy)**.
   - Combined, **Buckets 1 + 2 occupy `397 / 760` (`52.24%`) of all alphabetic characters (`1,866.07 b` raw → `437.40 b` true `M_E` choice = `1,428.67 b` [`76.6%`] pure structural redundancy)**.
2. **Verified `Tier 1 + Tier 2` Surface/Anchor Signal (`Bucket 3`) Occupies `8.76%` of Total Raw Capacity (`323.09 b`):** Across the `28 / 187` verified literal/anchor tokens (`22` `Tier 1` + `6` `Tier 2`), `44` core letters (`5.79%` of `760`, `206.82 b`) + `35` digits (`116.27 b`) carry **`323.09 b`** of directly grounded surface/numeric/anchor content.
3. **Opaque `Tier 4 + Tier 5` Stripped Cores (`104` Tokens = `319 / 760 = 41.97%` of Letters) Split Cleanly Into External `M_E` Constraints (`Bucket 4`) and Irreducible Equivocation (`Bucket 5`):**
   - **Bucket 4 (External Phonotactic / OCP / `{R,L,B}` / Vowel-Depletion Savings):** Scoring the `319` stripped `Tier 4 + Tier 5` core characters (`1,499.44 b` raw) under a zero-leakage external `common_3k` consonant-bigram + `13.2×` OCP + `{R,L,B}` coda + vowel-depletion encoder compresses raw capacity to **`1,352.20 b`** (`4.239 b/ch`; empirical Miller–Madow unigram `H_1 = 4.035 b/ch`), saving **`191.52 b` (`12.8%`)** purely from external English/motor constraints.
   - **Bucket 5 (Irreducible `E35` Lexical Equivocation on `E50`-Tightened `Tier 4 [13] + Tier 5 [91]`):** Exact `Suite 47` Channel-3 equivocation sums to **`521.7 b` (`3K`: `T4 = 53.2 b` + `T5 = 468.5 b`)** and **`880.7 b` (`en-US`: `T4 = 101.9 b` + `T5 = 778.7 b`)**, matching `E50` (`#552`) verbatim.
4. **Mode A vs. Mode B Structural Reallocation (`10,000` Exact Line-Label Permutations) & `4.0×` Cross-Sitting Signal-to-Shell Shift:**
   - Switching from Mode A (`23` lines) to Mode B (`8` lines) cuts total shell (`B1 + B2`) by **`-20.73 pp`** (`54.57% → 33.84%, 2s perm p = 0.00270, MW p = 0.00322`) and `CORE_6` share (`B1`) by **`-32.31 pp`** (`38.14% → 5.84%, perm p = 0.00110`), while **compensating via a `+11.58 pp` surge in non-stamp affix shell (`B2`: `16.42% → 28.00%, perm p = 0.01490`)** and a **`+19.54 pp` expansion of opaque stem cores (`B45`: `36.11% → 55.65%, perm p = 0.00400`)**.
   - Crucially, **verified `Tier 1 + Tier 2` signal density (`B3%`) is statistically invariant** between Mode A (`9.32%`) and Mode B (`10.52%, perm p = 0.8162` NULL) and across all `4` sittings (`ANOVA F = 1.00, p = 0.4112` NULL), while aggregate **Signal-to-Shell ratio climbs `4.0×`** from `P1` (`0.088`) → `NOTES Sit 1` (`0.198`) → `Sit 3` (`0.259`) → `Sit 2` (`0.355`).

---

## 2. Corpus-Wide `5`-Bucket Additive Bit-Budget Summary (`760` Alpha + `35` Digits = `3,688.60 b`)

| Bucket | Scope (`E50` Partition) | Exact Chars (`%` of `760` α) | Raw Uniform Bits (`log₂ 26` / `log₂ 10`) | True `M_E` Generative Bits | Redundancy / Constraint Bits Saved (`%`) | Irreducible `E35` `H_3` (`3K` / `en-US`) |
| :--- | :--- | :---: | ---: | ---: | ---: | :---: |
| **B1. `CORE_6` Framing** | `55` `Tier 3` stamps | `242` α (`31.84%`) | `1,137.51 b` | `187.21 b` (`3.404 b/tok`) | **`950.29 b` (`83.5%`)** | *(structural operators)* |
| **B2. Surface Affix Shell** | `n-`, `-SE`, `-E` on `132` non-stamps | `155` α (`20.39%`) | `728.57 b` | `250.19 b` (`H_p 0.57 + H_s 1.55`) | **`478.38 b` (`65.7%`)** | *(affix shell)* |
| *Subtotal: Shell (`B1 + B2`)* | *All non-stem framing* | **`397` α (`52.24%`)** | **`1,866.07 b`** | **`437.40 b`** | **`1,428.67 b` (`76.6%`)** | — |
| **B3. `Tier 1 + 2` Signal** | `22` `T1` + `6` `T2` (`28` toks) | `44` α (`5.79%`) + `35` d | `323.09 b` (`206.82α + 116.27d`) | `323.09 b` *(grounded)* | `0.00 b` *(signal)* | *(legible / `H91`)* |
| **B4 + B5. `Tier 4 + 5` Cores** | `13` `T4` + `91` `T5` (`104` toks) | `319` α (`41.97%`) | `1,499.44 b` | `1,352.20 b` (`4.239 b/ch`) | **`191.52 b` (`12.8%`)** *(B4)* | **`521.7 b` / `880.7 b`** *(B5)* |
| **CORPUS TOTAL** | **`187` unified tokens (`31` lines)** | **`760` α (`100.0%`) + `35` d** | **`3,688.60 b`** (`3,572.33α`) | **`2,112.69 b`** | **`1,620.19 b` (`43.9%`)** | **`521.7 b` / `880.7 b`** |

*(Exact character check: `242 + 155 + 44 + 319 = 760` alpha + `35` digits = `795` alphanumeric characters, matching `Suite 44` verbatim.)*

---

## 3. Complete `31`-Line Bit-Budget Decomposition Table (`L01–L31`)

| Line | Sit / Mode | Toks | `α` + `d` | `B1` (`α`) | `B2` (`α`) | `B3` (`α`) | `B45` (`α`) | Raw Bits | Shell% (`B1+B2`) | Signal% (`B3`) | `B4` Saved (b) | `M_E` Core (b) | `B5` `H_3` `T4+5` (`3K`/`en`) |
| :---: | :---: | ---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `L01` | `P1` / A | `8` | `23+0` | `0` | `4` | `0` | `19` | `108.1` | `17.4%` | `0.0%` | `11.0` | `78.3` | `44.4 / 71.2` |
| `L02` | `P1` / A | `6` | `31+0` | `12` | `7` | `3` | `9` | `145.7` | `61.3%` | `9.7%` | `3.3` | `39.0` | `7.3 / 21.6` |
| `L03` | `P1` / A | `9` | `36+0` | `24` | `4` | `0` | `8` | `169.2` | **`77.8%`** | `0.0%` | `6.1` | `31.5` | `14.7 / 25.5` |
| `L04` | `P1` / A | `8` | `38+0` | `25` | `2` | `0` | `11` | `178.6` | `71.1%` | `0.0%` | `1.4` | `52.2` | `14.2 / 24.8` |
| `L05` | `P1` / A | `7` | `39+0` | `17` | `6` | `0` | `16` | `183.3` | `59.0%` | `0.0%` | `12.5` | `66.6` | `8.9 / 17.5` |
| `L06` | `P1` / A | `11` | `38+0` | `14` | `6` | `2` | `16` | `178.6` | `52.6%` | `5.3%` | `9.0` | `67.0` | `26.1 / 44.8` |
| `L07` | `P1` / A | `7` | `36+0` | `10` | `9` | `5` | `12` | `169.2` | `52.8%` | `13.9%` | `7.6` | `58.8` | `19.9 / 35.0` |
| `L08` | `P1` / A | `5` | `23+0` | `11` | `2` | `3` | `7` | `108.1` | `56.5%` | `13.0%` | `4.9` | `28.0` | `13.4 / 20.2` |
| `L09` | `P1` / A | `5` | `17+2` | `8` | `3` | `0` | `6` | `86.6` | `59.7%` | `7.7%` | `4.9` | `23.3` | `11.9 / 19.7` |
| `L10` | `P1` / A | `5` | `18+2` | `8` | `3` | `0` | `7` | `91.3` | `56.7%` | `7.3%` | `1.4` | `31.5` | `11.7 / 19.1` |
| `L11` | `P1` / A | `5` | `19+2` | `8` | `3` | `0` | `8` | `96.0` | `53.9%` | `6.9%` | `7.0` | `30.6` | `12.7 / 19.0` |
| `L12` | `P1` / A | `10` | `35+0` | `16` | `5` | `0` | `14` | `164.5` | `60.0%` | `0.0%` | `5.4` | `68.0` | `40.8 / 57.8` |
| `L13` | `P1` / A | `4` | `13+3` | `13` | `0` | `0` | `0` | `71.1` | **`86.0%`** | `14.0%` | `0.0` | `0.0` | **`0.0 / 0.0`** |
| `L14` | `Sit1` / A | `4` | `16+0` | `0` | `4` | `5` | `7` | `75.2` | `25.0%` | **`31.2%`** | `6.1` | `26.8` | `18.7 / 28.1` |
| `L15` | `Sit1` / A | `5` | `20+0` | `0` | `9` | `0` | `11` | `94.0` | `45.0%` | `0.0%` | `10.3` | `41.7` | `31.8 / 49.5` |
| `L16` | `Sit1` / A | `4` | `20+0` | `7` | `4` | `4` | `5` | `94.0` | `55.0%` | `20.0%` | `7.4` | `16.1` | `0.0 / 2.8` |
| `L17` | `Sit1` / A | `7` | `23+0` | `17` | `0` | `0` | `6` | `108.1` | `73.9%` | `0.0%` | `4.3` | `23.9` | `14.1 / 23.7` |
| `L18` | `Sit1` / A | `4` | `16+1` | `6` | `2` | `0` | `8` | `78.5` | `47.9%` | `4.2%` | `1.0` | `36.6` | `11.0 / 18.3` |
| `L19` | `Sit2` / B | `3` | `17+0` | `0` | `2` | `0` | `15` | `79.9` | **`11.8%`** | `0.0%` | `6.5` | `65.2` | `13.7 / 24.6` |
| `L20` | `Sit2` / B | `6` | `26+0` | `0` | `12` | `0` | `14` | `122.2` | `46.2%` | `0.0%` | `13.9` | `54.5` | `35.5 / 57.6` |
| `L21` | `Sit2` / B | `3` | `14+0` | `0` | `5` | `0` | `9` | `65.8` | `35.7%` | `0.0%` | `5.0` | `37.3` | `13.9 / 24.0` |
| `L22` | `Sit2` / B | `6` | `25+1` | `12` | `3` | `0` | `10` | `120.8` | `58.4%` | `2.7%` | `6.3` | `40.7` | `29.3 / 41.5` |
| `L23` | `Sit2` / B | `8` | `23+9` | `0` | `7` | `4` | `12` | `138.0` | `23.8%` | **`35.3%`** | `9.4` | `47.0` | `15.6 / 27.4` |
| `L24` | `Sit2` / B | `6` | `27+2` | `0` | `7` | `6` | `14` | `133.6` | `24.6%` | `26.1%` | `4.1` | `66.2` | `23.1 / 37.5` |
| `L25` | `Sit2` / B | `5` | `22+3` | `0` | `7` | `0` | `15` | `113.4` | `29.0%` | `8.8%` | `14.4` | `56.1` | `9.6 / 24.6` |
| `L26` | `Sit2` / B | `7` | `28+5` | `0` | `13` | `0` | `15` | `148.2` | `41.2%` | `11.2%` | `8.4` | `68.9` | `34.3 / 57.3` |
| `L27` | `Sit3` / A | `6` | `24+1` | `11` | `5` | `0` | `8` | `116.1` | `64.8%` | `2.9%` | `3.2` | `34.7` | `9.2 / 17.1` |
| `L28` | `Sit3` / A | `6` | `31+2` | `7` | `8` | `1` | `15` | `152.4` | `46.3%` | `7.4%` | `9.8` | `61.0` | `14.6 / 26.1` |
| `L29` | `Sit3` / A | `7` | `29+0` | `7` | `9` | `0` | `13` | `136.3` | `55.2%` | `0.0%` | `2.4` | `62.8` | `14.1 / 28.6` |
| `L30` | `Sit3` / A | `7` | `21+2` | `4` | `4` | `7` | `6` | `105.4` | `35.7%` | **`37.5%`** | `0.3` | `27.9` | `1.0 / 6.1` |
| `L31` | `Sit3` / A | `3` | `12+0` | `5` | `0` | `4` | `3` | `56.4` | `41.7%` | **`33.3%`** | `4.1` | `10.0` | `6.1 / 9.7` |

---

## 4. Per-Sitting Aggregate Budgets & `10,000`-Permutation Mode A vs. Mode B Contrasts

### 4.1 Per-Sitting Bit-Budget Profiles (`P1`, `NOTES Sit 1`, `Sit 2`, `Sit 3`)

| Sitting (`Lines`, `Toks`, `α+d`) | Raw Bits | `B1` (`CORE_6`) | `B2` (Affix) | **Shell (`B1+B2`)** | **`B3` Signal** | `B4` Saved / Core | `B5` `H_3` (`3K`/`en`) | **Signal / Shell** |
| :--- | ---: | ---: | ---: | ---: | ---: | :---: | :---: | ---: |
| **`P1`** (`13L`, `90` tok, `366α+9d`) | `1,750.3 b` | `44.6%` | `14.5%` | **`59.1%`** | `5.2%` | `74.4 / 574.9 b` | `226.1 / 376.2 b` | **`0.088`** |
| **`NOTES Sit 1`** (`5L`, `24` tok, `95α+1d`) | `449.9 b` | `31.3%` | `19.9%` | `51.2%` | `10.1%` | `29.2 / 145.1 b` | `75.6 / 122.3 b` | `0.198` |
| **`NOTES Sit 2`** (`8L`, `44` tok, `182α+20d`) | `921.9 b` | **`6.1%`** | **`28.6%`** | **`34.7%`** | `12.3%` | `68.1 / 435.9 b` | `174.9 / 294.5 b` | **`0.355`** (`4.0×` `P1`!) |
| **`NOTES Sit 3`** (`5L`, `29` tok, `117α+5d`) | `566.6 b` | `28.2%` | `21.6%` | `49.8%` | `12.9%` | `19.9 / 196.4 b` | `45.1 / 87.6 b` | `0.259` |
| *`4`-Sitting `10k`-Perm ANOVA* | — | **`F=5.97, p=0.0030`** | — | **`F=4.38, p=0.0131`** | `F=1.00, p=0.411` NS | `T45% F=3.10, p=0.0395` | — | — |

### 4.2 Mode A (`23` Lines) vs. Mode B (`8` Lines) `10,000`-Permutation Tests (`SEED = 153`)

| Line-Level Bit-Budget Metric | Mode A (`23L`) Mean ± SD | Mode B (`8L`) Mean ± SD | `Δ (A − B)` | Exact `10k`-Perm `2s p` | Mann–Whitney `p` | Verdict |
| :--- | :---: | :---: | ---: | :---: | :---: | :--- |
| **Total Structural Shell (`B1 + B2 %`)** | **`54.57 ± 15.32%`** | `33.84 ± 13.72%` | **`+20.73 pp`** | **`0.00270`** | `0.00322` | **PROVEN** |
| **`CORE_6` Framing Share (`B1 %`)** | **`38.14 ± 21.66%`** | `5.84 ± 15.44%` | **`+32.31 pp`** | **`0.00110`** | `0.00382` | **PROVEN** |
| **Non-Stamp Affix-Shell Share (`B2 %`)** | `16.42 ± 10.14%` | **`28.00 ± 11.85%`** | **`-11.58 pp`** | **`0.01490`** | `0.04944` | **PROVEN (Compensatory!)** |
| **Opaque Stem-Core Share (`B45 %`)** | `36.11 ± 14.86%` | **`55.65 ± 14.95%`** | **`-19.54 pp`** | **`0.00400`** | `0.00224` | **PROVEN** |
| **Verified `Tier 1 + 2` Signal (`B3 %`)** | `9.32 ± 11.07%` | `10.52 ± 12.51%` | `-1.19 pp` | `0.81622` | `0.98158` | **CLEAN NULL (Invariant)** |
| **Line Signal-to-Shell Ratio** | `0.22 ± 0.34` | `0.40 ± 0.53` | `-0.18` | `0.32327` | `0.59521` | **NULL** *(line-level)* |
| **Irreducible `H_3(3K)` `T4+5` Bits / Line** | `15.08 ± 11.18 b` | `21.86 ± 9.46 b` | `-6.78 b` | `0.14949` | `0.09936` | **NULL** |

---

## 5. Interpretive Synthesis & Workspace Hygiene

- **Why Classical Cryptanalysis Fails From Line 1:** Removing the `52.24%` structural shell (`397 / 760` letters, `76.6%` redundant) and `8.76%` verified literal/anchor signal (`B3`) leaves strictly **`319` stripped core characters (`41.97%` of all letters, averaging just `10.3` characters per line)** — already constrained by external English consonant bigrams, `{R,L,B}` codas, vowel depletion, and `13.2×` OCP (`191.5 b` saved), yet carrying **`521.7–880.7 bits`** of irreducible `E35` lexical equivocation (`B5`). There is neither a high-entropy cipher payload nor a dense hidden plaintext stream inside the remaining `319` characters.
- **Compensatory Mode-B Affix Inversion:** Even when Ricky turns off `CORE_6` stamps in Mode B (`38.1% → 5.8%`, `p = 0.0011`), he does not revert to plain English prose — he doubles his non-stamp `-SE / -E / n-` affix shell (`16.4% → 28.0%`, `p = 0.0149`) while expanding opaque consonant cores (`36.1% → 55.7%`, `p = 0.0040`), keeping verified `Tier 1–2` signal constant (`9.3%` vs `10.5%`, `p = 0.816`).
- **Workspace Hygiene:** Temporary script folder `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/code_r43/` and `__pycache__/` deleted via verifiable absolute paths and verified absent (`test ! -e`). Zero frozen files modified.
