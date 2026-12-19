# Ricky McCormick 1999 Notes: Research Archive & Reproducibility Suite

Forensic, statistical, paleographic, and psycholinguistic investigation of the two handwritten pages recovered from Ricky McCormick's pockets in St. Charles County, Missouri on June 30, 1999 and released publicly by the FBI in March 2011.

This repository holds the full working archive across 58 research rounds (`H01-H185`), all 52 closed errata (`E01-E52`), the canonical diplomatic transcription (`187` unified tokens / `191` sub-tokens), a 71-suite offline replication script, 16 `300 DPI` `CC-BY-4.0` plates, an offline HTML5 explorer, journal manuscript drafts, and FOIA / Missouri Sunshine filing templates.

## Repository Layout

| Path | Contents |
| :--- | :--- |
| [reproduce_all_findings.py](reproduce_all_findings.py) | 1-command offline reproducibility script (`71` live suites / `64` `--no-image`) |
| [docs/](docs/) | Executive briefing, 31-line plain-English reader, monograph, FAQ, errata ledger, and `H01-H180` master dossier |
| [data/](data/) | Canonical token dataset (`mccormick_canonical_tokens.tsv`), full suite output (`reproduce_output.txt`), and public-domain FBI scans (`data/alt_scans/`) |
| [figures/](figures/) | 16 visually verified `300 DPI` `CC-BY-4.0` plates (`fig1` through `fig16`) |
| [explorer/](explorer/) | Zero-CDN offline HTML5 inspector ([explorer/mccormick_explorer.html](explorer/mccormick_explorer.html)) |
| [paper/](paper/) | Clean *Cryptologia* submission draft, comprehensive *Cryptologia* and *HistoCrypt* drafts, and 76-entry `.bib` |
| [foia/](foia/) | FBI FOIA and Missouri Sunshine filing packet, archival roadmap, cover letters, and Zenodo/OSF packaging guides |
| [reports/rounds/](reports/rounds/) | Complete round-by-round research reports (`R1-R58`, including `H181-H185`) |
| [reports/verifications/](reports/verifications/) | Independent audit logs for each verified round (`verification_r*.md`) |

## Summary of Findings

After testing classical and modern ciphers, commercial shorthands, 24 languages, glossolalia, single-domain jargon ledgers (aviation/METAR, sports, drug ledgers, clinical nursing, 1999 St. Louis bus routes, highways, and phone exchanges), steganography, and acquired clinical dysgraphias, the best-supported model (`M_E`) is a **single-hand, vernacular low-literacy pocket diary / life record** written across **4 physical sittings** (1 sitting on US wide-ruled notebook paper for `P1`, and 3 sittings across 5 hand-drawn enclosures on a commercial `NOTES` pad).

- **Readable surface words and biographical anchors (`28 / 187` tokens):** 13 plain numerals (`71, 74, 75, 194, 6, 36, 74, 29, 175, 35, 651, 99.84,5, 3`), 5 copied office/hospital formats (`D-W-m/Y`, `InC`, `InG`, `1n2`, `1/2`), 4 unambiguous words (`GDDmnSE` *goddamn*, `ONDRSE` *under*, `PSESHLE` *possible/special*, `AS`), and 6 persona-validated St. Louis anchors (`ALPNTE` *Alupent*, `SPRKSE` *Sparks*, `Hm CRE n mRE` *Home Care 'n' More*).
- **Consonant skeletons + visual padding (`52.24%` shell):** Initial and final consonant retention on verified anchors matches 19th-century semi-literate AAVE writers (`88.9% vs 88.9%`), while interior vowels drop sharply (`V_nt = 9.6%`). Trailing `-SE`/`-E` and leading `n-` pad short consonant stubs back to `90.9%` of ordinary English word length.
- **Six closed boilerplate stamps (`55 / 187` tokens):** `nCBE`, `WLD`, `PRSE`, `XL`, `RCBRn`, and `RCmSP` obey a right-anchored clause grammar (`54.8%` of lines close on `CORE_6`). A full `187 x 187` network scan finds zero 7th cross-page stamps (`0 / 67` BH-FDR survivors).
- **Emergent double-letter avoidance:** Adjacent identical letters occur `13.2x` less often than in English (`4 / 587` pairs, `p = 4.75e-19`), while vowel-separated repeats sit at `1.000`, matching Ferreiro and Teberosky's (1982) emergent "minimum variety" rule.
- **Single-hand unity with an honest attribution boundary:** Both pixel biometrics (`AUC = 0.981` against NIST SD19 writers) and pure consonant-bigram stylometry (`#1 / 106` historical writer pairs with zero pixels, stamps, affixes, or vowels) link `P1` and `NOTES` to one writer. Under ANSI/ASB Standard `070-22`, external attribution specifically to Ricky McCormick stays formally **Inconclusive** pending official known handwriting exemplars (such as Missouri DOC `#503506` or 22nd Circuit Court records).
- **Information-theoretic decoding ceiling:** `91` tokens remain opaque (`479.0` to `795.5` bits of Shannon equivocation; Fano error floor `>= 88.0%`). A Viterbi bigram decoder trained on `965,271` words of historical prose recovers `0 / 31` Ricky lines (`6 / 6` shuffled-order nulls, `p = 0.34-0.98`) while beating shuffled order on `88 / 100` real disemvoweled prose lines even with `25%` random consonant corruption. Defining the 6 `CORE_6` stamps from an external exemplar would unlock `50.3%` of the document.

## Start Reading

| File | Description |
| :--- | :--- |
| [docs/EXECUTIVE_ONE_PAGER.md](docs/EXECUTIVE_ONE_PAGER.md) | 2-minute summary of the verdict and evidence |
| [docs/COMPLETE_TRANSLATION_READER.md](docs/COMPLETE_TRANSLATION_READER.md) | Line-by-line diplomatic transcription and plain-English diary walkthrough (`L01-L31`) |
| [docs/INDEX_START_HERE.md](docs/INDEX_START_HERE.md) | Full navigation index across reports, plates, and verification logs |
| [docs/FINAL_MORNING_REPORT.md](docs/FINAL_MORNING_REPORT.md) | Detailed narrative report covering the top 90 findings |
| [docs/r56_master_dossier_h180.md](docs/r56_master_dossier_h180.md) | Complete `H01-H180` hypothesis ledger (`160` substantive tests + `20` artifact/QA milestones) |
| [explorer/mccormick_explorer.html](explorer/mccormick_explorer.html) | Offline, zero-CDN HTML5 inspector (`180` hypotheses, `187` tokens, `16` plates) |
| [paper/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex](paper/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex) | Clean 7,307-word *Cryptologia* submission manuscript (`7` main + `S1-S9` figures) |
| [paper/PAPER_DRAFT_HISTOCRYPT.tex](paper/PAPER_DRAFT_HISTOCRYPT.tex) | Compilable *HistoCrypt* manuscript draft (`8` figures) |
| [paper/ricky_mccormick_references.bib](paper/ricky_mccormick_references.bib) | 76-entry pure-ASCII verified BibTeX bibliography |
| [data/mccormick_canonical_tokens.tsv](data/mccormick_canonical_tokens.tsv) | Canonical 21-column dataset (`191` sub-tokens / `187` unified tokens) |
| [docs/ERRATA_AND_AUDIT_LOG.md](docs/ERRATA_AND_AUDIT_LOG.md) | Transparent audit ledger of all 52 logged and closed errata (`E01-E52`) |
| [foia/FOIA_FILING_PACKET_FBI_MO.txt](foia/FOIA_FILING_PACKET_FBI_MO.txt) | Counsel-audited FBI FOIA and Missouri Sunshine filing templates |

Latest Round 57-58 reports (`H181-H185`):
- [reports/rounds/r57_viterbi_bigram_decipherment_limits.md](reports/rounds/r57_viterbi_bigram_decipherment_limits.md) (joint Viterbi bigram-LM decipherment collapse, verified in [reports/verifications/verification_r57.md](reports/verifications/verification_r57.md))
- [reports/rounds/r57_paratextual_anomalies_and_p1_header.md](reports/rounds/r57_paratextual_anomalies_and_p1_header.md) (static-2D audit of circled `(P1)`, printed `NOTES`, `L01 -m-`, `L02` scribble, and `((ACSm)))`)
- [reports/rounds/r57_spelling_feature_rubric_abe_benchmark.md](reports/rounds/r57_spelling_feature_rubric_abe_benchmark.md) (7-feature spelling benchmark against 15 historical FSSP writers and Grade 1-3 ABE literature)
- [reports/rounds/r58_line_syntax_and_enclosure_grammar.md](reports/rounds/r58_line_syntax_and_enclosure_grammar.md) (line-slot record template and 7-compartment PERMANOVA note-card taxonomy)
- [reports/rounds/r58_glyph_slant_and_baseline_curvature.md](reports/rounds/r58_glyph_slant_and_baseline_curvature.md) (vertical stem slant vs. `Sit 2` paper-rotation test and ruled vs. unruled baseline curvature)

## Reproduce Everything Offline

Requires Python 3 with `numpy`, `scipy`, and `Pillow` (plus optional system English wordlists for lexical-collision suites):

```sh
# Full 71-suite offline run (uses public-domain FBI scans in data/alt_scans/)
python3 reproduce_all_findings.py

# Text and statistical suites only (64 suites, skips raw image checks)
python3 reproduce_all_findings.py --no-image
```

All 16 high-resolution (`300 DPI`) plates live in [figures/](figures/) (`fig1` through `fig16`) and are mapped to their exact test suites in [docs/FIGURE_TO_SUITE_MANIFEST.md](docs/FIGURE_TO_SUITE_MANIFEST.md).

## Licensing and Excluded Media

- **Code** (`reproduce_all_findings.py`, `explorer/mccormick_explorer.html`): MIT License.
- **Research reports, datasets, manuscripts, and plates (`docs/`, `data/*.tsv`, `paper/`, `figures/`, `reports/`):** CC BY 4.0.
- **Public-domain FBI scans (`data/alt_scans/`):** U.S. federal government works in the public domain under `17 U.S.C. 105(a)`.
- **Excluded third-party press frames:** Eight CNN and Fox 5 broadcast screenshots referenced in local provenance logs as `alt_scans_press/` are excluded from this repository to respect third-party copyright.

<details>
<summary>Citation and sources</summary>

If you use or write about this work, please credit Cinna Davis and cite [itsdavis.com](https://itsdavis.com/) along with this repository (`https://github.com/1337isnot1337/ricky-mccormick-notes`). For a specific statistical result, transcription claim, or figure, please cite the exact hypothesis report, reproducibility suite, or dataset file you used (see [CITATION.cff](CITATION.cff) and [docs/SUPPLEMENT_TABLE_S1_CROSSWALK.md](docs/SUPPLEMENT_TABLE_S1_CROSSWALK.md)).

If author profiles help readers, you are welcome to link to Cinna Davis on [GitHub](https://github.com/1337isnot1337) and [X (Twitter)](https://x.com/1337isnot1337).

</details>
