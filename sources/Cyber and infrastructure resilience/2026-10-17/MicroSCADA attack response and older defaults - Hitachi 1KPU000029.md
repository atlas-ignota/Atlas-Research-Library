---
type: source
kind: report
title: "Mandiant Blog Publication: Sandworm Disrupts Power in Ukraine Using a Novel Attack Against Operational Technology"
author: ["Hitachi Energy PSIRT"]
issued: 2023-11-13
publisher: "Hitachi Energy"
link: "https://publisher.hitachienergy.com/preview?DocumentID=1KPU000029&LanguageCode=en&DocumentPartId=&Action=Launch"
accessed: 2026-10-17
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
report-number: 1KPU000029 (revision 1)
status: unreviewed
standing: noncanonical
---

# Mandiant Blog Publication: Sandworm Disrupts Power in Ukraine Using a Novel Attack Against Operational Technology

**Provenance.** Hitachi's three-page final cybersecurity notification, recovered from the public publisher's unauthenticated document download. Read the PDF's extracted text, pages 1–3. Document title, publication date and revision are printed on page 1; current web metadata uses revision A while the PDF says 1. No full text: page 1 says "must not be reproduced or copied without written permission from Hitachi Energy".

**Who is behind it.** MicroSCADA manufacturer PSIRT; strong product expertise and a reputational interest in emphasizing unsupported software and deployment conditions. This is the OEM's statement, not a utility repair record.

## Facts

- Hitachi says the victim's SCIL-API was "enabled" on an end-of-life version (p. 2, Summary). Repeats [Mandiant](https://cloud.google.com/blog/topics/threat-intelligence/sandworm-disrupts-power-ukraine-operational-technology); as of 2023-11-13. ^f1
- Default disabling began with "v9.4" in "2014" (pp. 2–3, FAQ). Original product-history claim; as of 2023-11-13. This predates the attack, rather than documenting a new post-incident fix. ^f2
- The exposure description includes "Any MicroSCADA versions" with SCIL-API enabled and insecure deployment (p. 2, Which systems are at risk?). Original OEM claim; as of 2023-11-13. ^f3

## Views

- Hitachi recommends supported versions, maintenance releases, network isolation/firewalls and deployment guideline 1MRK511518 (pp. 2–3). Recommendations, with no victim-specific completion evidence. ^v1
