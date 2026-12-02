---
type: source
kind: report
title: "EUROCAE WG-114 Flash talk: AI in Aviation - From Innovation to Certification in the Machine Learning Era"
author: ["Kaakai, Fateh", "Serres, Sandrine", "Nguyen, Tri Thuc"]
issued: 2026
publisher: "EUROCAE / SAE International; hosted by EASA"
link: "https://www.easa.europa.eu/en/downloads/144162/en"
report-number: "EASA AI Days, 9-10 September 2026, slides 3-22 of the session collection"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["AI safety standards and certificate scope"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ED-324 / ARP6983 — committee update, September 2026

**Provenance.** Primary working-group presentation found through official EASA conference material. Read the committee segment, especially printed slides 8,14,17–21; visually checked slides 18 and 20 after rendering the PDF. The download bundles several talks. Draft standard text was not available without Workspace access. No full text: the footer says "Further use or distribution is not permitted without permission from EUROCAE" (slide 18).

**Who is behind it.** Presenters represent EUROCAE, Thales and Airbus and describe their joint EUROCAE WG-114 / SAE G-34 standards work. Strong authority on committee status/design; participants also have commercial stakes in an adoptable certification framework. This is neither the published standard nor a regulator adoption decision.

## Facts

- Slide 8 states "Reached consensus on 24 Aug 2026"; the timeline separately includes Council approval and publication. As of the September 9–10, 2026 conference; original committee report. The live [[EUROCAE WG-114 - AI standards work programme]] still lists the deliverable as draft on October 19. ^f1
- Issue 1 covers non-adaptive supervised ML, up to IDAL C / AL 3 / SWAL 2, and excludes information-security and human-factors considerations (slide 14, scope). The scope is described as "Development Assurance process". As of September 2026; original committee account. ^f2
- Data properties include completeness, representativeness, fairness and sufficiency; model properties include "generalization", performance, stability and robustness (slide 18). The robustness diagram includes boundary/corner cases, outliers/novelties and performance/concept drift. As of September 2026; original desired-properties framework, not reproduced normative clauses. ^f3
- Slide 20's Table C7, rows 7–10, shows compliance and traceability to data quality requirements and, where applicable, data provenance requirements for training/validation and "Test datasets". Checked the image's row labels and output columns; verification results are the listed lifecycle output. As of September 2026; original illustrative objective table, not a verified final-standard requirement. ^f4

## Views

- The committee's approach connects properties, lifecycle objectives and risk-proportionate assurance to existing aviation certification. Its W-shaped lifecycle runs from data/model design through verification and hardware/software implementation (slides 12,17–20). No quantitative confidence or acceptance threshold is stated. ^v1

## Summary

This update provides a useful bridge between a public project-status table and an inaccessible draft. It shows what evidence the draft authors intend to organize: requirements and ODD validity, data quality/provenance, model properties, and implementation verification. It does not show that committee consensus completed publication or that a regulator accepted the standard as a means of compliance.

## Key numbers

- Consensus: August 24, 2026 (slide 8); this is a distinct event from publication.

## Methods and limits

Presentation and selected table/diagram images, not normative draft review. No specific runtime-monitoring obligation or approved product was established. Draft-snapshot objective counts are omitted because the final standard may change.
