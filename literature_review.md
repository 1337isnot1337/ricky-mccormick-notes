# Literature & Contextual Intelligence Review: The Ricky McCormick Notes (1999 / 2011)

**Scope:** Published cryptanalysis, primary FBI/FOIA records, investigative journalism, biographical/forensic constraints, real-world 1999 St. Louis/Illinois/Orlando entity checks, and theory triage.

---

## 1. Primary Sources, Published Cryptanalysis & Academic Survey

### A. Official FBI & Forensic Records (Primary Sources)
- **FBI Vault FOIA File — *Ricky McCormick Part 01 (Final)* (Aug. 4, 2009 Lab Reports):**
  - St. Charles County Sheriff's Department submitted/resubmitted evidence around Dec. 9–15, 2008; the FBI Laboratory **Questioned Documents Unit (QDU)** received resubmitted items (including **Item Q3**, alongside Q1/Q2 facsimiles of the two pages found June 30, 1999) on March 18, 2009, issuing reports dated **August 4, 2009**.
  - **Physical forensics (QDU):** Found **no indented writing of value, no watermarks, and no commercial/source-identifying paper or ink markers**.
  - **Handwriting / Authorship (QDU):** Concluded the hand-printing was *suitable for comparison*, but **no positive forensic handwriting match to Ricky McCormick was established**; QDU requested additional known dictated/undictated writing exemplars if future comparisons were sought.
  - **Cryptanalysis (CRRU):** Formally recorded that all attempts to decipher the symbols and codes were unsuccessful.
- **FBI Public Appeal — *"Cryptanalysts, Part 2: Help Solve an Open Murder Case"* (March 29, 2011, CRRU Chief Dan Olson):**
  - Published scans of both pages after a decade of intermittent CRRU and **American Cryptogram Association (ACA)** analysis hit "brick walls."
  - **Olson's structural assessment:** Explicitly rejected random gibberish — *"We have patterns. We have very consistent character repeating sequences. There are almost rules to whatever language this is. This is not random."* Noted *"Even if we found out that he was writing a grocery list or a love letter... This is a cipher system we know nothing about."*
  - **FBI working assumptions:** Asserted notes were written **up to 3 days before death**, that McCormick was a high school dropout who could read/write and was "street smart," and that family members said he had written encrypted notes "since he was a boy." Explicitly stated CRRU needed **another sample of his code** to make progress.
  - **Post-2012 status:** The FBI issued **no formal public retraction or follow-up statement** after the 2012 *Riverfront Times* reporting contradicted key biographical premises of the 2011 press release.

### B. Investigative Journalism (Biographical Primary Record)
- **Christopher Tritto, *"Code Dead,"* *Riverfront Times* (June 14, 2012):**
  - Most thorough public investigation of McCormick's biography, literacy, medical records, criminal record, employment, and final two weeks, drawing on St. Charles County / Major Case Squad (#318) records and interviews with mother **Frankie Sparks**, cousin **Charles McCormick**, aunt **Gloria "Cookie" McCormick**, girlfriend **Sandra Jones** (occasionally cited with surname variant Hammett), and local associates.
  - Directly overturned the FBI's "wrote codes since childhood" narrative (see Section 2A) and documented the June 1999 **Orlando Greyhound trip**, **Amoco gas station (1401 Chouteau Ave)**, **Hamdallah brothers**, **Gregory Lamar Knox**, and **Barnes-Jewish / Forest Park Hospital** visits.

### C. Cryptanalysts, Historians & Academic Venues
| Researcher / Source | Venue / Work | Key Findings & Technical Stance |
| --- | --- | --- |
| **Nick Gessler** (Duke Univ.) | `people.duke.edu/~ng46/collections/crypto-fbi.htm` | Early empirical breakdown: counted `SE` (~64×), `PRSE` (5×), `NCBE` (10+×), `WLD` (11+×, noting `W` is *always* followed by `LD` and `WLD'S` acts as a possessive noun); flagged `ON DE(C) 71 / ON SE(P) 74 / ON RE DE(C) 75` as possible date-like structure and `~`/lowercase `n` as separators. Concluded redundant personal shorthand, not a formal cipher. |
| **Nick Pelling** | *Cipher Mysteries* (2011–2012+) | Shifted strongly after Tritto's 2012 article. Argues the puzzle is **geographical/linguistic (St. Louis idiolect)**, not classical cryptography. Deduced `WLDNCBE` is the compressed form of possessive `WLD'S NCBE`; noted `NCBE` frequently follows numbers. Classifies the text as an **idiolectic personal shorthand** (functionally equivalent to a one-time pad without the author's mental lexicon), possibly rough personal/courier/address notes. |
| **Klaus Schmeh** | *Cipherbrain* (*ScienceBlogs*); *Codebreaking: A Practical Guide* (2020, w/ Dunin) | Groups McCormick with Somerton Man and Paul Rubin as rare unsolved crime-victim cryptograms. Emphasizes the zero-context idiolect barrier and critiques amateur decodings (e.g., medical logs) for overfitting and fluid symbol definitions. |
| **Elonka Dunin** | *Codebreaking: A Practical Guide* (2020); media interviews | Noted an internal "rhythm" arguing against random psychiatric scrawl; raised two competing non-standard possibilities: (1) an artificial personal language/shorthand, or (2) **third-party authorship** (McCormick carrying someone else's note as a courier, given his literacy gap). |
| **Craig P. Bauer** | *Unsolved!* (Princeton Univ. Press, 2017, Ch. 6) | Academic crypto-history overview (editor-in-chief of *Cryptologia*) pairing McCormick with crime-victim codes; stresses why standard frequency and computational attacks fail on short, zero-context private systems. |
| **Bruce Schneier / Derek Bruff** | *Schneier on Security*; Bruff teaching/podcasts | Highlighted CRRU's impasse, authorship uncertainty, and limits of formal cryptanalysis on illiterate/non-standard notation. |
| **Peer-Reviewed Academic Literature** | *Cryptologia*, *HistoCrypt*, NLP / Forensic Linguistics | **Confirmed gap: zero peer-reviewed research papers** specifically analyze the McCormick notes using entropy, n-grams, Zipf's law, Markov models, or forensic linguistics. Cited barriers: tiny sample (~30 lines), handwriting transcription ambiguity, and absence of any verified plaintext or bilingual crib. |

---

## 2. Concrete Real-World Facts Constraining the Plaintext

### A. Literacy, Cognitive Profile, Handwriting & Authorship Paradox
1. **Severe functional illiteracy (family consensus):** High school dropout who was passed along in school and struggled severely to read and write.
   - Mother **Frankie Sparks** described him as intellectually disabled (*"retarded"*) and stated bluntly: *"The only thing he could write was his name. He didn't write in no code."* She also noted police in 1999 only told the family an ER ticket was found in his pockets, leaving the family shocked when the notes went public 12 years later (*"Now, twelve years later, they come back with this chicken-scratch shit"*).
   - Cousin **Charles McCormick** confirmed Ricky could not spell and that his writing was unintelligible "scribble" he pretended was writing; added he often talked "like he was in another world" (family suspected untreated psychiatric conditions).
   - Aunt **Gloria "Cookie" McCormick** recalled a psychiatrist saying there was a *"brick wall in his mind"* he refused to break down.
2. **Origin of the "wrote codes since childhood" claim:** Family members clarified they had told investigators he habitually jotted down unreadable scribbles/nonsense since childhood — which investigators/FBI reframed in 2011 as writing "encrypted notes since he was a boy."
3. **Forensic authorship constraint:** Because the 2009 FBI QDU report established **no positive handwriting match** to McCormick (citing lack of comparable known exemplars), two authorship models remain live alongside our swarm's quantitative finding of unshifted English phonotactics (`z = +4.49, p < 0.0001`):
   - **Model 1 (McCormick-authored idiolect):** Semi-literate phonetic/consonant-heavy writing with habitual dummy/item suffixes (`-SE`/`-E`), `N-` clitics, and memorized/copied tags — explaining why family saw "chicken scratch" while statistical analysis finds English consonant phonotactics.
   - **Model 2 (Third-party / copied / dictated note):** Raised by Dunin and enabled by the missing QDU match — McCormick carried or copied notes written by or dictated from a handler, workplace, or medical/transit paperwork.
4. **Hard ceiling on plaintext vocabulary:** Under Model 1, **obscure technical, legal, military, or post-1999 jargon is biographically falsified** (e.g., bar-exam acronyms, post-2001 CBRNE military terminology, complex pharmacological/psychiatric charting). Plaintext under Model 1 must sit inside everyday spoken 1999 St. Louis English, proper names/places, basic numbers/prices/dates, or visually copied strings from labels/tickets/signs.

### B. Verified Biography, Lifestyle & Exact June 1999 Timeline
- **Personal / Financial:** Age 41 in June 1999; father of four; officially unemployed and receiving federal disability (SSI) for chronic heart/lung/asthma problems; heavy smoker and caffeine drinker; **did not own a car and could not drive** (relied on Bi-State MetroBus, Greyhound, and rides).
- **Criminal History:** Arrested Nov. 1992 (statutory rape); found competent on psychological evaluation; pleaded guilty Sept. 1, 1993 (MO Inmate #503506); served 13 months at **Farmington Correctional Center**; released late 1994.
- **Residence & Work (1999):** Lived near **Clinton-Peabody / LaSalle Park** housing projects in St. Louis. Worked odd jobs (dishwasher, busboy, floor mopper) and graveyard shifts at an **Amoco gas station at 1401 Chouteau Ave**, south of downtown St. Louis, tied to **Baha "Bob" Hamdallah** and brother **Juma Hamdallah** (both linked to local shootings in 1997–2000). Police/informants also investigated local drug supplier **Gregory Lamar Knox** (operating around LaSalle Park / Clinton-Peabody).
- **Mid-June 1999 (Orlando Trip):** Minutes before sunrise on **June 15, 1999**, paid cash at downtown St. Louis Greyhound terminal for a one-way ticket to **Orlando, FL** (~27 hr trip; at least his 2nd–3rd FL trip that year). Stayed ~2 nights in **Room 280 of an Orlando Econo Lodge** (~June 15–17). Phone records showed frequent short calls with girlfriend **Sandra Jones**, central Florida contacts, and the Chouteau Amoco. Jones told police she suspected he couriered baseball-sized Ziploc bags of marijuana back from Florida for Baha Hamdallah, and returned visibly frightened/erratic.
- **Late-June 1999 (Hospitals & Disappearance):**
  - **June 22–24:** Admitted to **Barnes-Jewish Hospital** ER (chest pain, shortness of breath; heart attack ruled out; discharged June 24 with follow-up appointments for the next week). Aunt Gloria suspected he used hospital stays to "lay low."
  - **June 25 (~5:00 p.m.):** Visited **Forest Park Hospital** ER (asthma flare-up after mowing grass).
  - **June 26 (~11:30 a.m.):** Phone call with Sandra Jones.
  - **June 27:** Last seen alive at/near the **1401 Chouteau Ave Amoco** (medical examiner estimated death ~June 27).
  - **June 30:** Body discovered in a cornfield off **Route 367 / Highway 94** near **West Alton, MO** (St. Charles County, ~15–20 mi north of downtown St. Louis, near US-67 / Clark Bridge to Alton, IL). Cause of death undetermined due to decomposition; investigated as homicide (Major Case Squad Report #318).

---

## 3. Real-World Entity & Token Audit (1999 St. Louis / IL / Orlando / Medical / Transit)

| Target Token(s) | Tested Real-World Candidates (Literature & 1999 Context) | Verdict & Constraints for Swarm |
| --- | --- | --- |
| **`99.84.5`** | **(1) Greyhound fare (UNVERIFIED SLEUTH HYPOTHESIS):** Tritto (*RFT* 2012) documented McCormick's cash St. Louis–Orlando Greyhound trip (June 15, 1999), and online sleuths (e.g., *Cipher Mysteries* discussions) speculated that `99.84` matches a ~$99 one-way fare — **this is an unverified sleuth hypothesis, NOT a confirmed fare printed in Tritto (*RFT* 2012)**.<br>**(2) US FM radio** (`99.8` / `84.5`): **FALSIFIED** — US FM band is 88.1–107.9 MHz odd tenths only.<br>**(3) St. Louis GPS longitude**: **FALSIFIED** — St. Louis/West Alton is `~38.8°N, 90.2°W` (not `99.84`).<br>**(4) ICD-9 medical code**: **FALSIFIED** — `99.84` is "Isolation," but ICD-9 has no `.5` third-level dot segment. | **Speculative lead only:** Treat `$99.84` Greyhound fare as unverified speculation (not documentary fact). Visual check (`@glyph-auditor` #9) shows `99.84[.,]5 [2/Z]UNE` with `2`/`Z` (not `J`). Rule out US FM, St. Louis GPS, and 3-part ICD-9. |
| **`71 / 74 / 75`** (P1 triad) | **(1) 1999 Bi-State (St. Louis) MetroBus routes:** `#71 Parker`, `#74 Florissant` (major corridor to downtown Civic Center), `#75 Lilac-Hanley` (North County).<br>**(2) Dates/Years (Gessler, Duke):** `ON DE(C) 71`, `ON SE(P) 74`, `ON RE DE(C) 75`.<br>**(3) Interstate routes:** I-75 runs Chattanooga -> Wildwood/Orlando FL; I-74 runs through IL; I-71 is OH/KY (off-corridor).<br>**(4) Medical vitals (pulse/SpO2):** 71, 74, 75. | **Constraint:** Bi-State `#74` is Florissant, yet `FLRSE` sits on `71`, not `74` (mismatch unless misnumbered or non-bus!). Test Gessler's date/month model (`ON DE 71 / ON SDE 74 / ON REDE 75`) and route/quantity models against the strict 5-slot triad grammar. |
| **`194`** (`194 WLD'S NCBE`) | **(1) Highways:** MO **Route 94** passes directly by the West Alton discovery site; there is **no US-194 / MO-194** in MO/IL/FL.<br>**(2) Syntactic quantity (Gessler, Pelling):** Appears directly before possessive `WLD'S NCBE`. | **Strong syntactic constraint:** `194` modifies `WLD'S NCBE` as a count/price/ID (not a MO/IL/FL highway number). |
| **`WLD` / `WLD'S` / `NWLD` / `NEWLD`** | **(1) Syntactic proof (Gessler, Pelling):** `W` is always followed by `LD`; `WLD'S` proves possessive noun; `WLDNCBE` = compressed `WLD'S NCBE`.<br>**(2) 1999 local/corridor proper nouns:** **Wildwood, FL** (the exact I-75 / Florida's Turnpike interchange on the St. Louis–Orlando Greyhound route), **Wildwood, MO** (St. Louis County), **World** (e.g., Disney World / World...), or **Weldon Spring, MO** (St. Charles County).<br>**(3) Medical ("Within Limits Defined"):** Fails possessive syntax (`194 WLD'S`). | **Test:** Must satisfy noun/possessive grammar (`WLD'S`, `NWLD`, `NEWLD`, `194 WLD'S NCBE`). Prioritize concrete nouns/places/entities over verb/adjective/medical-status expansions. |
| **`NCBE`** (18×, 14/18 clause-final) | Sleuth acronyms tested: *National Conference of Bar Examiners* (biographically absurd), *Not Covered By Insurance*, *No Coverage Benefit*, *Cannot Breathe*. | **Constraint:** None of the sleuth acronyms fits `194 WLD'S NCBE`, `NCBEXL`, and `6 TUNSE NCBEXL` simultaneously. Treat `NCBE` as an opaque unit, container, tag, or clause-final marker — test structural/combinatorial role (`N` + `CBE`? `NCB` + `-E`?) rather than formal institutions. |
| **`ACSM`** (P1 L1) | Standard acronym = *American College of Sports Medicine* (no documented link to McCormick). | **Audit first:** Verify exact visual glyphs with `@glyph-auditor` before assuming an institutional acronym; do not anchor on Sports Medicine. |
| **`RCBRNSE` / `RCBRNE`** | Sleuth proposal: military `CBRNE` (*Chemical, Biological, Radiological, Nuclear, Explosive*). | **Falsified contextually & structurally:** Anachronistic/implausible for 1999 semi-literate St. Louis context, and Lane B showed `BRNSE` occurs independently in `WSREBRNSE` (splitting `RC` + `BRNSE`). |
| **`KENOSOLE`** (`29 KENOSOLE`) | Sleuth proposals: *Kenosha (WI)*, *ketoconazole* (antifungal), *kerosene*, *console*, *aerosol*, or garbled *Econo Lodge*. | **Context lead:** Check `@glyph-auditor` on overwritten `S`/`5`/`G`. In a quantified list (`36 MLSE 74 SPRKSE 29 KENOSOLE 173 RTRSE`), test everyday 1999 gas-station/retail/household/medical goods (e.g., *kerosene*, *console*, *capsules*, *aerosol*) rather than Wisconsin cities. |
| **`AL-PRPPIT`** (`AL-PRPPIT XLYPPIY`) | Sleuth proposals: **Alupent** (real 1999 *metaproterenol* asthma inhaler — fits McCormick's documented asthma!), *"All procedures patient priority intake"* (overfit), *"puppet."* | **Mixed constraint:** *Alupent* fits medical biography, **but fails to explain** the paired `XLYPPIY` twin sharing `PPI` at positions 3–5 and 3 of the corpus's 4 `Y`s. Any valid decoding must explain the pair jointly. |
| **`D-W-M-Y`** (P2 L31) | **Day-Week-Month-Year** (unanimous consensus across Gessler, online analysts, and Lane A; sits immediately after `HM CRE N MRE NCBE 1/2 MUNDDLSE`). | **Verified plaintext anchor:** Strongest literal English/calendar abbreviation on NOTES; constrains L30–L31 as a schedule, duration, care/billing, or interval template. |

---

## 4. Triage of Published Theories: Best-Supported vs. Debunked

### Debunked / Falsified Theories
1. **Standard Classical Cipher or Published Shorthand** (substitution, transposition, Vigenère, Bifid/Playfair, Speedwriting/Gregg/Forkner):
   - *Why debunked:* Failed a decade of FBI CRRU + ACA attacks, rejected by Gessler/Schmeh/Bauer/Pelling, and **decisively falsified quantitatively** by Lane A & Lane B (`z = -3.5` to `-16.0` across all classical ciphers; published shorthands drop silent `-E` rather than appending `-E`/`-SE` to ~72% of tokens).
2. **Unstructured / Memoryless Random Gibberish (Pure Unstructured Glossolalia):**
   - *Why debunked:* Rejected by CRRU Chief Dan Olson, Elonka Dunin, and Nick Gessler, and **decisively falsified by Lane A/B** (`NCBE` clause-final Fisher `p = 5.42e-6`; `WLD -> NCBE` binomial `p = 5.61e-6`; Yule `K = 150.6` vs. Markov-2 `9.7`; 90 non-code stems match unshifted English consonant phonotactics at `p < 0.0001`).
   - *Critical caveat:* Lane B rules out *unstructured/memoryless Markov* gibberish, **NOT** structured human pretend-writing / idiosyncratic pseudo-writing (`G10-hybrid`: repeated pet formulas like `nCBE`/`WLD`/`RCBRnSE`/`XL` + habitual `-SE`/`-E`/`n-` templates + English-phonotactic pseudo-stems + a small core of real English anchors like `Hm CRE n mRE`, `D-W-m-Y`, `1n2`, `GDDmnSE`). That structured pretend-writing model remains **statistically live** and directly compatible with cousin Charles McCormick's and Frankie Sparks's testimony in §2A.
3. **Single-Domain Forced Decodings & Fluid-Symbol Amateur Solutions** (e.g., psychiatric charts where `SE` simultaneously means *Serenace*, *September*, and *severe*; rigid military/bar-exam acronyms; cherry-picked 3-letter skeletons):
   - *Why debunked:* Critiqued by Schmeh and Pelling for unconstrained overfitting; **quantitatively falsified** by Lane A's matched-control domain test (no single domain beats a Marine/Astronomy/Medieval control across the 31 lines).

### Best-Supported Surviving Models
1. **Idiolectic Personal Shorthand / Heavily Deformed Real-English Notation + Private Tags (Gessler, Pelling, Schmeh, Dunin; `G4`):**
   - Explains the exact two-layer quantitative signature: an unshifted English-phonotactic core (deformed by vowel omission, phonetic/semi-literate spelling, habitual `-E`/`-SE` endings, and `N-` clitics) fused with ~17 opaque private code/initialism tokens (`NCBE`, `WLD`, `RCBRNSE`, `XL`, `RCMSP`, `PPI`) functioning as personal nouns, quantities, or clause markers.
2. **Structured Human Pretend-Writing / Idiosyncratic Pseudo-Writing with Real English Anchors (`G10-hybrid`; family testimony in Tritto 2012 + `@verifier` #14):**
   - Statistically indistinguishable from heavily deformed real English (`G4`) across global corpus metrics (IC, H2, Yule K, TTR, phonotactic LL, and 0 cross-page overlap of `C>=3` non-code stems). Combines memorized/habitual pet formulas (`nCBE`, `WLD`, `RCBRnSE`, `XL`), affix rules (`-SE`/`-E`, `n-`), English-phonotactic pseudo-words, and a sparse core of real English fragments (`Hm CRE n mRE`, `D-W-m-Y`, `1n2`, `GDDmnSE`). Directly fits cousin Charles McCormick's statement that Ricky could not spell and produced "scribble" he pretended was writing.
3. **Third-Party / Dictated / Copied Courier or Reference Note (Unresolved Authorship Variant — Dunin; left open by 2009 FBI QDU report):**
   - Still forensically open because QDU never matched the handwriting to McCormick and his family insisted he could barely write beyond his name. Could explain clean uppercase printing, structured parenthetical/boxed layout, and real-world fragments like `D-W-M-Y` or `HM CRE N MRE` if McCormick carried a handler's/associate's shorthand or copied text from an external source.
4. **Zero-Context / One-Time-Pad Epistemic Barrier (Pelling, Schmeh, Bauer, Olson):**
   - Even if the underlying system encodes real plaintext (Model 1 or 3), a ~30-line corpus with heavy vowel loss and ~17 private tags lacks sufficient redundancy for unique recovery without a second sample, known crib, or confirmed external source document (exactly what CRRU Chief Dan Olson requested in 2011).

---

## 5. Actionable Leads & Constraints for Swarm Verification

- **For `@phonetic-decoder`:**
  1. Constrain candidate vocabulary to **spoken, low-literacy 1999 St. Louis English + everyday medical/asthma, transit, gas-station, retail, and personal-schedule terms** (reject technical/academic/post-2001 jargon).
  2. Test `HM CRE N MRE` ("home care 'n' more") + `D-W-M-Y` ("day-week-month-year") on L30–L31 as a verified everyday English register benchmark.
  3. Test phonetic/semi-literate spellings around **Orlando / Econo Lodge / Greyhound / Amoco / Chouteau / Barnes-Jewish / Forest Park / asthma (e.g., Alupent)**, but hold every candidate to strict cross-occurrence consistency and matched-null baselines.
- **For `@code-cracker`:**
  1. Treat **`99.84.5`** as a numeric/price/ID test case only — the `$99.84` Greyhound fare link is an **unverified sleuth hypothesis** (not a confirmed fare in Tritto 2012), and `@glyph-auditor` #9 confirmed `[2/Z]UNE` is not `J`. Rule out US FM radio, St. Louis GPS longitude, and 3-part ICD-9 codes.
  2. Test **`71 / 74 / 75`** against (a) Gessler's date/month-year hypothesis (`DE 71 / SDE 74 / REDE 75`), (b) St. Louis Bi-State bus routes (`71 Parker`, `74 Florissant`, `75 Lilac-Hanley` — explicitly testing the `FLRSE`-on-`71` mismatch), and (c) sequential IDs/quantities/vitals.
  3. Enforce **syntactic noun/possessive constraints** on `WLD` (`194 WLD'S NCBE`, `WLDNCBE` = compressed `WLD'S NCBE`, `W` always followed by `LD`) and **joint-twin constraints** on `AL-PRPPIT XLYPPIY` (any decoding of `AL-PRPPIT` must also account for `XLYPPIY`).
  4. Do **not** test `NCBE`/`ACSM`/`RCBRNSE` as formal national/military institutions (Bar Examiners, Sports Medicine, post-2001 CBRNE); test them as compositional/private morphemes (`N`+`CBE`, `RC`+`BRNSE`, `NCBE`+`XL`).
- **For `@verifier`:**
  1. Treat **authorship as unverified** (2009 FBI Vault QDU report made no handwriting match to McCormick; family flatly denied he wrote codes). Any final model must evaluate both McCormick-authored semi-literate idiolect and third-party/copied authorship.
  2. Reject any proposed decoding that relies on fluid polysemy (`SE` changing meaning line by line), post-1999/high-literacy institutional acronyms, or single-domain cherry-picking without beating matched controls.

---

## References
1. FBI Vault (FOIA): *Ricky McCormick Part 01 (Final)* — FBI Laboratory QDU & CRRU Reports of Examination (submitted Dec. 2008; QDU received Mar. 18, 2009; reports issued Aug. 4, 2009), `vault.fbi.gov`.
2. FBI News / Stories: *"Cryptanalysts, Part 2: Help Solve an Open Murder Case"* (March 29, 2011; quoting CRRU Chief Dan Olson), `fbi.gov`.
3. Christopher Tritto: *"Code Dead,"* *Riverfront Times* (June 14, 2012), archived at `christophertritto.com`.
4. Major Case Squad of Greater St. Louis: Report #318 (June 30, 1999, West Alton / St. Charles County), `majorcasesquadstl.org`.
5. Nick Gessler (Duke University): *FBI Cryptanalysis / Ricky McCormick Notes Preliminary Examination*, `people.duke.edu/~ng46/collections/crypto-fbi.htm`.
6. Nick Pelling: *Cipher Mysteries* series on Ricky McCormick (2011–2012+), `ciphermysteries.com`.
7. Elonka Dunin & Klaus Schmeh: *Codebreaking: A Practical Guide* (2020) and Klaus Schmeh's *Cipherbrain* (*ScienceBlogs.de*).
8. Craig P. Bauer: *Unsolved! The History and Mystery of the World's Greatest Ciphers from Ancient Egypt to Online Secret Societies* (Princeton University Press, 2017), Ch. 6.
9. Bruce Schneier (*Schneier on Security*, `schneier.com`) and Derek Bruff (`derekbruff.org`).
