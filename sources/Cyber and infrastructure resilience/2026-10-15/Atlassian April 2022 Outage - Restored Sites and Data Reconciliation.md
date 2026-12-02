---
type: source
kind: post
title: "Post-Incident Review on the Atlassian April 2022 outage"
author: ["Viswanath, Sri"]
issued: "2022-04-29"
publisher: "Atlassian"
link: "https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience", "AI infrastructure security"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Atlassian April 2022 Outage - Restored Sites and Data Reconciliation.md"
---

# Post-Incident Review on the Atlassian April 2022 outage

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: April 29, 2022 operator postmortem; substantive HTML read, diagrams uninspected.

The importer checked facts f1 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage).

## Who is behind it
Atlassian CTO Sri Viswanath; operational access and reputational incentives, not independent assurance.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Erroneous deletion affected 883 sites representing 775 customers; service returned by April 18 after outages "up to 14 days" (What happened). Source as of 2022-04-29. ^f1
- Restoration 1 took approximately "48 hours" per batch: 112 sites, 53% of impacted users. Restoration 2 took approximately "12 hours" per site: 771 sites, approximately 47% (Workstreams 2–3). Source as of 2022-04-29. ^f2
- Reusing "old site identifiers" removed over half the restoration steps; automated and customer validation followed (Workstream 3). Source as of 2022-04-29. ^f3
- Post-restoration auditing found older snapshots for "57 customers"; remaining data was recovered, but applying it still required customer assistance at publication (Minimal data loss). Source as of 2022-04-29. ^f4

## Views
Author advocates wider recovery exercises and soft deletion. Library inference: backup availability did not ensure coordinated recovery at this scale. ^v1

## Summary
The operator restored availability after an erroneous bulk deletion, but recovery required more than locating backups. Changes to the restoration workflow shortened the process, while later checks identified customers needing older-snapshot data reconciled. The account therefore distinguishes service availability, recovered data and completed customer reconciliation. It provides an operational chronology rather than independent verification of proposed safeguards.

## Key numbers and locations
- 883 sites; 775 customers; outages up to 14 days. Older snapshots affected 57 customers (What happened; Minimal data loss; f 1, f 4).

## Methods and limits
Operator retrospective, not cyberattack evidence. Timing units differ. Site availability precedes complete data reconciliation; proposed fixes are not demonstrated deployment.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
