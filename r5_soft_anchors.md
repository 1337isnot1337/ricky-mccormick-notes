# Round 5 Analysis: Error-Tolerant Re-Opening of the 7 Recurring Anchors (Minimum-Error-Budget Optimization & Homograph Splits)

**Author:** `code-cracker`
**Methodology:** Re-opening all 7 recurring opaque anchors (`WLD`, `nCBE`, `RCBRn(S)E`+`WSREBRnSE`+`nCBRTSE`, `PRSE`, `XL*`, `RCmSP`, `AL-PRPPIT XLYPPIY`) under a realistic adult low-literacy **weighted phonetic Damerau-Levenshtein error budget** (`0.0` vowel drop / `-E`/`-SE` terminator; `0.5` soft confusion `C↔K/S`, `S↔Z`, `J↔Z`, `P↔B`, `T↔D`, `K↔G`, `F↔V`, `B↔V`, `M↔N`, `L↔R`, `O↔U`, `E↔I`, `X↔S/K/Z`, `Y↔I/E`; `0.75` adjacent transposition; `1.0` single consonant drop/insert; `1.5` hard consonant sub), explicitly allowing **2-sense homograph splits** (inevitable in vowel-dropped English) and scoring every occurrence across both pages without binary zero-tolerance vetoes.

---

## Executive Summary: Minimum-Error-Budget Scorecard Across All 7 Anchors

| # | Anchor (Count) | Best 1-Sense Reading (`sk_ED`) | 1-Sense Clean/Plausible Fit | Best 2-Sense / Homograph Split | 2-Sense Clean/Plausible Fit | Remaining Hard Stretches |
| --- | --- | --- | ---: | --- | ---: | --- |
| **1** | **`WLD`** (`13×`) | `world` (`0.5`) / `would` (`0.0`) | `5–7 / 13` | **`would` (verbal/clause) + `world` / `wallet` / `Wildwood` (nominal)** | **`11–12 / 13`** | `194 WLD'S` + `TOTE WLD n WLD` need a physical countable noun (favors *wallet/weld/unit* over *world*) |
| **2** | **`nCBE`** (`18×`) | `no can be / not be` (`1.0–1.5`) or `in cab/crib` (`0.0–1.0`) | `8–10 / 18` | **`no can be / not be` (after `WLD`, `InG`, `Hm CRE`) + `in cab / crib` (after `71/74/75`, `6 TUNSE`, `194 WLD'S`)** | **`14–15 / 18`** | `TFXLE TCXL nCBE` (L3b), `AL-PRPPIT XLYPPIY nCBE` (L4), `nCBE AU XL'R` (L29) |
| **3** | **`RCBRn(S)E`** (`6×`) + `WSREBRnSE` + `nCBRTSE` | `recover(s)` (`1.50`) or `(our/re) Barnes` (`1.00`) | `3–4 / 6` | **`recover(s)` (`WLD RCBRnSE`, `nCURE RCBRnE`) + `Barnes` (`WSREBRnSE`, `RCBRnSE`)** | **`4 / 6`** (`+1` `WSREBRnSE`) | L2 `nPBSE RCBRnSE nPRSE InC`, L22 `Nmn RCBRnSE PTE 2PTE WSREBRnSE`; `nCBRTSE` (`ED 0.0–0.75`: *cabaret/cooperate/incubator*) doesn't unify cleanly |
| **4** | **`PRSE`** (`6×` P1) | `price` (`0.50`) / `pairs` (`0.00`) / `press` (`1.00`) | `4 / 6` | **`price / pairs` (L9–11 triad) + `person / press` (L2–L4)** | **`5–6 / 6`** | **Cleanest anchor** once homograph split is permitted |
| **5** | **`XL*`** (`10×`) | `extra-large` (`0.0`) | `3–4 / 10` | **`extra-large` (`nCBEXL`, `STS mE XL`) + `ORL=Orlando` (`3 XORL`) + `exhaler/seller` (`AU XL'R`, `0.5–2.0`) + `travel/transfer` (`TRFXL`)** | **`6–7 / 10`** | Breaks proven morphemic swap `XLRCmSP ↔ nRCmSP` and leaves `TFXLE`, `XDRLX`, `XLYPPIY` strained |
| **6** | **`RCmSP`** (`2×`) | `our camp` (`1.00`) / `RC + Mississippi` (`0.0` on `mSP`) | `0–1 / 2` | `nRCmSP` (*in our camp / in [RC] Mississippi*) + `XLRCmSP` (*XL [RC] Mississippi*) | **`0–1 / 2`** | **Stubbornly opaque** — no everyday spoken phrase fits `TF nRCmSP` (L12) and `n WLD XLRCmSP` (L17) cleanly |
| **7** | **`AL-PRPPIT XLYPPIY`** (`1×` pair) | `all propped/prepped` (`2.50`) + `slippy` (`1.50`) | `0–1 / 2` | `all propped/prepped` + `XL-yuppie/hippie` (`1.0–2.0`) or `slippy` (`1.50`) | **`0–1 / 2`** | **Stubbornly opaque** — `ALUPENT` is `raw ED=5.00` (vs. exact L14 `ALPNTE`); no pair explains shared literal `PPI` + `2/3` corpus `Y`s + taller height (`#57`) |

**Key Takeaway:** Relaxing strict 1-sense constraints via natural **2-sense homograph splits** produces genuine dramatic relief on **`PRSE` (`5–6/6`)**, **`WLD` (`11–12/13`)**, and **`nCBE` (`14–15/18`)** — especially unlocking natural AAVE verb-chain fragments like **`WLD nCBE`** (*"would not/can't be"*), **`nCBE InG`** (*"not being"*), **`WLD RCBRnSE`** (*"would recover(s)"*), **`NEWLD`** (*"New World"*), and **`TOTE WLD n WLD`** (*"tote [wallet/item] 'n' [wallet/item]"*). Conversely, **`RCmSP`**, **`AL-PRPPIT XLYPPIY`**, **`XDRLX`**, **`TFXLE`**, and L2/L22 **`RCBRnSE`** remain stubbornly opaque even under generous edit budgets (`ED ≤ 2.5`).

---

## 1. Anchor 1: `WLD` (13×) — 1-Sense vs. 2-Sense Homograph Optimization

In vowel-dropped English, `W-L-D` is a **genuine natural homograph** colliding modal **`WOULD`** (`sk_ED = 0.00`), **`WILD`** (`0.00`), **`WELD`** (`0.00`), **`WORLD`** (`0.50`, R-drop / standard abbreviation `wld`), **`WEALTH`** (`0.50`, AAVE `TH→D`), **`WALLET`** (`0.50`, intervocalic flap `T→D`), and **`WILDWOOD`** (`1.00`, compound clip).

### Per-Occurrence Fit Comparison (1-Sense vs. 2-Sense `WOULD` + `WORLD/WALLET/WILDWOOD`)
| Line | Context | 1-Sense `WOULD` | 1-Sense `WORLD`/`WALLET` | **Optimal 2-Sense Homograph Assignment** | Cost / Rating |
| --- | --- | --- | --- | --- | --- |
| **L03** | `HLD WLD nCBE` | Strain (*hold would not be*) | **Clean** (*hold wallet/world*) | **`would`** (*hold—would not be*) OR **`wallet/world`** | `0.5` Clean |
| **L04** | `mEKSE WLD RCBRnSE PRSE` | **Clean** (*makes, would recover...*) | Strain (*makes world...*) | **`would`** (*makes [?], would recover...*) | `0.0` Clean |
| **L05a** | `WLD RCBRnSE nTOSNE...` | **Clean** (*would recover...*) | Strain | **`would`** (*would recover...*) | `0.0` Clean |
| **L05b** | `...CITRSE WLD nCBE` | **Clean** (*...would not be*) | Plausible (*...world in cab*) | **`would`** (*...would not be*) | `0.0` Clean |
| **L06a** | `AL WLD nCBE` | **Clean** (*all would not be*) | **Clean** (*all world...*) | **`would`** (*all would not be*) / **`world`** | `0.0` Clean |
| **L06b** | `...AS n WLD nCBE` | Strain (*as ain't would*) | **Clean** (*as in world*) | **`world`** (*as in world [in cab/not be]*) | `0.5` Clean |
| **L12a/b** | `...TOTE WLD n WLD nCBE` | **FAIL** | **Clean** (*tote wallet 'n' wallet*) | **`wallet` / `item`** (*tote [X] 'n' [X]*) — *world* strains | `0.5–1.0` Plausible |
| **L13** | `(194 WLD'S nCBE)` | **FAIL** | **Clean** (*194 wallets/worlds/welds*) | **`worlds` / `wallets` / `welds`** (countable plural `'S`) | `0.5` Clean |
| **L16** | `PNRTRSE ONDRSE WLD nCBE` | Plausible (*...under would not be*) | **Clean** (*under world/Wildwood*) | **`world` / `would`** | `0.5` Plausible |
| **L17a** | `n WLD XLRCmSP` | **FAIL** | **Clean** (*in world / in Wildwood*) | **`world` / `Wildwood`** | `0.5` Clean |
| **L17b** | `NEWLD STS mE XL` | **FAIL** | **Clean** (*New World sets me XL*) | **`world`** (**"New World"**, confirmed uppercase `NE+WLD` `#9`) | `0.5` Clean |
| **L27** | `nSREONSE PUTSE WLD nCBE` | **Clean** (*insurance puts [what] would not be*) | Plausible (*puts Wildwood/wallet*) | **`would`** (*insurance puts—would not be*) / **`Wildwood`** (near `(3 XORL)`) | `0.5` Clean |

- **Result:** Switching from 1-sense (`5–7/13` clean) to a natural **2-sense homograph (`WOULD` + `WORLD/WALLET`)** resolves **`11–12/13`** occurrences cleanly. Note that L12 (`TOTE WLD n WLD`) and L13 (`194 WLD'S`) still work better with a concrete physical countable object (*wallets/welds/units*) than abstract *worlds*, while L17b (`NEWLD`) and L06b (`AS n WLD`) strongly favor *world*.

---

## 2. Anchor 2: `nCBE` (18×) — Spoken Phrase & 2-Sense Homograph Ranking

| Candidate Reading | Phonetic `sk_ED` vs `NCB` | Clean / Plausible Slots (of 18) | Best-Fitting Lines | Hard-Stretch / Failing Lines |
| --- | ---: | ---: | --- | --- |
| **1. `"no can be" / "not be"`** (`n` + `C(an)` + `BE`) | `1.00–1.50` | **`10 / 18`** | All 7 `WLD nCBE` (*"would not/can't be"*), **`L08 nCBE InG`** (*"not being"*!), `L07`, `L30 Hm CRE n mRE nCBE` | `L09–11` (`71/74/75 nCBE`), `L13` (`194 WLD'S nCBE`), `L18` (`6 TUNSE nCBEXL`), `L03b`, `L04`, `L29` |
| **2. `"in cab" / "in crib" / "in club"`** (`n` + `CB` + `-E`) | `0.00–1.00` | **`8–9 / 18`** | `L09–11` (`ONDE 71/74/75 in cab`), `L13` (`194 WLD'S in cab`), `L18` (`6 TUNSE in cab XL`), `L03a`, `L12` | `L08 nCBE InG`, `L30 Hm CRE n mRE nCBE`, `L04 AL-PRPPIT XLYPPIY nCBE`, `L29` |
| **3. `"not covered (by)" / "no coverage"`** | `2.50–3.50` | **`6 / 18`** | `L27` (`nSREONSE... nCBE`), `L30` (`Hm CRE n mRE nCBE`), `L07`, `L08`, `L29` | `L09–11`, `L13`, `L18`, `L12` (`TOTE WLD n WLD`) |
| **4. `"no care be"` (`n` + `C(are)` + `BE`)** | `1.00` | `5 / 18` | `L30` (`Hm CRE n mRE` — echo of `CRE`!), `L06a`, `L07` | `L09–11`, `L13`, `L18`, `L08 nCBE InG` |
| **5. `"and see be" / "and see me"`** | `0.00 / 1.50` | `4 / 18` | `L03a`, `L05b`, `L06b` | Fails clause-final `L08`, `L09–11`, `L13`, `L18`, `L30` |
| **6. `"in city"` / `"next bus"` / `"northbound"`** | `1.50 / 3.50 / 4.50` | `3–5 / 18` | `L09–11` (`71/74/75 northbound/next bus`), `L17` | Heavy consonant mismatch (`B≠T`, missing `R/D/K/S`) + fails `L08`, `L13`, `L18`, `L30` |
| **BEST 2-SENSE SPLIT: `"no can be / not be"` (verbal/clause) + `"in cab / crib"` (numeric/locative)** | `0.00–1.50` | **`14–15 / 18`** | Covers all 7 `WLD nCBE`, `L08 nCBE InG`, `L07`, `L30`, PLUS `L09–11`, `L13`, `L18` | Still leaves **`L03b`** (`TFXLE TCXL nCBE`), **`L04`** (`AL-PRPPIT XLYPPIY nCBE`), **`L29`** (`nCBE AU XL'R`) opaque |

---

## 3. Anchor 3: `RCBRn(S)E` (6×) + `WSREBRnSE` (L22) + `nCBRTSE` (L8)

Exhaustive weighted phonetic `ED ≤ 2.0` search across `en-US.dic` (85,686 words) + named 2-word spoken phrases:

| Candidate | Skeleton | `phon_ED(RCBRN)` | `phon_ED(RCBRNS)` | Cross-Occurrence Assessment (`L02, L04, L05, L07 RCBRnE, L22, L28` + `WSREBRnSE`) |
| --- | --- | ---: | ---: | --- |
| **`(OUR/RE) BARNES`** *(2-word)* | `RBRNS` | `2.00` | **`1.00`** | **Best structural unifier:** links `BRnSE` (*Barnes-Jewish Hospital*) across `RCBRnSE`, `RCBRnE` (`nCURE RCBRnE` = *"cure Barnes"*), AND `WSREBRnSE` (*"was re-Barnes / West Barnes"*)! Leaves `RC-` prefix slightly strained (*rec/our-c?*). Fits **`4/7`** lines. |
| **`RECOVER(S)` / `RECEIVER`** | `RCVR(S)` | **`1.50`** | **`1.50`** | **Best single everyday verb** (`B↔V` = `0.5` + intrusive `n` = `1.0`): fits `L04`/`L05` (`WLD RCBRnSE` = *"would recover(s)"*), `L07` (`nCURE RCBRnE` = *"incur recovery"*), `L28` (`1n2 nTRLE RCBRnSE` = *"1 'n' 2 natural recovers"*). Fits **`4/6`**, does NOT explain `WSREBRnSE`. |
| **`REBORN` / `AIRBORNE`** | `RBRN` | **`1.00`** | `2.00` | Lowest single-word `ED` (`1.00`), unifies with `WSREBRnSE` (*"was reborn"* / `WATERBORNE` `1.50`), though semantically odd on `L02`/`L04`/`L22`. |
| **`RACE / REC / ROCK BARNS` / `RICE BRAN`** | `RCBRN(S)` | **`0.00–1.50`** | **`0.00–0.50`** | Exact consonant match (`0.00`), but weak biographical/semantic fit across all 6 lines. |
| **`CARBON` / `CARBINE` / `RECURRING`** | `CRBN` / `RCRRNG` | `1.00–1.75` | `2.00–2.75` | `RECURRING` (`1.00`, `B↔R`) fits medical/symptom context on `L04`/`L05`/`L07`, fails `L22`. |
| **`REFERENCE(S)` / `RETURN(S)` / `REMEMBER(S)` / `RECORD(S)` / `PRESCRIPTION`** | `RFRNS` / `RTRN` / `RMBR` / `RCRD` / `PRSCRPTN` | `2.00–3.50` | `2.00–3.50` | Higher edit cost than commonly assumed (`REMEMBER` requires `C↔M` + swap + `N` = `2.50`; `PRESCRIPTION` = `3.50`). |
| **`nCBRTSE` (L08) standalone** | `CBRT` / `NCBRT` | `0.00–1.00` | — | `CABARET` (`0.00`), `COOPERATE` / `COVERT` / `COBALT` (`0.50`), `INCUBATOR` (`0.75`), `ACCURATE` / `INCUBATE` (`1.00`) — *cooperate* (`L08: TENE TFRNE cooperate not being`) is the best spoken-English soft fit, though it breaks `nCBE` morpheme unity. |

---

## 4. Anchor 4: `PRSE` (6× on P1: L02 `nPRSE`, L03, L04, L09–L11)

| Candidate | `phon_ED(PRS)` | `phon_ED(PR)` | Clean Slots (of 6) | Notes |
| --- | ---: | ---: | ---: | --- |
| **`PRICE`** | **`0.50`** (`C↔S`) | `1.00` | `4 / 6` | Strong on L09–11 triad (*"floor/codeine/parts price on de 71/74/75"*) & L04 (*"recover price"*); strains L02 `nPRSE InC`. |
| **`PAIRS` / `PURSE` / `PRAISE`** | **`0.00`** | `1.00` | `3–4 / 6` | Exact zero-edit match; *pairs* fits L09–11 (*"pairs on de 71/74/75"*). |
| **`PRESS` / `PARTS` / `PERSON` / `PLACE`** | **`1.00`** | `1.50–2.00` | `4 / 6` | **`PERSON`** / **`PRESS`** fits L02 (`nPRSE InC` = *"in person Inc."*), L03 (`PRSE nMBSE` = *"person/press numbers"*), L04. |
| **BEST 2-SENSE SPLIT: `PRICE / PAIRS` (L09–11) + `PERSON / PRESS` (L02–L04)** | `0.00–1.00` | — | **`5–6 / 6`** | **Cleanest resolution of all 7 anchors** under a 2-sense homograph budget. |

---

## 5. Anchor 5: `XL*` Cluster (`10×`: `XL`, `TFXLE`, `TCXL`, `TRFXL`, `nCBEXL`, `XLRCmSP`, `AU XL'R`, `(3 XORL)`, `XDRLX`, `XLYPPIY`)

| Token | Top Exhaustive 85k / Rebus Candidates (`phon_ED`) | Assessment Under Soft Error Budget |
| --- | --- | --- |
| **`XL`** (`L17` 2×, `nCBEXL` L18) | **`extra-large`** (`0.0`), **`excel` / `axle`** (`0.5–1.0`), **`sell`** (`1.0`, `X↔S`) | *Extra-large* fits `STS mE XL` (*"sets me XL"*) and `6 TUNSE nCBEXL`, fails `XLRCmSP` swap with `n-`. |
| **`AU XL'R`** (L29) | **`seller` / `sealer` / `sailor` / `killer` / `solar`** (`0.50`, `X↔S/K`), **`exhaler`** (`2.00`), **`accelerator`** (`5.00`, rebus `X-L-'R`) | *"or exhaler"* (asthma context!) or *"or seller"* works locally on L29, at cost of splitting `XL` from its other 9 uses. |
| **`TRFXL`** (L13) | **`trifle` / `trafficker` / `tearful`** (`1.00`), **`travel`** (`1.50`), **`traffic XL` / `transfer XL`** (`2.00–3.00`) | *"transfer XL"* or *"travel"* works smoothly beside `(194 WLD'S nCBE)`! |
| **`TCXL`** (L03) | **`tackle` / `tickle` / `take XL`** (`0.50`), **`coaxial` / `tassel`** (`1.00`), **`ticket XL`** (`2.00`) | *"take XL"* / *"ticket XL"* works beside `TFXLE`! |
| **`TFXLE`** (L03) | **`outfall` / `outfox`** (`1.00`), **`theft XL` / `textile` / `taxable`** (`2.00`), **`tough XL`** (`2.50`) | Remains strained (`ED ≥ 2.0` for everyday words). |
| **`(3 XORL)`** (L27) | **`3 Orlando`** (`0.0` on `ORL`, `X` = prefix), **`3 oral`** (`0.0` on `ORL`), **`Israel`/`Karl`** (`0.50`) | *"3 Orlando"* or *"3 oral"* fits smoothly after L27 `nSREONSE PUTSE WLD nCBE`! |
| **`XDRLX`** (L31) | **`odorless` / `sterilize` / `ex-relax`** (`1.50`), **`Ex-Lax`** (`2.50`), **`extra-large`** (`3.00`) | Stubbornly opaque (`D-W-m-Y mPL XDRLX`); symmetric `X...X` frame looks like a private code/tag. |

- **Result:** Allowing ad-hoc per-token homographs makes **`6–7/10`** `XL*` tokens locally legible (*extra-large, transfer/travel, take/ticket XL, 3 Orlando/oral, or exhaler/seller*), **but at the explicit cost of discarding `XL`'s proven compositional unity** (`XLRCmSP ↔ nRCmSP`, `nCBEXL`, `XLYPPIY`).

---

## 6. Anchor 6: `RCmSP` (`nRCmSP` L12, `XLRCmSP` L17)

- **Exhaustive 85k `en-US.dic` + 2-word search (`ED ≤ 1.75`):** **`OUR CAMP`** (`1.00`), `RCMP` (`1.00`), `ERASMUS`/`RACINESS` (`1.50`), `CAMPUS`/`COMPOSE`/`COMPASS`/`CRAMP`/`CRISP`/`RACISM`/`CAR MAP` (`1.75`).
- **Named conceptual candidates:** `ROCK SHOP` (`2.50`), `REST STOP` / `RECOMPENSE` (`3.00`), `RECOMMEND` (`4.00`), `PRESCRIPTION` (`6.00`).
- **Compositional `RC` + `mSP`:** `mSP` = **`MISSISSIPPI`** (`0.00` under doubled-C collapse!), giving *"in [RC] Mississippi"* (L12 `TF nRCmSP`) and *"XL [RC] Mississippi"* (L17 `n WLD XLRCmSP`), yet `RC-` remains unexplained.
- **Result:** **`0–1 / 2`** clean everyday fits (`our camp` is phonetically closest at `1.00` but semantically weak on both L12 and L17). **`RCmSP` remains genuinely opaque.**

---

## 7. Anchor 7: `AL-PRPPIT XLYPPIY` (L04)

- **Exhaustive 85k `en-US.dic` raw-phonetic search:**
  - **`PRPPIT` (`ED ≤ 2.0`):** **`PREPPED` (`1.50`)**, **`PROPPED` (`1.50`)**, `PULPIT` (`2.00`), `PUPPET` (`2.00`), `PREPPY` (`2.00`), `POPPET` (`2.00`); with `AL-` prefix → **`"all propped"` (`2.50`)**, **`"all prepped"` (`2.50`)**, **`"all puppet/pulpit"` (`3.00`)**, **`"all prepaid"` (`3.50`)**, **`"all profit"` (`4.00`)**, **`"appropriate"` (`4.25`, `skED = 1.75`)**.
  - **`ALUPENT`:** `raw ED = 5.00`, `skED = 3.00` — **far worse** than L14 `ALPNTE` (`ED = 0.00`).
  - **`XLYPPIY` (`ED ≤ 2.75`):** **`SLIPPY` (`1.50`, `X↔S` + `I/Y`)**, `LIPPY` (`2.00`), `SLIPPERY` (`2.50`), `SLOPPY` (`2.50`), `FLIPPY` (`2.50`), `ZIPPY` (`2.50`).
  - **`YPPIY` (after stripping `XL-` prefix, `ED ≤ 2.0`):** **`YUPPIE` (`1.00`)**, `YIPPEE` (`1.50`), `HIPPIE / HIPPY` (`2.00`), `ZIPPY` (`2.00`), `LIPPY` (`2.00`).
- **Result:** Even under a wide `ED ≤ 2.75` budget, the closest everyday pair (**`"all propped/prepped slippy"`** or **`"all prepaid XL-yuppie/hippie"`**) is semantically bizarre and fails to explain **the aligned literal `PPI` core, `2/3` of the entire corpus's `Y`s, and the locally elevated glyph height (`23 vs 18 px, p = 0.0218`, `#57`)**. **`AL-PRPPIT XLYPPIY` remains one of the two hardest unresolved anchors in the corpus.**
