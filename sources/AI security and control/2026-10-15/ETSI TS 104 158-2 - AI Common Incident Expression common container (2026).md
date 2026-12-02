---
type: source
kind: standard
title: "Securing Artificial Intelligence (SAI); AI Incident Reporting; Part 2: AI Common Incident Expression (AICIE) Common Container"
author: ["ETSI Technical Committee Securing Artificial Intelligence (SAI)", "ETSI"]
issued: 2026-03
publisher: "ETSI"
link: "https://etsi.org/deliver/etsi_ts/104100_104199/10415802/01.01.01_60/ts_10415802v010101p.pdf"
report-number: "ETSI TS 104 158-2 V1.1.1 (2026-03)"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ETSI TS 104 158-2 V1.1.1 (March 2026): AICIE Common Container for AI incident reporting

**Provenance.** An ETSI Technical Specification, V1.1.1, dated 2026-03. A delegated reader found it while searching for adopted AI incident formats and retrieved the PDF with `fetch-source`. This lane read clauses 1–4 and the field definitions in this session, and grepped Annex A (the JSON Schema). Part 1 (ETSI TS 104 158-1, the AICIE Global Framework) was also retrieved by the reader but not read here. The foreword reportedly lists a Part 3 "Security Container" that was not found published. No full text is made, because the document carries this notice: "No part may be reproduced or utilized in any form or by any means, electronic or mechanical, including photocopying and microfilm except as authorized by written permission of ETSI" (p. 2).

**Who is behind it.** ETSI's Technical Committee on Securing AI, an industry-led European standards body. The specification says it is "derived from work of the OECD, published government and industry requirements, and other current researchers and providers of AI incident reporting" (Introduction, p. 5). Its informative references include the OECD common reporting framework, CSET's mandatory-regime report, AIID, AVID and the OWASP GenAI exploit round-up (clause 2.2). Bieringer et al. say their AI security incident taxonomy "has been adopted as the basis for the ETSI reporting standard for AI common incident expressions" ([[Practice-Informed, Practice-Ready - AI security incident taxonomy (Bieringer et al 2026)]]). Part 2's fields, however, follow the OECD framework almost one for one.

## Facts
- The format is a JSON record of "minimum essential information": "BOLD field names are mandatory, enum=enumeration, cb=checkbox" and the schema is defined "using the JSON Schema in Annex A" (§4.1.1, p. 8). ^f1
- The required fields are version, title, incident description, system relationship, submitter information, incident material, severity and harm type (§§4.1.2–4.1.13, pp. 9–11). For example, "This required value without any constraints describes the AI incident" (§4.1.4) and "This required value without any constraints describes the AI incident supporting materials address location - preferably as a persistent, precise, accessible Uniform Resource Location (URL)" (§4.1.9, p. 10). ^f2
- Agent-relevant fields are optional and copy the OECD wording. Examples: "This optional value without any constraints describes a title for the name and version of the AI system(s) or product(s)" (§4.1.10, p. 10); one field for organisations that "developed and/or deployed" the product (§4.1.11); "the maximum autonomy level" in four OECD levels (§4.1.28, p. 14); "actions taken" as "prevention mitigation ceasing remediation" (§4.1.29); and "steps taken to reproduce the AI incident" (§4.1.30, p. 14). ^f3
- The only date field is "the date of first known occurrence of the AI incident in Coordinated Universal Time" as year-month-day (§4.1.7, p. 10). The common container has no fields for tools, permissions, logs, scaffold, or detection, containment or stop times. This is this lane's reading of all 31 field clauses. ^f4
- Part 1 leaves most fields optional: "Part 1 … enables many different containers. Most of the information fields optional" (Introduction, p. 5). ^f5

## Views
- ETSI positions the container as an attempt "to bridge the highly diverse reporting and user communities" (Introduction, p. 5). It gives no evidence of piloting, completion burden or fill rates. ^v1

## Summary
TS 104 158-2 turns the OECD's 29-criterion common reporting framework ([[Towards a common reporting framework for AI incidents - OECD 2025]]) into a machine-readable JSON record with 31 fields: the OECD criteria plus a version field and minor renamings. It keeps the OECD's choices: few mandatory fields (eight, mostly descriptive), and optional system name and version, autonomy level, actions taken and reproduction steps. It adds nothing agent-specific, so an investigator still lacks tools and permissions, logs, scaffold, and detection and stop times. Its importance is as the first formal standard to encode the OECD set, making that set a de facto interchange baseline in Europe. Any agent supplement would extend this container, probably through the separate security container that Part 1 allows.

## Key numbers
- 31 field clauses (§§4.1.2–4.1.31); 8 required (^f2).
- Schema version 1.0.0 (§4.1.2).

## Methods and limits
- A specification, not an evaluation. Pages are the printed ETSI page numbers in the extracted text. The schema's enumeration lists contain minor errors (for example, "incident" appears twice in the severity list at §4.1.12).
- Part 3 was not found, so its security-specific fields are unknown.
