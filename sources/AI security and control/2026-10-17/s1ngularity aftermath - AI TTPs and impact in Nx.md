---
type: "source"
kind: "post"
title: "s1ngularity's Aftermath: AI, TTPs, and Impact in the Nx Supply Chain Attack"
author: ["McCarthy, Rami"]
issued: "2025-09-03"
publisher: "Wiz Blog"
link: "https://www.wiz.io/blog/s1ngularitys-aftermath"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# s 1 ngularity's Aftermath: AI, TTPs, and Impact in the Nx Supply Chain Attack

**Provenance.** Original responder’s longitudinal impact analysis, located during final checks for actual victim and credential counts. The report reproduces malware prompts addressed to AI tools; those instruction strings are omitted from the note and preserved text.

**Who is behind it.** Wiz Research responding for customers and affected organizations; commercial security vendor. Its public-repository sample is substantial but incomplete.

## Facts

- Phase 1 publicly exposed secrets from over 1700 users: "over 1,700 users had secrets publicly leaked" (A s 1 ngular(ity) impact; as of 2025-09-03; original reporting). ^f1

- GitHub repository removal did not immediately revoke the leaked credentials: "almost 90% remained valid the morning (UTC) of the 28th" (A s 1 ngular(ity) impact; as of 2025-08-28; original reporting). ^f2

- A bulk GitHub revocation campaign occurred between the evening of August 29 and August 30: "Some time between then and the evening of the 30th, GitHub conducted a revocation campaign." (A s 1 ngular(ity) impact; as of 2025-08-30; original reporting). ^f3

- Roughly 5%of observed GitHub keys remained valid afterwards: "roughly 5% of leaked GitHub keys remain valid" (A s 1 ngular(ity) impact; as of 2025-09-03; original reporting). ^f4

- Phase 2 used 480 or more accounts to expose more than 6700 private repositories: "at least 480 compromised accounts" (A s 1 ngular(ity) impact; same sentence reports over 6700 repositories; as of 2025-09-03; original reporting). ^f5

- A later phase began August 31 evening with two users exposing over 500 repositories: "starting the evening of August 31st" (A s 1 ngular(ity) impact; as of 2025-08-31; original reporting). ^f6

- Almost 100 npm tokens still worked at the report cutoff: "over 40% of leaked npm tokens from the first phase still are valid, almost 100 unique tokens." (Conclusion; as of 2025-09-03; original reporting). ^f7

## Views

- McCarthy expects a long tail of follow-on attacks from valid credentials and exposed private repositories. He cautions that adding local AI tools introduces configuration failures, refusals and incomplete searches; it does not imply universal successful exfiltration. ^v1

## Summary

The report shows why Nx’s own publication-token revocation does not bound the lifetime of credentials stolen from users. More than 1700 users had phase 1 secrets exposed; Wiz collected over 1000 cases. Nearly 90%of observed GitHub credentials were valid the morning of August 28, more than 24 hours after exfiltration repositories had been removed. A mass revocation campaign took place between the evenings of August 29 and 30, leaving approximately 5%valid. Measured from the advisory’s August 26 first publish, this is roughly 3–4 days to bulk stolen-GitHub-token action, at coarse resolution; no completion time is established.

Separate later phases publicized private code, including at least 480 accounts and 6700 repositories in phase 2 and over 500 repositories from two users beginning August 31. These are follow-on attacks, not necessarily new malicious npm publishes. The September 3 report still found over 40%of leaked npm tokens valid. Thus initial package removal, the publisher’s own token reset, downstream token revocation, repository cleanup and later credential abuse have separate endpoints. AI-assisted file collection was only one branch of the payload; the report’s 20, 000-file sample across 250 cases/225 users must not be confused with the overall phase 1 population.

## Key numbers

Phase 1>1700 users; sample>1000 cases; observed GitHub token validity~90%Aug 28,~80%Aug 29,~5%afterAug 29–30 campaign. Phase 2≥480 accounts/>6700 repos. Phase 3 Aug 31:2 users/>500 repos. >40%leakednpm tokens still validSep 3.

## Methods and limits

Vendor sample and credential checks; denominators differ by phase. No last successful infection or all-token-revocation endpoint. Later phases are secret reuse, not proof of an autonomousAIworm.
