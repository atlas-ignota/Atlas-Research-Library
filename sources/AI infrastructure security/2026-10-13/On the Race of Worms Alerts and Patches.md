---
type: source
kind: paper
title: "On the Race of Worms, Alerts, and Patches"
author: ["Vojnovic, M.", "Ganesh, A.J."]
issued: 2008-10
publisher: "IEEE/ACM Transactions on Networking"
link: "http://dx.doi.org/10.1109/TNET.2007.909678"
doi: "10.1109/tnet.2007.909678"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Autonomous replication and persistence of AI agents", "Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
csl-type: journal-article
bib-checked: 2026-10-13
---

# On the Race of Worms, Alerts, and Patches

**Provenance.** Read [the fourteen-page Microsoft Research manuscript](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/02/patch-journal.pdf), §§I–III. [The author's bibliography](https://personal.lse.ac.uk/vojnovic/publications.html) identifies the 2008 journal work; its issue number needs bib verification. Related 2005 workshop version is listed in manuscript p.1. References here use manuscript pages.

**Who is behind it.** Microsoft Research researchers; mathematical analysis, not a deployed patch service.

## Facts

- Model assumes an infected host “cannot be patched” (§III-A, p.3); patching protects susceptibles rather than removing infections. As of the read manuscript; original assumption. ^f1
- A 1,000-host subnet needs “20 hosts per second” patched for its illustrative Slammer limit (§II-C, p.3). As of the read manuscript; original modeled rate, not achieved throughput. ^f2

## Views

- Vojnović and Ganesh recommend combining automatic patching with scan-rate limits (Abstract); analytical recommendation. ^v1

## Summary

With instantaneous subnet alerts, final/initial infections are bounded by exp[(1−p₀)β/μ] (§II-C). Delays before an effective remedy inflate the initial infected population.

**Library interpretation.** This separates discovering a response from executing it. A rapid announcement that an exploit exists does not protect a workload while the recipient still verifies or installs the remedy. It should also keep the number already compromised at that point visible.

The explicit exclusion of infected-host patching is especially valuable: a curve that reaches a plateau can describe an indefinitely surviving population. Its endpoint cannot certify eradication. For an AI system, protecting future targets and terminating existing replicas should be separate operations with separate evidence. Slowing replication can buy time for a reliable rollout, but that time is useful only if the rollout actually completes and covers the remaining viable routes. An adaptive system also need not retain one fixed infection mechanism throughout the response. Applying this model would require a defensible bound on its effective replication rate under the interventions, rather than substituting an observed laboratory average.

## Key numbers

- §II-C: 1,000-host illustrative subnet; 20 hosts/second for Slammer.

## Methods and limits

Uniform scanning and immune patch servers; analytical large-population model checked by simulation. Infection removal is absent.
