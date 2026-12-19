# Round 24 (`H92c`): Live External Citation, URL, DOI/PMID & Primary-Source Fact-Check Audit (`r24_audit_citations_and_facts.md`)

**Author:** `stlouis-local`  
**Scope:** Live programmatic HTTP/API verification of every unique external URL (`102` valid full URLs), DOI (`16` unique DOIs via Crossref & DataCite REST APIs), and PubMed PMID (`6` unique PMIDs via NCBI PubMed E-utilities `esummary`) across all `8` citation-bearing reports (`r18_annotated_bibliography_and_methods.md`, `r14_foia_and_archival_leads.md`, `r17_executive_action_guide.md`, `r18_biographical_forensic_timeline.md`, `r19_prior_art_and_novelty_ledger.md`, `r21_vernacular_diary_literature.md`, `r22_pocket_notebook_comparative.md`, `r23_personal_names_and_rcmsp_audit.md`), paired with a cross-document identifier & conflation sweep across all `13` core synthesis documents.

---

## Executive Verdict (`H92c`)

- **DOIs (`15 / 16 = 93.8%` PASS; `1` GENUINE `404` INVALID DOI CAUGHT):** Every journal/book/dataset DOI except **one** resolved on Crossref or DataCite with **exact matching author, year, and title**. Caught **1 non-existent DOI** (`10.1017/CBO9780511608665` cited for Street 1984 in `r21_vernacular_diary_literature.md`, lines 42 & 106 — `NEEDS ERRATUM`).
- **PubMed PMIDs (`6 / 6 = 100.0%` PASS):** All 6 PMIDs (`3670611, 6084826, 7272708, 7470843, 8640322, 8788747`) verified live on NCBI PubMed with exact matching author, year, and title.
- **Public URLs (`98 / 102` Live or Standard WAF/Rate-Limited; `4` GENUINE `404` DEAD LINKS CAUGHT):** `78` URLs returned direct live `200/202/203`, `20` sit behind standard publisher/agency automated-client blocks (`403/406/429/503` or connection drop), and **`4` URLs returned genuine `404 Not Found`** (`NEEDS ERRATUM` — listed with exact replacements in §3 for `ERRATA_AND_AUDIT_LOG.md`).
- **Cross-Document Primary-Source Identifier & Fact-Check Sweep (`13 / 13` Files = `100.0%` PASS):** Zero wrong case/lab/inmate/DOB/statutory IDs, zero remaining biographical conflations (`0` `"Gregory Sparks"`, `0` `"Frankie Knox"`, `0` unflagged `"Thomas Crone"` byline errors), and zero unflagged `"heatwave"` overclaims across all 13 audited documents.

---

## 1. Live DOI Verification Table (`16` Unique DOIs via Crossref & DataCite APIs)

| # | Cited DOI | Live API Status | Returned Author(s), Year & Title | Source File(s) | Audit Verdict |
| :-: | :--- | :---: | :--- | :--- | :---: |
| 1 | `10.1001/archfami.5.6.329` | `CROSSREF_OK` | Baker (1996), *The health care experience of patients with low literacy* | `r21_vernacular_diary_literature.md` | **PASS** |
| 2 | `10.1007/BF00555366` | `CROSSREF_OK` | Worthy & Viise (1996), *Morphological, phonological, and orthographic differences...* | `r18_annotated_bibliography...`, `r21_vernacular...` | **PASS** |
| 3 | `10.1016/0028-3932(84)90098-8` | `CROSSREF_OK` | Sandson & Albert (1984), *Varieties of perseveration* | `r18_annotated_bibliography_and_methods.md` | **PASS** |
| 4 | `10.1016/0738-3991(95)00787-3` | `CROSSREF_OK` | Parikh, Parker, Nurss (1996), *Shame and health literacy: the unspoken connection* | `r21_vernacular_diary_literature.md` | **PASS** |
| 5 | **`10.1017/CBO9780511608665`** | **`404 NOT FOUND`** | *(Non-existent DOI — cited for Street 1984, Literacy in Theory and Practice)* | `r21_vernacular_diary_literature.md` (L42, L106) | **`NEEDS ERRATUM`** |
| 6 | `10.1017/CBO9780511841057` | `CROSSREF_OK` | Heath (1983), *Ways with Words* | `r21_vernacular_diary_literature.md` | **PASS** |
| 7 | `10.1037/0022-0663.89.2.262` | `CROSSREF_OK` | Greenberg, Ehri & Perin (1997), *Are word-reading processes the same or different...* | `r18_annotated_bibliography_and_methods.md` | **PASS** |
| 8 | `10.1037/0096-3445.115.3.267` | `CROSSREF_OK` | Intons-Peterson & Fournier (1986), *External and internal memory aids...* | `r21_vernacular_diary_literature.md` | **PASS** |
| 9 | `10.1037/0278-7393.12.1.66` | `CROSSREF_OK` | Mäntylä (1986), *Optimizing cue effectiveness: Recall of 500 and 600...* | `r21_vernacular_diary_literature.md` | **PASS** |
| 10 | `10.1037/h0020071` | `CROSSREF_OK` | Tulving & Thomson (1973), *Encoding specificity and retrieval processes...* | `r21_vernacular_diary_literature.md` | **PASS** |
| 11 | `10.1093/brain/104.1.21` | `CROSSREF_OK` | Beauvois & Dérouesné (1981), *Lexical or orthographic agraphia* | `r18_annotated_bibliography_and_methods.md` | **PASS** |
| 12 | `10.1093/brain/104.3.413` | `CROSSREF_OK` | Shallice (1981), *Phonological agraphia and the lexical route in writing* | `r18_annotated_bibliography_and_methods.md` | **PASS** |
| 13 | `10.1177/074171368303300301` | `CROSSREF_OK` | Fingeret (1983), *Social Network: A New Perspective on Independence...* | `r21_vernacular_diary_literature.md` | **PASS** |
| 14 | `10.1212/wnl.37.11.1736` | `CROSSREF_OK` | Sandson & Albert (1987), *Perseveration in behavioral neurology* | `r18_annotated_bibliography_and_methods.md` | **PASS** |
| 15 | `10.4324/9780203448885` | `CROSSREF_OK` | Barton & Hamilton (2012 eBook of 1998 ed.), *Local Literacies* | `r21_vernacular_diary_literature.md` | **PASS** |
| 16 | `10.7910/DVN/TYJKEZ` | `DATACITE_OK` | Tzioumis (2018), *Data for: Demographic aspects of first names* | `r23_personal_names_and_rcmsp_audit.md` | **PASS** |

---

## 2. Live PubMed PMID Verification Table (`6 / 6` Exact Matches via NCBI E-Utilities)

| PMID | Live PubMed Status | Returned PubDate, Authors & Title | Verdict |
| :---: | :---: | :--- | :---: |
| `3670611` | `PUBMED_OK` | `1987 Nov` · Sandson J, Albert ML — *Perseveration in behavioral neurology.* | **PASS** |
| `6084826` | `PUBMED_OK` | `1984` · Sandson J, Albert ML — *Varieties of perseveration.* | **PASS** |
| `7272708` | `PUBMED_OK` | `1981 Sep` · Shallice T — *Phonological agraphia and the lexical route in writing.* | **PASS** |
| `7470843` | `PUBMED_OK` | `1981 Mar` · Beauvois MF, Dérouesné J — *Lexical or orthographic agraphia.* | **PASS** |
| `8640322` | `PUBMED_OK` | `1996 Jun` · Baker DW, Parker RM, Williams MV — *The health care experience of patients with low literacy.* | **PASS** |
| `8788747` | `PUBMED_OK` | `1996 Jan` · Parikh NS, Parker RM, Nurss JR — *Shame and health literacy: the unspoken connection.* | **PASS** |

---

## 3. Live URL Audit Summary (`102` Full URLs) & Exact `4` Dead-Link Errata

- **Direct Live Resolution (`78 / 102`):** `75` HTTP `200` (incl. `dor.mo.gov/pdf/rates/1999/apr.txt`, `chicagorailfan.com/bcstlrte.html`, `majorcasesquadstl.org/investigations/1999/report-318/`, `christophertritto.com/.../rft-code-dead-mccormick-pdf.pdf`, `people.duke.edu/~ng46/collections/crypto-fbi.htm`, `ciphermysteries.com` [2013, 2016, 2024], `schneier.com` [2011], `scienceblogs.de` [2013, 2018], `nostarch.com/codebreaking`, `americanart.si.edu`, `cs.sjsu.edu/~stamp/Hampton/hampton.html`, `magd.cam.ac.uk/pepys`, `vam.ac.uk/collections/beatrix-potter`, `theadkx.org`, `efoia.fbi.gov`, `revisor.mo.gov` statutes, `bjchomecare.org/About`, `doc.mo.gov/media-center/sunshine-law`, `stlcitycircuitcourt.com`, `sccmo.org` FormCenter & FAQ, `www2.census.gov` 2010 surnames), plus `2` PubMed `203` & `1` Dataverse `202`.
- **Valid Pages Behind Automated-Client WAF / Rate-Limiting (`20 / 102` — `MINOR CAVEAT`, NOT Dead):** `11` HTTP `403` (publisher/gov bot WAFs: `academic.oup.com`, `doi.org` → OUP/Sage/Neurology, `drugs.com`, `fastcompany.com`, `muckrock.com`, `riverfronttimes.com`, `ssa.gov`), `6` HTTP `429` (Wikimedia Commons & Wayback Machine burst rate-limit during concurrent check; previously downloaded/verified live), `1` HTTP `406` (`cbsnews.com`), `1` HTTP `503` (Taylor & Francis DOI redirect; verified via Crossref), and `1` connection drop (`https://codebreaking-guide.com/` — companion `https://nostarch.com/codebreaking` is live `200`).

### Exact `4` Genuine `404` Dead Links / Invalid Citations Caught (`NEEDS ERRATUM` — For `ERRATA_AND_AUDIT_LOG.md`)

| # | Broken URL / Citation (`404`) | Affected File(s) | Exact Fix / Live Verified Replacement | Impact on Findings |
| :-: | :--- | :--- | :--- | :--- |
| **C1** | **`https://doi.org/10.1017/CBO9780511608665`** (Street 1984) | `r21_vernacular_diary_literature.md` (lines 42 & 106) | **Remove non-existent DOI**; retain verified Cambridge Univ. Press print ISBNs `978-0521289610` (pb) / `978-0521247856` (hc). | **None** (book itself is canonical; DOI was invalid). |
| **C2** | **`https://www.cs.sjsu.edu/~stamp/research/Hamptonese.pdf`** | `r18_annotated_bibliography_and_methods.md` (#30) | Replace with live HTTP `200` SJSU repository **`https://www.cs.sjsu.edu/~stamp/Hampton/hampton.html`** (already used in `r22_pocket_notebook_comparative.md`). | **None** (moves pointer to live SJSU Hampton archive). |
| **C3** | **`https://www.ftc.gov/news-events/news/press-releases/1999/11/staff-advisory-bjc-health-system`** | `r18_annotated_bibliography_and_methods.md` (#6), `r16_numeral_and_anchor_audit.md`, `r21_everyday_life_record_context.md` | Flag as FTC website URL rot (both old press-release & `/advisory-opinions/bjc-health-system` paths returned `404`); retain live HTTP `200` `https://www.bjchomecare.org/About` + textual citation (*FTC Staff Advisory Opinion to BJC Health System, Nov. 9, 1999*). | **None** (1999 BJC Home Care operation independently verified). |
| **C4** | **`https://www.sccmo.org/DocumentCenter/View/9020`** | `r14_foia_and_archival_leads.md`, `r17_executive_action_guide.md` | Flag removed St. Charles County DocumentCenter PDF ID (`404`); retain verified live contact `MedicalExaminer@sccmo.org` / `636-949-1878` & live `200` `https://www.sccmo.org/Faq.aspx?QID=94`. | **None** (email/phone/statutory FOIA channel intact). |

---

## 4. Cross-Document Primary-Source Fact-Check Matrix (`13` Core Documents — `100% PASS`)

Audited across `FINAL_MORNING_REPORT.md`, `INDEX_START_HERE.md`, `r23_master_dossier_h91.md`, `r14_foia_and_archival_leads.md`, `r17_executive_action_guide.md`, `r18_biographical_forensic_timeline.md`, `r18_annotated_bibliography_and_methods.md`, `r19_prior_art_and_novelty_ledger.md`, `r21_everyday_life_record_context.md`, `r21_vernacular_diary_literature.md`, `r22_pocket_notebook_comparative.md`, `r23_six_stamp_taxonomy.md`, and `r23_personal_names_and_rcmsp_audit.md`:

| Primary-Source Fact / Identifier | Verified Ground Truth (Primary Document) | Cross-Doc Audit Result |
| :--- | :--- | :---: |
| **Victim Name & DOB** | `McCormick, Ricky C.` (`M/B`, `DOB 06-14-1958`, age 41 at death; `fbi_vault` pp. 10–11) | **PASS (`0` errors)** |
| **St. Charles County Case No.** | **`99-4337`** (FBI p. 1 typist misprint `99-4377` explicitly flagged everywhere cited) | **PASS (`0` unflagged typos)** |
| **Major Case Squad Report** | **`Report #318`** (activated `06/30/1999`, `Suspicious Death`, `~1:12 p.m.`, Hwy 94 N / Rt 367 West Alton) | **PASS (`0` errors)** |
| **FBI Lab Submission IDs** | `011120026` (Nov. 26, 2001 delay), `011126008 LQ` (RRAU Mar. 12, 2002), `081215003 PF` (Dec. 22, 2008), `081215003 PF HB` (QDU Aug. 4, 2009), `081215003 PF AAQ` (CRRU Dec. 20, 2010) | **PASS (`0` errors)** |
| **`Q3` Specimen Expansion** | `2 pages` (2001 `011126008 LQ` p. 7) → `6` (CRRU pp. 1, 5) / `7` (QDU p. 3) `"various documents (Item # 13, 14, 16, & 35)"` | **PASS (`0` errors)** |
| **Criminal / DOC Record** | Arrested `Nov. 1992` (St. Louis City), Dr. Michael Armour exam, guilty plea `Sept. 1, 1993` (22nd Circuit), **`MO DOC #503506`** (`13 mos.` Farmington CC; Tritto *RFT* June 14, 2012) | **PASS (`0` errors)** |
| **Statutory & Legal Citations** | `5 U.S.C. § 552`, `28 CFR §§ 16.8, 16.10`, `RSMo §§ 610.023, 610.024, 610.026, 610.100, 217.075.1, 58.740`, `COR 2`, *Schrecker v. DOJ*, *NARA v. Favish* | **PASS (`0` errors)** |
| **Biographical Conflation & Errata Sweep** | Checked `Gregory Sparks`, `Frankie Knox`, unflagged `Thomas Crone` authorship, unflagged `heatwave` overclaims across all 13 docs | **PASS (`0` hits; all `heatwave` mentions sit strictly inside `#322` `"NOT a heatwave"` errata)** |

---

## 5. Verified Local Paths Audited

`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_annotated_bibliography_and_methods.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r14_foia_and_archival_leads.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r17_executive_action_guide.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_biographical_forensic_timeline.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r19_prior_art_and_novelty_ledger.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r21_vernacular_diary_literature.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r22_pocket_notebook_comparative.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r23_personal_names_and_rcmsp_audit.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/FINAL_MORNING_REPORT.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/INDEX_START_HERE.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r23_master_dossier_h91.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r21_everyday_life_record_context.md`, `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r23_six_stamp_taxonomy.md`
