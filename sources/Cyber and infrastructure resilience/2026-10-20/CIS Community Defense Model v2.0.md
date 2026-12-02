---
type: "source"
kind: "report"
title: "CIS Community Defense Model v2.0"
author: ["Center for Internet Security"]
issued: "2021-09-29"
publisher: "Center for Internet Security"
link: "https://irp.cdn-website.com/bf41e6a0/files/uploaded/CIS_Controls_Community_Defense_Model_2.0___Online_2022_0307.pdf"
accessed: "2026-10-20"
license: "CC BY-NC-ND4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CIS Community Defense Model v2.0

**Provenance.** Imported from dot escher's CIS Community Defense Model v2.0.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Official publication landing; PDF licence, executive summary and mapping/selection prose. Figures and master mappings not inspected. Import qualifications: Official landing confirms September 29, 2021; mirror filename2022_0307 does not establish identical revision. Numerical coverage checked in prose rather than flattened result tables.

**Who is behind it.** Center for Internet Security evaluates its own Controls through expert mappings, using industry threat reports; framework-advocacy incentives, no funding checked.

## Facts

- CIS sorted implementation groups by implementation difficulty and cost. Exact excerpt: "based on their difficulty and cost to implement." (Executive Summary, printed p. 1). As of 2021-09-29 publication; Original CIS framework rationale. ^f1
- CIS's overall coverage denominator excludes84 of 530 ATT&CK techniques lacking assigned mitigation. Exact excerpt: "out of the 530 ATT&CK (sub-)techniques in v8.2, 84 have no assignment to an ATT&CK mitigation" (Analysis, ATT&CK mapping discussion, printed p. 10). As of CDMv2 edition, released2021-09-29; CIS mapping of MITRE ATT&CKv8.2; MITRE underlying mapping not independently reconstructed. ^f2
- Within the 446 techniques assigned an ATT&CK mitigation, CIS maps all safeguards to 383 techniques, or86%; this is modeled coverage. Exact excerpt: "383, or 86%, can be defended against through implementation of all CIS Safeguards" (Analysis, ATT&CK mapping discussion, printed p.10). As of CDMv2 PDF edition accessed2026-10-20; Original CIS expert mapping; underlying MITRE assignments not independently reconstructed. ^f3

## Views

- Center for Internet Security: IG1 is essential cyber hygiene and CIS secure configuration4.1 is a linchpin. Reasoning: Technique-to-safeguard coverage mappings support prioritization. Confidence/limits: Coverage model; not observed incident reduction or causal cost-effectiveness. ^v1

## Summary

CIS maps Controlsv8 safeguards to ATT&CKv8.2 and constructs attack patterns from industry reports to justify implementation priorities. Implementation Groups are ordered by difficulty and cost. The coverage calculation excludes84 of 530 ATT&CK techniques without an assigned mitigation, leaving446; CIS reports383 covered by all safeguards. These are expert mappings rather than counts of prevented incidents, and exclusion of hard-to-mitigate attack types limits completeness. CIS evaluates its own control system and favors essential hygiene and secure configuration. The model informs prioritization without estimating marginal causal control benefits.

## Key numbers

- CIS's overall coverage denominator excludes84 of 530 ATT&CK techniques lacking assigned mitigation. (Analysis, ATT&CK mapping discussion, printed p. 10).
- Within the 446 techniques assigned an ATT&CK mitigation, CIS maps all safeguards to 383 techniques, or86%; this is modeled coverage. (Analysis, ATT&CK mapping discussion, printed p.10).

## Methods and limits

Control-framework developer's self-evaluation; industry-derived attack selection; no implementation tests or matched incident comparison. Source PDF is public mirror; official CIS landing confirms date.
