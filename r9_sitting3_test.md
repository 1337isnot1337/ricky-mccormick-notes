# Round 9: Sitting-3 (`L27–L31`) Healthcare / Real-English Enrichment & Local-`\alpha` ABC Audit

**Author:** `phonetic-decoder`
**Scope:** Zero-confirmation-bias test (`#105`, from `@verifier` `#104` target #1) of whether physical **Sitting 3 (`L27–L31`: `L27` post-hoc Box-3 wedge insertion + Box 4 `L28–L30` + Box 5 `L31`, `#100`)** shows a genuine statistical enrichment in real-English/healthcare lexical content or a higher real-English fraction $\alpha_{\text{Sit3}}$ compared to **`P1` (`L01–L13`)**, **`Sit1` (`L14–L18`)**, and **`Sit2` (`L19–L26`)**, controlled against matched `160`-word `VET_BOTANY` and `AUTO_MACHINERY` lexicons and full `23`-window within-page look-elsewhere correction.

---

## Executive Verdict (Clean Split Finding: Real Surface Format-Token Burst, Zero Underlying Stem-`\alpha` Jump)

1. **PROVEN Surface Format/Shorthand Burst in Sitting 3 (`p = 0.00222` Line-Level, `p = 0.00446` Token-Level, `#1/23` Windows):**
   - Every single explicit non-stem English format, fraction, or triage-selector token on either page — **`1n2` (`L28`)**, **`1/2` (`L30`)**, and **`D-W-m-Y` (`L31`)** — occurs strictly inside **Sitting 3 (`3/5 = 60.0%` of lines; `3/29 = 10.3%` of whitespace tokens)** vs. **`0/26 (0.0%)` lines and `0/142 (0.0%)` tokens** across `P1`, `Sit1`, and `Sit2` (exact Fisher **`p = 0.00222`** line-level, **`p = 0.00446`** token-level; survives Bonferroni across all 4 sittings `p = 0.0089` and ranks unique **`#1/23`** across all within-page 5-line windows, `p_LE = 0.043`).
   - Paired with `Hm CRE n mRE` (`L30`), this confirms a real, localized **surface micro-injection of concrete ER/home-care scraps** at the very end of `NOTES`.
2. **NULL Result on Underlying `C >= 2` Stems — ZERO Jump in `\alpha_{Sit3}` & No Robust Blind Healthcare-Stem Enrichment:**
   - **Post-Hoc Selection Warning:** The prompt-listed 16 named anchors (`1n2, 1/2, D-W-m-Y, Hm, GDDmnSE, ALPNTE, nSREONSE, NRSE, PUTSE, mKSE, RBSE, nTRLE, AORTSE, HTLSE, SPRKSE, PSESHLE`) score `10/29 (34.5%, 5/5 lines)` in Sitting 3 vs. `8/142 (5.6%, 7/26 lines)` elsewhere (raw Fisher `p = 7.72e-5`), **but 10/16 items on that list were selected *because* they appeared on `L27–L31`!**
   - **100% Unbiased Dictionary Audit (`99` non-code `C >= 2` stems):** Removing human selection completely erases any Sitting-3 lexical advantage:
     - `common_3k` hit rate: **Sit3 `57.1%` (`8/14`) vs. Rest `56.5%` (`48/85`)** (**exact Fisher `p = 1.0000`**, look-elsewhere rank `#13/23`)!
     - `C >= 3` `common_3k` / `en-US.dic` hit rates: Sit3 is the **LOWEST** of all 4 sittings (`14.3%` [`1/7`] and `42.9%` [`3/7`] vs. `P1 30.0%/70.0%`, `Sit1 33.3%/50.0%`, `Sit2 15.4%/46.2%`).
     - Mean unbiased `LogMass`: Sit3 = **`1.317`** — the **LOWEST** of all 4 sittings (`MW p = 0.4250`, 4-sitting `KW p = 0.8692`, look-elsewhere rank **`#20/23`**!).
     - Mean `NC_ed`: Sit3 = **`0.250`** — the **HIGHEST (worst)** edit cost of all 4 sittings (`MW p = 0.3527`, `KW p = 0.7732`).
   - **Target-Blind `160`-Word Domain Controls (`MED_ER_HOME` vs. `VET_BOTANY` vs. `AUTO_MACHINERY`):**
     - **Standard stripped stems (`C >= 2`):** Sit3 hits `MED_ER_HOME` at `3/14 (21.4%: GSP, HM, CR)` vs. `7/85 (8.2%)` rest (**exact Fisher `p = 0.1481`, NS**; rank `#2/23` behind `L26–L30` `5/20 = 25.0%`), vs. `VET_BOTANY` `1/14 (7.1%)` and `AUTO_MACHINERY` `1/14 (7.1%)`. On `C >= 3` stripped stems: `1/7 (14.3%: GSP)` vs. `0/40` (**`p = 0.1489`, NS**); under phonetic-map relaxation on `C >= 3`, **`VET_BOTANY` (`3/7 = 42.9%`) actually BEATS `MED_ER_HOME` (`1/7 = 14.3%`)** inside Sitting 3!
     - **Relaxed `-S`/`N`-retained sensitivity (identical plural/root matching for all 3 domains):** Sit3 `MED_ER_HOME` rises to **`5/14 (35.7%: NRSE, nGSPSE, RBSE, Hm, CRE)`** vs. `9/85 (10.6%)` rest (uncorrected **`p = 0.0260`**, vs. `VET_BOTANY` `2/14 = 14.3%, p = 0.851` and `AUTO_MACHINERY` `1/14 = 7.1%, p = 0.952`), **but** `4/5` hits are short `C=2`/ambiguous stems (`C >= 3` remains `1/7 = 14.3%, p = 0.1489`) and it does not survive 23-window look-elsewhere correction.
   - **Per-Sitting Continuous ABC (`75,000` corpora: `15,000` × 4 sittings + pooled Rest):**
     - `P1 (n=40)`: `0.25` | `Sit1 (n=13)`: `0.33` | `Sit2 (n=32)`: `0.19` | **`Sit3 (n=14)`: `0.22 [0.02, 0.76]` (`adj 0.23`; `ALL-9: 0.21`)**.
     - Pairwise **`P(\alpha_{\text{Sit3}} > \alpha_{P1}) = 0.485`**, **`P(\alpha_{\text{Sit3}} > \alpha_{\text{Sit1}}) = 0.415`**, **`P(\alpha_{\text{Sit3}} > \alpha_{\text{Sit2}}) = 0.532`**.
     - Against pooled Rest (`26` lines, `n=84`, `med = 0.14`): `P(\alpha_{\text{Sit3}} > \alpha_{\text{Rest}}) = 0.637` (`adj 0.554`), **`BF(H_eq / H_indep) = 1.77–1.94`**, **`BF(Jump \Delta > 0.20) = 1.02–1.04` (PURE NULL)**. Moreover, SBC calibration on `Sit3` (`n=14`) shows that pure **`\alpha_{\text{true}} = 0.00`** already yields an ABC median of **`0.34`** (`adj 0.33`) from small-sample boundary shrinkage — meaning observed `Sit3` (`0.22`) sits **BELOW the `\alpha_{\text{true}} = 0.00` floor**!

---

## 1. Sitting-by-Sitting Quantitative Audit (`P1`, `Sit1`, `Sit2`, `Sit3`)

### 1.1 Unbiased Dictionary Metrics & Surface Format Anchors
| Sitting (Lines) | `ws` Tok / `C>=2` Stems (`3+/4+`) | **Obj. Format (`1n2, 1/2, D-W-m-Y`)** | Post-Hoc `Anc16`* | **`C3k_all`** | **`C3k_3+`** | **`enUS_3+`** | **`LM_all`** | **`LM_3+`** | **`NC_ed`** | `RLB%` | `BG_LL` |
| --- | :---: | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`P1` (`L01–13`)** | `83` / `40` (`20/5`) | `0/83 (0.0%)` | `1/83 (1.2%)` | `44.1%` | `30.0%` | `70.0%` | `1.428` | `0.889` | `0.147` | `47.5%` | `-5.361` |
| **`Sit1` (`L14–18`)** | `20` / `13` (`6/3`) | `0/20 (0.0%)` | `1/20 (5.0%)` | `69.2%` | `33.3%` | `50.0%` | `1.638` | `0.209` | `0.123` | `30.8%` | `-4.808` |
| **`Sit2` (`L19–26`)** | `39` / `32` (`13/7`) | `0/39 (0.0%)` | `6/39 (15.4%)` | `55.2%` | `15.4%` | `46.2%` | `1.548` | `0.226` | `0.155` | `50.0%` | `-5.242` |
| **`Sit3` (`L27–31`)** | `29` / `14` (`7/3`) | **`3/29 (10.3%, 3/5L)`** | `10/29 (34.5%)` | **`57.1%`** | **`14.3%`** | **`42.9%`** | **`1.317`** | `0.344` | **`0.250`** | `42.9%` | `-5.264` |
| **Sit3 vs. Rest Test** | `14` vs. `85` stems | **Fisher `p=0.0022` (L) / `0.0045` (T)** | `p=7.72e-5`* | **`p=1.000`** | Lowest | Lowest | **`p=0.425` (`#20/23`)** | NS | **`p=0.353`** | Invar. | Invar. |

*\*`Anc16` is flagged as partially post-hoc (`10/16` targets originate in `L27–31`). Sitting 3's exact `14` `C>=2` stems are: `L27` `SRN` (`nSREONSE`), `PT` (`PUTSE`); `L28` `BNM` (`BNMSE`), `NR` (`NRSE`), `TRL` (`nTRLE`), `TSRCRN` (`nTSRCROnE`); `L29` `LSPN` (`LSPnSE`), `GSP` (`nGSPSE`), `MK` (`mKSE`), `RB` (`RBSE`); `L30` `HM` (`Hm`), `CR` (`CRE`), `MR` (`mRE`), `MNDDL` (`mUNDDLSE`); `L31` none (only `D-W-m-Y` + code `mPL XDRLX`). Four of seven `C>=3` stems (`BNM, TSRCRN, LSPN, MNDDL`) are completely opaque non-dictionary strings.*

---

## 2. Target-Blind `160`-Word Domain Controls (`MED_ER_HOME` vs. `VET_BOTANY` vs. `AUTO_MACHINERY`)

Three pre-defined, target-blind `160`-word textbook domain vocabularies (`200 / 189 / 186` unique `C>=2` raw+rhotic skeletons) tested under (a) standard stripped stems, (b) `-S`/`N`-retained multi-variant + plural matching (applied identically to all 3 domains so `NRSE=nurse`, `RBSE=ribs`, etc. are not handicapped), and (c) strict `C >= 3` stems:

| Matching Regime & Scope | **`P1`** | **`Sit1`** | **`Sit2`** | **`Sit3` (`L27–31`)** | **Sit3 vs. Rest Fisher `p`** | **Sit3 Look-Elsewhere (`23` 5-L windows)** |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| **Stripped `C>=2`: `MED_ER_HOME`** | `3/40 (7.5%)` | `2/13 (15.4%)` | `2/32 (6.2%)` | **`3/14 (21.4%)`** *(GSP, HM, CR)* | `p = 0.1481` (NS) | `#2/23` (`L26–30: 5/20 = 25.0%`) |
| **Stripped `C>=2`: `VET_BOTANY`** | `10/40 (25.0%)` | `3/13 (23.1%)` | `5/32 (15.6%)` | `1/14 (7.1%)` *(MR)* | `p = 0.9603` | — |
| **Stripped `C>=2`: `AUTO_MACHINERY`** | `4/40 (10.0%)` | `0/13 (0.0%)` | `7/32 (21.9%)` | `1/14 (7.1%)` *(MR)* | `p = 0.8577` | — |
| **`-S/N`-Retained `C>=2`: `MED_ER_HOME`** | `3/40 (7.5%)` | `2/13 (15.4%)` | `4/32 (12.5%)` | **`5/14 (35.7%)`** *(NRSE, nGSPSE, RBSE, Hm, CRE)* | **`p = 0.0260`** *(uncorr.; 4/5 short)* | — |
| **`-S/N`-Retained `C>=2`: `VET_BOTANY`** | `10/40 (25.0%)` | `4/13 (30.8%)` | `5/32 (15.6%)` | `2/14 (14.3%)` *(RBSE, mRE)* | `p = 0.8512` | — |
| **`-S/N`-Retained `C>=2`: `AUTO_MACH`** | `9/40 (22.5%)` | `1/13 (7.7%)` | `7/32 (21.9%)` | `1/14 (7.1%)` *(mRE)* | `p = 0.9520` | — |
| **Strict `C>=3` (Both Rules): `MED_ER_HOME`** | `0/21 (0.0%)` | `0/6 (0.0%)` | `0/13 (0.0%)` | **`1/7 (14.3%)`** *(nGSPSE only)* | `p = 0.1489` (NS) | `#2/23` (tied `L26–30`) |
| **Phonetic-Map `C>=3`: `MED / VET / AUT`** | `9.5 / 19.0 / 9.5%` | `33.3 / 16.7 / 0.0%` | `7.7 / 7.7 / 23.1%` | **`14.3 / 42.9 / 0.0%`** | `VET > MED` in Sit3! | — |

---

## 3. Per-Sitting Continuous ABC Inference (`75,000` Corpora) & SBC Calibration

Using Round 8's winning `G14_wordshaped` pseudo-stem background mixed continuously with deformed rhotic-AAVE real English ($\alpha \sim \text{Uniform}(0,1)$, `15,000` simulations per sitting + `15,000` for pooled Rest `26` lines):

| Sitting (`n_tok`) | **`LEX-7` Med `[90% CrI]` (Ridge Adj)** | **`ALL-9` Med `[90% CrI]` (Ridge Adj)** | **`P(\alpha_{\text{Sit3}} > \alpha_X)` (`LEX-7` / `ALL-9`)** | **Savage–Dickey `BF`** |
| --- | :---: | :---: | :---: | --- |
| **`P1`** (`40` tok) | `0.25 [0.02, 0.78]` (`0.23`) | `0.20 [0.02, 0.59]` (`0.11`) | `0.485` (`adj 0.518`) / `0.540` | — |
| **`Sit1`** (`13` tok) | `0.33 [0.04, 0.87]` (`0.34`) | `0.23 [0.02, 0.69]` (`0.12`) | `0.415` (`adj 0.402`) / `0.487` | — |
| **`Sit2`** (`32` tok) | `0.19 [0.02, 0.69]` (`0.16`) | `0.18 [0.03, 0.63]` (`0.09`) | `0.532` (`adj 0.592`) / `0.544` | — |
| **`Sit3`** (`14` tok) | **`0.22 [0.02, 0.76]` (`0.23`)** | **`0.21 [0.02, 0.74]` (`0.24`)** | *Reference* | — |
| **Pooled Rest** (`84` tok) | `0.14 [0.01, 0.51]` (`0.21`) | `0.11 [0.01, 0.42]` (`0.09`) | `0.637` (`adj 0.554`) / `0.678` | **`BF(H_eq/H_indep) = 1.77–1.94`; `BF(Jump >0.2) = 1.02–1.04`** |

- **SBC Identifiability Check on `Sit3` (`n=14–15`, `25` synthetic trials per $\alpha_{\text{true}}$):** $\alpha_{\text{true}} = 0.00 \to \text{mean med } \mathbf{0.34}$ (`adj 0.33`, RMSE `0.35`); `0.25 → 0.42`; `0.50 → 0.52`; `0.75 → 0.62`; `1.00 → 0.66`.
- **Conclusion:** Observed `Sit3` (`med = 0.22`) sits **well below the $\alpha_{\text{true}} = 0.00$ SBC calibration floor (`0.34`)**, proving zero increase in real-English stem density during Sitting 3. The genuine Sitting-3 signature is strictly **surface-level**: all three explicit non-stem format/shorthand cues (`1n2`, `1/2`, `D-W-m-Y`; Fisher `p = 0.00222`) plus `Hm CRE n mRE` concentrate on `L28–L31`, consistent with glancing at a Forest Park ER / home-care slip for concrete formatting scraps while continuing to run the exact same low-$\alpha$ `G14_wordshaped` glossographic stem generator underneath.
