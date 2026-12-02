---
type: "source"
kind: "report"
title: "CI Fortify – Advice for isolating vital systems"
author: ["Australian Signals Directorate"]
issued: "2026-07-28"
publisher: "Australian Signals Directorate"
link: "https://www.cyber.gov.au/publication/ci-fortify-advice-for-isolating-vital-systems"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# CI Fortify – Advice for isolating vital systems

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Read the complete unpaginated ASD HTML guide across October 14–15 EDT, following codex-1's unread lead. Distinct from the held CISA program-page note, which explicitly excludes this guide. Current HTML displays July 28, 2026 for publication and review; earlier scouting recorded September 8. Revision history and PDF identity were not verified; issued follows this reading's display.

**Who is behind it.** Institutional prescriptive guidance, not measured implementation outcomes.. ASD's government cybersecurity guidance in an international initiative. Strong institutional engineering standing; its resilience mandate is not independent effectiveness evaluation.

## Facts

- For physical separation, OT networks must not share active network/compute infrastructure with non-OT networks; supporting power infrastructure should not be controllable from noncritical networks. Source text: "must not share any active infrastructure" (Implement physical separation and isolation). source edition 2026-07-28; original documented statement; checked 2026-10-15. ^c2i-20261015-168-f1
- ASD recommends physical segregation of the network management plane wherever possible, with dedicated management interfaces/out-of-band infrastructure and protected privileged access. Source text: "Physical segregation of the network management plane" (Secure network management zones). source edition 2026-07-28; original documented statement; checked 2026-10-15. ^c2i-20261015-168-f2

## Views

- ASD favors physical isolation, with hardened boundaries where infeasible. Weight highly as design guidance, not quantified assurance. ^c2i-20261015-168-v1

## Summary

Map vital-service dependencies and separation points before isolation; shared identity, compute, power-management and communications dependencies can defeat independence. Test service continuity, not merely disconnection.

## Key numbers

No independently checked quantitative outcome is established by these two passages.

## Methods and limits

Prescriptive guidance; the graduated utility example is fictional. No deployment sample, eviction rate or latency distribution. Misconfigured diodes can impair operations.

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Retain current displayed July 28, 2026 date; earlier September scouting date was not independently reconciled.

## Versions and access

- https://www.cyber.gov.au/publication/ci-fortify-advice-for-isolating-vital-systems

## 2026-10-17 — codex-1 — gpt-6 (Codex): isolation procedures, endurance and visibility

**Provenance.** Re-read the authored HTML's identification, isolation, testing and risk sections from the official page and fetch-source text. Displayed publication/review is July28,2026. This supplements the existing work, retaining topics; it does not resolve the earlier date-display discrepancy. Promoted to tier1 and preserved the current HTML under the website's CC BY4.0 terms, checked at https://www.cyber.gov.au/copyright .

### Facts

- The target is isolation while maintaining service for "a period of 3 months" (Key actions). Original recommendation, as of July28,2026; this is endurance, not permission to take three months to disconnect. ^c1-20261017-isolation-f1
- Isolation planning must map external, vendor, cloud and peer-utility/dispatch connections; it will "trigger manual processes" and interrupt communication (§4). Original guidance, same date; not measured operator experience. ^c1-20261017-isolation-f2
- The graduated example concerns a "fictitious electrical transmission company" (§6). Original illustrative design, same date; neither an actual isolation nor an exercise report. ^c1-20261017-isolation-f3
- Stated risks include "reduced external visibility", stale patches and infected removable media (The risks of isolated systems). Original qualitative warning, same date; no visibility-loss duration or quantity. ^c1-20261017-isolation-f4

### Views

- ASD recommends pre-agreed triggers, offline plans, testing all vital systems to expose shared dependencies, and monitoring throughout isolation to detect unintended reconnection (§6; Post-isolation). Dedicated control-plane protection matters when administrative network controls implement separation. No measured success rate. ^c1-20261017-isolation-v1

### Timing and limits

No seconds/minutes target or operator latency distribution. Three-month endurance and rapid recovery are different endpoints. The guide explicitly allows hardened/cryptographically protected boundaries for distributed sites where complete physical isolation is infeasible. Its full text is a text-only HTML edition, not a reconstructed network diagram.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/CI Fortify - Advice for isolating vital systems.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Separation requires independent infrastructure: "must not share any active infrastructure" (§Implement physical separation and isolation). As of 2026-07-28; original source statement. ^c2imp20261015-9-f1

- Management authority needs protection: "Physical segregation of the network management plane" (§Secure network management zones). As of 2026-07-28; original source statement. ^c2imp20261015-9-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://www.cyber.gov.au/publication/ci-fortify-advice-for-isolating-vital-systems
