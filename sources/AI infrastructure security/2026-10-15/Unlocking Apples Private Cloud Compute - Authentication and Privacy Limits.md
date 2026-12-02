---
type: source
kind: paper
title: "Unlocking Apple's Private Cloud Compute: An Analysis of Privacy-Preserving Artificial Intelligence"
author: ["Dittmar, Yannik", "Stephan, Marvin Jerome", "Völkl, Thomas", "Hollick, Matthias", "Classen, Jiska"]
issued: 2026-05-22
publisher: "arXiv"
edition: "arXiv:2605.24239v1 author edition with WiSec 2026 metadata"
venue: "Proceedings of the 19th ACM Conference on Security and Privacy in Wireless and Mobile Networks"
arxiv: "2605.24239"
doi: "10.1145/3765613.3811691"
related-doi: "10.1145/3765613.3811691"
link: "http://arxiv.org/abs/2605.24239"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Unlocking Apples Private Cloud Compute - Authentication and Privacy Limits.md"
---

# Unlocking Apple's Private Cloud Compute: An Analysis of Privacy-Preserving Artificial Intelligence

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Complete substantive arXiv v1 HTML read; final publisher text unverified.

The importer checked facts f1 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2605.24239v1). Bibliography verified with the library bib helper using `2605.24239`; identifier lookup and retraction flag succeeded.

## Who is behind it
Academic security researchers analyze Apple's service through reverse-engineered clients and production queries. Public research funding and reproducibility interests are relevant; Apple documentation changes are attributed to the authors.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- One-time tokens (OTTs) remained usable "between 2 and 5 times"; expired-token requests failed (§3.3, experiments 2–3). Source as of 2026-05-22. ^f1
- Some altered token-granting-token (TGT) fields were accepted with a "valid OTT"; authors exclude complete authentication bypass (§3.3, experiment 5/Table 2). Source as of 2026-05-22. ^f2
- Salt-based request linking requires TGT, OTT and salt together, provided "only to the request-processing PCC Node" (§3.3, Salt Linking). Source as of 2026-05-22. ^f3
- Authors report Apple made "clarifications in the documentation", without protocol/check changes (Ethics Considerations). Source as of 2026-05-22. ^f4

## Views
The publicly funded academic team argues its interface enables reproducible proprietary-service research (§6). Their measurements substantiate implementation scrutiny, but broader trustworthiness conclusions exceed the tested outcomes; research-access incentives matter. ^v1

## Summary
The PCC analysis uses instrumented clients and service requests to examine token behavior and conditional request linkage. Reuse observations and accepted modified fields are narrower than a complete authentication bypass. The documented information needed for linking and the absence of trial denominators limit privacy conclusions. Reported documentation changes are distinguished from a protocol fix or proof of deletion.

## Key numbers and locations
- Observed one-time-token reuse 2–5 times (§3.3, experiment 3; f 1). Neither a user-identification success rate nor a deletion measurement is established.

## Methods and limits
Client reverse engineering and production-service queries used instrumented macOS/iOS research devices (§3.1). Token-trial denominators are unspecified. Conditional linkability is not demonstrated user identification; state-independent answers cannot prove deletion. Figure graphics, code and current deployment unverified; no replication.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
