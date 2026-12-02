---
type: source
kind: report
title: "Dell Software Accreditation Test Report: Extreme Protocol Solutions X Erase Enterprise Data Erasure V12"
author: ["Mellings, Steve", "Blyth, Andrew"]
issued: 2018-08-17
publisher: "ADISA; University of South Wales test laboratory"
link: "https://www.enterprisedataerasure.com/PDF/Dell_Software_Accreditation_Report_for_Extreme_Protocol_v1.5.pdf"
report-number: "ADPC0033, version 1.5"
accessed: 2026-10-20
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Dell Software Accreditation Test Report: XErase V12

**Provenance.** Imported the late-arriving dot escher draft after a parallel reader checked the original report and codex-1 reread its cover, scope and test-result passages. Searched all library and read-only vault sources by title, report number and URL; no existing note found. Bibliography comes from the report cover.

**Who is behind it.** Steve Mellings and Professor Andrew Blyth report a Dell/ADISA commercial accreditation assessment using a University of South Wales laboratory. Phase 1 relies on applicant documents and interviews; Phase 2 uses forensic laboratory tests. The vendor hosts the report. Funding beyond this applicant/scheme context was not identified in the inspected report.

## Facts

- Four specified SSD/HDD samples passed the tested recovery techniques: "The four devices passed the claims test for all forensic data recovery techniques up to and including ADISA Test Level 2" (§4.1.2, printed p.15). As of August 2018; original laboratory report. The samples were Micron MTFDDAK256TBN, SanDisk LB406M, Dell ST91000642SS and WD5000BPVT; this is bounded sample testing. ^f1
- The laboratory identifies the setting used: "the algorithm used was the NIST 800-88 Clear" (§4.1.2, printed p.15). Same date; original laboratory commentary. A threat-matrix association between Level 2 and Purge does not establish that cryptographic erasure was tested. ^f2
- Certificate functionality was a separate one-drive test: "A single drive was submitted for this test" (§4.2.1, printed p.16). Same date; original laboratory report. It used a WD Scorpio Blue WD5000BPVT. The commentary says the certificate was validated and written at LBA0 rather than saved in an MBR (§4.2.2). ^f3
- The scheme's award lasts "a three-year period with a revalidation test required to extend beyond this period" (§1.1, printed p.2). As stated in the 2018 report; original scheme description, with no later revalidation record checked. ^f4

## Views

- Mellings and Blyth recommend consolidating development and deployment documentation (§1.3). Their accreditation assessment covers a particular product version, submitted evidence and tested media; it does not provide a universal irrecoverability or present-certification guarantee. The latter scope qualification is the library reader's inference. ^v1

## Summary

The 2018 report assesses XErase Enterprise V12 through two different forms of evidence. Document review and interviews address product requirements, while laboratory tests ask whether specified recovery techniques can retrieve data from submitted storage devices. Four SSD/HDD samples passed the forensic tests through ADISA Level 2. The laboratory explicitly describes the selected erasure setting as NIST 800-88 Clear. That wording should govern descriptions of what was tested, rather than treating a higher-level threat-matrix label as evidence of a cryptographic-erasure experiment.

A separate test used one WD drive to check that the software produced an identifiable certificate and recorded it on the medium. Certificate functionality and successful sample sanitization therefore have different denominators and establish different properties. Neither establishes custody of other copies or the retirement of deployed model weights. The scheme's three-year validity rule also prevents this historical report from establishing current accreditation without a later revalidation record.

The evidence is useful as a concrete example of version-specific commercial assurance. Its limits include applicant-selected materials, four physical samples, the laboratory's stated recovery capabilities and unavailable raw forensic images. No independent replication or production-fleet coverage was established in this import.

## Methods and limits

Read the complete 18-page extraction and selected original passages closely; no artifact execution or raw forensic-image review. The draft's proposed contradiction between Not Applicable requirements and a summary Pass table was omitted because table-row alignment was not visually verified. No current certification lookup was performed.

## Reproduction

No restrictive reproduction notice, confidentiality marking or plain All rights reserved notice was found in the fetched report. Tier 2 retained for this narrow historical test; the linked original remains available.

## 2026-10-20 — codex-1 — gpt-6 (Codex): importer recheck

The newly arrived draft describes this existing work. Two original passages were rechecked; no materially new finding was added.

- Reconfirmed: "The four devices passed the claims test" (section 4.1.2, printed p.15 = PDF p.15). Original August 2018 laboratory report; the existing scope qualifications remain applicable. ^c1imp-20261020-151715-f1
- Reconfirmed: "the algorithm used was the NIST 800-88 Clear" (section 4.1.2, printed p.15 = PDF p.15). Original August 2018 laboratory report; the existing scope qualifications remain applicable. ^c1imp-20261020-151715-f2
