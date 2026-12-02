---
type: "source"
kind: "report"
title: "Concluding OT:ICEFALL: New vulnerabilities and a retrospect on OT security design and patching"
author: ["Wetzels, Jos","Hassanien, Abdelrahman"]
issued: "2023-06-20"
publisher: "Forescout Research - Vedere Labs"
link: "https://www.forescout.com/resources/concluding-ot-icefall-report/"
tier: 1
bib: "page"
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Concluding OT:ICEFALL: New vulnerabilities and a retrospect on OT security design and patching

**Provenance.** Original discoverers' retrospective. Read search-indexed cover, Table 3/p.12 and §3.2/p.15 excerpts from the publisher URL; direct browser retrieval was empty. Complete report remains unread. On 2026-10-12 the full-text pass retrieved the 16-page report PDF embedded in the landing page and checked the quotes and numbers in f1, f2 and v1 against it (p. 12, Table 3; §3.2, p. 15); all match. The full text omits the per-vulnerability write-ups (§1.1–1.2) and the Shodan query strings in Table 2. Full text: Concluding OT ICEFALL - New vulnerabilities and a retrospect on OT security design and patching - Full text.

**Who is behind it.** OT vulnerability researchers at a security vendor; strong discovery provenance but commercially interested recommendations.

## Facts
- Table 3's “average time to publish an advisory” was 178 days from private notification and 75 days from public disclosure (p.12). As of June 2023; original disclosure record. ^f1
- Schneider's ION advisory took “425” days from notification, 322 from disclosure (Table 3). As of June 2023; original vendor-advisory timing; not patch installation. ^f2

## Views
- Forescout says “vendor patches must be approved and tested by the OEM and system integrator” before owner rollout (§3.2, p.15); recommends consequence-based selection and stricter patch testing. No measured deployment cohort. ^v1

## Summary
Vendor communication itself can take months. An advisory can describe mitigations rather than a released fix; these timings cannot establish a disclosure-to-deployed-patch average.

## Key numbers
- 178/75 days: advisory endpoints only (Table 3).

## Methods and limits
- Selected disclosure campaign; table includes one unpublished advisory. Recheck complete report, averaging weights and exclusions before quantitative comparison.
