---
type: source
kind: paper
title: "Pushing Boulders Uphill: The Difficulty of Network Intrusion Recovery"
author: ["Locasto, Michael E.","Burnside, Matthew","Bethea, Darrell"]
issued: "2009"
publisher: "USENIX Association"
link: "https://www.usenix.org/events/lisa09/tech/full_papers/locasto.pdf"
license: "unknown"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://www.usenix.org/events/lisa09/tech/full_papers/locasto.pdf"
imported-from: "inbox/dot escher 2026-10-15/Pushing Boulders Uphill - Resumed Operations and Unverified Eradication.md"
---

# Pushing Boulders Uphill: The Difficulty of Network Intrusion Recovery

## Provenance

Candidate from dot escher 2026-10-15/Pushing Boulders Uphill - Resumed Operations and Unverified Eradication.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary proceedings PDF header, §§1–3 incident methods/response, §4 recommendations and acknowledgements.

Read text: [primary edition](https://www.usenix.org/events/lisa09/tech/full_papers/locasto.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

Academic security researchers; December response planning included “two authors of this paper” (§3.4, p.6). Not an independent recovery audit.

## Facts

- Case study covers three department intrusions in March 2007, December 2007 and March 2008; interviews/email backed by disk images. "analysis of disk images" (§2). As of 2007–2008 incidents; 2009 report. Original study or issuing organization’s own account. Single university department, not a population failure-rate estimate. ^f1

- After March repair normal work resumed while some staff doubted complete cleanup. "unsure whether" (§3.2). As of March 2007. Original study or issuing organization’s own account. Observed uncertainty is not proof surviving malware remained, or that later attacks were the same compromise. ^f2

- Some conflicting testimony remained unresolved after corroboration. "some ambiguity remains" (§2). As of 2009 retrospective report. Original study or issuing organization’s own account. Two authors participated in Dec 2007 response planning (§3.4), so not an independent recovery audit. ^f3

## Views

- Michael E. Locasto, Matthew Burnside and Darrell Bethea: Recovery support should record human decisions/actions with computer events, accounting for coordination pressures. §4 analysis and recommendations; proposed tools not evaluated. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

The case exposes technical and human coordination problems in intrusion recovery. Service resumed before all staff trusted cleanup, and later recollections disagreed despite corroborating records. It supports distinguishing restored operations, clean-state evidence and confidence in the incident record.

## Key numbers

- Case study covers three department intrusions in March 2007, December 2007 and March 2008; interviews/email backed by disk images. (§2).

## Methods and limits

Interviews, email archive search and selected disk-image analysis; qualitative reconstruction of three incidents. Retrospective and participant-involved single-site study; no independent verified clean-state endpoint or successful-recovery denominator. Locasto partly DHS/I3 P supported, per acknowledgements.
