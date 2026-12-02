---
type: "source"
kind: "webpage"
title: "Principle 5: Harden your OT boundary"
author: ["UK National Cyber Security Centre"]
issued: "2026-01-14"
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/collection/operational-technology/secure-connectivity/principle-5"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Principle 5: Harden your OT boundary

**Provenance.** NCSC original in Secure connectivity principles for operational technology, found while checking government analysis of diode weaknesses. Read substantive page through fetch-source. Page shows Published14 January 2026 and Reviewed18 March 2024; date inconsistency retained rather than resolved by inference.

**Who is behind it.** UK government's cybersecurity authority. Normative defensive guidance for OT, not a product certification report, incident investigation or AI-specific security demonstration.

## Facts

- The page distinguishes diode hardware from a broader cross-domain system: "a diode solely ensures data directionality" (Hardware-based controls/Data diodes). Original government architecture guidance, published 2026, accessed 16 October 2026. ^f1

## Views

- NCSC rejects treating untrusted input as safe merely by crossing a diode and then reaching a trusted-side software parser. It calls for content to be "structurally verified in hardware" at minimum (Data diodes). Government recommendation to reduce parser-vulnerability exposure, with no measured risk-reduction percentage. ^v1
- It describes opposing diodes plus trusted-side software orchestrating bidirectional APIs as "an anti-pattern" (Data diodes). Government architecture judgment, not evidence of a specific exploited deployment. ^v2

## Summary

NCSC's guidance clarifies why buying a diode is not the same as buying a complete safe cross-domain flow. Physical directionality constrains one link; content security still depends on where untrusted formats are interpreted and how transfers are controlled across layers. In particular, moving unsafe input across a one-way interface can expose the receiving system to a parser exploit.

The guidance expects structural hardware checks before such data reaches trusted software, and cautions against bolting two opposing links together while using high-side software to coordinate an API. Those recommendations help interpret the Fox software disclosures without inventing a physical-link reversal. They also provide a government statement against an architecture that can look reassuring in a simplified diagram.

Its threat and deployment context is OT. It does not specify a verified FPGA rate limiter, prove an information-theoretic leakage bound, or evaluate a particular AI facility. The public page offers architecture principles and operational recommendations, not a certification test script or a quantitative empirical comparison. The displayed publication/review dates conflict, so only the publication field is used in issued while both are recorded here.

## Key numbers

Published14 January 2026; reviewed 18 March 2024 shown on page. No cost, elapsed certification duration or measured failure rate.

## Methods and limits

Government guidance; no product-specific attack data.
