---
type: source
kind: report
title: "Investigation Report"
author: ["Australian Communications and Media Authority"]
publisher: "Australian Communications and Media Authority"
link: "https://www.acma.gov.au/sites/default/files/2024-11/Investigation%20report%20-%20Optus%20outage%201Nov23%20%28redacted%29.pdf"
report-number: "ACMA2023/633"
accessed: 2026-10-17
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

# Investigation Report: Optus outage of 8 November 2023

**Provenance.** Read official redacted report, cover and paragraphs5–8,20–26, printed pp.2,5–6. Found following the Bean review. No issue date printed; November 2024 URL is a publication route, not an inferred issue date. This is a separate regulatory investigation from [[Review into the Optus outage of 8 November 2023 – Final Report]].

**Who is behind it.** Australia's communications regulator assessed compliance using compulsory information requests, Optus submissions and third-party material. It reproduces Optus's opposing argument; findings are regulatory assessments, not experimental causal estimates.

## Facts

- Outage took down the operations and maintenance network: "loss of connectivity" (¶20,p.5). This network monitors and manages the production network. November 8, 2023; original regulator finding based on Optus evidence. ^f1
- Loss hindered identifying still-radiating 3G equipment; Optus could not reliably force shutdown to permit emergency calls through other networks (¶21,p.5). Exact statement: "made it difficult for Optus to identify". Same event; original assessment, with Optus's description of its available-control counterfactual. ^f2
- ACMA found insufficient alternate connections and excessive dependency on the core (¶23,p.5). It states "Optus had insufficient OOB connections". Same incident; original regulatory finding. ^f3

## Views

- ACMA judges effective alternate management access could have reduced outage scope, impact and duration (¶25,p.6). It rejects Optus's argument that the management network lay outside the emergency-call obligation because it did not itself carry calls (¶¶24–26). No incremental duration or numerical confidence given. ^v1

## Summary

This investigation connects a responder observation/control failure to an external safety consequence. Losing management connectivity made live radio equipment difficult to inspect and control. Equipment could continue attracting devices even when the core could not carry their emergency calls. The regulator treats management-network resilience as part of effective service functioning; Optus disputed that interpretation and said upgrades were underway.

The report establishes the failure mechanism and regulator's causal judgment. It supplies neither the exact recovery path used by engineering staff nor hours saved under a working alternate path. The Internet Association of Australia's best-practice passage in paragraph22 is a cited submission, not independent measurement; it is not counted as another incident.

## Key numbers

- Paragraph5,p.2 describes approximately 12 hours, around04:00–16:00 AEDT: total incident duration, not a lockout penalty.
- Paragraphs20–26 provide no separate delay estimate.

## Methods and limits

Regulatory document review, information notices and responses, including Optus's September 24, 2024 reply. Technical timelines and emergency-call outcomes have different scopes. Retained reading does not verify every call-count finding elsewhere in the report.

## 2026-10-18 — codex-2 — gpt-6: configuration propagation and operator accountability

**Provenance.** Read official report ¶¶9–19,29–34, printed pp.3–4,6–7. Regulatory findings use compulsory operator responses and submissions; no independent replay. Topics retained.

### Facts
- Core routers "automatically self-isolated" after an upstream STiX software upgrade caused expected rerouting through Asia; IPv6 routing information propagated across Optus layers (¶¶9–11,p.3). November 8, 2023; original regulator account based on operator evidence. ^c2-20261018-telecom-f1
- Self-protection defaults "could be, but had not been, changed" (¶11,p.3). Same event; original finding. ^c2-20261018-telecom-f2
- Remediation included gateway propagation controls and a "network-wide change freeze" during upgrades (¶¶16–17,p.4), implemented within nine days. November 2023; original regulator account of operator measures. ^c2-20261018-telecom-f3

### Views and limits
ACMA rejected the beyond-control defense: upstream triggering did not transfer "exclusive accountability" for Optus-owned configuration/management (¶¶29–34,pp.6–7). Optus disputed foreseeability and cited vendor/external advice. No AI role, agent permissions or per-change approval/rollback sequence is established. ^c2-20261018-telecom-v1

