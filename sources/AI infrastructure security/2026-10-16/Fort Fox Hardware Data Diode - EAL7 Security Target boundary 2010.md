---
type: "source"
kind: "report"
title: "Fort Fox Hardware Data Diode: Security Target, Version 2.04"
author: ["Gedrojc, Bartek"]
issued: "2010-06-03"
publisher: "Fox-IT, Fox Crypto"
link: "https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/Fox%20DataDiode%20Security%20Target%20EAL7%20%28v2.04%29.pdf"
report-number: "TD-10-02-00103"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fort Fox Hardware Data Diode: Security Target, Version 2.04

**Provenance.** Original public Security Target on CC Portal, read for exact TOE and software exclusions. No library full text: p.2 says "No part of this document shall be reproduced" and bars reproduction "without written permission of Fox-IT".

**Who is behind it.** Fox Crypto product author specifies the vendor's assurance claims. A Security Target is a claim specification, distinct from a certifier's report and subsequent incident evidence.

## Facts

- TOE is FFHDD2+ and the document claims "EAL7+" augmented with ASE_TSS.2 and ALC_FLR.3 (§§1–2, cover/claims). Original vendor specification 3 June 2010; government evaluation report not independently read for this product. ^f1
- Hardware "does not contain any logic, firmware or software" (§1.4.1, p.7). Original 2010 scope statement. Fox Core/proxy software CVEs therefore do not by themselves show failure of this hardware TOE. ^f2

## Views

- Fox presents an intentionally simple physical interface as the basis for a very high-assurance one-way property (§§1.3–1.4). Vendor design assessment under its assumptions; not a claim that every surrounding application is secure. ^v1

## Summary

The Security Target identifies the actual object behind Fox's EAL7 claim: the FFHDD2+ physical hardware device. It does not include the protocol-processing software that may be delivered around the diode. That distinction is essential when interpreting later advisories about the broader DataDiode appliance/Core product family.

An attacker may compromise a receiving application or exploit management access without reversing optical flow. Conversely, a certificate for a bare physical interface does not certify the safety of the files permitted to cross it. The 2022 file-transfer path-traversal and parser-denial-of-service advisories concern the software boundary, while this target concerns directionality. The differing version numbers refer to different components and cannot establish an exact common evaluated deployment.

This note uses the target to identify claimed properties and exclusions. It does not independently verify the certifier's complete test evidence, current certificate validity, later product revisions or absence of physical bypasses. The source explicitly restricts reproduction despite its PUBLIC marking, so only this short attributed note is held in the published library.

## Key numbers

Version2.04,3 June 2010; FFHDD2+ target; EAL7 augmentation claims as above. No cost/time data.

## Methods and limits

Vendor Security Target; selected scope/claims pages read. Actual certification report and deployed-system configuration remain separate evidence.
