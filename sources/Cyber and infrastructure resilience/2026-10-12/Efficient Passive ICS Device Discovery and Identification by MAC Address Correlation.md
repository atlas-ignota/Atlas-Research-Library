---
type: source
kind: paper
title: "Efficient Passive ICS Device Discovery and Identification by MAC Address Correlation"
author: ["Niedermaier, Matthias", "Hanka, Thomas", "Plaga, Sven", "von Bodisco, Alexander", "Merli, Dominik"]
issued: 2018-08
publisher: "Electronic Workshops in Computing"
link: "http://dx.doi.org/10.14236/ewic/ICS2018.3"
doi: "10.14236/ewic/ics2018.3"
arxiv: "1904.04271"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Efficient Passive ICS Device Discovery and Identification by MAC Address Correlation

**Provenance.** Read §§6.1–6.8/Table 5 in [expanded August 2019 preprint v2](https://arxiv.org/pdf/1904.04271). Original ICS-CSR 2018 proceedings DOI appears on its first page; both versions are this work. `bib` (run 2026-10-12) gives the proceedings version in BCS Electronic Workshops in Computing (August 2018) under CC BY 4.0, with an open published copy on ScienceOpen (https://www.scienceopen.com/document_file/92f3ab59-5c3d-4baf-a30c-f25431fe185d/ScienceOpen/ewic_icscsr18_paper3.pdf); the facts below come from the expanded arXiv v2.

**Who is behind it.** Augsburg/Fraunhofer AISEC researchers evaluating their own prototype. Funding was not identified in the inspected preprint sections.

## Facts
- Passive ARP/MAC correlation achieved "a discovery rate of 100%" (§6.6, p.10). As of August 2019; original 24-device experiment. ^f1
- Table 5 reports "66.67%" correct product identification, versus Nmap/NSE 41.67% and PLCScan/ZGrab 25%. Same date; original comparison, not host-discovery rates. ^f2
- "The firmware and software versions are not detected" (§6.8.6, p.11). Same date; original limitation. ^f3
- Validation used "8499 known devices" with testbed devices excluded (§6.6, p.9); two racks duplicated 12 models, with a 12-hour capture and one-second SCADA polling (§§6.1–6.2, p.7). August 2019; original setup. ^f4

## Views
- Authors regard broadcast listening as low-effort discovery without mirror ports; larger databases may improve model inference (§§6.5–6.6). No field confidence interval. ^v1

## Summary
Passive methods can have strong yield when devices emit observable broadcasts. Finding hosts does not establish correct model identity or firmware. Eight model guesses were wrong despite correct vendors; protocol support constrained active comparators.

## Key numbers
- 24 devices/12 duplicated models; 12-hour capture with one-second SCADA polls (§§6.1–6.2).
- 8,499 database entries, testbed devices excluded (§6.6).

## Methods and limits
Static ARP prevents discovery; MAC allocation/database quality govern identity. No disruption-rate comparison.
