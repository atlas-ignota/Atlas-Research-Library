---
type: source
kind: report
title: "Results for 2025 Remote Identity Validation Rally Selfie Match to Document Track"
author: ["U.S. Department of Homeland Security, Science and Technology Directorate", "Maryland Test Facility"]
issued: 2025-10-01
publisher: "DHS Science and Technology Directorate / Maryland Test Facility"
link: "https://mdtf.org/Files/Open?key=RIVR-SMTD-Printable-Results.pdf"
accessed: 2026-10-12
license: "Attribution and share-alike (DHS S&T data-use statement in the report)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Results for 2025 Remote Identity Validation Rally Selfie Match to Document Track

**Provenance.**
- What it is: a 13-page results report for the selfie-to-document face matching track of DHS S&T's 2025 Remote Identity Validation Rally (RIVR). The PDF is stamped "Generated on October 01 2025", which is used as `issued`.
- It is one of three separate track reports. The others are [[Results for the 2025 Remote Identity Validation Rally Identity Document Validation Track]] and [[Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track]].
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF and the results page (https://mdtf.org/rivr/Results) with `fetch-source`. It checked all five of the draft's facts, and all held.
- How the tables were read: the document-image tables (pp. 5–12) extract as interleaved number runs. Values were assigned by column order and confirmed by arithmetic (count ÷ total = printed rate) and against the results page's worst-case values (for example MTDS 13 document FTXR "<37.47%" and FNMR "<9.3%"), which matched.
- Lowered from tier 1 to 2.
- Reuse terms: attribution and share-alike. Required attribution: “These data were shared by permission of the Department of Homeland Security Science and Technology Directorate (DHS S&T). Use of these data in whole or in part does not constitute an endorsement by DHS S&T, the Maryland Test Facility (MdTF), or SAIC.” (Use of These Data, p. 1.)

**Who is behind it.**
- A DHS S&T evaluation at the Maryland Test Facility, with SAIC named in the attribution.
- Vendors volunteered and are aliased "To comply with information sharing agreements between DHS and the MTDS providers" (p. 1). No DHS product is under test.

## Facts

- **Scope.** The track tests match-to-document subsystems (MTDSs) on their ability "to match a selfie photo to a photo of a genuine U.S. state-issued ID card". Images were "captured in a controlled environment on modern smartphones, with reasonable effort to control image quality", and faces were compared "in 1:1 verification operations". ^f1
- **Threshold.** "All verifications were performed using the biometric threshold provided to achieve a false match rate below 1 in 10,000" (p. 1). ^f2
- **Scale.** 16 systems; 3 phones; images "gathered in data collection events in Maryland and California" (results page). ^f3
- **Two kinds of impostor.** False match rate (FMR) is reported for all impostor pairs and for "SSS", meaning impostors with similar age, same sex and same race (p. 2). ^f4
- **What FNMR excludes.** The false non-match rate (FNMR) is computed over "mated selfie-document template pairs" (p. 2). Images that failed to produce a template are reported separately as failure-to-extract rates (FTXR), so FNMR alone omits them. ^f5
- **Requested versus achieved FMR.** "Measured FMR values are the actual result of computations using the biometric threshold provided" (p. 13). Examples (p. 13):
  - MTDS 2: 1,218 of 7,886,169 non-mated pairs (0.0002), and 421 of 250,544 SSS pairs (0.0017), about eleven times higher.
  - MTDS 6: 95,241 of 7,863,895 (0.0121).
  - MTDS 16: 2,853 of 250,566 SSS pairs (0.0114).
  - Computed from the p. 13 counts, 8 of 16 systems exceeded 1 in 10,000 on all impostor pairs, and 13 of 16 did on SSS pairs. Some only marginally: MTDS 10 had 26 of 250,483. ^f6
- **Extraction and matching are separate gates.**
  - MTDS 13 made no false matches: 0 of 7,531,236 overall and 0 of 237,168 SSS (p. 13). But it failed to extract a face from 112 of 299 Maryland IDs photographed on the Samsung, and then falsely rejected 17 of the remaining 185 pairs (p. 11). Its overall FNMR was 0.0668 (Pixel), 0.0424 (iPhone) and 0.0917 (Samsung) (p. 10).
  - MTDS 14 had no false non-matches on any phone, with document extraction failures of 1 of 1,628, 1 of 1,625 and 4 of 1,625 (p. 11). ^f7
- **Some systems rejected most genuine users.**
  - MTDS 6: FNMR 0.9919, 0.9839 and 0.9796 (Pixel, iPhone, Samsung; p. 7).
  - MTDS 8: 0.5616, 0.5651 and 0.5231 (p. 8).
  - MTDS 5: 0.6665, 0.6828 and 0.6708 (pp. 6–7). ^f8
- **Selfie extraction.** Selfie FTXR was 0 for all 16 systems on all three phones (pp. 3–4). ^f9

## Views

- **DHS S&T / MdTF: report the worst case.** The results page shows "the “worst case” performance, the combination of smartphone and document state of issue where the MTDS had the highest error rate" (Selfie Match to Document Results). Unlike the PDF, it does not show average performance. ^v1

## Summary

The match-to-document track asks whether commercial systems can tell that the person in a smartphone selfie is the person on their ID card, and reject strangers. Sixteen systems were tested on volunteers from Maryland and California, with three phones, under controlled capture. Each vendor supplied a threshold meant to give fewer than 1 false match in 10,000.

Many did not achieve that target. Half exceeded 1 in 10,000 on random impostor pairs, and 13 of 16 exceeded it on demographically similar impostors, which are the realistic threat for someone borrowing a relative's or look-alike's ID. One system falsely matched about 1.2% of random pairs while also rejecting about 98–99% of genuine pairs. Others rejected more than half of genuine users. The system with zero false matches could not read the face on about 37% of Maryland IDs captured on one phone. A few systems did well on every measure. MTDS 12, for example, shows worst cases of document FTXR "<0.35%", FNMR "<0.08%" and FMR "<0.01%" on the results page, and 11 of 250,384 on SSS pairs (p. 13).

Face matching is the step that binds a remote "verified human" to a government document. These results show that a vendor's claimed operating point is not an achieved one. They also show that headline error rates must be read alongside extraction failures and look-alike impostors. All documents are genuine US IDs from two states, and captures are controlled, so the results are a best case for real-world use. Forged documents, morphs and deepfaked selfies are out of scope. Field results for complete products are in [[A large-scale study of performance and equity of commercial remote identity verification technologies across demographics]].

## Key numbers

- 16 systems; 3 phones; about 1,625–1,628 selfie and document images per phone (pp. 3–5). There were about 7.5–7.9 million non-mated pairs and about 237,000–251,000 SSS pairs per system (p. 13).
- Overall FMR range (p. 13): 0 of 7,531,236 (MTDS 13) to 95,241 of 7,863,895 = 0.0121 (MTDS 6).
- SSS FMR range (p. 13): 0 (MTDS 13) to 0.0114 (MTDS 16).
- Overall FNMR range: 0 (MTDS 14) to 0.9919 (MTDS 6, Pixel) (pp. 7, 11).
- Worst document FTXR on the results page: MTDS 13 at 37.47% (Maryland IDs on the Samsung, 112 of 299; p. 11).

## Methods and limits

- **Narrow sample.** Genuine documents only, from two states, under controlled capture. There were no fraudulent documents, morphs or synthetic selfies.
- **Pairs, not people.** Millions of comparisons come from about 1,600 volunteers per phone, so impostor pairs are far from independent samples of people.
- **Single operating point.** Each vendor set one threshold, and no error-trade-off curves are given.
- **Unexplained mismatch.** The results page's worst-case FMR for MTDS 6 is "<1.66%", higher than any FMR in the PDF's table (1.21% overall, 0.79% SSS). The page aggregates by phone and state, which the PDF's FMR table does not show, so the difference cannot be reconciled from what was read.
- **Anonymous vendors.** Aliasing prevents linking results to products.
