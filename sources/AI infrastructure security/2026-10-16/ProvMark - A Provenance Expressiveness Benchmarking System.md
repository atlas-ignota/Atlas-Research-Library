---
type: "source"
kind: "paper"
title: "ProvMark: A Provenance Expressiveness Benchmarking System"
author: ["Chan, Sheung Chi","Cheney, James","Bhatotia, Pramod","Pasquier, Thomas","Gehani, Ashish","Irshad, Hassaan","Carata, Lucian","Seltzer, Margo"]
issued: 2019-12-09
publisher: "Proceedings of the 20th International Middleware Conference"
link: "http://dx.doi.org/10.1145/3361525.3361552"
doi: "10.1145/3361525.3361552"
accessed: 2026-10-16
license: "Copyright held by authors; publication rights licensed to ACM. Abstracting with credit permitted; redistribution restricted."
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# ProvMark: A Provenance Expressiveness Benchmarking System

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Author PDF title/byline/rights, §1 tool-developer participation, §3.1, §4 demonstration, §5.4 limits, §6 conclusions, acknowledgments. DOI metadata gives the shortened title ProvMark; the full matching manuscript title is retained.

[Read edition](https://www.seltzer.com/assets/publications/middleware2019-provmark.pdf). Other versions/routes of this work: [DOI / publisher](https://doi.org/10.1145/3361525.3361552); [publisher / author copy](https://dl.acm.org/doi/pdf/10.1145/3361525.3361552).

## Who is behind it

University and SRI provenance researchers, including developers of the evaluated tools. AFOSR, ERC, DARPA and NSF funded the work; the assessment is not independent of tool builders.

## Facts

- Default SPADE Linux Audit rules omit the unsuccessful rename; OPUS records the attempted call, while CamFlow misses the reported case. Exact wording: "only report on successful system calls" (§3.1, p.271). As of 2019; original source. ^f1
- The benchmark evaluates 22 common syscall families rather than every possible execution path. Exact wording: "22 common system call families" (§4, p.274). As of 2019; original source. ^f2
- ProvMark supports deterministic activity; nondeterministic or concurrent activity is outside the described implementation. Exact wording: "deterministic activity only" (§5.4, p.278). As of 2019; original source. ^f3

## Views

- Chan et al.: Describe expressiveness benchmarking as a step toward validation and development of correctness/completeness criteria, proposing expanded benchmark automation, larger target activities, and nondeterministic support. Confidence not quantified. (§6 Conclusions, p.278). ^v1

## Summary

ProvMark compares how provenance tools represent selected operating-system actions. Repeated foreground/background runs isolate graph structures associated with a target action through subgraph comparison. Its examples include an unsuccessful rename whose representation differs across SPADE, OPUS and CamFlow. The evaluated suite covers selected file/process syscall families. The source describes deterministic small benchmarks as an initial step toward correctness and completeness criteria, and leaves nondeterministic/concurrent behavior outside its current support.

## Key numbers

22 selected syscall families (§4; ^f2).

## Methods and limits

Repeated background/foreground graph comparison and subgraph isomorphism using ASP solver. §4 versions: SPADEv2 tag tc-e3 and OPUS 0.1.0.26 on Ubuntu 16.04, CamFlow 0.4.5 on Fedora 27. Small deterministic benchmarks; concurrent/nondeterministic behavior outside scope. §3.1 bugfix statements were also read and hold.

## Reproduction notice

No library full text made. The read edition says "requires prior specific permission and/or a fee" (copyright block, p.268), covering uses beyond its stated copying permission.
