---
type: "source"
kind: "report"
title: "Source Code Audit on vLLM"
author: ["JJ","Vervier, Markus","Abel, Niklas","El Baaj, Yassine"]
issued: "2026-10-06"
publisher: "X41 D-Sec GmbH"
link: "https://ostif.org/wp-content/uploads/2026/10/X41-OSTIF-vLLM-Audit-Public-Report-2026-10-06.pdf"
accessed: "2026-10-15"
license: "CC BY-SA 4.0, except separately licensed logos, fonts and images"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
subtitle: "for the Open Source Technology Improvement Fund: Final Report and Management Summary"
commissioned-by: "Open Source Technology Improvement Fund"
edition: "Revision 3, Final Public Version; September retest incorporated in revision 2"
reviewed-url: "https://ostif.org/wp-content/uploads/2026/10/X41-OSTIF-vLLM-Audit-Public-Report-2026-10-06.pdf"
---

# Source Code Audit on vLLM

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full final public report read: initial scope v0.14.0, September retest v0.29.0.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://ostif.org/wp-content/uploads/2026/10/X41-OSTIF-vLLM-Audit-Public-Report-2026-10-06.pdf>).

## Who is behind it
Commercial assessor X41, commissioned through OSTIF; consulting and fundraising incentives apply.

## Facts
- Four consultants used "68 person-days"; five security findings comprised one critical and four high, distinct from 15 informational notes (Dashboard; §3). As of 2026-10-15 reading; original source account. ^c2i1209-52-f1
- Retesting classified 3/5 security findings fully and 2/5 partly remediated. Authentication and two embedding findings were resolved "for default deployments"; enabling the optional embedding features retains allocation risks. Partial fixes concern schema and media budgets (§2; §§7.1.1, 7.1.3, 7.1.5). As of 2026-10-15 reading; original source account. ^c2i1209-52-f2
- Informational remediation was six full, four partial, five unresolved. Four unresolved items remain "operator responsibilities": authentication, transport encryption, inter-instance trust and container restrictions (§2). As of 2026-10-15 reading; original source account. ^c2i1209-52-f3

## Methods and limits
White-box review, targeted API tests, fuzzing and retesting, not fleet measurement. API tests used v0.8.5.post1 despite the declared v0.14.0 scope (§10.2).

## Views
X41 warns that security depends on the recommended trusted network (§3). Its informational classification therefore does not establish safety outside that boundary. ^c2i1209-52-v1

## Summary

X41 audited vLLM and retested reported issues against a later release. Five vulnerabilities and fifteen informational issues were tracked separately. Three security findings were fully repaired and two partly repaired; default deployment gates resolve some risks while optional configurations retain responsibilities. Four unresolved informational concerns cover authentication, transport security, inter-instance trust and container capabilities. The report supplies concrete remediation evidence while showing that safer defaults cannot substitute for deployment-boundary assumptions.

## Key numbers

- 4 consultants; 68 person-days; 1 critical+4 high findings; 15 informational (p 4/§3).
- Retest 3 fully+2 partly remediated security findings (§2 p 6).
- Informational 6 fully+4 partly+5 unresolved (§2).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Dashboard p. 4; §3 p. 7 and §2 Retest Summary p. 6. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

Licensed full text: Source Code Audit on vLLM - Retested Fixes and Deployment Responsibilities - Full text.

