# Round 14 Actionable FOIA / Missouri Sunshine Law Forensic Package & 2011–2026 Secondary Alternate-Scan Audit (`r14_foia_and_archival_leads.md`)

**Author:** `stlouis-local`  
**Scope:** (1) Exhaustive secondary 2011–2026 alternate-scan, documentary, and MuckRock/law-enforcement archive hunt beyond our 17 verified assets in `alt_scans/` and `alt_scans_press/`; (2) complete primary-source verification of every official case, lab, and inmate identifier directly from `fbi_vault_ricky_mccormick_part01.pdf` (11 pp.), Major Case Squad Report `#318`, and Christopher Tritto's June 2012 *Riverfront Times* print PDF; and (3) ready-to-file, legally grounded **Federal FOIA (`5 U.S.C. § 552`)** and **Missouri Sunshine Law (`RSMo Chapter 610` / `COR 2`)** request templates specifically engineered to break our **`344–597`-bit Shannon unicity ceiling (`H42`/`H63`)** and resolve **external writer attribution (`H46`/`H61`)**.

---

## 1. Secondary 2011–2026 Alternate-Scan, Documentary & FOIA Hunt

### 1.1 Major Case Squad of Greater St. Louis Report `#318` Audit (New Web Source Tested & Debunked as Independent Scan)
We located and audited the official **Major Case Squad of Greater St. Louis** archive page for this homicide:
- Page URL: `https://majorcasesquadstl.org/investigations/1999/report-318/`
- 1965–2017 Master Archive PDF: `https://majorcasesquadstl.squarespace.com/s/1965-2017-MCS-Investigations-Archive.pdf`

Direct inspection revealed three hosted images under `/media/original_images/`:
1. **`https://majorcasesquadstl.org/media/original_images/McCormick-Cipher-Page-One.jpg`** (served as WebP): `1280×1019 RGB`, `77,996 B`, `SHA-256 = fb7e98d13af6b513...`, mean chroma `0.2`. Direct visual & Laplacian sharpness audit against our `Q = 6.67` raw March 2011 FBI master (`fbi_2011_raw_p1_1225x1584.jpg`, cropped to `y < 888`) proves it is a **cropped, `4.0×` softer (`lap = 446.0` vs. `1765.5`) re-encoded derivative of the exact same March 29, 2011 FBI B&W master** (identical circled `(P1)`, dual vertical rules, and pure white `255.00` lower margin).
2. **`https://majorcasesquadstl.org/media/original_images/McCormick-Cipher-Page-2.jpg`** (served as WebP): `1280×1170 RGB`, `124,884 B`, `SHA-256 = 9eaa92ad7d705499...`, mean chroma `0.3`. Direct visual & Laplacian audit proves it is a **cropped, `17.9×` softer (`lap = 239.2` vs. `4286.6`) derivative of the exact same March 29, 2011 FBI B&W master** (identical right-side black smudge and top notches).
3. **`https://majorcasesquadstl.org/media/original_images/Ricky-McCormick-.jpg`**: `289×329 RGB`, `14,632 B`, `SHA-256 = 8bc0c20ff658ddb4...` (standard mugshot portrait).

**Verdict:** Even the Major Case Squad's own official Report `#318` archive republishes softer derivatives of the 2011 FBI web scans; zero new pixel data exists there, so no duplicate files were added to `alt_scans_press/`.

### 1.2 MuckRock, Documentaries (*The UnXplained*, *Unsolved Mysteries*, *Brad Meltzer*), *FBI Law Enforcement Bulletin* & Local St. Louis Archives
- **MuckRock (`https://www.muckrock.com`):** Domain search for `"Ricky McCormick"` returned **0 indexed FOIA requests or releases** on MuckRock. The sole public FOIA release remains the 11-page **FBI Vault** file (`https://vault.fbi.gov/ricky-mccormick`, mirrored byte-identically on Internet Archive at `https://archive.org/details/RickyMcCormickFBI`).
- **TV Documentaries & *FBI Law Enforcement Bulletin* (2011–2026):** Searches across *The UnXplained* (History Channel), *Brad Meltzer's Decoded*, *Unsolved Mysteries*, and *FBI Law Enforcement Bulletin* turned up **zero publicly released color photographs, reverse-side scans, or additional pocket sheets** beyond the 17 verified assets already archived in `alt_scans/` (`3.3 MB`) and `alt_scans_press/` (`1.7 MB`).
- **Bottom-Line Provenance Ceiling:** Across **every** public federal, state, local, broadcast, print, book, and community repository searched in Rounds 11–14, the highest-fidelity public visual assets remain strictly:
  1. `alt_scans/fbi_2011_raw_p1_1225x1584.jpg` (`280,718 B`, `150 DPI`, `Q = 6.67`) & `alt_scans/fbi_2011_raw_notes_1224x1584.jpg` (`493,058 B`, `150 DPI`, `Q = 6.67`) — March 29, 2011 FBI web masters; and
  2. `alt_scans_press/cnn_2011_t1larg_notes_quantico.jpg` (`640×360 RGB`, `84,047 B`) & `alt_scans_press/fox5_2011_notes_smudge_pan.png` (`640×480 RGB`) — April 2011 Quantico camera shots of the CRRU's cleaner, un-clipped continuous-tone printout of `NOTES`.

---

## 2. Verified Primary-Source Record Identifiers (Zero Unverified Docket Numbers)

Every identifier below was verified directly from our downloaded 11-page `alt_scans/fbi_vault_ricky_mccormick_part01.pdf`, the live Major Case Squad Report `#318` page, or Christopher Tritto's June 14–20, 2012 *Riverfront Times* print-edition PDF (`https://christophertritto.com/wp-content/uploads/2011/12/rft-code-dead-mccormick-pdf.pdf`):

| Record / Entity | Verified Exact Identifier | Exact Primary Source & Citation |
| :--- | :--- | :--- |
| **Victim Legal Name & DOB** | `McCormick, Ricky C.` (`M/B`, `DOB 06-14-1958`, age 41 at death) | `fbi_vault_ricky_mccormick_part01.pdf`, pp. 10–11 (Nov. 14, 2001 St. Charles County Sheriff letter) |
| **Discovery Date, Time & Location** | `06/30/1999`, `~1:12 p.m.`, `14000 block of Highway 94 North near West Alton, MO` (spotted from `Route 367`; estimated dead `3–5 days`; Sheriff letter p. 10 notes *"Because of the wound to the neck, it is surmised that he was killed by a cut to his throat"*) | `fbi_vault_ricky_mccormick_part01.pdf`, pp. 10–11; `https://majorcasesquadstl.org/investigations/1999/report-318/` |
| **St. Charles County Sheriff Report / Case No.** | **`99-4337`** *(Note: FBI typist misprinted `99-4377` on p. 1 only; Sheriff's original letterhead p. 10 and FBI Lab pp. 3, 5, 7, 9 all confirm **`99-4337`** — cite both in FOIA requests!)* | `fbi_vault_ricky_mccormick_part01.pdf`, pp. 1, 3, 5, 7, 9, 10 |
| **Major Case Squad Activation** | **Major Case Squad of Greater St. Louis Report `#318`** (activated `06/30/1999` at request of St. Charles County Sheriff's Dept.) | `https://majorcasesquadstl.org/investigations/1999/report-318/` |
| **FBI Lab Submission #1 (2001–2002)** | **`011120026`** (Nov. 26, 2001 9/11 delay notice, p. 9; p. 11) & **`011126008 LQ`** (specimens received `Nov. 13, 2001`; RRAU Report dated `March 12, 2002`, pp. 7–8; initialed `DBO:klp (3)` = Dan B. Olson; handwritten note p. 7: *"CASE DOCUMENTS MAINTAINED IN RRAU"*) | `fbi_vault_ricky_mccormick_part01.pdf`, pp. 7–11 |
| **FBI Lab 2001 Specimen Catalog** | **`Q1`**: Facsimile copies of 2 pocket pages; **`Q2`**: **Color photographs / color prints** of the 2 pocket pages (UNRELEASED); **`Q3`**: Original documents (2 pages in 2001) | `fbi_vault_ricky_mccormick_part01.pdf`, p. 7 & pp. 10–11 |
| **FBI Lab Resubmission #2 (2008–2010)** | **`081215003 PF`** (resubmitted `Dec. 9, 2008` from `101 Sheriff Dierker Court, O'Fallon, MO 63366`; received `Dec. 15, 2008`, pp. 5–6). Sub-reports: **`081215003 PF HB`** (QDU Report, `Aug. 4, 2009`, pp. 3–4, received in QDU `Mar. 18, 2009`) & **`081215003 PF AAQ`** (CRRU Report, `Dec. 20, 2010`, pp. 1–2) | `fbi_vault_ricky_mccormick_part01.pdf`, pp. 1–6 |
| **FBI Lab 2008–2010 Expanded `Q3` Inventory** | **`Q3`: "Six various documents (Item # 13, 14, 16, & 35)"** (CRRU pp. 1, 5) / **"Seven various documents (Item # 13, 14, 16, & 35)"** (QDU p. 3) — **4–5 unreleased case/pocket documents!** QDU p. 4 explicitly notes: ***"Additional assessments and observations have been made regarding the submitted specimens and recorded for possible future comparisons. ... Digital records of Q3 are retained."*** CRRU p. 2 states: ***"The submitted documents will be retained by the Cryptanalysis and Racketeering Records Unit."*** | `fbi_vault_ricky_mccormick_part01.pdf`, pp. 1–5 |
| **FBI Vault FOIA Release** | `Ricky McCormick Part 01 -Final.PDF` (`11 pp.`, `461,101 B`; cites exemptions `b6`, `b7C`, `b7A` on FBI Case ID No. and examiner names) | `https://vault.fbi.gov/ricky-mccormick` |
| **MO Dept. of Corrections Inmate ID** | **Missouri DOC State Inmate `#503506`** — arrested `November 1992` (St. Louis City, 1st-degree sexual abuse); evaluated by Dr. Michael Armour (St. Louis State Hospital); pleaded guilty `September 1, 1993`; served `13 months` at **Farmington Correctional Center** before conditional release | Christopher Tritto, *Riverfront Times* "Code Dead" (June 14–20, 2012), `https://christophertritto.com/wp-content/uploads/2011/12/rft-code-dead-mccormick-pdf.pdf` |
| **1992 St. Louis 22nd Judicial Circuit Court Docket No.** | **Not published in open web indices** *(do NOT guess!)* — retrieve directly from the 22nd Judicial Circuit Clerk (`stlcircuitclerk@courts.mo.gov` / Missouri Case.net pre-2000 archive) using verified name `Ricky C. McCormick`, `DOB 06-14-1958`, arrest `Nov. 1992`, plea `Sept. 1, 1993` | `https://www.stlcitycircuitcourt.com/how_do_i/request_public_records.php` |

---

## 3. Forensic Evidence Priority Matrix (Targeted at Breaking `H42` & Resolving `H46`)

| Priority | Target Record | Holding Agency | Scientific Barrier Solved | Legal Lever & Expected Friction |
| :---: | :--- | :--- | :--- | :--- |
| **P1 (Highest)** | **4–5 Unreleased `Q3` Documents (`Item # 13, 14, 16, & 35`)** + **QDU Digital Records (`081215003 PF HB`)** | FBI Laboratory (CRRU & QDU, Quantico) via FBI RIDS FOIPA | **Directly attacks `H42`/`H63` (`344–597` bits / `4–13` page unicity ceiling):** 4–5 additional pages of McCormick handwriting could raise cross-page vocabulary overlap (`Ov3`) and break the unicity wall or confirm `G14_wordshaped` across `6–7` sheets! | `5 U.S.C. § 552` + segregability `§ 552(b)`; challenge stale 27-year `(b)(7)(A)` claim where no enforcement proceeding is reasonably anticipated; attach proof of death (`DOB 06-14-1958`, died `06/1999`) for `(b)(7)(C)`. |
| **P1 (Highest)** | **Known 1992–1993 Ricky McCormick Handwriting Exemplars** (guilty plea signature, pro se/intake forms, commissary slips, non-medical DOC records) | 22nd Judicial Circuit Court (St. Louis City) & MO Dept. of Corrections (`#503506`) | **Directly resolves `H46` (External Writer Attribution):** Applying `H61`'s `24×24` diagnostic allograph NCC test (`Є, m, n, S`, slant, `W/H`) to known 1992–1993 signatures/writing proves whether Ricky himself penned `P1`/`NOTES`! | **High release odds:** Court pleadings are open under **Missouri Court Operating Rule 2 (`COR 2`)**; non-medical MO DOC offender records are designated **public records** under **`RSMo § 217.075.1`** (explicitly exclude closed medical records under `§ 217.075.1(1)`!). |
| **P2 (High)** | **High-DPI Color Scans of `Q2` (Color Prints of `P1` & `NOTES`)** + **CRRU Un-Clipped Continuous-Tone Prints** (shown on CNN/Fox 5 April 2011) | FBI Laboratory (CRRU) & St. Charles County Police Dept. | **Resolves paper/ink forensics (`H57`/`H59`) & remaining smudge/overwrite sites (`H56`):** Recovers true paper stock, ballpoint/pencil medium, ink bleed/re-inking on `L28 BNMSE`, and faint margin/crease detail lost in the 2011 B&W web crush. | **Strongest public-domain waiver argument:** FBI already publicly released B&W scans of both pages (`Q1`) in March 2011 soliciting public decoding; withholding the color/continuous-tone versions of those exact two pages has zero plausible `(b)(7)(A)` interference! |
| **P3 (Medium)** | **St. Charles County Incident Report (`99-4337`), Pocket Inventory List, Chain-of-Custody Log & Inactive Status Determination** | St. Charles County Police Dept. *(2015 successor to Sheriff for criminal investigations!)* | Establishes exact item mapping of `Items #13, 14, 16, & 35` (e.g., whether June 25 Forest Park ER discharge slip or Barnes-Jewish paperwork was among the 6–7 `Q3` docs!) and verifies pocket placement (`P1` vs. `NOTES`). | **Incident report is open by statute (`RSMo § 610.100.2`)**; challenge closure of investigative report under **`RSMo § 610.100.1(3)(b)`** (*"ten years after the commission of the offense, whichever date earliest occurs"* — now 27 years elapsed!). Fallback: circuit-court balancing petition under **`RSMo § 610.100.5`**. |
| **P4 (Supplemental)** | **Autopsy / External Examination Summary & Non-Graphic Cause-of-Death Determination** | St. Charles County Office of the Regional Medical Examiner | Reconciles Sheriff's Nov. 14, 2001 *"cut to his throat"* surmise (`fbi_vault` p. 10) vs. press reports of *"undetermined"* cause of death; confirms clothing/pocket inventory on arrival at St. Louis County Morgue (`6059 N. Hanley Rd., Berkeley, MO`). | Governed by **`RSMo § 58.740`** (charter-county medical examiner records) & **`RSMo Chapter 610`**. Note: office policy (*prior DocumentCenter PDF URL removed; live contact `MedicalExaminer@sccmo.org` / `636-949-1878` & County FAQ `https://www.sccmo.org/Faq.aspx?QID=94`*) restricts routine autopsy copies to next-of-kin (`$20` fee), so non-family requesters should limit requests to administrative/public cause-of-death determinations and explicitly waive graphic photographs. |

---

## 4. Ready-to-File Request Templates (Legally Grounded & Verified)

### Template A — Federal FOIA Request to FBI RIDS (`5 U.S.C. § 552`)
- **Online Portal (Preferred):** `https://efoia.fbi.gov` (instructions: `https://www.fbi.gov/how-we-can-help-you/more-fbi-services-and-information/freedom-of-information-privacy-act/requesting-fbi-records`)
- **Mailing Address:**  
  Federal Bureau of Investigation  
  Attn: Record/Information Dissemination Section (Initial Processing Operations Unit / FOI/PA)  
  200 Constitution Drive, Winchester, VA 22602

```text
Subject: Freedom of Information Act Request — Ricky C. McCormick (Deceased; DOB 06-14-1958)
         FBI Lab Nos. 011120026, 011126008 LQ, 081215003 PF / 081215003 PF HB / 081215003 PF AAQ
         St. Charles County Sheriff Case No. 99-4337 (also cited as 99-4377 on 12/20/2010 Lab Report)

Dear FOIA Officer:

Pursuant to the Freedom of Information Act, 5 U.S.C. § 552, I request electronic copies (highest available resolution, native color PDF/TIFF/PNG) of the following agency records concerning the June 30, 1999 death investigation of Ricky C. McCormick (M/B, DOB 06-14-1958; deceased June 1999, confirmed in FBI Vault release "Ricky McCormick Part 01"):

1. Uncompressed / high-DPI digital color scans of Specimen Q2 ("Color photographs of Q1 [two pages found on June 30, 1999 in the trouser pocket of the deceased victim, Ricky McCormick]"), cataloged in FBI Laboratory Report No. 011126008 LQ (March 12, 2002, p. 1).
2. Uncompressed / high-DPI digital scans of the un-thresholded continuous-tone working prints of both notes held by the Cryptanalysis and Racketeering Records Unit (CRRU) and filmed on camera by CNN Newsroom (April 9, 2011) and WTTG Fox 5 DC (April 4, 2011).
3. Digital scans of the remaining four to five unreleased handwritten/printed documents included within Specimen Q3 ("Six various documents [Item # 13, 14, 16, & 35]" per CRRU Report No. 081215003 PF AAQ, Dec. 20, 2010; "Seven various documents [Item # 13, 14, 16, & 35]" per QDU Report No. 081215003 PF HB, Aug. 4, 2009), together with the retained "Digital records of Q3" and QDU bench notes referenced on page 2 of Report No. 081215003 PF HB ("Additional assessments and observations have been made regarding the submitted specimens and recorded for possible future comparisons").
4. Any non-exempt evidence inventory or itemization sheet identifying the individual items numbered #13, #14, #16, and #35.

Exemption & Segregability Notes:
- Exemption 7(A) (5 U.S.C. § 552(b)(7)(A)): This death occurred nearly 27 years ago (June 1999). Furthermore, on March 29, 2011, the FBI publicly released monochrome scans of the two Q1 notes specifically soliciting public cryptanalytic assistance. Releasing color or continuous-tone versions of those already-public sheets—and segregable handwriting specimens from Q3—cannot reasonably be expected to interfere with any active or reasonably anticipated enforcement proceeding.
- Exemption 7(C) (5 U.S.C. § 552(b)(7)(C)): Ricky C. McCormick is deceased (June 1999, established on pp. 7 and 10 of the FBI's own Vault release, satisfying proof-of-death evaluation under Schrecker v. DOJ). I expressly DO NOT seek any crime-scene photographs, autopsy photographs, or third-party personal identifying information (names/phone numbers of living witnesses or examiners), eliminating any survivor privacy concern under NARA v. Favish, 541 U.S. 157 (2004).
- Segregability (5 U.S.C. § 552(b)): If any portion of a responsive record is deemed exempt, please release all reasonably segregable non-exempt portions and provide a specific exemption justification for each redaction.

Please deliver responsive files electronically via eFOIPA. I agree to pay up to $25.00 in standard duplication fees and request notification prior to incurring charges above that threshold.

Sincerely,
[Requester Name, Email, Mailing Address, Phone]
```

---

### Template B — Missouri Sunshine Law Request to St. Charles County Police Department (`RSMo Chapter 610`)
- **Important Local Jurisdiction Note:** Effective **January 1, 2015**, St. Charles County transitioned all patrol and criminal investigation duties (and historical investigative files) from the elected **St. Charles County Sheriff's Department** to the **St. Charles County Police Department** at the same headquarters (`101 Sheriff Dierker Court, O'Fallon, MO 63366`; phone `636-949-3000`; online County Record Request Form: `https://sccmo.org/FormCenter/County-Registrar-Office-13/Record-Request-Form-58`; FAQ: `https://www.sccmo.org/Faq.aspx?QID=94`). Submit to the **St. Charles County Police Department Custodian of Records** (NOT the Sheriff's courthouse civil-process office!).

```text
Subject: Missouri Sunshine Law Request (RSMo Chapter 610) — Case No. 99-4337 / MCS Report #318
         Decedent: Ricky C. McCormick (DOB 06-14-1958; Found June 30, 1999, West Alton, MO)

To: Custodian of Records, St. Charles County Police Department
    101 Sheriff Dierker Court, O'Fallon, MO 63366

Dear Custodian of Records:

Pursuant to the Missouri Sunshine Law, RSMo Chapter 610 (including RSMo §§ 610.023, 610.026, and 610.100), I request electronic copies of the following public records regarding St. Charles County Sheriff's Department Report No. 99-4337 (also investigated under Major Case Squad of Greater St. Louis Report #318, June 30, 1999; decedent Ricky C. McCormick, DOB 06-14-1958):

1. The initial Incident Report for Report No. 99-4337 (open public record under RSMo § 610.100.2).
2. Written confirmation of whether Investigation No. 99-4337 is currently classified as "active" or "inactive" under RSMo § 610.100.1(3) (noting RSMo § 610.100.1(3)(b): expiration of statute of limitations "or ten years after the commission of the offense, whichever date earliest occurs"—nearly 27 years having elapsed since June 1999).
3. If inactive (or to the extent segregable under RSMo § 610.024):
   (a) The evidence/property inventory listing all items seized from Mr. McCormick's clothing/pockets and identifying the items designated "Item # 13, 14, 16, & 35" submitted to the FBI Laboratory (Lab Nos. 011126008 LQ and 081215003 PF);
   (b) High-resolution color scans of the original color photographs ("Q2") transmitted to the FBI Laboratory on November 14, 2001, and copies of any additional non-graphic handwritten/printed pocket documents within Items #13, #14, #16, and #35 (including any June 1999 Barnes-Jewish Hospital or Forest Park Hospital ER discharge slips);
   (c) Any non-exempt chain-of-custody logs documenting the 2001 and December 9, 2008 FBI submissions.

I expressly DO NOT request crime-scene or post-mortem photographs of the decedent, nor social security numbers or contact details of living witnesses. Pursuant to RSMo § 610.023.3, please respond within three (3) business days. If any record is withheld, please cite the specific statutory subsection authorizing closure (RSMo § 610.023.4) and separate non-exempt material (RSMo § 610.024). Please advise in advance if copying/research fees under RSMo § 610.026 will exceed $25.00.

Sincerely,
[Requester Name, Email, Mailing Address, Phone]
```

*(Note on St. Charles County Regional Medical Examiner: If seeking non-graphic administrative/cause-of-death records, send a separate brief request under `RSMo § 58.740` & `Chapter 610` to `MedicalExaminer@sccmo.org` — Office of the Regional Medical Examiner, 1650 Boone's Lick Road, St. Charles, MO 63301; `636-949-1878`; County Records FAQ: `https://www.sccmo.org/Faq.aspx?QID=94` [prior DocumentCenter PDF URL removed].)*

---

### Template C — Known Handwriting Exemplar Requests (`H46` Writer-Attribution Test)

#### C1. 22nd Judicial Circuit Court of the City of St. Louis (`COR 2` — Highest Success Probability)
- **Official Public Records Page:** `https://www.stlcitycircuitcourt.com/how_do_i/request_public_records.php`
- **Certified Copies Clerk Email:** `stlcircuitclerk@courts.mo.gov` *(Media/Sunshine inquiries: `joel.currier@courts.mo.gov`)*
- **Physical Address:** Circuit Clerk, 22nd Judicial Circuit Court, Civil Courts Building (3rd Floor), 10 North Tucker Boulevard, St. Louis, MO 63101 (`314-622-4500`).

```text
Subject: Missouri Court Operating Rule 2 (COR 2) Public Court File Request — Ricky C. McCormick (DOB 06-14-1958; 1992–1993 Criminal Case)

To: Office of the Circuit Clerk, 22nd Judicial Circuit Court (stlcircuitclerk@courts.mo.gov)

Dear Clerk:

Pursuant to Missouri Supreme Court Operating Rule 2 (COR 2), I request non-certified electronic copies of publicly accessible pleadings and filings from the 1992–1993 City of St. Louis criminal proceeding involving:

- Defendant: Ricky C. McCormick (DOB: 06-14-1958; MO DOC Inmate #503506)
- Approximate Dates: Arrested November 1992 (first-degree sexual abuse); pleaded guilty September 1, 1993; sentenced to Missouri Department of Corrections (Farmington Correctional Center).

Specifically, I request:
1. The case docket sheet (with official case number);
2. Any publicly filed guilty-plea petition, waiver of rights, recognizance/bond forms, or pro se letters/motions bearing the handwritten signature or hand printing of Ricky C. McCormick.

I understand that victim-identifying information and any sealed psychiatric/mental-health evaluation reports (e.g., competency exam) are confidential and excluded from public access under COR 2 and Missouri law; please redact or omit any confidential portions accordingly. Please advise of the case number and copy fee so I may remit payment promptly.

Sincerely,
[Requester Name, Email, Mailing Address, Phone]
```

#### C2. Missouri Department of Corrections (`RSMo § 217.075` & `Chapter 610` — State Inmate `#503506`)
- **Official Sunshine Law Page:** `https://doc.mo.gov/media-center/sunshine-law`
- **Custodian Email:** `OD.SunshineRequest@doc.mo.gov`
- **Mailing Address:** Missouri Department of Corrections, Office of the Director / Custodian of Records, 2729 Plaza Drive (P.O. Box 236), Jefferson City, MO 65102 (`573-751-2389`).

```text
Subject: Missouri Sunshine Law Request (RSMo Chapter 610 & § 217.075) — Offender Records of Deceased Former Inmate Ricky C. McCormick (DOC #503506; DOB 06-14-1958)

To: Custodian of Records, Office of the Director, Missouri Department of Corrections (OD.SunshineRequest@doc.mo.gov)

Dear Custodian of Records:

Pursuant to the Missouri Sunshine Law (RSMo Chapter 610) and RSMo § 217.075.1—which designates offender records maintained by the Department as public records except personal medical history (§ 217.075.1(1)), records closed by law (§ 217.075.1(2)), and institutional security reports (§ 217.075.1(3))—I request electronic copies of non-exempt, non-medical archived records from the offender file of deceased former inmate:

- Name: Ricky C. McCormick | MO DOC ID: #503506 | DOB: 06-14-1958 | Deceased: June 1999 (St. Charles County, MO)
- Facility / Period: Farmington Correctional Center (~September 1993 – October 1994, 13 months served prior to conditional release).

Specifically, I request copies of any retained non-medical, non-security intake, property, educational, grievance, or release acknowledgement forms containing Mr. McCormick's handwriting or hand printing (for scholarly forensic paleographic comparison against the FBI's publicly released 1999 Ricky McCormick notes). I expressly exclude all personal medical/mental-health records (§ 217.075.1(1)) and institutional security reports (§ 217.075.1(3)). Please respond within three (3) business days per RSMo § 610.023.3 and advise if fees under RSMo § 610.026 exceed $25.00.

Sincerely,
[Requester Name, Email, Mailing Address, Phone]
```

---

## 5. Complete Verified Source URL Index (Full Plain Copyable Text)

- FBI Vault (Ricky McCormick Part 01, 11 pp.): `https://vault.fbi.gov/ricky-mccormick`
- Internet Archive Mirror of FBI Vault PDF: `https://archive.org/details/RickyMcCormickFBI`
- FBI eFOIPA Electronic Portal: `https://efoia.fbi.gov`
- FBI FOIA Request Instructions: `https://www.fbi.gov/how-we-can-help-you/more-fbi-services-and-information/freedom-of-information-privacy-act/requesting-fbi-records`
- Major Case Squad of Greater St. Louis Report `#318`: `https://majorcasesquadstl.org/investigations/1999/report-318/`
- Major Case Squad 1965–2017 Master Archive PDF: `https://majorcasesquadstl.squarespace.com/s/1965-2017-MCS-Investigations-Archive.pdf`
- Major Case Squad Hosted Note Derivatives (audited & verified softer copies of 2011 FBI master): `https://majorcasesquadstl.org/media/original_images/McCormick-Cipher-Page-One.jpg` and `https://majorcasesquadstl.org/media/original_images/McCormick-Cipher-Page-2.jpg`
- Christopher Tritto *Riverfront Times* "Code Dead" Print PDF (June 14–20, 2012, verifying MO DOC `#503506` & Sept. 1, 1993 plea): `https://christophertritto.com/wp-content/uploads/2011/12/rft-code-dead-mccormick-pdf.pdf`
- St. Charles County Record Request Form: `https://sccmo.org/FormCenter/County-Registrar-Office-13/Record-Request-Form-58`
- St. Charles County Police Department FAQ: `https://www.sccmo.org/Faq.aspx?QID=94`
- St. Charles County Regional Medical Examiner Contact (prior DocumentCenter PDF URL removed): `MedicalExaminer@sccmo.org` / `636-949-1878` (County FAQ: `https://www.sccmo.org/Faq.aspx?QID=94`)
- Missouri Department of Corrections Sunshine Law Portal: `https://doc.mo.gov/media-center/sunshine-law`
- 22nd Judicial Circuit Court (City of St. Louis) Public Records Page: `https://www.stlcitycircuitcourt.com/how_do_i/request_public_records.php`
- Missouri Revised Statutes (Official Revisor): `https://revisor.mo.gov/main/OneSection.aspx?section=610.100`, `https://revisor.mo.gov/main/OneSection.aspx?section=610.023`, `https://revisor.mo.gov/main/OneSection.aspx?section=610.026`, `https://revisor.mo.gov/main/OneSection.aspx?section=217.075`, `https://revisor.mo.gov/main/OneSection.aspx?section=58.740`, `https://revisor.mo.gov/main/OneSection.aspx?section=58.451`
- April 2011 Quantico Broadcast Sources Referenced in Template A: `http://i.cdn.turner.com/cnn/2011/CRIME/04/08/coded.notes.mystery/t1larg.coded.note.cnn.jpg`, `https://archive.org/details/CNN_20110409_210000_CNN_Newsroom`, `https://archive.org/details/WTTG_20110405_030000_Fox_5_News_Edge_at_11`
