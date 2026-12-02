---
type: "source"
kind: "paper"
title: "Dissecting Latency in the Internet's Fiber Infrastructure"
author: ["Bozkurt, Ilker Nadi","Aqeel, Waqar","Bhattacherjee, Debopam","Chandrasekaran, Balakrishnan","Godfrey, Philip Brighten","Laughlin, Gregory","Maggs, Bruce M.","Singla, Ankit"]
issued: "2018-11-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/1811.10737"
doi: "10.48550/arXiv.1811.10737"
arxiv: "1811.10737"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Dissecting Latency in the Internet's Fiber Infrastructure

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Lead11272; read [original HTML](https://arxiv.org/html/1811.10737v1), §§1–11. Sole listed arXiv version. Distinct from Durairajan et al.’s 2015 InterTubes mapping paper (DOI10.1145/2785956.2787499), which it reuses, not revises. [Coauthor’s bibliography](https://balakrishnanc.github.io/research/) lists this as a preprint.

**Who is behind it.** Duke; ETH Zürich; MPI Informatik; UIUC; Yale; Akamai Technologies. Networking researchers with Akamai participation; relevant access, commercial low-latency interests.

## Facts

- Original, 2018 report: 82,382 server pairs, including same-location pairs; 552 of 1,080 directed conduit opportunities measured . Source text: "82,382" (§4.1, Measurement setup). source edition 2018-11-26; original documented statement; checked 2026-10-15. ^c2i-20261015-117-f1
- Original, 2018 report: 124 directed links meet tolerance of 25% or 0.5ms above conduit-propagation latency, whichever is larger . Its 11% denominator is all 1,080, not 552 measured directions. Source text: "124" (§4.2, Summary of the results). source edition 2018-11-26; original documented statement; checked 2026-10-15. ^c2i-20261015-117-f2

## Views

- Bozkurt et al. favor investigating lower-layer routes and equipment (§§5,10). Strong diagnostic motivation, not proof of each delay’s cause. ^c2i-20261015-117-v1

## Summary

Mapped geometry does not establish usable connectivity.

## Key numbers

- Original, 2018 report: 82,382 server pairs, including same-location pairs; 552 of 1,080 directed conduit opportunities measured . (§4.1, Measurement setup).
- Original, 2018 report: 124 directed links meet tolerance of 25% or 0.5ms above conduit-propagation latency, whichever is larger . Its 11% denominator is all 1,080, not 552 measured directions. (§4.2, Summary of the results).

## Methods and limits

Minimum RTTs, endpoint proximity and geolocation heuristics; incomplete maps. ESnet lengths themselves derive from optical latency (§8): agreement is not independent geometric validation. No current topology established.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Math is duplicated by HTML-to-text extraction. Keep numeric quotes short and use §4.1/§4.2 prose to avoid quoting duplicate math.

## Versions and access

- https://arxiv.org/abs/1811.10737v1
- https://arxiv.org/html/1811.10737v1
