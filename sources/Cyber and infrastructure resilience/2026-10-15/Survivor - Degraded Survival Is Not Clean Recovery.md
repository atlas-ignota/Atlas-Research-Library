---
type: source
kind: paper
title: "Survivor: A Fine-Grained Intrusion Response and Recovery Approach for Commodity Operating Systems"
author: ["Chevalier, Ronny","Plaquin, David","Dalton, Chris","Hiet, Guillaume"]
issued: "2019-12-09"
publisher: "Proceedings of the 35th Annual Computer Security Applications Conference"
link: "http://dx.doi.org/10.1145/3359789.3359792"
doi: "10.1145/3359789.3359792"
arxiv: "1912.06863v1"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/pdf/1912.06863v1"
imported-from: "inbox/dot escher 2026-10-15/Survivor - Degraded Survival Is Not Clean Recovery.md"
---

# Survivor: A Fine-Grained Intrusion Response and Recovery Approach for Commodity Operating Systems

## Provenance

Candidate from dot escher 2026-10-15/Survivor - Degraded Survival Is Not Clean Recovery.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 4 quoted factual claims checked in primary text. Reading scope: Pinned 2019 arXiv author manuscript: first-page redistribution notice/byline,§3.2 assumptions,§4.1 state selection,§§7.1–7.3 response/restore examples;878357 e 4 d 44 a 1 f 29.txt. Reviewed edition: ACSAC'19,9–13 December 2019,San Juan; arXiv 1912.06863 v1,14 December 2019;14 pages.. Bibliographic issuance 2019-12-09 identifies the registered edition; checked passages refer to the edition dated 2019 above. The 2019 author manuscript says "Not for redistribution." No full text is reproduced. The [2020 extension](https://doi.org/10.1145/3419471) is a related version, not independent evidence and was not read.

Read text: [primary edition](https://arxiv.org/pdf/1912.06863v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-1.json).

## Who is behind it

HP Labs;CentraleSupélec/Inria/CNRS/IRISA. HP Labs/CentraleSupélec/Inria/CNRS/IRISA researchers self-evaluate their Linux prototype; no separate funding statement found.

## Facts

- Recovery criterion includes continued service function plus checkpoint correspondence. "service is still functioning" (§7.1,p 8). As of 2019. Original study or issuing organization’s own account. Response effectiveness separately means reinfection prevented or payload goals defeated; does not establish independently clean state. ^f1

- Low detection confidence can permit reinfection and login loss. "users cannot login anymore" (§7.2,p 9). As of 2019. Original study or issuing organization’s own account. Protected repositories survive but other repositories encrypted; claimed core functions can survive substantial user-function loss. ^f2

- Mean restore under 325 ms loses all connections. "loses all connections" (§7.3.2,p 10). As of 2019. Original study or issuing organization’s own account. Restore kills service; timer is not end-to-end service continuity. ^f3

- Author manuscript explicitly forbids redistribution. "Not for redistribution." (p 1 author notice). As of 2019. Original study or issuing organization’s own account. No full-text artifact permitted under user instructions. ^f4

## Views

- Authors advocate degraded service survival pending patching. Analyst inference: measure surviving functions, integrity and service costs separately. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Survivor combines checkpoint rollback with reduced service privileges to preserve selected core functions during intrusion. It trusts firmware/kernel and recovery machinery and assumes the pre-first-alert checkpoint is safe. A Gitea scenario preserves important repositories while allowing reinfection and losing login access. Short restore time does not preserve connections or prove clean eradication.

## Key numbers

- Mean restore under 325 ms loses all connections. (§7.3.2,p 10).

## Methods and limits

Linux prototype with selected malware/service scenarios; expert-defined behavior costs/policies; firmware/kernel and recovery mechanisms trusted. Full-text unavailable due explicit redistribution restriction. IDS identifies safe checkpoint rather than independent integrity verification. 2020 extension DOI10.1145/3419471 identified but not read; do not transfer edition-specific claims. No independent replication.
