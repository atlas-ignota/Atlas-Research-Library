---
type: source
kind: paper
title: "NoScope: Optimizing Neural Network Queries over Video at Scale"
author: ["Kang, Daniel", "Emmons, John", "Abuzaid, Firas", "Bailis, Peter", "Zaharia, Matei"]
issued: 2017-08
publisher: "Proceedings of the VLDB Endowment"
link: "http://dx.doi.org/10.14778/3137628.3137664"
doi: "10.14778/3137628.3137664"
arxiv: "1703.02529"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI surveillance cost and authoritarian control"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# NoScope: Optimizing Neural Network Queries over Video at Scale

**Provenance.** Read arXiv v3 abstract, mechanism, §§8–9.2 and Table 1. [Stanford's publication record](https://dawn.cs.stanford.edu/publications/noscope) supplies journal date/DOI. Preprint v1: March 7, 2017; v3: August 8. One work. Codex cannot run bib; identifier verification pending. On 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output. `bib` printed the title truncated as "NoScope", so the note keeps the full title. The VLDB PDF formerly in `link` is https://www.vldb.org/pvldb/vol10/p1586-kang.pdf.

**Who is behind it.** Stanford InfoLab systems researchers; prototype evaluation, not a surveillance operator. Funding not checked.

## Facts

- §9 reports "40-5400× higher throughput" at 99% reference-model accuracy under the authors' window-based metric, across seven fixed-angle videos (PDF p.7). 2017; original experiment, not human-labeled truth. ^f1
- Timing excludes decoding: "excluding the time taken to decode video frames" (§9.1, p.7). Uses at most one P100 and 32 CPU cores. 2017; original method disclosure. ^f2

## Views

- Authors propose specialized cascades and difference detection to reduce expensive inference; §8 limits transfer to fixed-angle, binary queries and warns about drift (pp.6–7). No claim about political understanding. ^v1
