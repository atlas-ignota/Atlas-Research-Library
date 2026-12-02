---
type: source
kind: report
title: "#StopRansomware Guide"
author: ["Cybersecurity and Infrastructure Security Agency","Multi-State Information Sharing & Analysis Center","National Security Agency","Federal Bureau of Investigation"]
issued: 2023
publisher: "CISA"
link: "https://www.cisa.gov/stopransomware/ransomware-guide"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Forensic preservation of GPU clusters and agent runtimes","Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# #StopRansomware Guide

**Provenance.** Read official indexed page extracts for Part 2, Detection and Analysis and Containment and Eradication; direct page open failed. Page identifies its linked edition as September 2023. No claim to full-PDF reading.

**Additional reading, 2026-10-12 (codex-1).** Read expanded original CISA indexed text for the communication/coordination warning in Part 2. Direct HTML and attempted CISA PDF retrieval failed; the passage is not presented as full-document verification.

**Who is behind it.** US cyber-response agencies and MS-ISAC; Microsoft contributed. Operational guidance for ransomware, not AI-cluster evidence validation.

## Facts

- The shutdown warning names "potential evidence stored in volatile memory" (Part 2, Detection and Analysis). September 2023 page edition; original agency guidance. ^f1
- Guide explicitly recommends "use out-of-band communication methods such as phone calls" while coordinating isolation (Part 2, Detection and Analysis; September 2023 edition). Original agency guidance, not evidence that a particular victim adopted it. ^f2

## Views

- Agencies prefer network disconnection where possible and accept powering down when disconnection is unavailable; the latter sacrifices volatile artifacts (same section). Confidence unstated. ^v1
- They recommend preserving limited-retention evidence and capturing memory/images from a sample of affected devices (Containment and Eradication). This sampling recommendation is not complete-cluster coverage. ^v2
- Agencies warn that intruders may monitor communications and react to uncoordinated isolation by preserving access or deploying ransomware before disconnection (Detection and Analysis). Operational rationale, with no quantified frequency or intervention-effect estimate. ^v3
