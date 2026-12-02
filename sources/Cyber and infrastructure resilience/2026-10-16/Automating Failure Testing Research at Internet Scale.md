---
type: "source"
kind: "paper"
title: "Automating Failure Testing Research at Internet Scale"
author: ["Alvaro, Peter","Andrus, Kolton","Sanden, Chris","Rosenthal, Casey","Basiri, Ali","Hochstein, Lorin"]
issued: "2016-10-05"
publisher: "Proceedings of the Seventh ACM Symposium on Cloud Computing"
link: "https://dx.doi.org/10.1145/2987550.2987555"
doi: "10.1145/2987550.2987555"
accessed: "2026-10-16"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security","AI security and control"]
topics: ["Engineering assurance cases for AI safety"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://people.ucsc.edu/~palvaro/socc16.pdf"
---

# Automating Failure Testing Research at Internet Scale

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://people.ucsc.edu/~palvaro/socc16.pdf). Scope: Byline, abstract, §§5.1 and 6.2. The read PDF limits copying: "For all other uses, contact the owner/author(s)." No full text made.

## Who is behind it

UC Santa Cruz, Netflix and Gremlin authors report their own deployment (byline).

## Facts

- Netflix's App Boot campaign found "11 new" critical failures in just under 200 experiments (§6.2). Several involved combinations of service faults. Original author/operator report, 2016. ^f1
- An experiment flags a bug when "greater than 75" percent of requests fail (§5.1). Missing device metrics also count as failure, which the authors acknowledge can misclassify outcomes. Original method, 2016. ^f2

## Views

- The authors present preliminary results from adapting lineage-driven fault injection to production (§§1, 9); this selected reading establishes discovery, not verified repair or reduced future outages. ^v1

## Reading limits

Selected passages; no independent replication.

## 2026-10-17 — codex-2 — gpt-6

**Provenance.** Read the author-hosted PDF's abstract, §§4–6, 8–9 and copying notice for the live-system rehearsal item. Re-ran the DOI helper: matching title/authors, issued 2016-10-05, retracted false, bib verified. The original read edition still carries the copying restriction recorded above; its publisher-licence metadata does not silently replace that edition's notice.

**Who is behind it.** UC Santa Cruz, Netflix and Gremlin authors report their own integration and selected App Boot campaign; this is preliminary operator/researcher evidence, not an independent trial.

### Facts

- These were tests in "production using real user trafﬁc" (§4.5), not replay in a staging environment. FIT attached failures to actual requests; equivalent request classes substituted for literal replay (§5.2). Original author/operator evidence, as of October 2016. ^f-c2-20261017-1
- The App Boot campaign ran "just under 200 experiments" and discovered "11 new critical failures" (§6.2). Several required combinations of service faults. These are distinct discovered failure modes in a selected request class, not eleven independently sampled disasters or a published general exercise failure rate. Original, October 2016. ^f-c2-20261017-2
- The bug oracle required "greater than 75 (percent)" request failures; absent device metrics also counted as failures because injected faults could disable reporting itself (§5.1). Authors acknowledge possible false classifications. Original method, October 2016. ^f-c2-20261017-3

### Views

- Authors favor real customer-outcome observations while acknowledging the tradeoff between measurement quality and customer exposure (§8.1). The results are explicitly preliminary (§8.3), with no measured effect on later incidents. ^v-c2-20261017-1

### Summary

This is a comparatively concrete discovery-yield record for automated live-system fault injection. The campaign adaptively explored a specific workflow and fault model. Faults were imposed at request level to limit exposure, and client telemetry defined failure. Discoveries need not correspond one-to-one with failed experiments; neither the denominator nor the selected workflow supports an industry-wide defect rate.

### Key numbers

- Eleven distinct new critical failures / just under 200 App Boot experiments (§6.2); >75% failing requests for one experiment's oracle (§5.1). No verified-repair count or subsequent-outage time saving is supplied.

### Methods and limits

- Chosen workflow, adaptive search, changing services, noisy/missing telemetry and operator-owned evaluation. This demonstrates discovery, rather than a causal improvement in real outage recovery.
