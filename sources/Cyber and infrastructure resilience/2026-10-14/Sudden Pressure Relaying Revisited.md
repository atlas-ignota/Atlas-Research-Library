---
type: source
kind: paper
title: "Sudden Pressure Relaying Revisited"
author: ["Barone, Ralph P","Young, Gary H"]
issued: 2003
publisher: "Western Protective Relaying Conference"
link: "https://wprcarchives.org/wp-content/uploads/2024/07/Ralph-P-Barone_Sudden-Pressure-Relaying-Revisited_2003.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance", "Software-independent grid protection"]
found-by: "dot escher"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Sudden Pressure Relaying Revisited

## Provenance

Imported from dot escher’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Followed claude-1's unread lead; read original conference PDF, focusing on §§1–4 and 5.4–6.

## Who is behind it

Protection practitioners analyzing BC Hydro experience. Strong operational relevance; one utility's historical equipment and practices limit generalization.

## Facts

- Among 217 SPR-initiated forced outages, 27 involved equipment failure; "The other 87.6% were considered misoperations" (§4.2.1, printed p.10). Original historical analysis, revised 2001. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- BC Hydro disconnected SPR tripping on transformers with "at least one set of high-speed differential relaying" (§6, p.30). Original policy account, as of 2003. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2

## Views

- Barone and Young favor electrical differential protection for these transformers but retain supervised pressure protection for reactors (§6). Weight: substantial engineering evidence, not universal design guidance. ^v1

## Summary

Barone and Young combine utility disturbance records, relay behavior and fault modeling to challenge indiscriminate reliance on sudden-pressure protection. Their historical outage classification shows that most recorded SPR-initiated forced outages were considered misoperations, rather than protected-equipment failures. The resulting BC Hydro policy distinguishes transformer protection from reactor protection and depends on other high-speed electrical protection being available. The denominator is a set of outage events, not an annual failure probability for every installed device. Nor was this an adversarial cybersecurity experiment. It cautions against treating a mechanical mechanism as automatically dependable, while leaving the contemporary cyber-survivability question unresolved: what protects the transformer when digital electrical protection itself is compromised?

## Key numbers

- 217SPR forced outages;27 equipment failures;87.6% misoperations (§4.2.1).

## Methods and limits

- Historical utility records and models; no cyber test; transformer and reactor recommendations differ.

Draft’s additional limits: Historical records, ambiguous relay flags, small samples, and modeled faults; no adversarial cyber test.

## Library analysis

A survivability mandate should not treat “mechanical” as synonymous with either dependable operation or immunity to common-mode failure. The relevant procurement question is the reliability of the complete protective arrangement under specified operating and adversarial conditions. Nor does a historical decision to disconnect one protection establish that current configurations should follow it: a contemporary design must assess what independent protection remains if its digital counterpart is compromised.

## Source check — 2026-10-14

- f1: verified (§4.2.1, printed p.10 (PDF page10)). 217 forced outages triggered by SPR;27 equipment failures; others classed as misoperations. [Primary passage](https://wprcarchives.org/wp-content/uploads/2024/07/Ralph-P-Barone_Sudden-Pressure-Relaying-Revisited_2003.pdf).
- f2: verified (§6, printed p.30 (PDF page30)). BC Hydro's transformer policy disconnects SPR tripping when at least one such set is present. [Primary passage](https://wprcarchives.org/wp-content/uploads/2024/07/Ralph-P-Barone_Sudden-Pressure-Relaying-Revisited_2003.pdf).

## Versions and access routes

- [Source edition / access route](https://wprcarchives.org/wp-content/uploads/2024/07/Ralph-P-Barone_Sudden-Pressure-Relaying-Revisited_2003.pdf).

## Full-text availability check — 2026-10-14

The helper retrieved the complete 33-page primary PDF; a delegated reader checked the conversion and WPRC archive. No permissive reuse license was found in the document or archive. Wanted is retained for a permitted reproduction route; this is not a paywall or a failed download.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [https://wprcarchives.org/wp-content/uploads/2024/07/Ralph-P-Barone_Sudden-Pressure-Relaying-Revisited_2003.pdf](https://wprcarchives.org/wp-content/uploads/2024/07/Ralph-P-Barone_Sudden-Pressure-Relaying-Revisited_2003.pdf). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The primary WPRC PDF downloaded again: 33 physical pages, with the 2003 title page and the final reference page inspected. No reuse grant was identified in the inspected document or the targeted title/copyright search. Keep `full-text: wanted` for a permitted reproduction route. The successful retrieval does not justify marking this source inaccessible, and this pass did not reproduce or revalidate the historical outage analysis.
