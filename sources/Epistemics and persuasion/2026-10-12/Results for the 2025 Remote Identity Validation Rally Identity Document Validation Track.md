---
type: source
kind: report
title: "Results for the 2025 Remote Identity Validation Rally Identity Document Validation Track"
author: ["U.S. Department of Homeland Security, Science and Technology Directorate", "Maryland Test Facility"]
issued: 2026-02-10
publisher: "DHS Science and Technology Directorate / Maryland Test Facility"
link: "https://mdtf.org/Files/Open?key=RIVR-IDV-Printable-Results.pdf"
accessed: 2026-10-12
license: "Attribution and share-alike (DHS S&T data-use statement in the report)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Results for the 2025 Remote Identity Validation Rally Identity Document Validation Track

**Provenance.**
- What it is: an 8-page results report for one of the three tracks of DHS S&T's 2025 Remote Identity Validation Rally (RIVR). The PDF is stamped "Generated on February 10 2026", which is used as `issued`.
- The three tracks are separate reports with their own titles and dates, so each has its own note: this one, [[Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track]] and [[Results for 2025 Remote Identity Validation Rally Selfie Match to Document Track]]. A shared results page (https://mdtf.org/rivr/Results) shows each system's worst-case values.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF, the results page and the RIVR event page (https://mdtf.org/rivr) with `fetch-source`. It checked all five of the draft's facts, and all held.
- How the tables were read: they extract as unlabelled runs of numbers. Values were assigned to columns by order, then checked by arithmetic (count ÷ total = rate) and against the results page's worst-case figures, which all matched.
- Lowered from tier 1 to 2.
- Reuse terms: "These data are shared with the provisions of attribution and share-alike". The required attribution is: “These data were shared by permission of the Department of Homeland Security Science and Technology Directorate (DHS S&T). Use of these data in whole or in part does not constitute an endorsement by DHS S&T, the Maryland Test Facility (MdTF), or SAIC.” Also: "If you remix, transform, or build upon the material, you must distribute your contributions with the same provisions as the original." (Use of These Data, p. 1.)

**Who is behind it.**
- A US government evaluation run at the Maryland Test Facility (MdTF) for DHS S&T. SAIC is named in the attribution statement. A paper by SAIC and DHS staff says SAIC's Identity and Data Sciences Laboratory runs these scenario tests for the DHS S&T Biometric and Identity Technology Center ([[Robustness of Presentation Attack Detection in Remote Identity Validation Scenarios]], Acknowledgments).
- DHS has no product in the test. Vendors volunteer and are aliased "To comply with information sharing agreements between DHS and the DVS providers" (p. 1), so results cannot be tied to named products.
- The framing is an industry challenge: RIVR "challenges industry to deliver secure, accurate, and easy-to-use remote identity validation technologies" (p. 1).

## Facts

- **Scope.** The track tests document validation subsystems (DVSs) "on their ability to classify genuine U.S. state-issued IDs as valid and fraudulent IDs as invalid". Document images were "captured in controlled environments on modern smartphones, with reasonable effort to control image quality", and both front and back were processed (p. 1). There were seven DVSs and three phones: iPhone 14, Pixel 7 and Galaxy S22. Systems were submitted as Docker containers, with the final deadline on 22 August 2025 (RIVR event page). ^f1
- **Test set.**
  - Genuine IDs were "validated by a multi-spectral government ID validation tool". One Samsung capture was dropped for quality.
  - Fraudulent documents "were collected in partnership with the DHS Homeland and Security Investigations (HSI) Laboratory" (p. 2).
  - Counts: 2,032 genuine documents (2,031 on the Samsung) and 1,938 fraudulent documents on each phone (pp. 3–8).
  - Genuine IDs by state: California 1,298, Maryland 526, Virginia 97 and District of Columbia 55 (p. 5).
  - The types of fraud are not described. ^f2
- **Definitions.** A false rejection is a genuine document for which the subsystem "returned an error or deemed invalid" (p. 2). System errors on genuine documents are therefore already inside the document false reject rate (DFRR). ^f3
- **Best balance.** DVS 6 had a DFRR of 2.95%, 1.77% and 3.15% (iPhone, Pixel, Samsung; p. 7) and a document false accept rate (DFAR) of 0.62%, 0.72% and 0.88% (12, 14 and 17 of 1,938; p. 8). ^f4
- **Trade-offs.**
  - DVS 5 rejected only 0.59%, 0.59% and 0.20% of genuine documents (pp. 6–7) but accepted 11.92%, 13.78% and 13.05% of fraudulent ones (p. 8).
  - DVS 1 accepted 72.76%, 76.68% and 71.26% of fraudulent documents (p. 8).
  - DVS 4 rejected 97.29% of genuine documents captured on the iPhone (p. 6). ^f5
- **Variation by state and phone.**
  - DVS 1 rejected 54 of the 55 DC IDs on every phone (DFRR 0.9818; p. 5), against 11–17% overall.
  - DVS 7's DFRR was 60.73% on the iPhone but 7.87% on the Pixel (p. 7).
  - The results page shows each system's "highest relevant error rate over all smartphones tested" (Document Validation Results). ^f6

## Views

- **DHS S&T / MdTF: measure both fraud and access.** "It is important to understand the performance of these systems and the degree to which they may reduce fraud while maintaining access to services" (results page, introduction). The report scores both errors and makes no overall ranking. ^v1

## Summary

DHS's 2025 rally tested seven commercial systems that judge from smartphone photos whether a US state ID is genuine. About 2,000 genuine IDs from volunteers and about 1,900 fraudulent documents from the DHS forensic lab were photographed front and back on three phones under controlled conditions.

Performance varied enormously, and the two error types traded off. One system (DVS 6) wrongly rejected about 2–3% of genuine IDs and accepted under 1% of fakes. Another (DVS 5) almost never rejected genuine IDs but passed 12–14% of fakes. One (DVS 1) passed more than 70% of fakes, and one (DVS 4) rejected 97% of genuine IDs on one phone. Results also swung with the phone and the issuing state; one system rejected nearly every DC licence.

This measures one link in remote identity proofing, the step that personhood-credential proposals often lean on. A "document check" is not a uniform guarantee: the best systems are good under controlled capture, but buyers cannot see which product is which, and many products fail badly on one error or the other. The test covers only four US jurisdictions, controlled image capture and an undisclosed mix of fraud types. It says nothing about non-US documents, home capture conditions, or adversaries adapting to a known system. The certification standard for this step is [[Document Authenticity Verification Requirements]].

## Key numbers

- 7 systems; 3 phones; 2,032 genuine and 1,938 fraudulent documents per phone (pp. 3–8).
- DFRR by system (iPhone / Pixel / Samsung; pp. 5–7):

  | System | iPhone | Pixel | Samsung |
  |---|---|---|---|
  | DVS 1 | 17.37% | 11.02% | 11.37% |
  | DVS 2 | 5.12% | 6.30% | 5.07% |
  | DVS 3 | 19.39% | 19.34% | 17.38% |
  | DVS 4 | 97.29% | 63.29% | 76.51% |
  | DVS 5 | 0.59% | 0.59% | 0.20% |
  | DVS 6 | 2.95% | 1.77% | 3.15% |
  | DVS 7 | 60.73% | 7.87% | 10.14% |

- DFAR by system (iPhone / Pixel / Samsung; p. 8):

  | System | iPhone | Pixel | Samsung |
  |---|---|---|---|
  | DVS 1 | 72.76% | 76.68% | 71.26% |
  | DVS 2 | 13.05% | 12.33% | 13.16% |
  | DVS 3 | 5.68% | 5.47% | 5.42% |
  | DVS 4 | 6.40% | 10.27% | 3.30% |
  | DVS 5 | 11.92% | 13.78% | 13.05% |
  | DVS 6 | 0.62% | 0.72% | 0.88% |
  | DVS 7 | 39.16% | 69.20% | 48.71% |

## Methods and limits

- **Narrow conditions.** Capture was controlled and quality-managed. Documents came from four US jurisdictions, mostly California and Maryland.
- **Unknown fraud mix.** The composition and sophistication of the fraud set are not reported.
- **Not independent samples.** The same documents appear on all three phones, and counts are documents, not people.
- **No uncertainty.** Each system ran at a single, vendor-chosen operating point. There are no confidence intervals, and the results page reports worst cases over phones.
- **Component, not the full app.** Containerised algorithms processed stored images; vendors' capture apps and user guidance were not part of the test.
- **Anonymous vendors.** Aliasing prevents procurement use.
