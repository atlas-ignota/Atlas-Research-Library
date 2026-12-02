---
type: "source"
kind: "paper"
title: "CyberBunker 2.0 - A Domain and Traffic Perspective on a Bulletproof Hoster"
author: ["Kopp, Daniel", "Strehle, Eric", "Hohlfeld, Oliver"]
issued: 2021-11-12
publisher: "Proceedings of the 2021 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3460120.3485352"
doi: "10.1145/3460120.3485352"
arxiv: "2109.06858"
accessed: "2026-10-12"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Bulletproof hosting and enforcement durability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
csl-type: proceedings-article
oa-url: "https://arxiv.org/pdf/2109.06858"
oa-version: "submittedVersion"
---

# CyberBunker 2.0 -- A Domain and Traffic Perspective on a Bulletproof Hoster

**Provenance.** Three-page ACM CCS poster, found from the CyberBunker lead and read completely by the parallel reader. Bibliography from arXiv and the PDF; DOI verification pending. ArXiv and ACM versions are the same work.

**Who is behind it.** Daniel Kopp at DE-CIX; Eric Strehle and Oliver Hohlfeld at Brandenburg University of Technology. Network-measurement expertise and access to ISP/IXP observations; no funding claim verified here.

## Facts

- "We find no signs for re-wiring for all three prefixes" (p. 2, §2). Original routing observation across June 2013–September 2019; stability is an observation-window result, not proof of uninterrupted operation by every server. ^f1

## Views

- The authors question whether earlier routing-instability indicators generalize to this host, and caution against generalizing their own single-host findings (pp. 2–3). Their reasoning is stable upstream connectivity alongside suspect hosting activity; this is a detection limitation, not evidence of immunity to seizure. ^v1

## Summary

CyberBunker illustrates a hosting pattern that differs from a rapidly rotating reseller. Its three observed prefixes had stable routing relationships through the study period. A detector that expects frequent upstream changes can therefore miss an abuse-tolerant operator with durable connections.

The authors combine routing history, passive DNS, archived websites and sampled traffic. These views show different aspects of infrastructure. Routing identifies connectivity; DNS links names to addresses; archived pages describe publicly visible services; sampled traffic supplies behavioral signals. None alone establishes the operator's knowledge of each customer's crimes, a server's physical location or the duration of a particular workload.

The important contribution is a detection caveat. Continued network presence over six years is consistent with a long-running hosting operation, but it should not be entered as six years of continuous useful model inference. Likewise, suspicious traffic does not establish that every customer or machine was malicious. The appellate judgment is the better source for legally established conduct and operating dates.

This case also makes the physical-control question concrete. Stable upstreams did not prevent a later physical raid. Ownership, customer anonymity and complaint refusal can impede response while leaving identifiable equipment and connectivity dependencies. A rogue-deployment exercise should test both discovery and intervention against this quieter hosting pattern.

The paper supplies no historical GPU-rental evidence. Its traffic and domain findings cannot answer whether the seized hardware could have run a specified model.

## Key numbers

- Routing snapshots every eight hours, five RIPE collectors, June 2013–September 2019 (§2).
- 1,159 identified domains; archived landing pages for 468 (§2).
- Six weeks of sampled traffic in June–July 2019, from one tier-1 ISP and one IXP (§3).

## Methods and limits

No traffic payloads; incomplete observation at particular network vantage points; exploratory scanning/C&C interpretation; one host. Printed page 1 limits copying to conditional personal/classroom use and says "For all other uses, contact the owner/author(s)." No library full text is made under that notice.

## Other versions

[ACM DOI](https://doi.org/10.1145/3460120.3485352); [arXiv PDF](https://arxiv.org/pdf/2109.06858).
