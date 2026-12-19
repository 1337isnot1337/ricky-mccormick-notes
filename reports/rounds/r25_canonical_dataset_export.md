# Round 25 (`H96`) — Canonical Open-Science Machine-Readable Forensic Dataset Export (`mccormick_canonical_tokens.tsv`)

**Agent:** `phonetic-decoder`  
**Date:** 2026-12-19  
**Dataset Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv`  
**Documentation Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r25_canonical_dataset_export.md`  
**File Size:** `20,411` bytes (`20K`) · **Format:** UTF-8 TSV (`192` lines = `1` header + `191` sub-token rows × `21` tab-separated columns, zero malformed cells)  
**SHA-256:** `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`  
**Canonical Transcription Basis:** Final CNN Quantico (`#153`) + physical pixel micro-spacing (`#149`) + `H69` punctuation (`((ACSm)))`, `99.84,5`, `D-W-m/Y`) 31-line consensus (`L01–L31`).

---

## 1. Quick-Start Python Loader (5 Lines)

```python
import csv
with open("/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv", encoding="utf-8") as f:
    rows = list(csv.DictReader(f, delimiter="\t"))
print(f"Sub-tokens: {len(rows)} | Unified: {len({r['unified_id'] for r in rows})} | Letters: {sum(len(r['alpha_only']) for r in rows)}")
stamps = [r for r in rows if r["is_code_stamp"] == "YES"]  # 55 unique CORE_6 stamp tokens
```

*(In `pandas`: `df = pd.read_csv(".../mccormick_canonical_tokens.tsv", sep="\t", keep_default_na=False)` — use `keep_default_na=False` so literal `"NA"` sentinel values stay strings.)*

---

## 2. Automated 15-Point Forensic Reconciliation Ledger (`100%` Exact Pass)

Every aggregate in `mccormick_canonical_tokens.tsv` was programmatically verified by assertion directly against the audited campaign reports (`r11_under_overwrites.md`, `r11_allograph_census.md`, `r13_token_entropy_lexicon.md`, `r21_diary_todo_structure.md`, `r23_six_stamp_taxonomy.md`, `r23_personal_names_and_rcmsp_audit.md`, and `r24_audit_stats_and_simulators.md`):

| # | Reconciled Invariant | Observed in `.tsv` | Campaign Target | Status |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Total lines (`L01–L31`) | **`31`** | `31` (`P1 L01–13`, `NOTES L14–31`) | **EXACT PASS** |
| 2 | Sub-token rows (`sub_id`: `S001–S191`) | **`191`** | `191` (splitting `L20 n-mRSE` [`+1`] & `L31 D-W-m/Y` [`+3`]) | **EXACT PASS** |
| 3 | Unified tokens (`unified_id`: `U001–U187`) | **`187`** | `187` (grouping `U120 n-mRSE` & `U185 D-W-m/Y`, keeping `99.84,5` atomic) | **EXACT PASS** |
| 4 | Total pure alphabetic letters (`sum(len(alpha_only))`) | **`760`** | `760` (`CORPUS_R15`, post-CNN `ZUNE`) | **EXACT PASS** |
| 5 | `H63` non-code token count | **`109`** | `109` (`r13_token_entropy_lexicon.md`) | **EXACT PASS** |
| 6 | `H63` tier breakdown (`T1 / T2 / T3A / 3B_OOV`) | **`4 / 11 / 88 / 6`** | `4 / 11 / 88 / 6` | **EXACT PASS** |
| 7 | `H63` in-vocab Shannon entropy sum (`103` tokens) | **`417.22` bits** (`4.05` b/tok) | `417.2` bits (`4.05` b/tok) | **EXACT PASS** |
| 8 | Unique `CORE_6` structural stamp tokens (`is_code_stamp == YES`) | **`55`** | `55` (`r23_six_stamp_taxonomy.md`; `3` pipe-joined compounds) | **EXACT PASS** |
| 9 | `CORE_6` family memberships (`nCBE* / WLD* / XL* / RCBRn* / PRSE* / RCmSP*`) | **`19 / 13 / 10 / 8 / 6 / 2`** | `19 / 13 / 10 / 8 / 6 / 2` (`58` slots across `55` tokens) | **EXACT PASS** |
| 10 | Pure numeral tokens (`h63_tier == NA_NUMERAL`) | **`13`** | `13` (`71,74,75,194,6,36,74,29,175,35,651,99.84,5,3`) | **EXACT PASS** |
| 11 | Unified printed formats (`h63_tier == NA_FORMAT`, distinct `unified_id`) | **`5`** | `5` (`InC, InG, 1n2, 1/2, D-W-m/Y`) | **EXACT PASS** |
| 12 | `T16`/`H81` pre-audited surface cues (`excl. _PART/_CONT`) | **`36`** | `36` (`r21_diary_todo_structure.md` Table 1A) | **EXACT PASS** |
| 13 | `T16`/`H81` block distribution (`P1 / Box1 / Box2 / Box3 / Sit3`) | **`14 / 5 / 0 / 11 / 6`** | `14 / 5 / 0 / 11 / 6` | **EXACT PASS** |
| 14 | `H56` verified non-paren letter-overwritten tokens (`D / W / other`) | **`18`** (`6 D`, `4 W`, `8` other) | `18` (`6 D`, `4 W`, `8` other; `+1` digit `L23 36`, `+1` struck `-m-`, `+1` paren retrace) | **EXACT PASS** |
| 15 | `H58` formulaic `R`-stamp class (`RCBRn(S)E + (n)PRSE + BRnSE`) | **`13` tokens / `19` `R`s** | `19` `R`s (`16/19 = 84.2%` looped post-CNN `#153`, `Suite 14 p = 7.80×10⁻⁵`) | **EXACT PASS** |

---

## 3. Complete 21-Column Schema Reference

| # | Column Name | Type / Domain | Exact Definition & Aggregation Notes |
| :---: | :--- | :--- | :--- |
| 1 | `sub_id` | `S001–S191` | Monotonic primary key across all `191` sub-tokens (splitting `L20 n-mRSE → n + mRSE` and `L31 D-W-m/Y → D + W + m + Y`). |
| 2 | `unified_id` | `U001–U187` | Unified token ID grouping multi-part tokens (`U120` = `n-mRSE`, `U185` = `D-W-m/Y`) while keeping `99.84,5` atomic (`187` total). |
| 3 | `line_id` | `L01–L31` | Canonical consensus line number (`L01–L13` on `P1`, `L14–L31` on `NOTES`). |
| 4 | `page` | `P1`, `NOTES` | Physical sheet identifier (`P1` = half-sheet; `NOTES` = memo pad sheet). |
| 5 | `sitting` | `P1`, `Sit1`, `Sit2`, `Sit3` | Physical writing sitting (`H47/H86`: `Sit1 = L14–18`, `Sit2 = L19–26`, `Sit3 = L27–31`). |
| 6 | `box_compartment` | `P1`, `Box1`, `Box2`, `Box3`, `Sit3` | Five-block spatial compartment used in `H81` (`Box1 = L14–18`, `Box2 = L19–21`, `Box3 = L22–26`, `Sit3 = L27–31`). |
| 7 | `mode` | `A`, `B` | Structural writing regime (`Mode A = P1 + Sit1 + Sit3`; `Mode B = Sit2 [L19–26]`). |
| 8 | `token_raw` | string | Case-preserving canonical sub-token text (retains paleographic lowercase `n`, `m`, `v` vs. uppercase `N`, plus apostrophes/slashes/decimals). |
| 9 | `alpha_only` | string (empty for pure numerals) | Pure alphabetic characters `[A-Za-z]` preserving case (`sum(len) == 760`). |
| 10 | `cons_skeleton` | uppercase string (empty for pure numerals/vowels) | Uppercase consonant skeleton stripping `{A, E, I, O, U}` (`Y` retained per `H34/H90` consonant-set convention). |
| 11 | `prefix_n_case` | `LOWER_n_PRE_C`, `LOWER_n_PRE_V`, `UPPER_N_PRE_V`, `UPPER_N_PRE_C`, `BARE_n`, `HYPHEN_n_CLITIC`, `NONE` | Exact `H32` word-initial `n`/`N` orthographic case classification. |
| 12 | `suffix_type` | `-SE`, `-E`, `BARE_SE`, `-'S`, `-'R`, `NONE` | Surface suffix class (`-SE` for `len ≥ 4`, `-E` for `len ≥ 3`, apostrophe suffixes `WLD'S`, `XL'R`). |
| 13 | `is_code_stamp` | `YES`, `NO` | Binary membership in the `6` structural code-stamp families (`55` `YES` tokens). |
| 14 | `stamp_family` | `nCBE*`, `WLD*`, `XL*`, `RCBRn*`, `PRSE*`, `RCmSP*`, pipe-joined compounds, `NONE` | Exact `H90` family membership; `3` cross-family compounds/bridges use `\|` (`L08 nCBRTSE` = `nCBE*\|RCBRn*`, `L17 XLRCmSP` = `XL*\|RCmSP*`, `L18 nCBEXL` = `nCBE*\|XL*`). |
| 15 | `h63_tier` | `T1`, `T2`, `T3A`, `3B_OOV`, `NA_CODE`, `NA_NUMERAL`, `NA_FORMAT`, `NA_CLITIC_SINGLE`, `NA_CLITIC_PART`, `NA_ZERO_CONS` | Exact `H63` Bayesian lexicon tier (`r13_token_entropy_lexicon.md`). On `U120 n-mRSE`, `T3A` attaches to `mRSE` and `NA_CLITIC_PART` to `n` to prevent double-counting. |
| 16 | `h63_entropy_bits` | float (`0.07–6.21`), `OOV`, `NA` | Exact `H63` vowel-aware Shannon posterior entropy $H_i$ in bits (`417.22` bits across `103` in-vocab tokens). |
| 17 | `h63_top1` | lowercase English word, `NONE_OOV`, `NA` | Exact `#1` highest-posterior word in `r13_token_entropy_lexicon.md` (`73,798`-word blind model). |
| 18 | `h91_bio_tier` | `TIER_A_*`, `POSTHOC_LEAD_*`, `TIER_B_*`, `TIER_C_REJECTED_*`, `NA` | Exact `H91` `10,000`-persona St. Louis biographical audit classification (`r23_personal_names_and_rcmsp_audit.md`), explicitly tagging rejected illusions (`XORL`, `LRSTE`, `GLSE`) and unproven post-hoc lead (`RCmSP`). |
| 19 | `t16_category` | `NUM_DATE`, `FMT_ER_ADMIN[_HEAD/_PART]`, `CRIB_*[_HEAD/_CONT]`, `T1_GEN_PERS`, `T2_*`, `NONE` | Exact `H81`/`T16` pre-audited surface cue classification (`36` unified cues excluding `_PART` and `_CONT` continuations). |
| 20 | `h56_overwrite_flag` | `YES_LETTER_D`, `YES_LETTER_W`, `YES_LETTERS_L_AND_D`, `YES_LETTER_*`, `YES_DIGIT_3_8`, `STRUCK_M_HYPHEN`, `PAREN_RETRACE_ONLY`, `NO` | Exact `H56` overwrite/retrace audit (`r11_under_overwrites.md` Table 1: `18` letter-overwritten tokens = `6 D + 4 W + 8` other, plus `L23 36`, `L01 -m-`, `L01 ((ACSm)))`). |
| 21 | `h58_looped_r_flag` | `FORMULA_R_*`, `OTHER_R_LOOPED_EXEMPLAR`, `OTHER_R_OPEN_EXEMPLAR`, `OTHER_R_GROUP_UNSPEC`, `NO_R` | Exact `H58` looped-knot `R` allograph status (`r11_allograph_census.md` §3.2 + CNN `#153`). Preserves zero-overclaim discipline: `NOTES` formulaic `R`s are labeled individually (`L22 RCBRnSE 2/2`, `L22 BRnSE 0/1`, `L28 RCBRnSE 1/2`), while `P1` formulaic `R`s carry group tag `FORMULA_R_P1_GROUP_*` (`13/14` looped pooled, avoiding unmeasured token-level guesses). |

---

## 4. Open-Science Value & Reusability for Future `Q3` Evaluation

Any future researcher (or the FBI CRRU / independent forensic linguists testing a newly released `Q3` exemplar under pre-registered `H72`) can ingest `mccormick_canonical_tokens.tsv` directly without re-parsing `31` lines of prose or reconciling historical tokenization splits (`187` unified vs. `191` sub-tokens, `CORPUS` vs. `CORPUS_R15`). Every single row carries full provenance linking paleographic ductus (`H32, H56, H58`), structural grammar (`H49, H81, H90`), Bayesian entropy (`H63`), and look-elsewhere biographical controls (`H91`) into one verified flat table.
