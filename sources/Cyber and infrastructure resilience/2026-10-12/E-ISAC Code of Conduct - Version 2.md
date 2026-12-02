---
type: source
kind: standard
title: "Electricity Information Sharing and Analysis Center Code of Conduct"
author: ["North American Electric Reliability Corporation"]
issued: 2023-07-17
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/pa/CI/ESISAC/Documents/E-ISAC%20Code%20of%20Conduct.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Near-miss and incident sharing among infrastructure operators"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Electricity Information Sharing and Analysis Center Code of Conduct

**Provenance.** NERC's published governance specification; version table identifies 2.0, July 17, 2023. Read definitions, departmental roles, separation of functions and sharing restrictions (§§3.9,4.4,5–6), plus version history, with a parallel reader. Found by tracing E-ISAC's confidentiality model. On 2026-10-12 the full-text pass fetched the PDF (the link now redirects to https://www.nerc.com/globalassets/programs/electricity-isac/e-isac-code-of-conduct.pdf; 10 pages) and checked f1–f3, v1 and the Key numbers against it; all match. Full text: E-ISAC Code of Conduct - Version 2 - Full text.

**Who is behind it.** NERC operates E-ISAC and separate compliance functions. The document specifies controls over its own personnel, not evidence that all controls work or that operators trust them.

## Facts

- E-ISAC uses a secure portal to "receive voluntary reports" of security events and off-normal occurrences (§4.4, printed p.4). As of the 2023 specification; original governance text, including non-registered participants. ^f1
- Compliance personnel "cannot have access to the E-ISAC Portal" (§5.2, p.5). As of this edition; original separation requirement, not a verified access-control audit. ^f2
- Information also reported to another NERC department or government "is not Protected Information" under this code (§3.9, p.3). EAP reports and mandatory reports are expressly excluded; other confidentiality policies may still apply. As of 2023; original scope limitation. ^f3

## Views

- NERC establishes voluntary threat-and-mitigation sharing and separation from compliance functions as its operating model (§§1,4–6). This is an institutional commitment; its effect on reporting behavior is not measured. ^v1

## Summary

E-ISAC is a voluntary cyber and physical security information channel inside the same broader organization that administers mandatory reliability compliance. Its code separates personnel, portal access and responsibilities. It also distinguishes attributed and unattributed information, allowing useful threat knowledge to circulate while restricting disclosure of reporting identities and asset locations.

This protection is defined narrowly. Mandatory reports, event-analysis information and information reported elsewhere are not automatically covered by the code's protected-information category. The existence of other confidentiality rules does not erase that distinction. Operators considering participation therefore need a clear description of which route they are using and what that route protects.

The inference is that adoption design needs both trusted reporting channels and a clear connection to whoever can implement corrections. Confidentiality can help solicit evidence, but a promise of protection is not a demonstrated increase in truthful reporting. Likewise, shared threat intelligence does not demonstrate a completed recipient fix.

A pilot could measure willingness to report, completeness of technical detail, applicability assessments and deployed mitigations separately. It should also distinguish information obtained through voluntary ISAC channels from information required by regulatory instruments. The source is useful for governance feasibility and reporting boundaries; outcome evidence must come from operator records, audits or follow-up performance. No recipient implementation rate or avoided-incident estimate is offered here.

## Key numbers

- Version 2.0 dated July 17, 2023; revision extended application across the ERO Enterprise (version history, PDF p.10).
- No reporting-volume or fix-effectiveness statistics.

## Methods and limits

Public process specification. This is not blanket immunity, a guarantee against legally compelled disclosure, or an audit of real enforcement separation. Do not treat EAP reporting as interchangeable with E-ISAC protected reporting. See [[2025 E-ISAC End-of-Year Report]] for observed activity measures and their limits.
