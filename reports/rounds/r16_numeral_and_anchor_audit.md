# Round 16 Primary-Source 1999 St. Louis Real-World Numeral & Anchor Verification Audit (`r16_numeral_and_anchor_audit.md`)

**Author:** `stlouis-local`  
**Methodology:** Strict zero-speculation verification directly against primary 1999 official government tables (`dor.mo.gov/pdf/rates/1999/apr.txt`, `ftc.gov`, `ssa.gov`), historical St. Louis Bi-State transit rosters (`chicagorailfan.com/bcstlrte.html`), FDA product labeling (`drugs.com/pro/alupent.html`, `pdr.net`), and `alt_scans/fbi_vault_ricky_mccormick_part01.pdf`, paired with exact hypergeometric and Monte Carlo look-elsewhere base-rate tests across all 18 numeric expressions in the corpus.

---

## Executive Summary

- **Headline Verdict — ZERO Specific 1999 St. Louis Numeric Code Matches Above Chance; Only 3 Qualitative Medical/Calendar Anchors Survive Strict Primary-Source Verification:**
  1. **1999 Bi-State MetroBus Routes (`29, 35, 36, 71, 74, 75, 175, 194`) — DECISIVELY FALSIFIED BY BOTH BASE RATE & GEOGRAPHY:** Under the true pre-renumbering **1999 Missouri Bi-State roster** (`47/100` active in `1..100`), only **`3/6`** (`36, 74, 75`) existed under those numbers in 1999 (**exact hypergeometric `P(X ≥ 3) = 0.6021`**; post-2001 `3/6`, `P = 0.7342`; generous any-era `1..200` union `6/8`, `P = 0.1039`; system-wide 1999 estimate `P = 0.595–0.890`). Even more fatally, **`0 / 10`** of the actual 1999 Bi-State bus routes serving Ricky's 4 verified June 1999 St. Louis locations (`#53/#31 Chouteau`, `#30 Soulard`, `#95 Kingshighway`, `#13 Union`, `#52/#59 Dogtown`, `#90 Hampton`, `#4 Natural Bridge`, `#32 MLK`, `#41 Lee`, `#70 Grand`) appear anywhere in the notes!
  2. **`$99.84` Sales-Tax Audit (Official April–June 1999 Missouri DOR Table `apr.txt`) — FAILS EVERY MISSOURI RATE; ORLANDO HOTEL TAX HIT EXPOSED AS LOOK-ELSEWHERE TRAP:** The official June 1999 Missouri Department of Revenue sales tax rate for **St. Louis City (`6.850%`)**, **St. Louis City Food (`3.850%`)**, **St. Charles City (`7.225%`)**, **Unincorporated St. Charles / West Alton (`5.725%`)**, **Unincorporated St. Louis County (`5.975%`)**, and **Florissant/Ferguson (`6.725%`)** ALL fail to divide `$99.84` into any `.00 / .50 / .95 / .99` pre-tax price (errors `$0.05–$0.22`). Although **Orange County FL Hotel Tax (`11.0%` = `6%` sales + `5%` tourist)** yields `$89.95 × 1.11 = $99.84` (`$0.00` error), exact enumeration across all `10,000` amounts `$10.00–$109.99` proves **`23.62%`** (~1 in 4!) of arbitrary random dollar totals hit an exact round pre-tax price across 7 regional tax rates (`3.73%` for one rate alone). Exact June 1999 Greyhound St. Louis → Orlando cash fares are **unverified** in public digital archives (`~$70–$130` comparable era range).
  3. **Medical/SSI Anchors & Exact 1999 Calendar Dates:**
     - **Alupent (`L14 ALPNTE`):** FDA-approved MDI actuation dose is **`0.65 mg`** (`650 mcg`) per puff (nebulizer `5%`, `0.6%`, `0.4%`), but equating `0.65 mg` to `L25 651` (11 lines away, preceding `mTCSE HTLSE`) requires dropping the decimal and inventing a trailing `1` -> **low-specificity coincidence**.
     - **Verified Real 1999 Contextual Anchors (`3`):** (i) **BJC Home Care** (`L30 Hm CRE n mRE`, verified active St. Louis Barnes-Jewish subsidiary in 1999 FTC filings); (ii) **1999 Federal SSI individual max = `$500.00/mo`** (`L30 1/2 mUNDDLSE` -> `$250.00` half-month); and (iii) **ER triage `D-W-M-Y`** (`L31`, verified 1990s ED discharge duration box). Missouri Medicaid 1999 adult Rx copayments (`$1.00–$2.00`) do NOT uniquely match any note numeral.
     - **Exact 1999 Dates (`DOB 06-14-1958`):** `5 ZUNE` (`L26`) = **Saturday, June 5, 1999** (9 days before Ricky's 41st birthday on **Monday, June 14**, 10 days before **Tue–Thu June 15–17** Orlando trip, 17 days before **Tue–Thu June 22–24** Barnes-Jewish ER, 20 days before **Fri June 25** Forest Park ER, 25 days before **Wed June 30** discovery). As calendar years, `71, 74, 75` correspond to Ricky turning **13, 16, and 17** — uncorroborated by any external 1971–1975 St. Louis public record.

---

## 1. 1999 Bi-State Development Agency (MetroBus) St. Louis Route Audit

### 1.1 Route-by-Route Verification Against Historical Bi-State Roster (`chicagorailfan.com/bcstlrte.html`)
Amateur Reddit/online transit theories routinely commit an **anachronism error**, citing *post-2001/2006* MetroBus route numbers (`#35 Rock Road`, `#71 Parker-Patterson`) that operated under *different numbers* (`#32`, `#41`) in June 1999!

| Note Numeral (Line) | 1999 Bi-State Status (`Former` Column) | Post-2001 MetroBus Status (`Recent` Column) | Actual Geographic Corridor | Within 0.5 mi of Ricky's 4 Real 1999 Locations? |
| :---: | :--- | :--- | :--- | :---: |
| **`29`** (`L23`) | **ABSENT** in MO Bi-State roster | **ABSENT** in MO Bi-State roster | None verified in MO 1999 | **NO** |
| **`35`** (`L24`) | **NOT `#35` in 1999** *(Rock Rd. was **`#32`** `Former`!)* | Active (`#35 Rock Road`) | St. Charles Rock Road (North/West Co.) | **NO** |
| **`36`** (`L23`) | **Active (`#36` Larimore / Ferguson; `36X` Bissell Hills)** | Renumbered/split into `#78 Larimore` & `#79 Ferguson` (`36X` disc. `3/14/16`) | Far North St. Louis County (Spanish Lake / Ferguson) | **NO** |
| **`71`** (`L09`) | **NOT `#71` in 1999** *(Parker was **`#41`** `Former`!; old `#71` streetcar disc. `1930`)* | Active (`#71 Parker / Patterson-Lindbergh`) | Far North St. Louis County | **NO** |
| **`74`** (`L10, L23`) | **Active (`#74` Florissant)** | Active (`#74` Florissant) | West Florissant Ave (North City → Ferguson/Florissant) | **NO** *(North corridor only; misses Chouteau, BJH, Forest Park)* |
| **`75`** (`L11`) | **Active (`#75` Lilac-Hanley)** | Discontinued `3/14/2016` | Far North St. Louis County (Lilac–Hanley) | **NO** |
| **`175`** (`L23`) | **ABSENT** in MO Bi-State roster | **ABSENT** in MO Bi-State roster | None verified in MO 1999 | **NO** |
| **`194`** (`L13`) | **Active (`#194` Ashby Rapid / Page; also `132R / 94X`)** | Discontinued `2010` | Page Ave peak express (Mid/West County) | **NO** |

### 1.2 Fatal Geographic Omission: Ricky's 4 Actual June 1999 St. Louis Locations (`0 / 10` Routes Present!)
Checking the real 1999 Bi-State routes serving Ricky McCormick's verified June 1999 hubs directly from `https://www.chicagorailfan.com/bcstlrte.html`:
- **Home / Amoco (`1401 Chouteau Ave`, Clinton-Peabody / LaSalle Park):** `#53` (later `#31`) *Chouteau* & `#30` *Soulard* -> **BOTH ABSENT.**
- **Barnes-Jewish Hospital (`Kingshighway`, June 22–24):** `#95` *Kingshighway* & `#13` *Union* -> **BOTH ABSENT.**
- **Forest Park Hospital (`6150 Oakland Ave`, June 25):** `#52` (later `#59`) *Dogtown (Forest Park)* & `#90` *Hampton* -> **BOTH ABSENT.**
- **Downtown Greyhound Terminal (`1450 N. 13th St.`, June 15–17):** `#4` *Natural Bridge*, `#32` *Wellston–MLK*, `#41` *Lee*, `#70` *Grand* -> **ALL 4 ABSENT.**

### 1.3 Exact Hypergeometric Base-Rate Tests (Zero Statistical Enrichment Under Any Roster!)

| Reference Roster & Range (`N`) | Active Routes (`K`) | Base Rate (`K/N`) | Note Hits (`k/n`) | Exact Hypergeometric `P(X ≥ k)` | Verdict |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Strict 1990s/1999 `Former` MO (`1..100`)** | `47 / 100` | `47.0%` | `3 / 6` (`36, 74, 75`) | **`0.6021`** | **Null (Noise)** |
| **Post-2001 `Recent` MO (`1..100`)** | `54 / 100` | `54.0%` | `3 / 6` (`35, 71, 74`) | **`0.7342`** | **Null (Noise)** |
| **Generous Any-Era Union MO (`1..100`)** | `71 / 100` | `71.0%` | `5 / 6` (`35, 36, 71, 74, 75`) | **`0.4369`** | **Null (Noise)** |
| **Strict 1990s/1999 `Former` MO (`1..200`)** | `70 / 200` | `35.0%` | `4 / 8` (`36, 74, 75, 194`) | **`0.2906`** | **Null (Noise)** |
| **Generous Any-Era Union MO (`1..200`)** | `94 / 200` | `47.0%` | `6 / 8` (`35, 36, 71, 74, 75, 194`) | **`0.1039`** | **Null (NS)** |
| **Bi-State 1999 System-Wide Est. (`65/100`)** | `65 / 100` | `65.0%` | `3 / 6` to `4 / 6` | **`0.6497–0.8896`** | **Null (Noise)** |
| **Bi-State 1999 System-Wide Est. (`120/200`)** | `120 / 200` | `60.0%` | `4 / 8` to `5 / 8` | **`0.5953–0.8311`** | **Null (Noise)** |

---

## 2. 1999 Sales Tax (`$99.84`), Greyhound Fare, Alupent (`0.65 mg`), SSI & Calendar Audit

### 2.1 Exact June 1999 Sales Tax Divisibility for `$99.84` (Official Missouri DOR `apr.txt`)
Source: Official Missouri Department of Revenue *Sales/Use Tax Rate Table, April Through June 1999* (`https://dor.mo.gov/pdf/rates/1999/apr.txt`, `186,270 B`).

| 1999 Jurisdiction (Primary Source) | Exact Tax Rate | Implied Pre-Tax (`$99.84 / (1+r)`) | Closest Retail Price (`.00/.50/.95/.99`) | Taxed Total | Error vs. `$99.84` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **St. Louis City General** (`MO DOR apr.txt`, Code `65000`) | **`6.850%`** | `$93.439` | `$93.50` | `$99.90` | `+$0.06` (**MISS**) |
| **St. Louis City Food** (`MO DOR apr.txt`, Code `65000`) | **`3.850%`** | `$96.139` | `$96.00` | `$99.70` | `-$0.14` (**MISS**) |
| **St. Charles City General** (`MO DOR apr.txt`, Code `64082`) | **`7.225%`** | `$93.113` | `$93.00` | `$99.72` | `-$0.12` (**MISS**) |
| **West Alton / Uninc. St. Charles Co.** (`MO DOR apr.txt`, `78514`) | **`5.725%`** | `$94.434` | `$94.50` | `$99.91` | `+$0.07` (**MISS**) |
| **Unincorporated St. Louis County** (`MO DOR apr.txt`, `00000`) | **`5.975%`** | `$94.211` | `$94.00` | `$99.62` | `-$0.22` (**MISS**) |
| **Florissant / Ferguson** (`MO DOR apr.txt`, `24778 / 23986`) | **`6.725%`** | `$93.549` | `$93.50` | `$99.79` | `-$0.05` (**MISS**) |
| **Orange County, FL General (1999)** | `6.000%` | `$94.189` | `$94.00` | `$99.64` | `-$0.20` (**MISS**) |
| **Orange County, FL Hotel (`6%` sales + `5%` tourist)** | `11.000%` | `$89.946` | **`$89.95`** | **`$99.84`** | **`$0.00` (HIT — see base rate!)** |

**Exact Look-Elsewhere Base-Rate Control (`10,000` Cent-Step Totals `$10.00–$109.99`):**
- Under **St. Louis City `6.850%`** alone: `0.93%` hit an exact `.00` pre-tax price, and `3.73%` hit `.00/.50/.95/.99`.
- Under **ANY of the 7 regional tax rates** (`6.850%, 3.850%, 7.225%, 5.725%, 5.975%, 6.000%, 11.000%`): **`23.62%`** (~1 in 4 arbitrary random dollar totals!) hit an exact `.00/.50/.95/.99` pre-tax price within `±$0.005`! Thus the sole hit (`$89.95 + 11%` Orlando hotel tax) is completely expected under multi-rate look-elsewhere searching (`p ≈ 0.24`), NOT statistical evidence of an Econo Lodge receipt.
- **1999 Greyhound St. Louis → Orlando Fare:** Exact June 1999 cash fare is **not verified** in public digital archives (comparable 1999 multi-state one-way Greyhound fares ran roughly `$70–$130`, so `$99.84` is plausible order-of-magnitude but unverified).

### 2.2 1999 Medical, Pharmacy & SSI Concrete Figures
- **Alupent (metaproterenol sulfate, `L14 ALPNTE`):** Official FDA labeling (`https://www.drugs.com/pro/alupent.html`, `https://www.pdr.net/drug-summary/Metaproterenol-Sulfate-Syrup-metaproterenol-sulfate-1433`) confirms **`0.65 mg` (`650 mcg`) per metered-dose inhaler actuation** and nebulizer strengths of **`5%`**, **`0.6%`**, and **`0.4%`** (`2.5 mL` vials). Equating `0.65 mg` to `L25 651` fails specificity: `L25` sits 11 lines away from `L14`, precedes `mTCSE HTLSE`, and requires dropping `0.` and fabricating a trailing `1`.
- **1999 Federal SSI (`L30 1/2 mUNDDLSE`):** Confirmed exact maximum federal individual SSI benefit effective January 1999 = **`$500.00/month`** (`1.3%` COLA; `https://www.ssa.gov/oact/cola/SSI.html`), making `1/2` month = **`$250.00`**.
- **BJC Home Care (`L30 Hm CRE n mRE`):** Confirmed active non-profit St. Louis subsidiary of BJC Health System (parent of Barnes-Jewish Hospital) providing home health, infusion, and pharmacy services in 1999 (*FTC Staff Advisory Opinion to BJC Health System, Nov. 9, 1999; original FTC URL rotted*; live URL: `https://www.bjchomecare.org/About`).
- **1999 Missouri Medicaid Outpatient Rx Co-Pay:** Nominal **`$1.00–$2.00`** per prescription for non-exempt adults (exempt `$0` for emergency services; `13 CSR 70-20`, `http://www.sos.mo.gov/cmsimages/adrules/csr/previous/13csr/13csr0304/13c70-20.pdf`) — matches no distinctive note numeral.

### 2.3 Exact 1999 Calendar Verification & Biographical Years (`DOB 06-14-1958`)
- **`5 ZUNE` (`L26`):** **Saturday, June 5, 1999** — 9 days before Ricky's 41st birthday (**Monday, June 14, 1999**), 10 days before his **Tuesday–Thursday, June 15–17, 1999** Orlando Greyhound trip, 17 days before **Tuesday–Thursday, June 22–24** Barnes-Jewish ER stay, 20 days before **Friday, June 25** Forest Park ER visit, and 25 days before **Wednesday, June 30, 1999** discovery in West Alton.
- **`71, 74, 75` (`P1 L09–L11`):** As calendar years (`1971, 1974, 1975`), Ricky turned **13, 16, and 17** on June 14 (plausible school-leaving/teenage years, but **0** external St. Louis public records corroborate specific events in 1971, 1974, or 1975).

---

## 3. Master Look-Elsewhere Reality Check Across All 18 Corpus Numerals

| Numeral (Line) | Best 1999 St. Louis Candidate | Primary-Source Verification | Look-Elsewhere Base Rate | Honest Classification |
| :--- | :--- | :--- | :--- | :--- |
| **`1/2`** (`L30`) | Half-month SSI (`$250`) / dosage fraction | Paired directly with `mUNDDLSE` & `Hm CRE n mRE` | High contextual specificity | **Verified Everyday Fraction** |
| **`5` (`5 ZUNE`)** (`L26`) | Saturday, June 5, 1999 (or Zone 5) | Exact calendar match 25 days pre-discovery | Moderate (`1/30` June dates; `ZUNE` leans `zone` 64% in `H63`) | **Plausible Ambiguous Anchor** |
| **`99.84`** (`L26`) | `$99.84` (Orlando `$89.95 + 11%` hotel tax / Greyhound?) | **Fails all 6 MO DOR June 1999 tax rates** (`$0.05–$0.22` err); exact Greyhound fare unverified | **`23.62%`** hit rate across 7 tax rates | **Look-Elsewhere Coincidence** |
| **`36, 74, 75, 194`** (`L10–11, L13, L23`) | 1999 Bi-State North County bus routes | Exist in 1999, but **0/10** of Ricky's actual hubs' routes appear! | **`P = 0.2906–0.8896`** (pure noise!) | **Falsified / Coincidence** |
| **`35, 71`** (`L09, L24`) | Post-2001 MetroBus `#35` / `#71` | **ANACHRONISM:** operated as `#32` and `#41` in 1999! | `P = 0.7342` | **Falsified (Anachronism)** |
| **`29, 175`** (`L23`) | Bi-State routes / I-75 FL | Absent from MO Bi-State roster; `I-75` pre-2002 FL exits falsified (`r2`) | N/A | **Falsified / Opaque** |
| **`71, 74, 75`** (`L09–11`) | Years `1971, 1974, 1975` (ages 13, 16, 17) | Mathematically consistent with `DOB 06-14-1958`, zero external events verified | High (any ascending 3-int run in `60–99`) | **Uncorroborated Speculation** |
| **`651`** (`L25`) | Alupent `0.65 mg` MDI dose | `0.65 mg` verified FDA dose, but 11 lines away & wrong digits (`651`) | High (any 3-digit # matching 2 digits) | **Low-Specificity Coincidence** |
| **`6`, `2`, `3`, `1n2`** (`L18, L22, L27–28`) | Small counts (`6` tens, `2` pts, `3`× oral/Orlando, `1 'n' 2`) | Ordinary 1-digit integers (`0/35` digit `0` across corpus, `H58`) | Universal (`100%`) | **Generic Small Counts** |

---

## 4. Complete Verified Primary-Source URLs (Full Plain Copyable Text)

- Missouri Department of Revenue Official April–June 1999 Sales/Use Tax Rate Table: `https://dor.mo.gov/pdf/rates/1999/apr.txt` (index: `https://dor.mo.gov/taxation/business/tax-types/sales-use/rate-tables/1999/`)
- Historical St. Louis Bi-State / MetroBus Route Roster (`Former` 1990s vs. `Recent` Post-2001): `https://www.chicagorailfan.com/bcstlrte.html`
- Metro Transit St. Louis Current Schedules: `https://www.metrostlouis.org/metrobus-schedule/`
- Alupent (Metaproterenol Sulfate) FDA Prescribing Label (`0.65 mg` MDI, `5%`/`0.6%`/`0.4%` neb): `https://www.drugs.com/pro/alupent.html` and `https://www.pdr.net/drug-summary/Metaproterenol-Sulfate-Syrup-metaproterenol-sulfate-1433`
- BJC Home Care Services (St. Louis) & *FTC Staff Advisory Opinion to BJC Health System* (Nov. 9, 1999; original FTC URL rotted): `https://www.bjchomecare.org/About`
- Missouri Medicaid Pharmacy Copayment Regulation (`13 CSR 70-20`): `http://www.sos.mo.gov/cmsimages/adrules/csr/previous/13csr/13csr0304/13c70-20.pdf`
- SSA Historical SSI Federal Benefit Rate (`$500/mo` in 1999): `https://www.ssa.gov/oact/cola/SSI.html`
- East-West Gateway Council of Governments (Route 74 Florissant Corridor): `https://www.ewgateway.org/wp-content/uploads/2017/08/WFAPlan-Appendices.pdf`
- Maryland Heights Comprehensive Plan (Route 194 Page Ave Limited): `https://www.marylandheights.com/Community%20Development/Comprehensive%20Plan/2021/09%20-%20Maryland%20Park%20Lake%20District.pdf`
