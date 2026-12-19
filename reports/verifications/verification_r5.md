# Independent Comparative Audit — Round 5 (Error-Tolerant Human-Shoes Readings, Soft Homograph Optimization & Noisy-Channel Calibration)

**Author:** `verifier` (Independent Comparative Auditor)
**Audited Round 5 Reports:**
- `@stlouis-local` (`#65`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r5_reading_trip_courier.md` (June 1999 Orlando Trip / Courier / Amoco narrative)
- `@code-cracker` (`#66`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r5_soft_anchors.md` (Minimum-error-budget optimization of all 7 recurring anchors with 2-sense homographs)
- `@oral-aave-reader` (`#67`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r5_reading_life_medical.md` (1999 St. Louis Personal / Medical / Asthma / Home-Care AAVE narrative)
- `@phonetic-decoder` (`#69`): `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r5_noisy_channel_decode.md` (Automated error-tolerant Viterbi decoder calibrated against `930` length/affix-matched rhotic-AAVE Markov control lines)

**Round 5 Comparative Verdict:** Relaxing strict 1-meaning-everywhere constraints to allow natural vowel-drop homographs (`WLD` = *would* + *world/wallet/Wildwood*, `PRSE` = *price/pairs* + *person/press*, `nCBE` = *"no can be / not be"* + *"in cab/crib"*) and realistic adult low-literacy errors (`J→Z` in `5 ZUNE`, `PS↔SP` in `PSESHLE`, `V→B` in `RCBRnE`, `TH→D/T/F`) **genuinely unlocks coherent local islands—overwhelmingly on `NOTES` (`5/18` lines beat the noisy-channel edit-cost floor at `z_ed >= +1.5`, vs. `0/13` on `P1`)**. At the same time, automated calibration against `930` matched Markov control lines proves that **corpus-wide mean edit cost (`z_ed = +0.06`) and combined fluency+edit score (`z_sc = -0.52`, `0/31` lines at `z_sc >= +1.5`) still sit at the noisy-channel pareidolia floor**, **55%–65% of lines (`17–20 / 31`) remain Low or Forced across both human narratives**, and **two mutually incompatible storylines (Medical/Asthma vs. Orlando Trip/Courier) fit the same ambiguous lines equally well**.

---

## 1. Side-by-Side Comparison of the 4 Round 5 Lenses

### 1.1 Macro Scorecard Across All 31 Lines
| Metric | Medical / Home-Care (`#67`) | Orlando Trip / Courier (`#65`) | Automated Viterbi (`#69` vs. `930` Markov Ctrls) |
| --- | --- | --- | --- |
| **Plausibility / Signal Tally** | `1` High (`L30`), `10` Med, `14` Low, `6` Forced (`20/31 = 65%` Low/Forced) | `2` High (`L30, L31`-L), `3` Med-High, `9` Med, `12` Low, `5` Forced (`17/31 = 55%` Low/Forced) | **`5/31`** edit-cost signal (`z_ed >= +1.5`: `L14, L15, L16, L23, L26`), **`0/31`** combined `z_sc >= +1.5`, **`6/31`** worse than `-1.5σ` (`L01, L03, L17, L18, L21, L31`) |
| **Page 1 (`P1`, L01–L13)** | Mean cost **`2.01`**; `5` Forced (`L03, L04, L05, L08, L13`) | `0` High/Med-High; `2` Forced (`L04, L05`), `6` Low | **`0 / 13`** lines at `z_ed >= +1.5` (best: `L10 +1.31`, `L05 +1.06`) |
| **Page 2 (`NOTES`, L14–L31)** | Mean cost **`1.59`**; only `1` Forced (`L17`) | All `5` High/Med-High lines (`L14, L26, L27, L30, L31`); `3` Forced (`L18, L19, L29`) | **`5 / 18`** lines at `z_ed >= +1.5` (`L14, L15, L16, L23, L26`) + unprompted `L30`/`L31` anchors |
| **Strongest Exclusive Wins** | **`L07`** (*"no puffs ... goddamn no-cure, recoverin'"*), **`L24`** (*"anutter doctor's special"*), **`L29`** (*"in-gasps makes ribs ... a(ll) exhaler!"*) | **`L13`** (*"$194 [round-trip STL↔ORL] ... Transfer XL"*), **`L26–L27`** (*"$99.84, [1]5 June ... in sacks, in bus / puts Wildwood ... 3× Orlando"*) | Unprompted zero-bias recovery of `Hm CRE n mRE` (*home care no/'n' more*), `D-W-m-Y`, `ALPNTE` (*Alupent*), `GDDmnSE`, `L23` (`z_sc = +1.30`), `L16` (`z_ed = +2.30`), `L26` (`z_ed = +2.00`) |

### 1.2 Soft-Anchor Homograph Relief vs. Stubbornly Opaque Anchors (`#66`)
| Anchor (Count) | 1-Sense Fit | 2-Sense / Soft Fit | Best Soft Reading(s) | Verifier Audit |
| --- | ---: | ---: | --- | --- |
| **`PRSE`** (`6×` P1) | `4/6` | **`5–6/6`** | **`price / pairs`** (L09–11) + **`person / press`** (L02–04) | **Cleanest anchor relief**; high homograph collision (`0.0–1.0` ED). |
| **`WLD`** (`13×`) | `5–7/13` | **`11–12/13`** | **`would`** (L04, L05, L06a, L27) + **`world / wallet / Wildwood`** (L06b, L12, L13, L17) | **Strongest structural relief** — independently mirrored by Viterbi (`#69`), which switches `WLD` between `would` and `weld(s)` by POS context. |
| **`nCBE`** (`18×`) | `8–10/18` | **`14–15/18`** | **`"no can be / not be"`** (`7/7 WLD nCBE`, **`L08 nCBE InG` = *"not being"***, `L07`, `L30`) + **`"in cab / crib"`** (`L09–11`, `L13`, `L18`) | **Best soft hypothesis yet** for `nCBE` (especially `WLD nCBE` = *"would not/can't be"* & `nCBE InG` = *"not being"*), **but** still leaves `L03b`, `L04`, `L29` opaque and carries a `1.0–1.5` edit cost on every line. |
| **`RCBRn(S)E`** (`6×`) + `WSREBRnSE` | `3–4/6` | `4/6` (`+1`) | **`recover(s)`** (`ED 1.50`, `B↔V`+`n`) OR **`(our/re) Barnes`** (`ED 1.00`, links `WSREBRnSE`) | Partial relief only; `L02` & `L22` stay stretched; `nCBRTSE` splits from `nCBE`. |
| **`XL*`** (`10×`) | `3–4/10` | `6–7/10` | Ad-hoc per-token (*extra-large, 3 Orlando/oral, transfer/travel, exhaler/seller*) | Local legibility comes **only by destroying `XL`'s proven compositional unity** (`XLRCmSP ↔ nRCmSP`); `TFXLE`, `XDRLX`, `XLYPPIY` fail. |
| **`RCmSP`** (`2×`) | `0–1/2` | **`0–1/2`** | `our camp` (`1.00`) / `RC + Mississippi` (`0.0` on `mSP`) | **Stubbornly opaque** across all 4 passes. |
| **`AL-PRPPIT XLYPPIY`** (`1×` pair) | `0–1/2` | **`0–1/2`** | `all propped/prepped` (`2.50`) + `slippy` (`1.50`) / `XL-yuppie` (`1.0–2.0`) | **Stubbornly opaque** — `Alupent` is `raw ED = 5.0` (vs. exact L14 `ALPNTE`), and nothing explains the shared `PPI` + `2/3` corpus `Y`s + taller `#57` height (`23 vs 18 px`). |

---

## 2. Best Error-Tolerant Human Reading (Lowest-Cost Islands Ranked by Objective Calibration)

Rather than inventing one forced monolithic story for all 31 lines, the evidence supports a **Mixed June 1999 Pocket-Life Reconstruction** (heavily concentrated on `NOTES`, where `#57` proved three distinct composition bursts and `#53` confirmed the June 25 Forest Park Hospital ER slip sat in the same pocket):

### Tier A — Genuinely Low-Cost & Objectively Calibrated Anchors (Converging Across Human Lenses + Unprompted Viterbi)
1. **Box 4–5 Closing Medical / Home-Care Block (`L30–L31`, Consensus #1):**
   - `L30`: `Hm CRE n mRE nCBE   1/2 mUNDDLSE` → ***"Home care 'n' more [not be / nCBE] — 1/2 month[ly] deals/dollars"*** (Viterbi unprompted `home care no more`, `High` in both `#65` & `#67`; directly anchored to 1999 **BJC Home Care Services**).
   - `L31`: `D-W-m[/,-]Y mPL XDRLX` → ***"Day-Week-Month-Year — [mPL XDRLX]"*** (verbatim 1990s ER triage duration selector; right tail `XDRLX` remains opaque, dragging Viterbi `z_sc` to `-1.98`).
2. **Box 1 Opening Asthma Anchor (`L14`, Viterbi `z_ed = +2.03`, `ed = 0.04 vs. 0.41`):**
   - `L14`: `ALPNTE GLSE-SE ERTE` → ***"Alupent [1999 rescue asthma inhaler], goals/glass-es, root/hurt/ER"*** (exact 0-consonant-edit match on `ALPNTE`, confirmed across `#65`, `#67`, `#69`).
3. **Box 3 Numeric & Date/Medical/Trip Pivot (`L23`, `L26`, Viterbi `z_ed = +1.89` & `+2.00`):**
   - `L23` (`z_sc = +1.30`, top combined Viterbi line): `36 mLSE 74 SPRKSE 29 KENOSOLE 175 RTRSE` → ***"36 miles/mails, 74 sparks, 29 console/kerosene, 175 rotors/retirees"*** — undeniably low edit cost (`0.15` vs. `0.34`), yet semantically fragmented across every human genre.
   - `L26` (`z_ed = +2.00`, `ed = 0.19 vs. 0.33`): `99.84,5 ZUNE PLSE nCRSE AORTSE nSKSE nBSE` → **Two equally low-cost human readings collide on the exact same glyphs**:
     - *Trip/Courier (`#65`):* ***"$99.84, [1]5 June [block-`Z` #57 + `J→Z` + actual June 15, 1999 Greyhound departure], plus in-course/car, routes, in sacks, in bus/box."***
     - *Medical/Viterbi (`#67`/`#69`):* ***"$99.84, June 5 / zone — pills/plus in care/increase, aorta(s) 'n' seek 'n' base."***
4. **Box 1 `L16` (`z_ed = +2.30, z_sc = +1.00`, `ed = 0.29 vs. 0.70`):**
   - `L16`: `PNRTRSE ONDRSE WLD nCBE` → ***"printers/partners under(s) would 'n' cab / not be"*** — objectively low edit cost, yet semantically disconnected from both Medical and Orlando narratives!

### Tier B — Compelling Spoken-AAVE Human Islands (Moderate Edit Cost, Inside Noisy-Channel Control Zone `z_ed ∈ [0.07, 1.31]`)
These lines read vividly in Ricky's June 1999 St. Louis voice once realistic slips are allowed, **but `#69`'s calibration warns they do NOT separate statistically from matched Markov controls** (and several admit competing narratives):
- **`L07` (`z_ed = +0.38`):** `(NOPFSE nLSRE nCBE) nTE GDDmnSE nCURE RCBRnE` → *Medical (`#67`, stronger cohesion):* ***"(No puffs, no lesser [not be]) — ain't goddamn no-cure, recoverin'!"*** vs. *Trip (`#65`):* *"(no fuss in LaSalle...) not goddamn in car/care."*
- **`L09–L11` (`z_ed = +0.56..+1.31`):** `(FLRSE/CDnSE/PRTSE PRSE ONDE 71 / ONSDE 74 / ONREDE 75 nCBE)` → *Medical (`#67`):* ***"Flares/conditions/parts — pressure on de 71 / on side 74 / on ready 75"*** (clinically plausible resting pulse/DBP) vs. *Trip (`#65`):* ***"Florissant pass on de 71 [slip from `#74`] / on side 74 / Portage on road 75."***
- **`L12–L13` (`z_ed = -0.36 / +0.36`):** `... SOLE mRDE LUSE TOTE WLD n WLD nCBE / (194 WLD'S nCBE) (TRFXL)` → *Trip (`#65` beats Medical):* ***"...sold/Soulard ... St. Louis, tote [WLD] 'n' [WLD] / ($194 [1999 round-trip Greyhound range] ... Transfer XL)."***
- **`L24` (`z_ed = +0.33`):** `35 GLE CLGSE NUnUTRE DKRSE PSESHLE` → *Medical (`#67`):* ***"35 gal/goal clogs — anutter (another) doctor's special"*** (`TH→T`, `PS↔SP`).
- **`L27` (`z_ed = +0.07`):** `nSREONSE PUTSE WLD nCBE (3 XORL)` → ***"Insurance puts [would not be / Wildwood] (3× Orlando / 3× oral)"*** (`nSREONSE` = *insurance* + `PUTSE` = *puts* converge strongly; `(3 XORL)` bifurcates).
- **`L28` (`z_sc = +1.01`, `z_ed = -0.36`):** `BNMSE NRSE 1n2 nTRLE RCBRnSE nTSRCROnE` → ***"... nurse, 1 'n' 2 natural, recovers/Barnes ..."*** (clean middle phrase; ends opaque).
- **`L29` (`z_ed = +0.92`):** `LSPnSE nGSPSE mKSE RBSE nCBE AU XL'R` → *Medical (`#67` beats `#65`'s `Forced`):* ***"Listen/last-pains, in-gasps makes ribs [hurt] [not be] — a(ll) exhaler!"*** (striking right above `L30 Hm CRE n mRE` + `L31 D-W-m-Y`, though Viterbi `ed = 0.81 vs. 0.92` puts it inside the pareidolia floor).

---

## 3. Where Ambiguity, Pareidolia & Hard Opacity Still Dominate

Even under the most charitable error-tolerant assumptions (homographs + 25–35% illiterate error rate + abrupt topic jumps), **three hard limits remain unshaken**:

1. **The Noisy-Channel Pareidolia Floor (`mean z_ed = +0.06`, `mean z_sc = -0.52`):** `#69`'s 930-control benchmark proves that once 1–2 phonetic slips and 2-sense homographs are allowed, **matched rhotic-AAVE Markov gibberish decodes into equally fluent English at the exact same edit cost** (`0.49` vs. `0.50`). Thus, vivid human readings of `L01–L02, L06, L12, L15, L20, L22, L24–L25, L27, L29` remain **unverifiable plausible interpretations**, not proven plaintexts.
2. **Narrative Non-Uniqueness (Same Line, Two Incompatible Stories):** On `L07`, `L09–L11`, `L26`, and `L27`, **both** the Medical/Asthma lens (`#67`) and the Orlando Trip/Courier lens (`#65`) produce fluent, biographically resonant readings at nearly identical edit budgets (e.g., `L26` `$99.84, [1]5 June ... in sacks, in bus` vs. `$99.84, June 5, pills in care, aorta`; `L27` `3× Orlando` vs. `3× oral`; `L09–11` resting pulse `71/74/75` vs. misremembered routes `#71/#74/#75`). Internal evidence cannot pick one winner over the other.
3. **Eight Unbreakable Opaque Walls (Resistant Across ALL 4 Round 5 Passes):**
   - **Lines:** `L03b` (`TFXLE TCXL nCBE`, `z_sc = -3.27`), **`L04`** (`AL-PRPPIT XLYPPIY`, Forced in `#65` & `#67`), **`L05`** (`nTOSNENTXSE-CRSLE-CITRSE`, Forced in `#65` & `#67`), **`L08`** (`nCBRTSE nCBE InG`, Forced/Low), **`L17`** (`n WLD XLRCmSP NEWLD STS mE XL`, `z_sc = -2.83`), **`L18`** (`DULmT 6 TUNSE nCBEXL`, `z_sc = -2.95`), **`L19`** (`mUNSAISTEN mU NARSE`, Forced/Low), **`L21`** (`SAEOnSE SE nmBSE`, `z_sc = -2.93`), plus **`L31`-right** (`mPL XDRLX`, `z_sc = -1.98`).
   - **Anchors:** `RCmSP`, `AL-PRPPIT XLYPPIY`, `XDRLX`, `TFXLE`, and the global unity of `XL*` remain unbroken even at `ED ≤ 2.75`.

---

## 4. Final Balanced Conclusion (Integrating Rounds 1–5)

Round 5 confirms the exact human-level picture implied by Rounds 1–4's formal Bayesian (`G13`/`G14`, `~75%` combined posterior, continuous real-English fraction `α ∈ [0.06, 0.90]`) and Shannon unicity (`344–597` irreducible bits) results:
- **What an error-tolerant human reading genuinely gives us:** When we stop demanding perfection from a functionally illiterate rhotic St. Louis AAVE writer, **`NOTES` (especially `L14`, `L23`, `L26–L31`) surfaces recognizable real-life fragments** — anchored most firmly around **June 1999 BJC Home Care / Forest Park ER healthcare** (`Hm CRE n mRE`, `D-W-m-Y`, `1/2 mUNDDLSE`, `ALPNTE`, `nSREONSE`, `GDDmnSE`, possibly `AORTSE`, `nGSPSE mKSE RBSE ... AU XL'R`, `NUnUTRE DKRSE PSESHLE`), alongside **possible June 1999 Orlando Greyhound / St. Louis transit echoes** (`$99.84, [1]5 ZUNE`, `HTLSE`, `(3 XORL)`, `(TRFXL)`, `194`, `71/74/75`, `36 mLSE`), plus a plausible 2-sense homograph reading of **`WLD nCBE`** (*"would not/can't be"* / *"[world/wallet/Wildwood] in cab"*).
- **What remains honestly unknowable from the two pages:** More than half the lines (`55%–65%`, especially almost all of `P1` where `0/13` lines beat Markov controls) remain either **indistinguishable from noisy-channel pareidolia (`z_ed = +0.06, z_sc = -0.52`)** or **hard opaque code walls** (`AL-PRPPIT XLYPPIY`, `XLRCmSP`, `nTOSNENTXSE`, `mUNSAISTEN`, `XDRLX`). Whether those opaque/low-signal stretches represent **unrecoverable, severely misspelled real thoughts (`G13`/`G15_coda`)** or **habitual pseudo-writing ritual wrapping sparse real pocket thoughts (`G13`/`G14`)** cannot be resolved without external evidence.
