---
type: "source"
kind: "report"
title: "NENA Telephony Denial of Service (TDoS) Information Document"
author: ["National Emergency Number Association"]
issued: "2025-07-01"
publisher: "National Emergency Number Association"
link: "https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-INF-045.1-2025_TDoS_202.pdf"
report-number: "NENA-INF-045.1-2025"
license: "Copyright 2022–2025 National Emergency Number Association"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency call abuse, automated threats and TDoS"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NENA Telephony Denial of Service (TDoS) Information Document

**Provenance.** Read NENA's public 18-page information document, especially pp.2–3 and 9–13 (downloads/4a4af01579df7da3.txt). Original approval March 4, 2022; July 1, 2025 is reaffirmation, not a new incident census.

**Who is behind it.** Industry association working group includes public-safety and vendor participants. Expert technical guidance; funding and representative deployment measurements unstated.

**As-of basis.** Unless an observation date is specified, the following describes the source as published or reaffirmed on 2025-07-01.

## Facts

- NENA defines low volume relative to call-taker capacity, medium volume exceeding staff but below network capacity, and high volume exceeding ingress capacity (§2.3, p.9). "Some attacks also include conferencing of multiple call takers" (Executive Overview, p.2). Guidance as reaffirmed 2025; no new measured incident series. ^f1
- Number authentication can coexist with attack traffic from "legitimate call sources" (§3, p.9). It authenticates origin information, not the caller's intent. Technical explanation as reaffirmed 2025. ^f2

## Views

- NENA judges that legacy systems lack effective mitigation for medium/large attacks (§4, pp.10–11), and warns: "The Bad Actor mechanism is not effective if spoofing is used with random identities" (§5, p.13; quote excerpt). Its NG911 mitigations assume deployable border controls, stable identity and prearranged overflow. ^v1

## Summary

The document separates exhaustion of people from exhaustion of network capacity. NG911 can suppress identified abusive origins and distribute calls to available staff. Stable authenticated identity helps repeated-source filtering but does not establish a truthful emergency. Statements about limited deployment retain the older document's context; reaffirmation alone does not establish a 2025 deployment survey.

## Methods and limits

Consensus engineering assessment, without measured success fractions or controlled comparisons. Its repeated historical examples are leads, not independent new observations.
