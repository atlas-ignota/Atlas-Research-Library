---
type: source
kind: paper
title: "Fixing Security Vulnerabilities with Agentic AI in OSS-Fuzz"
author: ["Zhang, Yuntong","Wang, Jiawei","Berzin, Dominic","Mirchev, Martin","Roychoudhury, Abhik"]
issued: "2026-04-12"
publisher: "Proceedings of the IEEE/ACM 48th International Conference on Software Engineering: Software Engineering in Practice"
link: "http://dx.doi.org/10.1145/3786583.3786880"
doi: "10.1145/3786583.3786880"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://abhikrc.com/pdf/icse2026-seip.pdf"
imported-from: "inbox/dot escher 2026-10-15/Fixing Security Vulnerabilities with Agentic AI in OSS-Fuzz.md"
---

# Fixing Security Vulnerabilities with Agentic AI in OSS-Fuzz

## Provenance

Candidate from dot escher 2026-10-15/Fixing Security Vulnerabilities with Agentic AI in OSS-Fuzz.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Author-hosted 11-page ICSE-SEIP2026 PDF; title/byline/license,§4.3 and Figure 11 text, manual assessment discussion;3935 c 5 d 989 d 962 cd.txt. Reviewed edition: ICSE-SEIP'26,12–18 April 2026,Rio de Janeiro;11 pages; DOI10.1145/3786583.3786880. Bibliographic issuance 2026-04-12 identifies the registered edition; checked passages refer to the edition dated 2026 above.

Read text: [primary edition](https://abhikrc.com/pdf/icse2026-seip.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-1.json).

## Who is behind it

Zhang/Wang/Berzin/Roychoudhury at NUS; Mirchev at SonarSource Singapore, per byline.. NUS/SonarSource program-repair researchers evaluate their own agent: relevant expertise, project allegiance. Singapore public research grants support the work.

## Facts

- 45 cases yield 33 plausible,12 author-correct,9 submitted and 5 merged. "Patch deemed as correct by us" (§4.3/Figure 11,p 9). As of 2026. Original study or issuing organization’s own account. Correctness is author judgment; five merges into four projects are paper-time reports, not independently checked repositories. ^f1

- Three author-correct patches were already fixed before submission. "Vulnerability already fixed before we submit" (Figure 11,p 9). As of 2026. Original study or issuing organization’s own account. Among four unmerged submissions, two got independent human fixes and two had unprocessed PRs/inactive projects. ^f2

- Manual plausibility-to-correctness assessment remains. "largely automated" (§4.3,p 9). As of 2026. Original study or issuing organization’s own account. Authors explicitly retain manual correctness assessment despite automation from fuzz report to patch submission. ^f3

## Views

- Authors infer feasibility of an end-to-end protection cycle. Analyst inference: upstream transfer feasible, unattended correctness and user protection unestablished. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

CodeRover-S adapts an agent to fuzz-discovered security repairs. The unpatched set contains 45 reproducible C/C++ vulnerabilities across 28 projects, publicly disclosed January–April 2025. Of 33 plausible patches, authors judge 12 correct; after three independent fixes, nine are submitted and five reported merged. Manual correctness review remains part of the pipeline.

## Key numbers

- 45 cases yield 33 plausible,12 author-correct,9 submitted and 5 merged. (§4.3/Figure 11,p 9).

## Methods and limits

Selected reproducible OSS-Fuzz cases; excludes nonreproducible and non-C/C++ projects. Author manual correctness judgment and reported upstream PR outcomes. No repository/merge verification or downstream deployment measure. Figure text read; not visually inspected or artifact-reproduced. Funding list not checked in this pass.
