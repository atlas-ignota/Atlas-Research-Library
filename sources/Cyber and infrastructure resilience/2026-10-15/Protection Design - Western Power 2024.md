---
type: "source"
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Protection Design: Guidelines"
author: ["Western Power"]
issued: "2024"
publisher: "Electricity Networks Corporation trading as Western Power"
link: "https://www.westernpower.com.au/49fb14/siteassets/documents/transmission-network-documentation/supporting-documents/g-p---protection-design.pdf"
report-number: "EDM 34258889"
tier: 2
---

# Protection Design: Guidelines

## Provenance
Western Power's public engineering guidelines, found through protection-philosophy searches. Cover says updated March 2024, implemented April 2017. Read cover and pp.25–27, not the entire 377-page document. Earlier URL redirects to the canonical link above. Copyright notice prohibits copying without permission except statutory exceptions: "without the written permission of Western Power" (cover). No full text made.

## Who is behind it
Western Australia's transmission/distribution operator; its Engineering and Design Function owns the document. Primary evidence of its design rules, with an information-only/currentness disclaimer; no fleet compliance audit.

## Facts
- Table 2.1 requires two main protections at 66/132 kV and at 220 kV and above (pp.25–26). Exact heading fragment: "Number of protections". Original design requirements, March 2024. ^f1
- The redundancy rule calls for "Two fully independent schemes of differing principle" (§2.5.2.3, p.27). Independence includes two trip circuits, independent CT/VT secondaries, supplies, signalling and wiring. Original requirements, March 2024. ^f2
- Same-maker relays qualify only with different hardware/algorithms and no common failure mode (§2.5.2.3.2, p.27); exact condition: "different hardware and different algorithms". Original requirements, March 2024. ^f3

## Views
- Western Power treats diversity and complete path separation as safeguards against common-mode failure (p.27); it can require users to demonstrate this. No quantitative failure reduction is estimated. ^v1

## Summary
These rules explicitly distinguish two relays from two independent schemes. Manufacturer labels alone are insufficient: actual hardware, algorithms and supporting circuits matter.

## Key numbers
- Two main schemes at the listed transmission voltages, with scope/exceptions in Table 2.1 (f1).

## Methods and limits
Normative operator guidance; does not measure installed prevalence. Different hardware/algorithms are not an explicit assurance against a common compromised engineering environment. The low-voltage exceptions and system-backup timing should prevent extending this rule to all circuits.
