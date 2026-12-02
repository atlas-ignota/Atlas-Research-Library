---
type: "source"
kind: "legislation"
title: "DFARS 252.204-7012 - Safeguarding Covered Defense Information and Cyber Incident Reporting"
author:
  - "U.S. Department of Defense"
issued: "2024-05"
publisher: "Acquisition.gov"
link: "https://www.acquisition.gov/node/36383/printable/print"
license: "U.S. federal regulatory text"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.acquisition.gov/node/36383/printable/print"
---

# DFARS 252.204-7012 - Safeguarding Covered Defense Information and Cyber Incident Reporting

## Provenance
Official printable Acquisition.gov clause, May 2024 version identified in clause heading. Dot draft checked against definitions and operative paragraphs. No exact clause source note found; related CMMC/NIST sources are distinct works. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
US Department of Defense regulation published by Acquisition.gov. Authoritative clause wording, not evidence that any contractor or AI asset complies. This importer gives a scope reading, not a case-specific legal determination.

## Facts
- Covered defense information must be controlled technical information or other qualifying CUI requiring controls, together with either the DoD provision/contract-identification condition or support-of-performance condition. Exact excerpt: "Collected, developed, received, transmitted, used, or stored" (paragraph(a), Covered defense information(1)-(2)).  As of May 2024 clause, read 2026-11-05. Original regulatory text; capitalization corrected from draft lowercase quotation. ^f1
- Technical-information examples include data sets; covered systems process, store or transmit covered defense information. Model weights/training data are not expressly named. Exact excerpt: "data sets" (paragraph(a), Technical information and Covered contractor information system).  As of May 2024 clause. Original definitions; omission observation from complete clause read. ^f2
- For systems outside government-operated IT-service scope, the applicable SP 800-171 version is that effective at solicitation or authorized by the contracting officer; external cloud services require FedRAMP Moderate-equivalent requirements plus enumerated incident obligations. Exact excerpt: "in effect at the time the solicitation is issued or as authorized by the Contracting Officer" (paragraphs(b)(2)(i) and(b)(2)(ii)(D)).  As of May 2024 clause. Original regulatory requirements, not observed implementation. ^f3
- Rapid reporting means reporting within 72 hours of discovering a cyber incident. Exact excerpt: "within 72 hours of discovery of any cyber incident" (paragraph (a), Rapidly report; paragraph (c)).  As of May 2024 clause, read 2026-11-05. Original regulatory definition and requirement. ^f4
- Images of affected systems and relevant monitoring/packet-capture data must be preserved for at least 90 days after report submission. Exact excerpt: "at least 90 days from the submission of the cyber incident report" (paragraph (e), Media preservation and protection).  As of May 2024 clause, read 2026-11-05. Original regulatory requirement; this clock starts at submission, separately from discovery. ^f5

## Views
The source states operative requirements; no source-authored AI-specific interpretation is recorded here.

## Summary
The clause defines protected defense information by both information category and its relationship to contract performance. It then sets safeguarding, incident reporting, media preservation, forensic access and subcontract flow-down duties. For nongovernment-operated systems it points to SP 800-171 at solicitation or contracting-officer authorization; qualifying external clouds need Moderate-equivalent requirements and incident obligations. Definitions mention datasets and software generally but do not expressly classify model weights. The central library value is the actual coverage test and distinct reporting/preservation clocks. This clause does not by itself establish which assets a particular developer's contract designates, whether requirements are implemented, or whether a certification has been granted.

Coverage requires both a qualifying controlled-information category and one of the specified relationships to contract performance (paragraph a). Technical information includes data sets, but the clause does not expressly classify AI model weights. Its clocks also differ: rapid reporting is within 72 hours of discovery, whereas media preservation lasts at least 90 days after submitting the report (paragraphs a, e). These requirements describe duties, not measured contractor behavior. Applying them to a particular training set, weight checkpoint or cloud service requires the relevant contract and asset classification. No case-specific contract, authorization package or compliance assessment was read.

## Key numbers
- For systems outside government-operated IT-service scope, the applicable SP 800-171 version is that effective at solicitation or authorized by the contracting officer; external cloud services require FedRAMP Moderate-equivalent requirements plus enumerated incident obligations. (paragraphs(b)(2)(i) and(b)(2)(ii)(D)).
- Rapid reporting means reporting within 72 hours of discovering a cyber incident. (paragraph (a), Rapidly report; paragraph (c)).
- Images of affected systems and relevant monitoring/packet-capture data must be preserved for at least 90 days after report submission. (paragraph (e), Media preservation and protection).

## Methods and limits
- Complete official clause read; no underlying contract, adjudication or contractor compliance audit was examined. Scope statements in this note are textual observations, not DoD determinations about specific AI assets.

## 2026-11-06 — codex-1 — gpt-6

Archived DFARS 252.204-7012 - Covered Information and AI Asset Scope - Full text from https://www.acquisition.gov/node/36383/printable/print. Official printable DFARS clause 252.204-7012, May 2024 wording, complete through (End of clause). The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
