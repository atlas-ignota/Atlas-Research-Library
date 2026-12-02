---
type: "source"
kind: "report"
title: "Extracting a 3DES key from an IBM 4758"
author:
  - "Bond, Mike"
  - "Clayton, Richard"
issued: "2001"
updated: "2002-02-05"
publisher: "University of Cambridge Computer Laboratory"
link: "https://www.cl.cam.ac.uk/~rnc1/descrack/"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.cl.cam.ac.uk/~rnc1/descrack/"
---

# Extracting a 3DES key from an IBM 4758

## Provenance
Original Cambridge demonstration microsite: Summary, FAQ validation answer, Some real results, and Who are we read. Base page footer says last modified 15Nov 2001 but includes explicit 5Feb 2002 update; record both history and update rather than infer a modern date. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
At the time Mike Bond and Richard Clayton were Cambridge Computer Laboratory security PhD students. Bond devised the API attack; Clayton built the FPGA design. They acknowledge Altera's hardware contribution. Researchers reporting their own demonstration; not a bank incident series or regulator's certification review.

## Facts
- Demonstration prerequisites were about 20 minutes uninterrupted privileged physical access, one person's Combine_Key_Parts permission, a$995 FPGA evaluation board and about two days of cracking. Exact excerpt: "about two days of "cracking" time" (Summary, prerequisites).  As of 2001 demonstration; site updated 2002-02-05. Original researchers' demonstration; board price is not total attack cost. ^f1
- Authors distinguish validated hardware/firmware at FIPS 140-1Level 4 and OS atLevel 3 from the unvalidated CCA interface. Exact excerpt: "the Common Cryptographic Architecture has not been validated at all" (FAQ: I heard that the IBM4758 is FIPS Level 4 validated. Have you broken the validation?).  As of 2001-era FAQ. Original researchers' description of certification scope; underlying certificate not independently inspected. ^f2
- Results prose calls the cracking sessions 16 hours and 37 hours, while printed start/end timestamps imply about 18h 12m and 36h 36m. Preserve the discrepancy. Exact excerpt: "two cracking sessions of 16 hours and 37 hours" (Part 6: Some real results).  As of October 2001 trials. Original logs/prose; first 9Oct 17:01:43→10Oct 11:13:22, second 10Oct 18:17:19→12Oct 06:53:36. Elapsed figures are importer arithmetic. ^f3
- 5February 2002 update says CCA2.41 includes targeted fixes but also access-control settings that disable them for compatibility. Exact excerpt: "Extra access control points have been created which disable the fixes" (Summary, NEW:5FEB2002 update).  As of 2002-02-05. Original researchers' update about IBM release, not their post-fix retest. ^f4

## Views
- Mike Bond and Richard Clayton: Certification that excludes the exposed API can leave banks without the assurance they expect; IBM and FIPS should rethink validation marketing. (FAQ validation answer). ^v1

## Summary
The microsite documents an API-level attack on IBM4758 running CCA, using authorized transaction privileges plus offline key search rather than breaching the protected enclosure. It describes the access requirements, FPGA hardware and real cracking logs. The authors explicitly separate the validated cryptographic hardware and operating system from unvalidated CCA behavior. A later update describes IBM's targeted software fixes and compatibility switches that can disable them. The record is useful evidence that assurance scope must include the interface actually used to protect keys. It is one historical demonstration, with no fleet denominator or evidence about modern products. The published session-duration prose disagrees with its own timestamps and should not be silently harmonized.

The summary lists about twenty minutes of uninterrupted privileged access, a US$995 FPGA board and about two days of offline search. The price covers the board rather than total attack cost. Hardware/firmware validation at Level 4 and operating-system validation at Level 3 are the authors’ descriptions; the CCA interface is explicitly outside that validation (FAQ). Results prose and start/end logs disagree about the first cracking-session duration, and the discrepancy is retained. The 2002 update describes fixes and compatibility switches that disable them, with no comparable post-fix retest. It does not establish bank compromise or current HSM vulnerability.

## Key numbers
- Demonstration prerequisites were about 20 minutes uninterrupted privileged physical access, one person's Combine_Key_Parts permission, a$995 FPGA evaluation board and about two days of cracking. (Summary, prerequisites).
- Authors distinguish validated hardware/firmware at FIPS 140-1Level 4 and OS atLevel 3 from the unvalidated CCA interface. (FAQ: I heard that the IBM4758 is FIPS Level 4 validated. Have you broken the validation?).
- Results prose calls the cracking sessions 16 hours and 37 hours, while printed start/end timestamps imply about 18h 12m and 36h 36m. Preserve the discrepancy. (Part 6: Some real results).
- 5February 2002 update says CCA2.41 includes targeted fixes but also access-control settings that disable them for compatibility. (Summary, NEW:5FEB2002 update).

## Methods and limits
- Historical self-reported laboratory demonstration; no independent replication or currentHSM inference. Results contain demonstration cryptographic keys; do not reproduce these in a source note. No comparable post-fix retest presented.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived IBM 4758 Key Extraction - Certification Boundary and Timing Limits - Full text. Canonical summary/index page and all three source-note-cited subpages (FAQ, results, authors). The demonstration account/PIN diagram is omitted and demonstration keys/token values are redacted; other linked microsite sections are listed as outside this selected edition in Converter notes. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
