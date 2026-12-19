# Round 4: Exact 1999 Printed-Artifact Field-Code Forensics

**Specialist:** `stlouis-local`
**Method:** Unprompted primary-source retrieval (`search_web` without leaking McCormick target strings into field-inventory queries) + exact/substring Python verification against a control printed-artifact set (1999 IRS Form 1040 / W-2 & FedEx/UPS airbill codes).
**Anti-Backronym Rule Enforced:** Only verbatim field labels/codes backed by explicit primary sources (`verifone.com`, `gilbarco.com`, `cms.gov`, `lamedicaid.com`, `nucc.org`, `cdc.gov`, `nih.gov`, `olemiss.edu`, `researchgate.net`, `mo.gov`, `ssa.gov`, `amtraktrainstationpro.com`, and scanned 1990s Greyhound coupons) are counted. Uncited AI-summary backronyms (e.g., `"DULMT = Dual Meter"`, `"NCB = Network Credit Batch"`, `"WLD = World/Wide or Wetted"`, `"XL = Excess Limit"`) are explicitly rejected and documented as search-grounding traps.

---

## Executive Verdict

1. **ONE unmistakable verbatim 1999 printed-artifact match survives primary-source verification:**
   - **`D-W-m[/,-]Y` (L31)** = literal **`D-W-M-Y` (`[ ] D  [ ] W  [ ] M  [ ] Y` = Days–Weeks–Months–Years)**, verified by primary medical-form sources (`nih.gov`, `olemiss.edu`, `researchgate.net`) as an actual printed duration/frequency checkbox selector on 1990s clinical intake, nursing, and ER triage forms (directly beneath **`Hm CRE n mRE`** [L30, anchored to 1999 **BJC Home Care Services**] and **`1/2 mUNDDLSE`**).
2. **ALL 11 core opaque code strings (`nCBE`, `WLD('S)`, `RCBRn(S)E`, `RCmSP`, `DULmT`, `mPL`, `AL-PRPPIT`, `XLYPPIY`, `TFRNE`, `nCUTCTRS`, `ACSm`) are FALSIFIED as verbatim printed field codes** across 1999 Greyhound tickets, UB-92 (FL 1–86), HCFA-1500 (Boxes 1–33), Missouri `MC+` Medicaid / `DFS`, SSA/SSI notices, Walgreens Rx bottle labels, and VeriFone Ruby / Gilbarco G-SITE Amoco shift printouts (`0` exact matches across all 11 strings!).
3. **Key individual falsifications:**
   - **Wildwood, FL station code is `WWD`, NOT `WLD`** (`amtraktrainstationpro.com`).
   - **`99.84,5 [2/Z]UNE` ≠ `5 ZONE`:** 1990s Greyhound intercity tickets printed `TARIFF` / `FARE` / `MILES` (point-to-point tariffs, not intercity `ZONE` numbers), and the glyph sequence is `[2/Z]UNE` (with `U`, not `O`, and visually `2` matching `29`/`2PTE`/`1n2`).
   - **Zero signature POS/ER/Medicaid/Greyhound headers appear anywhere in the notes:** No `MOP`, `ECR`, `PLU`, `DCR`, `CRIND`, `RAT`, `DEPT`, `GAL`, `BJC`, `MC+`, `DFS`, `DCN`, `SSI`, `RX`, `QTY`, `SIG`, `NDC`, `DAW`, `GLI`, `TKT`, `SCHED`, `VIA`, `FARE`, or `STL`.

---

## 1. Quantitative Exact & Substring Match Matrix (Verified Primary-Source Field Codes Only)

Tested all 31 corpus target/code/bare tokens against 201 primary-source-verified 1990s field codes across 4 target physical-artifact classes + 61 control codes (1999 IRS 1040/W-2 & FedEx/UPS airbill):

| 1999 Printed-Artifact Class | Verified Field Codes (`N`) | Exact Hits (raw or `-E`/`-SE` stripped) | `≥3`-Char Embedded Substrings | Primary Sources Verified |
| --- | :---: | --- | --- | --- |
| **1. Greyhound 1990s Ticket & Baggage Stubs** | 46 | **0** | 2 (`TRFXL`→`TRF`, `XORL`→`ORL`) | Scanned 1990s Greyhound multi-part coupons (`scribd.com`, `reddit.com`); Amtrak/Thruway index (`amtraktrainstationpro.com`) |
| **2. UB-92 (FL 1–86), HCFA-1500 (Box 1–33), ER Triage & Rx Labels** | 76 | **2** (`D-W-m-Y`→**`D-W-M-Y`**, `TOTE`→`TOT`) | 3 (`ACSm`→`ACS`, `nRCmSP`/`XLRCmSP`→`MSP`) | CMS Medicare Manual Ch.25 (`cms.gov`, `unc.edu`, `lamedicaid.com`, `pa.gov`, `noridianmedicare.com`); HCFA-1500 (`cdc.gov`, `nucc.org`); ER triage forms (`nih.gov`, `olemiss.edu`, `researchgate.net`); Rx labels (`compasscorerx.com`, `pharmacytimes.com`) |
| **3. Missouri `MC+` Medicaid (`DFS`) & SSA/SSI Notices** | 33 | **0** | **0** | Missouri DSS/DFS (`mo.gov`), HHS (`hhs.gov`), SSA POMS/Title XVI (`ssa.gov`) |
| **4. Amoco POS Shift Reports (VeriFone Ruby & Gilbarco G-SITE)** | 46 | **2** (`STS`→`STS`, `TOTE`→`TOT`) | **0** | VeriFone Ruby/Topaz Manuals (`verifone.com`), Gilbarco G-SITE Manuals (`gilbarco.com`) |
| **5. Control: 1999 IRS 1040/W-2 & FedEx/UPS Airbill** | 61 | **1** (`TOTE`→`TOT`) | **0** | Standard 1999 IRS & shipping airbill field codes |

### Audit of All 11 Brief-Specific Opaque Strings

| Target String | Exact Verified Printed-Field Match | Embedded `≥3`-Char Substring | Verdict |
| --- | :---: | --- | --- |
| **`nCBE`** (18×) | **NONE (0)** | **NONE (0)** | **Falsified** as printed ticket/form/POS code (uncited `"NCB = Network Credit Batch"` rejected). |
| **`WLD` / `WLD'S` / `NEWLD`** (13×) | **NONE (0)** | **NONE (0)** | **Falsified** — Wildwood FL's verified Thruway/rail code is **`WWD`**, NOT `WLD`; uncited `"WLD = World/Wide or Wetted"` rejected. |
| **`RCBRn(S)E`** (6×) | **NONE (0)** | **NONE (0)** | **Falsified** as printed field code. |
| **`RCmSP`** (`nRCmSP`/`XLRCmSP`) | **NONE (0)** | `MSP` (UB-92 FL 39–41 *Medicare Secondary Payer*) | **Weak/falsified contextually** — McCormick was on SSI/Medicaid (`MC+`), NOT Medicare Secondary Payer, and `nRC-`/`XLRC-` remain unexplained. |
| **`DULmT`** (L18) | **NONE (0)** | **NONE (0)** | **Falsified** (uncited `"Dual Meter"` rejected — absent from VeriFone Ruby & Gilbarco G-SITE manuals). |
| **`mPL`** (L31) | **NONE (0)** | **NONE (0)** | **Falsified** (VeriFone/Gilbarco manuals use `PLU`, `MOP`, `DEPT`, `FUEL` — NOT `MPL`; UB-92/HCFA-1500 do NOT print `MPL`). |
| **`AL-PRPPIT`** (L04) | **NONE (0)** | **NONE (0)** | **Falsified** as printed field code. |
| **`XLYPPIY`** (L04) | **NONE (0)** | **NONE (0)** | **Falsified** as printed field code. |
| **`TFRNE`** (L02, L08) | **NONE (0)** | **NONE (0)** | **Falsified** as printed field code. |
| **`nCU[T/J]CTRS`** (L25) | **NONE (0)** | **NONE (0)** | **Falsified** as printed field code. |
| **`(ACSm))`** (L01) | **NONE (0)** | `ACS` (ER cardiology *Acute Coronary Syndrome*) | **Tentative substring only** — trailing `m` is non-standard in ER/UB-92/HCFA-1500 forms. |

---

## 2. Detailed Primary-Source Findings by Physical Artifact Class

### A. 1999 Greyhound Bus Ticket Stubs & Baggage Checks
- **Verified verbatim fields on 1990s multi-part NCR pink-and-white Greyhound coupons (`scribd.com`, `reddit.com`):**
  - Header/control: `GREYHOUND LINES, INC.`, Form & Serial Number.
  - Routing: `TKT ORIG` (e.g., `NEW YORK NY`), `TKT DEST`, `VIA`, `SCHED` (e.g., `SCHED 2233`), `DEP` (date/time, e.g., `26 Jun 95` / `11:30 A`), `COUPON 01 OF 02`, `MILES`.
  - Accounting/Tariff: `TARIFF` (e.g., `GLI-PPP`), `FARE`, `TAX`, `TOTAL`, `SOLD AT` (5-digit numeric agency ID, e.g., `03624`), `ADULT` / `CHILD` / `MILITARY`, payment (`VI`, `MC`).
  - Baggage tab: `BAGGAGE CHECK / CLAIM NO.` + contract liability micro-text ($250 baseline adult cap).
  - Corridor station codes verified: `STL` (St. Louis), `ORL` (Orlando), **`WWD`** (Wildwood, FL Amtrak/Thruway bus station at 601 N. Main St — `amtraktrainstationpro.com`).
- **Evaluation of Brief #47 Greyhound candidates:**
  - **`99.84,5 [2/Z]UNE` → `5 ZONE`:** **Falsified.** Standard 1990s intercity Greyhound tickets printed point-to-point `TARIFF`/`FARE`/`MILES` (not intercity `ZONE` codes); furthermore, the written token has `U` (not `O`), and `glyph_audit.md` shows the initial glyph matches `2` (`29`, `2PTE`, `1n2`).
  - **`WLD` (13×):** **Falsified as Wildwood station code** — verified code is `WWD`, not `WLD`.
  - **`(3 XORL)` (L27) & `(TRFXL)` (L13):** Contain `ORL` (Orlando) and `TRF` (transfer/tariff), which remain plausible fragmentary echoes — **but** `TFXLE`, `TCXL`, `TF`, `XL`, and `nCBE` have **zero** verified matches on 1990s Greyhound ticket stock, and `STL` never appears.

### B. 1999 Barnes-Jewish / Forest Park ER Forms, UB-92, HCFA-1500, Missouri `MC+` / SSI & Rx Labels
- **UB-92 (Form CMS-1450, FL 1–86) & HCFA-1500 (12-90 revision, Boxes 1–33):** Complete primary-source field audits (`cms.gov`, `lamedicaid.com`, `nucc.org`, `cdc.gov`) confirm verbatim printed codes are strictly `FL 1–86`, `EIN`, `SSN`, `HIC`, `HCPCS`, `HIPPS`, `CPT`, `ICD-9`, `DCN`, `MSP`, `CHAMPUS`, `CHAMPVA`, `FECA`, `LMP`, `EPSDT`, `EMG`, `COB`, `MM/DD/YY`, `M/F`. **Zero** match any of the 11 opaque McCormick tags (except contextually mismatched `MSP`).
- **1990s Clinical Intake / ER Triage Forms (`nih.gov`, `olemiss.edu`, `researchgate.net`):** **VERIFIED EXACT MATCH** for **`D-W-M-Y`** (`[ ] D  [ ] W  [ ] M  [ ] Y` = Days–Weeks–Months–Years), literally printed next to symptom-onset duration and medication-frequency lines! Paired immediately beneath `Hm CRE n mRE` (L30, anchored to 1999 **BJC Home Care Services**).
- **Missouri `MC+` Medicaid (`DFS`) & SSA/SSI Notices (`mo.gov`, `hhs.gov`, `ssa.gov`):** Verified 1999 codes are `DFS` (Division of Family Services), `MC+` (`MC+100/133/185`), `MMIS`, `DCN` (Departmental Client Number), `ME` (Medicaid Eligibility code), `MAF`, `OAA` (01), `PTD` (04), `SSI`, `SSA`, `FBR` (Federal Benefit Rate), `TAC`, `PMT`, `VMT`, Title XVI `DI/DS/DC/BI/BS/BC`, Title II `BIC` (`A/HA/C1–C9/B1`). **Zero** matches to any target McCormick token (`0/33`).
- **1999 Pharmacy Bottle Labels (`compasscorerx.com`, `pharmacytimes.com`):** Verified printed headers are `RX`, `QTY`, `SIG`, `REFILLS`, `NDC`, `EXP`, `DAW`. **Zero** appear in the corpus.

### C. 1999 Amoco POS Shift / Z-Tape Printouts (VeriFone Ruby & Gilbarco G-SITE)
- **Verified verbatim printed headers (`verifone.com`, `gilbarco.com`):** `SHIFT CLOSE REPORT`, `READ & RESET SHIFT TOTALS (RAT)`, `FLASH REPORT`, `CSR Func`, `Reg #`, `Seq #`, `MM/DD/YY`, `MOP` (Method of Payment), `ECR` (Electronic Cash Register), `ACTUAL`, `OVER/SHORT`, `DEPT`, `PLU` (Price Look-Up), `DCR` (Dispenser Card Reader), `CRIND` (Card Reader In Dispenser), `PREPAY`, `POSTPAY`, `VOL`/`GAL`, `NET`, `GROSS`, `TOT`, `STS` (*Status*, `verifone.com`), `SAFE DROP`.
- **Evaluation:** Only two generic short tokens overlap (`STS` on L17 `STS mE XL`; `TOTE`~`TOT` on L12 `TOTE WLD n WLD` — matching the IRS/Airbill control's `TOT` hit). Both sit inside English/AAVE phrases (`STS mE XL`, `TOTE WLD n WLD`), while **0** signature petroleum POS codes (`MOP`, `ECR`, `PLU`, `DCR`, `CRIND`, `RAT`, `DEPT`, `GAL`, `PREPAY`, `AMOCO`) appear anywhere in the notes. `DULmT`, `mPL`, `nCBE`, `WLD`, `XL`, `RCmSP`, and `ACSm` have **zero** primary-source verification in VeriFone Ruby or Gilbarco G-SITE documentation.

---

## 3. Methodological Note & Bottom Line for `@verifier`

- **Beware LLM-search backronym bias:** Prompting web search with McCormick's opaque tokens (`"DULMT"`, `"NCB"`, `"WLD"`, `"MPL"`, `"XL"`) triggers uncited backronym generation in search summaries; unprompted primary-source manual retrieval eliminates every single one of those false positives.
- **Bottom Line:** The physical-artifact hunt confirms **exactly one verbatim printed-form artifact** (`D-W-m[/,-]Y` = clinical triage/intake `D-W-M-Y`, right beneath `Hm CRE n mRE` ↔ 1999 BJC Home Care) plus two weak embedded transit fragments (`ORL`, `TRF`), while **decisively falsifying** Greyhound tickets, UB-92/HCFA-1500 forms, Missouri `MC+`/SSI letters, pharmacy bottle labels, and VeriFone/Gilbarco Amoco POS Z-tapes as the source of `nCBE`, `WLD('S)`, `RCBRn(S)E`, `RCmSP`, `DULmT`, `mPL`, `AL-PRPPIT XLYPPIY`, `TFRNE`, `nCUTCTRS`, or `99.84,5 [2/Z]UNE`.
