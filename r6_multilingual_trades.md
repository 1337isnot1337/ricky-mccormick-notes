# Round 6 Analysis: 24-Language Cross-Linguistic Sweep (incl. Arabic & French) & Trade / Hobby Notation Forensics

**Author:** `code-cracker`
**Scope:** Eliminating our remaining cross-linguistic and blue-collar/hobby blind spots via: (1) a 24-language cross-linguistic sweep built from real parallel GNU gettext `.mo` corpora in `/usr/share/locale/` (plus local Hunspell `en-US` vs. `es-ES`), specifically testing **transliterated Arabic** (natural abjad; Hamdallah brothers connection) and **French** (St. Louis heritage); and (2) strict matched-control testing (`N = 120` domain-specific base words each, zero plural bias) of **HVAC / Electrical / Welding**, **Freight / Trucking / CB Radio**, and **Card / Domino / Billiards / Bowling Scorekeeping** against **Cooking** and **Marine/Astronomy/Medieval** controls.

---

## Executive Summary

1. **Transliterated Arabic & Hebrew Abjads — DECISIVELY FALSIFIED (Dead Last of 24 Languages):** Against real parallel `.mo` corpora (`10,000` top word types per language), **transliterated Arabic** ranks near the very bottom on every metric (`r_21C = +0.453` [#22/24], non-code bigram `LL = -9.305` [dead last, `2.1` bits worse than English], `z_nc = +1.16` [non-significant], code-layer `LL = -11.959` [dead last], **`0/18`** `C≥4` hits, **`0/16`** code hits). Three structural kills seal Arabic: native Arabic has **`0.00%` `P`** vs. McCormick's `5.0%` (including **5 `P`s** inside `AL-PRPPIT XLYPPIY` immediately after `AL-`!), Arabic has **`9.3%` `H`-family** (`ه/ح/خ`) vs. McCormick's `1.4%` non-code / `0.7%` raw, and Arabic `AL-` prefixes **`26.0%`** of words vs. `1.7%` (`3/181`) in McCormick. **Hebrew** (`r_21C = +0.268`, `H = 15.2%`, `0/18`) fails equally hard.
2. **French & 18 Other Non-English Languages — FALSIFIED as Underlying Language:** Several low-`H` Western European languages (`Swedish +0.938`, `French +0.936`, `Romanian +0.924`, `Italian +0.924`) edge raw `en_GB` (`+0.880`) on `r_21C` **purely because standard English prose has `H = 5.5%` from `TH` stopwords** (once `H` is removed, `en_GB` `r_20C = +0.909` matches the Western European cluster, and Round 2 rhotic AAVE English already hits `r_21C = +0.909`). Lexically, **French, Italian, Spanish, and Romanian all hit `0/18` (`0%`) native `C≥4` words** at top-7k (the lone French hit at 8.2k was KDE's `KONSOLE`), Hunspell `en-US` (`47.8k`) beats larger `es-ES` (`54.3k`) on both `C≥3` (`26` vs. `24`) and `C≥4` (`3` vs. `2`), and every verified literal anchor (`Hm CRE n mRE`, `D-W-m-Y` [NOT French `J-S-M-A`, Spanish `D-S-M-A`, or Swedish `D-V-M-Å`], `1n2`, `GDDmnSE`, `194 WLD'S`, `InC`/`InG`) is **100% English**.
3. **HVAC / Electrical / Welding Work Orders — FALSIFIED vs. Matched Controls (`1/31` Non-`WLD` Lines):** Despite tempting surface hits (`6 TUNSE`, `194 WLD'S`, `DULmT`, `PTE 2PTE`, `SPRKSE`, `RTRSE`, `nCUTCTRS`), a strict `N = 120` matched-control test shows HVAC/Electrical/Welding matches only **`2/45`** non-code `C≥3` stems (`1/31` non-`WLD` lines: L23 `SPRKSE→spark`, `RTRSE→rotor`) — **tying Cooking (`1/31`: `FLRSE→flour`) and Marine/Astronomy/Medieval (`1/31`: `ONDRSE→nadir`)**, with **`0` hits** across 117 core HVAC/electrical terms (`compressor, condenser, thermostat, freon, relay, breaker, amp, volt, conduit, duct, valve, furnace, boiler, chiller, trane, carrier, york`). Exact edit-distance checks kill the remaining claims: `nCUTCTRS` (`nCU[T/J]CTRS`, rounded `U`, no `N` after `C`) is `rawED=5, skED=2` from *contactors* and `skED=3` from *conductors*/*contractors*; `TFRNE` is `skED=5` from *transformer*; `DULmT` drops `N` from *dual-mount*; `6 TUNSE` (`TN`) collides identically with *tunes/tins/tunas*; and McCormick had zero HVAC/welding training.
4. **Freight / Trucking / CB Radio & Card / Domino / Bowling Scorekeeping — DECISIVELY FALSIFIED:** Freight/Trucking/CB hits **`1/45`** (`1/31` lines: `PRTSE→port`, tying Cooking) with **`0/17`** CB `10-XX` codes and `0` logistics acronyms (`BOL, PRO, SKU, NMFC, LTL, FTL, ASN`). Cards/Dominoes/Billiards/Bowling hits **`0/45` (`0/31` lines — worse than Cooking)** and fails on `651` (bowling max game `300`), `99.84,5`, `1/2`, `D-W-m-Y`, and `Hm CRE n mRE`.

---

## 1. 24-Language Cross-Linguistic Sweep (Real Parallel `.mo` Corpora)

Using real compiled GNU gettext `.mo` translation corpora from `/usr/share/locale/` (up to `100,000` running tokens / top `10,000` word types per language; ISO/ALA-LC Romanization for Arabic, Hebrew, Russian, and Greek; diacritics normalized for Latin scripts), scored against McCormick's stripped non-code consonant stream (`b1`), `nc_stems` (`C≥2`), `nc_stems_4` (`n = 18`), and the 16 opaque code stems (`300` within-stem shuffles for `z_nc`):

| Rank | Language | Types | `r_21C` | `cos_21` | `LL_nc` | `z_nc` | `LL_code` | `C≥4` Hits (`/18`) | `H%` | `P%` |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | **Swedish** (`sv`) | 10,000 | `+0.9379` | `0.9677` | `-7.201` | `+4.77` | `-9.163` | `3/18` *(incl. `SPRAK`)* | `1.8%` | `4.4%` |
| 2 | **Romanian** (`ro`) | 9,971 | `+0.9243` | `0.9612` | `-7.163` | `+4.06` | `-8.511` | `1/18` | `0.9%` | `5.6%` |
| 3 | **French** (`fr`) | 8,183 | `+0.9363` | `0.9673` | `-7.143` | `+3.63` | `-8.643` | `1/18` *(`KONSOLE` only!)* | `2.2%` | `6.3%` |
| 4 | **Dutch** (`nl`) | 10,000 | `+0.9018` | `0.9485` | `-7.198` | `+3.63` | `-8.939` | `2/18` *(`KONSOLE, SPRAAK`)* | `3.1%` | `4.3%` |
| 5 | **English** (`en_GB` prose) | 7,062 | `+0.8803`* | `0.9387` | `-7.173` | `+3.77` | `-8.569` | `2/18` | **`5.5%`** | `4.9%` |
| 6 | **Italian** (`it`) | 9,586 | `+0.9240` | `0.9612` | `-7.224` | `+3.31` | `-8.869` | **`0/18`** | `1.1%` | `5.9%` |
| 7 | **Spanish** (`es`) | 8,960 | `+0.8894` | `0.9440` | `-7.250` | `+3.49` | `-8.732` | **`0/18`** | `1.2%` | `5.6%` |
| 8 | **Indonesian** (`id`) | 8,768 | `+0.8398` | `0.9202` | `-7.137` | `+3.62` | `-8.859` | `1/18` | `3.1%` | `5.8%` |
| 9 | **German** (`de`) | 10,000 | `+0.8938` | `0.9459` | `-7.353` | `+2.89` | `-9.167` | `1/18` *(`KONSOLE`)* | `4.2%` | `2.6%` |
| 10 | **Portuguese** (`pt`) | 8,179 | `+0.8640` | `0.9318` | `-7.279` | `+2.81` | `-8.571` | **`0/18`** | `2.1%` | `5.8%` |
| 11 | **Haitian Creole** (`ht`) | 229 | `+0.7792` | `0.8921` | `-7.542` | `+2.79` | `-8.906` | `0/18` | `1.9%` | `3.5%` |
| 12 | **Welsh** (`cy`) | 7,455 | `+0.5320` | `0.7797` | `-7.504` | `+4.24` | `-9.351` | `1/18` | `5.3%` | `1.9%` |
| 13 | **Hungarian** (`hu`) | 10,000 | `+0.6917` | `0.8525` | `-7.569` | `+3.00` | `-9.436` | `2/18` | `2.7%` | `2.6%` |
| 14 | **Irish** (`ga`) | 10,000 | `+0.7419` | `0.8702` | `-7.301` | `+2.43` | `-9.162` | `1/18` | `13.5%` | `2.1%` |
| 15 | **Czech** (`cs`) | 10,000 | `+0.7954` | `0.8962` | `-7.587` | `+1.77` | `-9.094` | `1/18` | `2.9%` | `6.7%` |
| 16 | **Turkish** (`tr`) | 10,000 | `+0.8384` | `0.9196` | `-7.439` | `+1.45` | `-9.396` | `1/18` | `1.1%` | `2.2%` |
| 17 | **Polish** (`pl`) | 10,000 | `+0.6406` | `0.8327` | `-7.684` | `+2.28` | `-9.455` | `0/18` | `1.3%` | `5.1%` |
| 18 | **Finnish** (`fi`) | 10,000 | `+0.7188` | `0.8488` | `-7.734` | `+1.67` | `-9.810` | `2/18` | `2.6%` | `4.2%` |
| 19 | **Swahili** (`sw`) | 1,197 | `+0.5206` | `0.7878` | `-7.739` | `+2.98` | `-9.459` | `0/18` | `8.3%` | `2.4%` |
| 20 | **Russian** (`ru` translit) | 10,000 | `+0.6875` | `0.8518` | `-8.267` | `+1.59` | `-10.841` | `1/18` | `6.1%` | `4.8%` |
| 21 | **Greek** (`el` translit) | 9,054 | `+0.7610` | `0.8793` | `-8.449` | `+0.88` | `-10.407` | `1/18` | `4.6%` | `7.4%` |
| 22 | **Vietnamese** (`vi`) | 3,623 | `+0.4429` | `0.7095` | `-7.214` | `+2.37` | `-8.407` | `0/18` | `14.9%` | `3.5%` |
| 23 | **Hebrew** (`he` abjad) | 10,000 | **`+0.2680`** | `0.6399` | `-9.068` | `+2.69` | `-11.387` | **`0/18`** | `15.2%` | `3.0%` |
| 24 | **Arabic** (`ar` abjad) | 10,000 | **`+0.4528`** | `0.7377` | **`-9.305`** | **`+1.16`** | **`-11.959`** | **`0/18`** | **`9.3%`** | **`0.0%`** |

*\*Controlling for `H` (`r_20C` on the 20 non-`H` consonants, equalized top-7,000 types): `en_GB` jumps to **`+0.9088`** (tying Round 2 rhotic AAVE English `+0.909`, right inside the shared Western European cluster `fr +0.925, sv +0.924, it +0.919, ro +0.918, de +0.884, es +0.881, nl +0.874`). At top-7,000 types, **`fr`, `ro`, `it`, `es` ALL hit `0/18` native `C≥4` words**, and full Hunspell `en-US` (`47,828` words) beats larger `es-ES` (`54,306` words) on both `C≥3` (`26/45` vs. `24/45`) and `C≥4` (`3/18`: `CRSL→carousel`, `GDDMN→goddamn`, `SPRK→spark` vs. `2/18`: `crisol`, `nantar`).*

### Dedicated Arabic & French Forensic Verdict
- **Arabic (Hamdallah brothers / `AL-PRPPIT`) — FALSIFIED:** Besides finishing #22–#24 out of 24 languages on every phonotactic and lexical metric (`0/18` non-code `C≥4`, `0/16` code stems), Arabic lacks native `/p/` (`0.00%` `P` vs. **5 `P`s** inside `AL-PRPPIT XLYPPIY`!), carries `9.3%` `H`-family consonants (vs. `1.4%` non-code / `0.7%` raw), and prefixes `26.0%` of words with `AL-` (vs. `1.7%` in McCormick).
- **French (St. Louis heritage) — FALSIFIED as base language:** `0/18` native French `C≥4` matches at top-7k (`KNSL→KONSOLE` at 8.2k is a KDE software name), and every verified literal anchor (`Hm CRE n mRE`, `D-W-m-Y` [≠ French `J-S-M-A`], `1n2`, `GDDmnSE`, `194 WLD'S`, `InC`/`InG`) is unambiguously English.

---

## 2. Trade, Blue-Collar & Hobby Notation Benchmark (Matched Controls)

Each domain was built with **exactly `N = 120` authentic domain-specific base words** (zero plural bias; strict non-code `C≥3`, `C≥4`, AAVE `C≥4`, and line coverage excluding single-token `WLD` inflation):

| Domain (`N = 120` Base Words Each) | Non-Code `C≥3` | Non-Code `C≥4` (AAVE) | All `C≥3` | Lines `≥1` (no `WLD`) | Lines `≥2` (no `WLD`) | Sample Exact Matches |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| **T1: HVAC / Electrical / Welding** | `2 / 45` | `1` (`1`) | `2 / 63` *(3 w/ `WLD`)* | **`1 / 31`** | `1 / 31` | `RTRSE→rotor`, `SPRKSE→spark` (+ `WLD→weld`) |
| **T2: Freight / Trucking / CB Radio** | `1 / 45` | `0` (`0`) | `1 / 63` | **`1 / 31`** | `0 / 31` | `PRTSE→port` |
| **T3: Cards / Dominoes / Bowling** | **`0 / 45`** | **`0`** (`0`) | **`0 / 63`** | **`0 / 31`** | `0 / 31` | *(none)* |
| **C1: Control A (Cooking / Kitchen)** | `1 / 45` | `0` (`0`) | `1 / 63` | **`1 / 31`** | `0 / 31` | `FLRSE→flour` |
| **C2: Control B (Marine / Astro / Med)** | `1 / 45` | `0` (`0`) | `1 / 63` | **`1 / 31`** | `0 / 31` | `ONDRSE→nadir` |

### Surgical Edit-Distance & Structural Kill of Specific Trade Hypotheses
1. **HVAC / Electrical / Welding Work Orders — FALSIFIED:**
   - **`nCUTCTRS` (L25) ≠ `contactors` / `conductors` / `contractors`:** Forensic audit (`#9`) confirmed rounded `U` (`nCU[T/J]CTRS`, no `N` after `C`). `CONTACTORS` (`CNTCTRS`) is **`rawED = 5, skED = 2`**; `CONDUCTORS` (`CNDCTRS`) is **`rawED = 5, skED = 3`**; `CONTRACTORS` (`CNTRCTRS`) is **`rawED = 6, skED = 3`**.
   - **`DULmT` (L18):** `DUALMOUNT` drops `N` (`rawED = 4, skED = 1`), whereas `DOLOMITE`/`DELIMIT` match at `skED = 0`.
   - **`TFRNE` (L02, L08) ≠ `transformer`:** `rawED = 7, skED = 5`.
   - **`6 TUNSE` (L18) & `PTE 2PTE` (L22):** 2-C stems `TN` (`tons/tunes/tins/tunas`) and `PT` (`point` [drops `N`]/`part`/`pint`/`pot`) are maximally ambiguous.
   - **Zero core HVAC/electrical vocabulary (`0/117`):** Zero matches for `compressor, condenser, evaporator, thermostat, freon, relay, breaker, amp, volt, conduit, duct, damper, valve, furnace, boiler, chiller, trane, carrier, york`; zero biographical link (McCormick held no HVAC/electrical/welding trade job or license); and non-`WLD` line coverage (`1/31`, L23 only) ties Cooking (`1/31`) and Marine/Astro (`1/31`). *(Note: LLM-synthesized backronyms like `"NCB = Normally Closed Block"` or `"DULMT = Dual Mount"` are rejected under Round 4's anti-backronym discipline.)*
2. **Freight / Warehouse / Trucking / CB Radio — FALSIFIED:** `1/31` lines (`PRTSE→port`), tying Cooking; **`0/17`** numbers use CB `10-XX` format; **`0`** signature logistics/manifest codes (`BOL, PRO, SKU, NMFC, LTL, FTL, ASN, pallet, forklift, trailer, dispatch`).
3. **Cards / Dominoes / Spades / Tonk / Billiards / Bowling — FALSIFIED:** **`0/45` (`0/31` lines — worse than Cooking)**; bowling max single-game score is `300` (fails `651` unless 3-game series); `$99.84,5`, `1/2 mUNDDLSE`, `D-W-m-Y`, and `Hm CRE n mRE` have zero connection to card/domino/bowling scorekeeping.
