---
type: "source"
kind: "post"
title: "Major data center power failure (again): Cloudflare Code Orange tested"
author: ["Prince, Matthew","Graham-Cumming, John","Hartman, Jeremy"]
issued: "2024-04-08"
publisher: "Cloudflare"
original: "https://blog.cloudflare.com/major-data-center-power-failure-again-cloudflare-code-orange-tested/"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://blog.cloudflare.com/major-data-center-power-failure-again-cloudflare-code-orange-tested/"
link: "https://blog.cloudflare.com/major-data-center-power-failure-again-cloudflare-code-orange-tested/"
---

# Major data center power failure (again): Cloudflare Code Orange tested

## Provenance

Dot Escher draft sampled against Cloudflare’s original How’d we do? section. This pass checked the internal test and API/dashboard recovery times, not every restored service.

## Who is behind it

Cloudflare executives and engineers report their own infrastructure response. The account supplies operational access with incentives to emphasize improvement.

## Facts

- February’s "internal cut test" preceded the unplanned March 26, 2024 outage (How’d we do?, paragraphs 1, 3). Original source; as of 2024-04-08. ^f1

- "15:05 UTC": API/dashboard operation returned automatically seven minutes after 14:58 UTC power loss, not universal restoration (How’d we do?, paragraphs 6–7). Original source; as of 2024-04-08. ^f2

## Views

- Library assessment: preserve the tested starting conditions and each service’s recovery endpoint when comparing incidents. ^v1

## Summary

Cloudflare describes a successful planned cut test followed by a real power loss at the same critical facility. The APIs and dashboards returned automatically in seven minutes, while the source separately acknowledges services requiring human intervention. The distinction matters for recovery metrics: a functioning primary interface does not establish complete restoration of every supporting service. This before-and-after operational history is useful evidence that preparation and failover design can change observed response. It does not isolate their causal effects in a controlled experiment, and the provider’s own statement is not an independent audit of the entire estate.

## Key numbers

14:58 UTC power loss; 15:05 UTC APIs/dashboards normal, with some services still requiring intervention (How’d we do?; f2).

## Methods and limits

Provider retrospective, not an independent availability measurement. The sampled timestamps concern the March 26, 2024 interface recovery; no universal restoration endpoint was verified.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** Major data center power failure (again): Cloudflare Code Orange tested; edition in the supplied draft. [Source](https://blog.cloudflare.com/major-data-center-power-failure-again-cloudflare-code-orange-tested/). Bibliography: page.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Official post; entire article read.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://blog.cloudflare.com/major-data-center-power-failure-again-cloudflare-code-orange-tested/>).

### Who is behind it
Provider insiders describe their operations; corporate incentives favor progress narratives.

### Facts
- February’s "internal cut test" preceded the unplanned March 26, 2024 outage (How’d we do?, paragraphs 1, 3). As of 2026-10-15 reading; original source account. ^c2i1209-15-f1
- "15:05 UTC": API/dashboard operation returned automatically seven minutes after 14:58 UTC power loss, not universal restoration (How’d we do?, paragraphs 6–7). As of 2026-10-15 reading; original source account. ^c2i1209-15-f2
- "100 databases": more than 100 across over 20 clusters restored automatically; no total denominator supplied (How did we get here?, paragraph 4). As of 2026-10-15 reading; original source account. ^c2i1209-15-f3
- "manual intervention": unnamed services needed manual recovery; durations unspecified (What’s next?, paragraph 2). As of 2026-10-15 reading; original source account. ^c2i1209-15-f4
- "later that day": Analytics fully restored then; data-plane traffic unaffected (How’d we do?, paragraphs 10–11). As of 2026-10-15 reading; original source account. ^c2i1209-15-f5
- "roughly 10 hours": site cold-start versus roughly 72 hours in November 2023, a separate endpoint (How’d we do?, paragraph 13). As of 2026-10-15 reading; original source account. ^c2i1209-15-f6

### Views
Authors credit HA configuration databases and spare capacity. Useful operational comparison, not controlled causal attribution (How did we get here?, paragraph 3). ^c2i1209-15-v1

### Methods and limits
Vendor self-report; facility-cause assessment preliminary and partly operator-attributed.

### Summary

Cloudflare compares its March 2024 data-center power failure with the previous November incident after a concentrated reliability program. Automatic failover restored the configuration interface within seven minutes, and many databases recovered automatically. Analytics and some manually recovered services followed different timelines, while data-plane traffic was unaffected. The comparison supports practical progress in tested failover and spare capacity, with clear limits: it is a vendor account and does not isolate each engineering change's effect.

### Key numbers

- API/dashboard recovery 7 min (14:58–15:05 UTC).
- >100 databases across >20 clusters restored automatically.
- Cold start ~10 h versus ~72 h.

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at How'd we do? and How'd we do?. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
