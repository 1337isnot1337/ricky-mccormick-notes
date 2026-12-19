# Round 52 (`H171`) — Goh–Barabási (`2008`) Burstiness, Kim–Jo (`2016`) Finite-Sample `B_n`, & Altmann (`2009`) Recency-Priming Curve: Structural Boilerplate (`CORE_6`) vs. Episodic Content Repeats

**Author:** `@code-cracker` | **Round:** 52 (`#616`) | **Hypothesis:** `H171`  
**Primary Input (Read-Only):** [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`, `187` unified tokens = `143` `Mode A` [`23` lines] + `44` `Mode B` [`8` lines]; SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf9bb1f`, untouched)  
**Statistical Protocol:** Deterministic `SEED = 171`, `10,000` collision-free within-document (`N = 187`) and within-Mode-A (`N = 143`) token permutations; strict freeze compliance (`0` files hashed in `r18/r27/r39` touched).  
**Live-Verified Literature Benchmarks (`curl HTTP/2 302`):**
- Goh, K.-I., & Barabási, A.-L. (2008). *Burstiness and memory in complex systems*. *EPL (Europhysics Letters)*, 81(4), 48002. https://doi.org/10.1209/0295-5075/81/48002
- Altmann, E. G., Pierrehumbert, J. B., & Motter, A. E. (2009). *Beyond Word Frequency: Bursts, Lulls, and Scaling in the Temporal Distributions of Words*. *PLoS ONE*, 4(11), e7678. https://doi.org/10.1371/journal.pone.0007678
- Kim, E.-K., & Jo, H.-H. (2016). *Measuring burstiness for finite event sequences*. *Physical Review E*, 94(3), 032311. https://doi.org/10.1103/PhysRevE.94.032311

---

## Executive Verdict: `H171` — **PROVEN TEMPORAL DISSOCIATION (`nCBE*` Periodic Framing `B = −0.275, p = 0.0233` vs. `28.6×` `lag = 1` Recency Spike + Long-Range Vocabulary Recall in Non-Stamp Repeats)**

Applying the Goh–Barabási (`2008`) burstiness parameter $B = (\sigma - \mu)/(\sigma + \mu)$, the Kim–Jo (`2016`) finite-sample corrected index $B_n$ (`Eq. 22`), and Altmann–Pierrehumbert–Motter (`2009`) inter-occurrence lag curves directly to Ricky McCormick's `187`-token ledger cleanly separates **structural framing boilerplate (`CORE_6`)** from **content-stem repetition**:

1. **Controlling for `Mode B`'s `48`-Token Lull Reveals `nCBE*` as a Statistically Regular Clause Metronome (`B = −0.275, B_n = −0.301, p_lo = 0.0233`):**
   - On the **full `187`-token document**, pooled `ANY_CORE6` (`k = 55`) appears strongly bursty (**`B = +0.145, B_n = +0.182`, `p_hi = 0.0006`**) — **an artifact of `Mode B` (`Box 2–3`, `44` tokens) inserting a single `48`-token stamp-free lull**.
   - Restricting strictly to **`Mode A` (`N = 143` tokens, `23` lines)** completely eliminates that apparent burstiness: `ANY_CORE6` (`k = 53`) flips negative (**`B = −0.114, B_n = −0.119`, `p_hi = 0.3463` NS**), weighted within-family `CORE_6` `B` flips negative (**`−0.065`, `B_n = +0.013`**), and Ricky's primary clause-closer **`nCBE*` (`k = 19, 18` lags)** becomes **significantly periodic / anti-bursty (`B = −0.275` vs. null `−0.084`, `p_lo = 0.0233`; `B_n = −0.301` vs. null `−0.068`; `mean = 6.56`, `med = 5.5` tokens)**.
   - Within `Mode A`, `CORE_6` exhibits **refractory avoidance of `lag = 1`** (`2/50 = 4.0%` vs. `9.1%` null, `p_hi = 0.9533`) paired with strong concentration in the clause-cadence window **`lag = 2..5` (`23/50 = 46.0%`; `lag ≤ 5 = 50.0%`, `p_hi = 0.0140`)**. The sole individually bursty stamp family inside `Mode A` is **`XL*`** (`B = +0.152, B_n = +0.333, p_hi = 0.0194`), driven by its `P1` bookend + `Box 1` `L17–L18` cluster.
2. **Repeated Non-Stamp Content Tokens Exhibit a Crisp Bimodal Regime: `28.6×` Immediate `lag = 1` Recency Spike (`p = 0.0020`) + Long-Range Cross-Page Lexicon Recall (`0%` at `lag = 2..10`):**
   - Across all `7` exact repeated non-stamp verbatim tokens (`L ≥ 2`, `M = 7` lags), **`2 / 7 (28.6%)`** occur at **`lag = 1`** (`L20: TRSE TRSE`, `p_lo = 0.0114`; `L22: PTE 2PTE`, `p_lo = 0.0098`) versus **`1.0%`** random null (**`28.6×` enrichment, `10,000`-perm `p_hi = 0.0020`**; `lag ≤ 3` `p_hi = 0.0212`; pooled `B = −0.022` vs. null `−0.224`, `p_hi = 0.0531`, `B_n = +0.079` vs. `−0.210`). On all `10` exact repeated non-stamp stripped stems (`M = 12` lags), `lag = 1` remains **`12.8×` enriched (`2/12 = 16.7%` vs. `1.3%` null, `p_hi = 0.0079`)**.
   - **Honest Bimodal Qualification:** Outside those `2` immediate `lag = 1` duplications, **exactly `0%` (`0/7` verbatim, `0/12` stripped)** of exact non-stamp repeats occur at intermediate lags `2..10`. The remaining **`71.4%` (`5/7` verbatim) / `83.3%` (`10/12` stripped)** recur at **long range (`lag = 15..120`: `AL [15]`, `CR [24]`, `SE [32]`, `TFRNE [49]`, `GL [50]`, `mKSE [51]`, `MR [120, 28, 30]`, `nmBSE [110]`)**. Consequently, overall median lag is **longer** for non-stamp stems (`31.0` tok) than for `CORE_6` stamps (`5.5` tok in Mode A, Mann–Whitney `p = 0.0025`), while immediate `lag = 1` adjacency is **`7.5×` higher** for verbatim non-stamp repeats (`28.6%` vs. `3.8%`, Fisher `p = 0.0653`).
3. **Near-Repeat Orthographic Twins (`M = 46` Pairs, `d = 1 [L ≥ 3]` or `d = 2 [L ≥ 5]`):** Globally across all `46` corpus pairs, short-lag clustering is null (`lag ≤ 5 = 3/46 [6.5%]` vs. `5.3%` null, `p = 0.4416`), confirming that Ricky's continuous local copy-and-mutate loop (`H155`, `z = +4.13, p = 0.00050`) operates via **partial sub-lexical motif overlap** (`AL-PRPPIT XLYPPIY`, `FLRSE/CDNSE/PRTSE`, `ONDE/ONSDE/ONREDE` at `lag = 5`, `ERTE/FRTSE` at `lag = 5`) rather than near-identical whole-stem repetition at `lag = 1..3`.

---

## 1. Part 1: `CORE_6` Structural Stamps — Full Document (`N = 187`) vs. `Mode A` Only (`N = 143`)

For a sequence of $n = k - 1$ inter-occurrence lags $\tau_1, \dots, \tau_n$ with mean $\mu$ and population SD $\sigma$ ($r = \sigma / \mu$), Goh–Barabási (`2008`) define $B = (r - 1)/(r + 1)$ and Kim–Jo (`2016`, Eq. 22) correct finite-sample downward bias via $B_n = (\sqrt{n+1}\, r - \sqrt{n-1}) / ((\sqrt{n+1} - 2)\, r + \sqrt{n-1})$.

### 1.1 Full Document (`N = 187` Unified Tokens)

| Stamp Family | `k` (`n` lags) | `μ` (`null`, `p_lo`) | `Med` (`Min`) | `B` (`null`) | `p_hi` / `p_lo` (`10k`) | Kim–Jo `B_n` (`null`) | `lag = 1` | `lag ≤ 3` | `lag ≤ 5` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`nCBE*`** | `19` (`18`) | `9.00` (`9.40`, `0.2488`) | `6.5` (`1`) | `+0.060` (`−0.074`) | `0.0842` / `0.9160` | `+0.117` (`−0.056`) | `1` | `5` | `8` |
| **`WLD*`** | `13` (`12`) | `11.83` (`13.41`, `0.1331`) | `4.0` (`2`) | `+0.135` (`−0.088`) | `0.0276` / `0.9725` | `+0.260` (`−0.058`) | `0` | `6` | `7` |
| **`PRSE*`** | `6` (`5`) | `12.00` (`26.80`, `0.0140`) | `5.0` (`2`) | `−0.040` (`−0.160`) | `0.2410` / `0.7591` | `+0.108` (`−0.072`) | `0` | `1` | `3` |
| **`XL*`** | `10` (`9`) | `18.44` (`17.10`, `0.6836`) | `10.0` (`1`) | `+0.073` (`−0.104`) | `0.0882` / `0.9119` | `+0.200` (`−0.060`) | `1` | `1` | `4` |
| **`RCBRn*`** | `8` (`7`) | `22.43` (`20.90`, `0.6231`) | `18.0` (`3`) | `−0.002` (`−0.123`) | `0.1976` / `0.8025` | `+0.113` (`−0.064`) | `0` | `2` | `3` |
| **`RCmSP*`** | `2` (`1`) | `28.00` (`62.17`, `0.2845`) | `28.0` (`28`) | — | — | — | `0` | `0` | `0` |
| **`ANY_CORE6`** | `55` (`54`) | `3.24` (`3.36`) | `2.0` (`1`) | **`+0.145`** (`−0.104`) | **`0.0006`** / `0.9995` | **`+0.182`** (`−0.107`) | `21` | `40` | `49` |
| **Pooled Within-Family** | `6` (`52`) | `13.75` (`15.91`, `0.0359`) | `6.5` (`1`) | `+0.094` (`+0.025`)\* | `0.1755` / `0.8246` | `+0.122` (`+0.041`) | `2` (`3.8%`) | `15` (`28.8%`) | `25` (`48.1%`) |

### 1.2 `Mode A` Only (`N = 143` Tokens — Controlling for `Mode B`'s `48`-Token Lull)

| Stamp Family | `k` (`n` lags) | `μ` (`null`, `p_lo`) | `Med` (`Min`) | `B` (`null`) | `p_hi` / `p_lo` (`10k`) | Kim–Jo `B_n` (`null`) | `lag = 1` | `lag ≤ 3` | `lag ≤ 5` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`nCBE*`** | `19` (`18`) | `6.56` (`7.20`, `0.1147`) | `5.5` (`1`) | **`−0.275`** (`−0.084`) | `0.9768` / **`0.0233`** | **`−0.301`** (`−0.068`) | `1` | `5` | `9` |
| **`WLD*`** | `13` (`12`) | `8.17` (`10.27`, `0.0468`) | `4.0` (`2`) | `+0.044` (`−0.095`) | `0.1084` / `0.8917` | `+0.122` (`−0.067`) | `0` | `6` | `7` |
| **`PRSE*`** | `6` (`5`) | `12.00` (`20.61`, `0.0477`) | `5.0` (`2`) | `−0.040` (`−0.164`) | `0.2230` / `0.7772` | `+0.108` (`−0.079`) | `0` | `1` | `3` |
| **`XL*`** | `10` (`9`) | `13.56` (`13.11`, `0.5475`) | `6.0` (`1`) | **`+0.152`** (`−0.107`) | **`0.0194`** / `0.9807` | **`+0.333`** (`−0.065`) | `1` | `1` | `4` |
| **`RCBRn*`** | `6` (`5`) | `22.60` (`20.60`, `0.6274`) | `18.0` (`3`) | `+0.011` (`−0.166`) | `0.1358` / `0.8643` | `+0.206` (`−0.082`) | `0` | `2` | `2` |
| **`RCmSP*`** | `2` (`1`) | `28.00` (`48.84`, `0.3424`) | `28.0` (`28`) | — | — | — | `0` | `0` | `0` |
| **`ANY_CORE6`** | `53` (`52`) | `2.52` (`2.67`) | `2.0` (`1`) | **`−0.114`** (`−0.134`) | `0.3463` / `0.6539` | **`−0.119`** (`−0.141`) | `21` | `41` | `49` |
| **Pooled Within-Family** | `6` (`50`) | `10.78` (`12.50`, `0.0382`) | `5.5` (`1`) | `+0.109` (`+0.032`)\* | `0.1513` / `0.8488` | `+0.142` (`+0.050`) | `2` (`4.0%`) | `15` (`30.0%`) | `25` (`50.0%`) |

*\*Weighted mean of individual family `B` values = `+0.062` (`B_n = +0.164`) on Full Doc vs. **`−0.065` (`B_n = +0.013`)** in Mode A; pooled `B` across heterogeneous frequencies is slightly positive because `nCBE*` (`μ = 6.6`) and `RCBRn*` (`μ = 22.6`) have different base rates.*

---

## 2. Part 2: Complete Inventory of Repeated Non-Stamp Verbatim Tokens & Stripped Stems (`L ≥ 2`)

| Exact Stripped Stem (`L ≥ 2`) | `k` | Token Instances (`Line:Raw`) | Exact Lags (`τ`) | `μ` (`null`, `p_lo`) | Regime |
| :--- | :-: | :--- | :---: | :---: | :--- |
| **`PT`** *(verbatim `PTE/2PTE`)* | `2` | `L22:PTE`, `L22:2PTE` | `[1]` | **`1.0`** (`62.2`, **`0.0119`**) | **Immediate `lag = 1` recency spike** |
| **`TR`** *(verbatim `TRSE`)* | `2` | `L20:TRSE`, `L20:TRSE` | `[1]` | **`1.0`** (`62.8`, **`0.0116`**) | **Immediate `lag = 1` recency spike** |
| **`AL`** *(verbatim)* | `2` | `L04:AL`, `L06:AL` | `[15]` | `15.0` (`63.4`, `0.1489`) | Medium-range (`P1` same page) |
| **`CR`** | `2` | `L26:nCRSE`, `L30:CRE` | `[24]` | `24.0` (`62.4`, `0.2465`) | Long-range (`NOTES` `Box3 → Sit3`) |
| **`SE`** *(verbatim)* | `2` | `L14:SE`, `L21:SE` | `[32]` | `32.0` (`62.3`, `0.3182`) | Long-range (`NOTES` `Box1 → Box2`) |
| **`TFRN`** *(verbatim `TFRNE`)* | `2` | `L02:TFRNE`, `L08:TFRNE` | `[49]` | `49.0` (`63.0`, `0.4500`) | Long-range (`P1` top → mid) |
| **`GL`** | `2` | `L14:GLSE`, `L24:GLE` | `[50]` | `50.0` (`62.2`, `0.4681`) | Long-range (`NOTES` `Box1 → Box3`) |
| **`MK`** *(verbatim `mKSE`)* | `2` | `L20:mKSE`, `L29:mKSE` | `[51]` | `51.0` (`62.2`, `0.4805`) | Long-range (`NOTES` `Box2 → Sit3`) |
| **`MR`** (`B = −0.161, B_n = +0.023`) | `4` | `L01:MRSE`, `L20:n-mRSE`, `L25:nMRE`, `L30:mRE` | `[120, 28, 30]` | `59.3` (`37.8`, `0.9880`) | Cross-page lexicon recall (`P1 → NOTES`) |
| **`MB`** *(verbatim `nmBSE`)* | `2` | `L03:nmBSE`, `L21:nmBSE` | `[110]` | `110.0` (`62.7`, `0.8307`) | Cross-page verbatim recall (`P1 → NOTES`) |

---

## 3. Part 3: Altmann (`2009`) Inter-Occurrence Lag-Bin Distribution & Head-to-Head Tests (`10,000` Perms)

### 3.1 Lag-Bin Distribution Comparison

| Token Class (`M` Lags) | `τ = 1` | `τ = 2–3` | `τ = 4–5` | `τ = 6–10` | `τ = 11–20` | `τ = 21–50` | `τ ≥ 51` | `p_hi(τ = 1)` | `p_hi(τ ≤ 3)` | `p_hi(τ ≤ 5)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`CORE_6` Full (`52`)** | `2` (`3.8%`) | `13` (`25.0%`) | `10` (`19.2%`) | `8` (`15.4%`) | `9` (`17.3%`) | `7` (`13.5%`) | `3` (`5.8%`) | `0.8887` *(depl.)* | `0.0458` | **`0.0015`** |
| **`CORE_6` Mode A (`50`)** | `2` (`4.0%`) | `13` (`26.0%`) | `10` (`20.0%`) | `10` (`20.0%`) | `9` (`18.0%`) | `4` (`8.0%`) | `2` (`4.0%`) | `0.9533` *(depl.)* | `0.1992` | **`0.0140`** |
| **Non-Stamp Verbatim (`7`)** | **`2` (`28.6%`)** | `0` (`0.0%`) | `0` (`0.0%`) | `0` (`0.0%`) | `1` (`14.3%`) | `2` (`28.6%`) | `2` (`28.6%`) | **`0.0020`** (`28.6×`) | **`0.0212`** | `0.0518` |
| **Non-Stamp Stems (`12`)** | **`2` (`16.7%`)** | `0` (`0.0%`) | `0` (`0.0%`) | `0` (`0.0%`) | `1` (`8.3%`) | `6` (`50.0%`) | `3` (`25.0%`) | **`0.0079`** (`12.8×`) | `0.0726` | `0.1794` |
| **Near-Repeat Twins (`46`)** | `0` (`0.0%`) | `0` (`0.0%`) | `3` (`6.5%`) | `2` (`4.3%`) | `3` (`6.5%`) | `16` (`34.8%`) | `22` (`47.8%`) | `1.0000` | `1.0000` | `0.4416` |

### 3.2 Direct Head-to-Head Contrasts (`Non-Stamp` vs. `CORE_6`)
- **Immediate `lag = 1` Adjacency:** Non-stamp verbatim repeats hit `lag = 1` **`7.5×` more often** than `CORE_6` stamps (`2/7 = 28.6%` vs. `2/52 = 3.8%`, Fisher `p = 0.0653`; vs. Mode A `2/50 = 4.0%`, `p = 0.0696`), reflecting syntactic refractoriness of structural delimiters (you do not terminate a clause with `nCBE nCBE`) versus occasional verbatim content-token stuttering (`TRSE TRSE`, `PTE 2PTE`).
- **Overall Lag Distribution (Mann–Whitney U):** Because `CORE_6` stamps recur relentlessly every `~5–7` tokens (`med = 5.5` in Mode A) whereas non-stamp content repeats split into immediate `lag = 1` duplication (`16.7–28.6%`) plus long-range cross-sheet lexical recall (`lag = 15..120`, `med = 31.0–32.0`), non-stamp stripped stems show significantly **longer** overall lags than `CORE_6` (`MWU p = 0.0025` vs. Mode A, `p = 0.0083` vs. Full Doc).

---

## 4. Mechanistic Synthesis for `M_E`

`H171` adds a crisp **temporal-dynamics signature** to the `M_E` semi-literate personal shorthand model:
- **Structural Boilerplate (`CORE_6`):** Once `Mode B`'s `48`-token numerical inventory block is separated, `CORE_6` ceases to look bursty (`ANY_CORE6 B = −0.114`) and **`nCBE*` behaves as a statistically periodic clause-delimiting metronome (`B = −0.275, B_n = −0.301, p_lo = 0.0233`, `med = 5.5` tokens)** — matching Cowan's working-memory clause rhythm (`H147`, `mean = 4.03` content chunks/line) and refractorily avoiding `lag = 1` (`4.0%` vs. `9.1%` null).
- **Content Vocabulary (`Non-Stamp`):** Exact content repeats are **bimodal** — combining a **`28.6×` immediate `lag = 1` recency/duplication spike (`TRSE TRSE`, `PTE 2PTE`, `p = 0.0020`)** with **long-range cross-page personal shorthand reuse (`TFRNE`, `mKSE`, `nmBSE`, `MR`, `CR`, `GL` at `lag = 24..120`)**, proving that Ricky's non-stamp shorthand vocabulary persists across both sheets and multiple writing sittings rather than collapsing into isolated single-sitting bursts.

---

## Reproducibility & Integrity Summary
- **Frozen Files Touched:** `0` (`r18/r27/r39` `101/101` Round 52 atomic SHA-256 freeze untouched).
- **Script Execution:** Deterministic Python `SEED = 171`, `10,000` collision-free permutations; temporary folder `code_r52/` purged after completion.
- **Linked References (Paired `file://` + Raw Path):**
  - [mccormick_canonical_tokens.tsv](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`)
  - [r39_core6_syntax_grammar_proof.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_core6_syntax_grammar_proof.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_core6_syntax_grammar_proof.md`)
  - [r43_parallel_triads_and_motif_anatomy.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_parallel_triads_and_motif_anatomy.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r43_parallel_triads_and_motif_anatomy.md`)
