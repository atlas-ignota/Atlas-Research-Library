---
type: "source"
accessed: "2026-10-13"
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "An evidence-driven analysis of threat information sharing challenges for industrial control systems"
author: ["Krief, Rubin", "Hahn, Adam", "Rebori-Carretero, Daniel", "Elyashar, Aviad", "Urlaub, Nik", "Puzis, Rami"]
issued: 2026-10
publisher: "Computers & Security"
link: "http://dx.doi.org/10.1016/j.cose.2026.104979"
doi: "10.1016/j.cose.2026.104979"
arxiv: "2512.18714"
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 1
csl-type: journal-article
oa-url: "https://doi.org/10.1016/j.cose.2026.104979"
oa-version: "publishedVersion"
---

# ICS threat information sharing challenges

**Provenance.** Read [preprint v3](https://arxiv.org/html/2512.18714v3), January 27, 2026, and indexed publisher §§5, 8. Preprint title adds “and Future Directions”; author order differs. Journal issue: October 2026. Bibliography/retraction check pending.

**Who is behind it.** MITRE, Ben-Gurion/Cyber@BGU, Shamoon College and NREL researchers.

## Facts
- Narrative reports "Only two of the nine vendor advisories" containing detections (§5.1). Author analysis as published in 2026; counting discrepancy below. ^f1
- Publisher tables 10a/b contain eight advisory rows and eleven CVEs, with two outside KEV; §8 states "Our contribution is analytical rather than experimental". Original analysis; counts independently checked this session. ^f2

## Views
- Authors recommend better technical detail and ICS observables so recipients can build detections; no experimentally established prevention benefit. ^v1

## Summary
The useful result is a documentation gap. Library inference: advisory omissions do not imply commercial IPS lacks signatures. Conversely, a parser or rule link does not imply validated blocking. The table/narrative mismatch prevents adopting the headline as a coverage percentage. A reproducible audit should publish its CVE-level inclusion list and distinguish advisory, vulnerability and rule denominators.

## Key numbers
- Eight rows, eleven CVEs, two positive rule rows (Tables 10a/b).

## Methods and limits
Document review, with broader LLM-assisted ATT&CK analysis; no release-time cohort, vendor-wide coverage test or production prevention trial. Retraction verification not completed.
