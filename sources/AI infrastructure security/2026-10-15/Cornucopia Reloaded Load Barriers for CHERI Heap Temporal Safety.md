---
type: "source"
kind: "paper"
title: "Cornucopia Reloaded: Load Barriers for CHERI Heap Temporal Safety"
author: ["Filardo, Nathaniel Wesley","Gutstein, Brett F.","Woodruff, Jonathan","Clarke, Jessica","Rugg, Peter","Davis, Brooks","Johnston, Mark","Norton, Robert","Chisnall, David","Moore, Simon W.","Neumann, Peter G.","Watson, Robert N. M."]
issued: "2024-04-27"
publisher: "Proceedings of the 29th ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 2"
link: "http://dx.doi.org/10.1145/3620665.3640416"
doi: "10.1145/3620665.3640416"
accessed: "2026-10-15"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cornucopia Reloaded: Load Barriers for CHERI Heap Temporal Safety

## Provenance

Imported from `dot escher 2026-10-15/Cornucopia Reloaded - Revocation Completion and Pause Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Cambridge/Microsoft/SRI/SCI Semiconductor CHERI developers: relevant expertise, implementation incentives; Innovate UK/DARPA funding (§9).

## Facts

- Revocation permits safe reuse, not immediate inaccessibility: “use-after-free is possible” (§2.2.2, PDF p.3). As of 2024-04-27; original source statement. ^c2imp20261015-4-f1

- Startup scans registers and “kernel capability hoards” before concurrent page scanning (§4.3, PDF p.6). As of 2024-04-27; original source statement. ^c2imp20261015-4-f2

## Views

Authors argue load barriers broaden practical temporal safety (§8). Weight as implementation evidence, not unconditional security assurance. ^c2imp20261015-4-v1

## Summary

The implementation distinguishes freeing an object, completing capability revocation and safely reallocating its memory. An old capability can still access the old object until revocation finishes. Completion also requires dealing with register state and capabilities retained by the kernel. The practical assurance question therefore includes both the coverage of revocation and the pauses needed to obtain it. The claim concerns heap temporal safety under this mechanism; it does not establish immediate loss of every capability at a requester's chosen time.

## Key numbers

- Revocation permits safe reuse, not immediate inaccessibility: “use-after-free is possible” (§2.2.2, PDF p.3). As of 2024-04-27; original source statement.

- Startup scans registers and “kernel capability hoards” before concurrent page scanning (§4.3, PDF p.6). As of 2024-04-27; original source statement.

## Methods and limits

Physical Morello; eight SPEC integer benchmarks, twelve retained runs/condition; two benchmarks never revoke. Phase timing: ≥4 runs on ≥2 boards (§§5.1,5.4). Comparator is reimplemented Cornucopia (§4.5). Benchmarks bypass bitmap access controls; aliased-page defects were unexercised (footnotes 10,20). Main text read; code not audited.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

The inspected author PDF grants personal/classroom copies subject to conditions, and says other copying/redistribution "requires prior specific permission" (first page). The registry CC BY entry was not silently transferred to this manuscript edition; full text unavailable.

## Versions and access

- https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/202404asplos-cornucopia-reloaded.pdf
