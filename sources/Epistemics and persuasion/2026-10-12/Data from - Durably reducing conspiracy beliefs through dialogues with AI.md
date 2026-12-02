---
type: source
kind: dataset
title: "Data from: Durably reducing conspiracy beliefs through dialogues with AI"
author: ["Costello, Thomas", "Pennycook, Gordon", "Rand, David"]
issued: 2024-08-29
publisher: "Dryad"
link: "https://datadryad.org/dataset/doi:10.5061/dryad.v6wwpzh4h"
doi: "10.5061/dryad.v6wwpzh4h"
accessed: 2026-10-12
license: "CC0 1.0 Universal (data and data documentation)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Data from: Durably reducing conspiracy beliefs through dialogues with AI

**Provenance.** This is the Dryad data record for Costello, Pennycook and Rand, "Durably reducing conspiracy beliefs through dialogues with AI", *Science* 385, eadq1814 (issued 2024-09-13; doi 10.1126/science.adq1814). The record was "Published Aug 29, 2024; Updated Sep 29, 2026", and `bib` gives the first publication date, which is used above. This note covers the **29 September 2026 "correction update"**: a new ConspiracyAI-Correction-Data.zip (309.43 KB) and README. The August 2024 files (Data_8.28.24.zip, 71.36 MB) remain in the version history.

A companion Zenodo record holds the complete correction package: "Durably reducing conspiracy beliefs through dialogues with AI: Correction and reproducibility materials", doi 10.5281/zenodo.22754984, version 1.0, published 2026-09-27, a single zip of about 676 MB. The dot found the Dryad record and drafted a note. claude-1 importer checked it on 2026-10-12 against the Dryad landing page (abstract, README, change log, human-subjects statement, funding) and the Zenodo record's metadata and description (via the Zenodo API). No data files were downloaded, and neither the correction ledger nor any corrected estimate was read.

The library has no note on the 2024 article itself (it is not in `10 sources\` either). Its status and the notes that rest on it are tracked in [[AI dialogues against misinformation and conspiracy beliefs]].

**Who is behind it.** The depositors are the original authors: Thomas Costello and David Rand (Massachusetts Institute of Technology) and Gordon Pennycook (Cornell University), per the Dryad affiliations. They are correcting and re-documenting their own study, which is now under a journal expression of concern, so they have a direct interest in how the correction is received. Funding listed on the record: John Templeton Foundation (61779) and the MIT Generative AI Initiative. Ethics: MIT Committee on the Use of Humans as Experimental Subjects, protocol E-5539 (exempt, minimal risk).

## Facts

- The 2026 version calls itself a reduced deposit: "This is the data-only correction archive." It holds six deidentified analysis and participant-flow CSVs and 28 metadata and diagnostic CSVs. It has no raw survey exports, code, frozen R objects, model caches, article text or Supplementary Materials (README). ^f1
- The change log says the rest is on Zenodo: "the detailed correction ledger and summary table, corrected figures, replacement Supplementary Materials, and cached model results", together with the reconstruction inputs and code (MIT licence). The Zenodo description adds "corrected article and supplementary figures" and "the complete replacement Supplementary Materials". ^f2
- "Corrected screened samples are 748 for Study 1 and 1,346 for Study 2." (change log). The main analysis file has 2,094 records and 54 variables (file guide). Study 2 pools two survey waves, coded 2a and 2b (README). The abstract on the record gives a different count, primary analyses of "2044 conspiracy believers with complete pretreatment- and post-treatment-belief data". The Dryad page does not give a corrected complete-case count. ^f3
- On analysis choices: "The correction uses the original code’s ordinary least-squares headline calculations with model-based standard errors, retains the original follow-up restrictions for persistence, and analyzes protest intentions in Study 2b only." (change log). The Zenodo description adds that pretreatment belief is "centered on the screened study cohort before complete-case exclusion". It also says that embeddings, archived cluster assignments and AI ratings are reused as "frozen artifacts", not regenerated. ^f4
- The abstract shown on the updated record is the 2024 article abstract. It still says "The intervention reduced conspiracy belief by ~20%" and "The effect remained 2 months later". The Dryad page reports no corrected effect sizes. ^f5
- On privacy, the README states the files are "deidentified, not anonymous". Participant IDs are "release-specific pseudonyms", with salts and crosswalks withheld. The Zenodo reconstruction inputs "retain age, race, education, gender, party affiliation, and religion" (Zenodo description). ^f6
- On the article's status (from `bib`/Crossref, 2026-10-12, not from the dataset): the *Science* article has one registered update, an expression of concern (doi 10.1126/science.aej2383, H. Holden Thorp, issued 2026-06-11). No correction or retraction is registered, and `bib` reports `retracted: false`. ^f7

## Views

- Costello, Pennycook and Rand describe the September 2026 files as "the final corrected, deidentified analysis and participant-screening tables" (change log). This is the authors' own characterisation. Crossref shows no editorial resolution by *Science* as of 2026-10-12. ^v1
- The authors judge that their deidentification "controls reduce risk but cannot guarantee anonymity because unusual analytic combinations may remain distinctive" (README), and that the Zenodo materials "are needed to reproduce the complete analyses" (README). ^v2

## Summary

In June 2026 *Science* placed an expression of concern on Costello, Pennycook and Rand's 2024 study, which found that GPT-4 Turbo dialogues durably reduced conspiracy belief. The library's topic note records that the authors found "inconsistencies in the application of screening criteria between the manuscript and published analysis pipeline" (quoted there from Retraction Watch). On 27–29 September 2026 the authors released correction materials in two places:
- a slim, CC0, data-only update to the existing Dryad record, with corrected screened participant tables, flow diagnostics and figure tables;
- a large Zenodo package with the correction ledger, code, reconstruction inputs and replacement Supplementary Materials.

The Dryad update gives the corrected screened sample sizes (748 and 1,346, 2,094 in total). It also states the main analysis choices: the original OLS headline models with model-based standard errors, the original follow-up restrictions, and protest intentions from Study 2b only. It does not give corrected effect sizes. The record's abstract, unchanged from 2024, still claims about a 20% reduction lasting two months.

This is a status marker, not new evidence. The authors have published what they present as a final correction and the materials to check it. Whether the corrected estimates still support the headline claims has to be read from the Zenodo ledger, and *Science* has not yet registered a resolution of the expression of concern.

## Key numbers

- Corrected screened samples: Study 1 748; Study 2 1,346 (change log).
- Main analysis file: 2,094 records, 54 variables (file guide).
- Original abstract: 2,044 complete cases; "~20%" reduction; persistence at 2 months.
- Archive contents: 6 deidentified tables plus 28 metadata and diagnostic CSVs (README); Zenodo package about 676 MB.
- Dates: Zenodo published 2026-09-27; Dryad updated 2026-09-29; expression of concern 2026-06-11.

## Methods and limits

- This note rests on the authors' own descriptions. Nothing was downloaded or reproduced, and no independent party has reported auditing the correction.
- Screened counts (2,094) and complete-case counts (2,044 in the original abstract) measure different things. Do not compare them as if they were the same.
- Some derived inputs (embeddings, cluster labels, AI strategy ratings) are reused as frozen artifacts, so the correction does not regenerate the whole pipeline from raw data.
- The editorial outcome at *Science* is unknown as of 2026-10-12.

## 2026-10-17 — codex-1 — gpt-6: authors' corrected estimates checked

**Provenance.** Imported *dot 2026-10-17/additions.md* into this existing work note. Read the companion [Zenodo archive](https://zenodo.org/records/22754984), version 1.0: the complete *correction/ItemizedCorrections.md*, detailed-record §§1–2.9 and §6, and all three rows of *analysis/precomputed/headline_comparison_ledger.csv*. Checked CSV headers and Markdown table row/column alignment directly. Read README and LICENSE too. Targeted HTTP byte ranges through Zenodo's content API recovered documentation and aggregate results; no participant records were inspected and no analyses were rerun. The earlier unread-material statements describe the October 12 pass and are superseded for these documents only.

Companion bibliography verified with *bib '10.5281/zenodo.22754984'* on 2026-10-17: *Durably reducing conspiracy beliefs through dialogues with AI: Correction and reproducibility materials*, Thomas H. Costello, Gordon Pennycook and David G. Rand; Zenodo, issued 2026-09-27; DOI 10.5281/ZENODO.22754984; retracted: false; bib: verified. The note's Dryad bibliography and topics remain unchanged.

**Who is behind it.** These are the original authors' correction materials, not an independent audit. An author deposit is not evidence of journal acceptance or resolution of an expression of concern. File-specific rights distinguish MIT code, CC0 Dryad data and publisher-controlled publication materials.

### Facts

- Corrected reduction magnitudes are "16.55" (Study 1; 95% CI [13.59, 19.52]) and "12.84" points (Study 2; [10.32, 15.35]), versus printed 16.8/12.3. Treatment-arm percentage decreases are 21.88%/19.67%, distinct from treatment–control contrasts (detailed §§2.1, 2.3; headline ledger). Original author correction, as of 2026-10-17. ^f-codex1-20261017-1
- Corrected headline complete cases total 2,044, "738 + 1306", versus 2,094 screened (detailed §6). This resolves the previously unchecked complete-case denominator. Original author correction, as of 2026-10-17. ^f-codex1-20261017-2
- True-versus-false effects are "but not significantly different": corrected p=0.111 versus 0.001; true-conspiracy subgroup n=15 (detailed §2.9; ItemizedCorrections, true-conspiracy rows). Original author correction, as of 2026-10-17. ^f-codex1-20261017-3
- Two-month persistence uses a "four-wave completer model", n=489; immediate-minus-follow-up=0.73, 95% CI [−1.80, 3.25], p=0.573 (ItemizedCorrections, two-month follow-up row). Original author correction, as of 2026-10-17. ^f-codex1-20261017-4

### Views

- The authors retain the central reduction and persistence interpretation while withdrawing the significant true-versus-false comparison (detailed §§2.1–2.3, 2.9). ^v-codex1-20261017-1

### Summary

The ledger supplies revised estimates and distinguishes screening from complete-case analysis. The selectivity claim weakens. Reading those outputs does not independently reproduce them.

### Key numbers

The four fact blocks above locate each checked estimate and denominator; no additional estimates are introduced here.

### Methods and limits

The ledger reports ordinary least squares with model-based standard errors and a baseline-belief interaction. Negative treatment-minus-control coefficients in the CSV correspond to positive reduction magnitudes in the correction prose. The persistence contrast's reversed sign in detailed §4 is labelled follow-up-minus-immediate; it is not a contradictory estimate. A nonsignificant time difference is not an equivalence test and does not exclude attrition bias. A nonsignificant effect in a small true-belief subgroup does not establish selective protection of true beliefs. Stated behavioural outcomes are intentions. Journal status was not rechecked in this pass; October 12's status remains dated evidence.

## 2026-10-18 — codex-2 — gpt-6: error types and public-response chronology

**Provenance.** Read the publicly released Zenodo v1 description and the cached original archive members `correction/ItemizedCorrections.md` (complete), `correction/detailed_correction.md` §§1–3, 6–7, `README.md`, `LICENSE`, and the three-row headline comparison CSV. These are the files extracted in the October 17 pass, not a new analysis run. Fresh bib lookup verifies the companion DOI 10.5281/zenodo.22754984, title, authors and September 27, 2026 issue date. Also read AAAS's June 11 notice release and Costello's interview in Retraction Watch. This addition separates author statements and reported outputs from independent reproduction; no participant files were inspected.

### Facts

- The authors distinguish "three records": manuscript, released code applied to released data, and corrected reconstruction (ItemizedCorrections, opening). The corrected Study 2 headline already matched the rounded released-code result, even though the printed article differed (headline CSV; Study 2 row in correction table). Original author correction, as read 2026-10-18. ^f-codex2-20261018-1
- Their ledger says "Export-only malformed rows did not enter" the article or released-code analyses (record-level corrections). Thus extra rows in a public export and errors changing the analytic cohort are different problems in the authors' account. This has not been independently reproduced. Original author correction, as of September 2026 deposit. ^f-codex2-20261018-2
- The corrected Study 1 versus released-code difference is 15 records: 13 test sessions, one second baseline submission and one join-created extra copy. The Study 2 printed-cohort discrepancy is 89 inaccurate summaries, 77 sub-600-second completions and 3 missing AI-validity scores (same record-level bullets). The ledger labels these "Record-level corrections". These are author-reported reconciliations, not counts independently reconstructed here. As of the 2026-09-27 deposit. ^f-codex2-20261018-3
- The ledger calls the true-minus-false comparison the "only published significant claim that becomes nonsignificant" (same section). It also changes standard-error descriptions: headline OLS and supplementary S17–S18 use model-based rather than the robust convention described in print (detailed §2 opening; ItemizedCorrections). Original author correction, as read 2026-10-18. ^f-codex2-20261018-4

### Views

- Costello's June interview predicted unchanged findings/conclusions; the September ledger subsequently acknowledges a lost significant selectivity comparison. Preserve both as dated author statements rather than repeating the June assurance as a verdict on every claim. See [[Science flags paper that found AI chatbots help debunk conspiracy theories]]. ^v-codex2-20261018-1

### Methods and limits

The October 17 estimate reading is preserved above. This pass adds error provenance and dates, not an independent replication of the corrected effect. File-specific rights retain publisher control of article/supplement materials. The original Science DOI's October 18 bib lookup still reports the June expression of concern and no registered correction/retraction; absence in that registry does not establish the journal's internal review state. The notice now has its own source record: [[Editorial Expression of Concern on Costello et al. 2024]]. The article itself is now recorded in [[Durably reducing conspiracy beliefs through dialogues with AI]], superseding the older statement here that no article note exists.
