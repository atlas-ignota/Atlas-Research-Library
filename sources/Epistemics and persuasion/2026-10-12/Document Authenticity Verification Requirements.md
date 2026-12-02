---
type: source
kind: standard
title: "Document Authenticity Verification Requirements (Version 1.1, Final Document, July 09, 2024)"
author: ["Schuckers, Stephanie", "FIDO Alliance"]
issued: 2024-07-09
publisher: "FIDO Alliance"
link: "https://fidoalliance.org/specs/idv/docauth/document-authenticity-verification-requirements-v1.1-fd-20240709.pdf"
accessed: 2026-10-12
license: "Copyright © 2024 FIDO Alliance. All Rights Reserved."
tier: 3
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Document Authenticity Verification Requirements (FIDO, v1.1)

**Provenance.**
- What it is: the FIDO Alliance's certification requirements and test procedures for automated identity-document authenticity checks used in remote identity verification. It is a 29-page PDF marked "Final Document, July 09, 2024"; the URL gives version 1.1.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF with `fetch-source` and checked all four of the draft's facts, which all held.
- Lowered from tier 2 to 3: a scope-defining standard with no performance data.

**Who is behind it.**
- The FIDO Alliance, an industry association whose stated mission is "Stronger, Simpler Authentication to Solve the World’s Password Problem" (§2). The document is owned by its Identity Verification and Binding Working Group.
- The editors are Stephanie Schuckers (Clarkson University), a UK Digital Cabinet Office official, and staff of identity-verification vendors and their customers: IDNow, AU10TIX, Idemia, Thales, Jumio, MasterCard and Onfido (p. 1).
- Vendors whose products are certified helped write the test, and they choose which document types are certified (^f4).

## Facts

- **Automated checks only.** "The current version of the certification program handles only automated checks." Any manual review in a commercial product is outside the test (§2.3, p. 5). ^f1
- **Other exclusions.**
  - Selfie matching and liveness are left to other documents (§2.3).
  - "Document Liveness is currently out of scope" (§2.3.2.12, p. 10).
  - "Resistance to the video or image replay of genuine documents stolen through malware or other means is currently out of scope" (§2.3.2.2, p. 8).
  - State-level "Level D attacks are currently out of scope for testing" (§6.2.1.2, p. 17).
  - Tier 1–2 documents are excluded because they lack "sufficient security features to facilitate scaleable and effective fraud detection using only software and through a mobile device" (§2.3.1, p. 6). ^f2
- **Pass marks.**
  - DFRR (genuine documents wrongly rejected) "SHALL meet the requirement of less than 10% for the upper bound of a 95% confidence interval" (§3.1.1, p. 11).
  - DFAR (fraudulent documents wrongly accepted): each Level A, B and C fraud-instrument species "SHALL achieve a DFAR of less than 10%" (§3.1.2, p. 12).
  - A note retained in the final document says these values "should only be seen as examples" and that "The final values for the requirements for DFRR and DFAR will need further discussion within the complete IDWG" (§3, p. 11). ^f3
- **Vendors choose coverage.** "A vendor shall specify the set of document types to be assessed" (§2.3.3, p. 10). A certificate covers only the requested document types, not all documents. ^f4
- **Test sizes conflict.**
  - The statistical procedure requires "at least 100 genuine documents" and at least 300 fraud images (§3.2, p. 12). The test-set section requires "For genuine documents, the test set shall have a minimum size of 300 images" (§6.2, p. 16).
  - Test sizes are set so that a product "may show one error and would still pass" (§3.2, p. 13).
  - The physical test uses 100 genuine documents per document type and at least 100 subjects (§7.2.1–7.2.2, p. 21). ^f5

## Views

- **FIDO Alliance: certified proofing protects FIDO's value.** "Weak account creation and account recovery can undermine FIDO’s value proposition for strong security" (§2, p. 3). The stated aim is to balance attacks against user experience for a "safe" and "simple" solution. ^v1
