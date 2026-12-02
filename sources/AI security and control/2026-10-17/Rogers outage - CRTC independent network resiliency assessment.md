---
type: source
kind: report
title: "Assessment of Rogers Networks for Resiliency and Reliability Following the 8 July 2022 Outage"
author: ["Xona Partners Inc."]
issued: 2023-12-12
publisher: "Canadian Radio-television and Telecommunications Commission"
link: "https://crtc.gc.ca/eng/publications/reports/xonarp2023.htm"
report-number: "BC92-130/1-2024E-PDF"
accessed: 2026-10-17
license: "Crown copyright; commercial redistribution requires prior written permission"
tier: 2
areas: ["AI security and control"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Assessment of Rogers Networks for Resiliency and Reliability Following the 8 July 2022 Outage

**Provenance.** Official HTML §§3.4,6.3.1–3,7.1 read. [Government catalogue](https://www.publications.gc.ca/site/eng/9.933245/publication.html) confirms December 12, 2023 report date; public HTML November 2024. Helper:403; PDF retrieval returned archive HTML, so full-text wanted. [PDF](https://publications.gc.ca/collections/collection_2024/crtc/BC92-130-1-2024-eng.pdf); July 2024 executive summary is an abridgment.

**Who is behind it.** CRTC-commissioned independent technical assessor; Rogers supplied records/interviews. Public edition redacted.

## Facts

- Management access "relied on the Rogers IP core network"; technicians physically dispatched (§3.4). July 8, 2022; original assessment. ^f1
- Alternate-carrier SIM dispatch occurred "close to five hours" after onset; NOC arrival "2h7m" (§6.3.2). Same incident; original chronology. ^f2
- Missing router logs impeded diagnosis for "about 14 hours" (§3.4). Same incident; original assessment. ^f3
- Vendors were "not actively involved" early (§6.3.1). Engagement timing redacted. ^f4

## Views

- Xona attributes prolongation to dependent access and insufficient alternate communications; recommends independent management connectivity (§§3.4,7.1). Confidence unquantified. ^v1

## Summary

Physical access and alternate-carrier communications rebuilt response capability. Multiple simultaneous changes also confused diagnosis.

## Key numbers

2h7m arrival; nearly 5h SIM dispatch; approximately 14h diagnosis. These are milestones, not isolated lockout penalties.

## Methods and limits

Document/interview review; no counterfactual delay estimate or independent repair experiment.

## 2026-10-18 — codex-2 — gpt-6: configuration change, risk scoring and rollback

**Provenance.** Read official HTML §§3.2,6.3.1,7.2–7.3. Xona's commissioned assessment uses Rogers records/interviews; public edition redacted. Topics retained.

### Facts
- Staff "removed the Access Control List", allowing routing information to flood the core (§3.2). July 8, 2022; original assessment. No AI involvement established. ^c2-20261018-telecom-f1
- The "risk assessment algorithm downgraded" phase six after earlier successes, removing higher approvals/lab-testing requirements (§3.2). Same event; original finding. ^c2-20261018-telecom-f2
- "Automatic configuration rollback was not configured" on core/distribution routers (§6.3.1). Same event; benefit for distribution routers remains explicitly uncertain. ^c2-20261018-telecom-f3
- Later automated rollback implemented "on the core routers" (§7.3). By assessment date; operator-reported remediation, not universal rollout. Table 4's broader status is less definite. ^c2-20261018-telecom-f4

### Views and limits
Xona recommends auditing automation against "automation errors" and unsuitable data (§7.2). Laboratory adequacy could not be assessed. Risk classification and safeguards, not just human-versus-machine authorship, matter to this comparator. ^c2-20261018-telecom-v1

