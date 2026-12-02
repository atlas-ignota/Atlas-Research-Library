---
type: source
kind: paper
title: "Sanare: Pluggable Intrusion Recovery for Web Applications"
author: ["Matos, David R.","Pardal, Miguel L.","Correia, Miguel"]
issued: "2023-01-01"
publisher: "IEEE Transactions on Dependable and Secure Computing"
link: "http://dx.doi.org/10.1109/TDSC.2021.3139472"
doi: "10.1109/tdsc.2021.3139472"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://web.tecnico.ulisboa.pt/david.r.matos/media/files/IEEE_TDSC_Sanare_Pluggable_Intrusion_Recovery_for_Web_Applications.pdf"
imported-from: "inbox/dot escher 2026-10-15/Sanare Recovery - Timed Reversals Are Not Eradication.md"
---

# Sanare: Pluggable Intrusion Recovery for Web Applications

## Provenance

Candidate from dot escher 2026-10-15/Sanare Recovery - Timed Reversals Are Not Eradication.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary accepted-manuscript PDF header/notice, §3.2 threat model, §9.3 timing, §9.5/Table 5. Reviewed edition: Author-hosted accepted manuscript; footer copyright 2021, downloaded Jan 4 2023, journal publication date not established by this copy. The accepted manuscript says "republication/redistribution requires IEEE permission" (p.1); full-text reproduction is unavailable.

Read text: [primary edition](https://web.tecnico.ulisboa.pt/david.r.matos/media/files/IEEE_TDSC_Sanare_Pluggable_Intrusion_Recovery_for_Web_Applications.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

INESC-ID/Técnico researchers evaluate their own system.

## Facts

- Timing uses randomly selected requests from a one-million-request log tagged malicious, ten repeats per count. "not different from the legit requests" (§9.3, manuscript p.12). As of Accepted manuscript, copyright 2021. Original study or issuing organization’s own account. Measures compensating-operation timing, not real intrusion eradication. Text says 10–100; Figure 6 caption says 10–60. ^f1

- Threat model excludes tampering with app code, Sanare or logs. "code of the web application" (§3.2, manuscript p.3). As of Accepted manuscript, copyright 2021. Original study or issuing organization’s own account. It also requires every application request to pass through Sanare and excludes direct database/filesystem access. ^f2

- Pair matching F1 scores are 97.83%,97.83%,97.71% for database/filesystem/web services. "F1-Score" (Table 5, manuscript p.14). As of Accepted manuscript, copyright 2021. Original study or issuing organization’s own account. Precision 97.72/97.29/97.91 and recall 97.95/98.38/97.51 describe correlation classifier, not whole-system recovery completeness. ^f3

## Views

- David R. Matos, Miguel L. Pardal and Miguel Correia: Pluggable compensation can reverse application-state effects without modifying app source. System design and three-application evaluation; integrity restoration scope, not confidentiality or intrusion prevention. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Sanare correlates HTTP requests with database, filesystem and service operations, then compensates selected attack effects. Timing experiments use ordinary requests tagged malicious; classifier evaluation measures pair matching. These are useful but distinct from proving that an attacker and every persistence mechanism were removed.

## Key numbers

- Pair matching F1 scores are 97.83%,97.83%,97.71% for database/filesystem/web services. (Table 5, manuscript p.14).

## Methods and limits

Prototype on WordPress/GitLab/ownCloud; logged-request tagging, timing and binary correlation classification. Protected recovery components/logs and application-level intrusion model. Timing synthetic tagged reversals and matching accuracy do not demonstrate persistence eradication or complete real-attack repair.
