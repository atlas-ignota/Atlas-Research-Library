---
type: "source"
kind: "report"
title: "The Missing Security Primer for Bare Metal Cloud Services"
author: ["Eclypsium"]
issued: "2019-02-26"
publisher: "Eclypsium"
link: "https://eclypsium.com/wp-content/uploads/The-Missing-Security-Primer-for-Bare-Metal-Cloud-Services-2020.pdf"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
edition: "Official seven-page PDF; publication day stated in disclosure timeline"
reviewed-url: "https://eclypsium.com/wp-content/uploads/The-Missing-Security-Primer-for-Bare-Metal-Cloud-Services-2020.pdf"
---

# The Missing Security Primer for Bare Metal Cloud Services

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: All seven pages read. Publication day follows the disclosure timeline, not the PDF filename.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://eclypsium.com/wp-content/uploads/The-Missing-Security-Primer-for-Bare-Metal-Cloud-Services-2020.pdf>).

## Who is behind it
Eclypsium reports its own research; commercial firmware-security interests warrant caution about generalized impact claims.

## Facts
- After reacquiring the same SoftLayer server, researchers found their benign firmware marker survived: "flipped bit was still present" (pp.3–4). As of 2026-10-15 reading; original source account. ^c2i1209-14-f1
- The added "IPMI user was removed", but BMC logs and root password remained (p.4). As of 2026-10-15 reading; original source account. ^c2i1209-14-f2
- The timeline discusses IBM's February 25 response, while saying researchers had "not observed these remediations" as recently as February 16 (p.7). As of 2026-10-15 reading; original source account. ^c2i1209-14-f3

## Methods and limits
One documented server-reacquisition case, not a fleet sample. The experiment used a harmless marker, not deployed malicious firmware or observed customer-data theft. IBM's reported mitigation is not an independent remediation retest.

## Views
Authors recommend checking and restoring firmware during reclamation. These recommendations exceed the experiment's demonstrated outcomes. ^c2i1209-14-v1

## Summary

Eclypsium modified a bare-metal cloud server with a harmless firmware marker, released it, then reacquired the same physical machine. The marker remained, showing that account-level reclamation had not restored the tested BMC firmware. Cleanup did remove an added IPMI user, yet logs and the root password persisted. The case supports testing firmware-state independence across tenants, while proposed data theft and destructive outcomes exceed the benign experiment.

## Key numbers

- One documented release/reacquisition case (pp 3–4).
- IBM response Feb 25, research publication Feb 26 2019; last reported unobserved remediation Feb 16 (p 7).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at pp3–4, reacquisition experiment and p. 4. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

