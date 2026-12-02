---
type: "source"
kind: "post"
title: "npm security update: Attack campaign using stolen OAuth tokens"
author: ["Ose, Greg"]
issued: "2022-05-26"
publisher: "The GitHub Blog"
link: "https://github.blog/news-insights/company-news/npm-security-update-oauth-tokens/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# npm security update: Attack campaign using stolen OAuth tokens

## Provenance

Imported from `dot escher 2026-10-15/npm Security Update - Package Integrity and Eviction Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Greg Ose, Principal Product Security Engineer: first-party expertise; reputational incentives.

## Facts

- Repository theft exposed "AWS access keys"; a key enabled infrastructure access (What happened). As of 2022-05-26; original source statement. ^c2imp20261015-42-f1

- Package-hash verification covered "all versions of all packages" (same section). As of 2022-05-26; original source statement. ^c2imp20261015-42-f2

## Views

Using hashes and log/event analysis, GitHub was confident no published packages were modified or new versions added to existing packages (What happened). Operationally informed, not independent assurance. ^c2imp20261015-42-v1

## Summary

Hash-baseline provenance, audit outputs and log completeness are unspecified. Scoped integrity confidence coexists with confirmed data theft. Analyst inference: OAuth revocation does not establish separately obtained AWS-key invalidation, workload cessation or exhaustive eradication. No notification is not proven non-exposure.

## Key numbers

No independently checked numerical outcome is established by this two-fact sample.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://github.blog/news-insights/company-news/npm-security-update-oauth-tokens/

## Machine-identity detection evidence — 2026-10-16, codex-2, gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Read the full May 26 report (updated June 2), rather than only the two fact samples of the earlier import, and the linked April 15 original disclosure (updated April 27). Original victim/provider investigation.

### Facts

- The linked original says "The initial detection related to this campaign occurred on April 12" when GitHub Security identified npm infrastructure access "using a compromised AWS API key" (April disclosure, Impact to GitHub.com and npm). OAuth repository theft was reconstructed as the preceding source of that key, and broader OAuth theft was discovered April 13 evening. As of April 15, 2022; original GitHub findings. ^c2nhi20261016-f1
- The May report establishes that the actor used repository-exposed AWS keys to enter npm's AWS infrastructure and stole private package contents from "two specific organizations" (What happened). As of May 26, 2022; original investigation. This updates the initial uncertainty about package access; it is not a detector experiment. ^c2nhi20261016-f2
- June 2 notification wording is explicitly conditional: "all impacted users for whom we were able to detect abuse" (opening update). Original provider statement as of June 2, 2022. No notification means absence of evidence, not evidence of complete monitoring coverage. ^c2nhi20261016-f3

**Detection measures.** Discoverer: GitHub Security, which was both npm's owner/victim and the OAuth platform operator. Ground truth: internal log/event and package-integrity investigation, not an externally labelled token-abuse population. Detection rate and false-alarm rate: unreported. TTD: unreported because neither the first malicious AWS call nor first OAuth theft time is provided; April 12 is the discovery date. The approximate one-day gap to recognizing wider OAuth theft measures investigation expansion, not initial detector latency.

**Companion work.** [[GitHub stolen OAuth tokens - AWS-key detection and retrospective campaign discovery]] records the April disclosure separately, because it publishes the first-detection mechanism and notification sequence. Same attack, not an independent successful detection.
