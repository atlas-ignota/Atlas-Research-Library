---
type: source
kind: paper
title: "False Data Injection Attacks Against Synchronization Systems in Microgrids"
author: ["Mohamed, Amr S.", "Arani, Mohammadreza Fakhari Moghaddam", "Jahromi, Amir Abiri", "Kundur, Deepa"]
issued: 2021-09
publisher: "IEEE Transactions on Smart Grid"
link: "http://dx.doi.org/10.1109/TSG.2021.3080693"
doi: "10.1109/tsg.2021.3080693"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
csl-type: journal-article
bib-checked: 2026-10-13
---

# False Data Injection Attacks Against Synchronization Systems in Microgrids

**Provenance.** [Author-hosted published PDF](https://www.comm.utoronto.ca/dkundur/pub_pdfs/MohAraJahKunTSG21.pdf) read; [accepted manuscript](https://eprints.whiterose.ac.uk/176397/1/Manuscript.pdf) is another version. Notice: "republication/redistribution requires IEEE permission" (p.4471); no full text reproduced.

**Who is behind it.** Toronto/Ryerson/Leeds power researchers; NSERC and FRQNT funding. Bibliography/retraction verification pending.

## Facts

- Falsified synchronizer commands trip a healthy generator "just after 2 seconds" (§V-A1, p.4480). Original OPAL-RT simulation, 2021. ^f1
- Local anomaly gating disables synchronization "in less than 1 second" (§V-B1, p.4481), then retries and disables again. Original simulation, 2021. ^f2
- Without attack, limiting extends acceptable synchronization from "approximately 124 seconds" to approximately 159 seconds (§IV-C, p.4479). Original simulation, 2021. ^f3

## Views

- Authors recommend local command limiting and frequency-change checks; simulation-supported, unquantified field confidence. ^v1

## Summary

Reconnection control can provoke legitimate protective trips without corrupting relays. Local safeguards preserve generation but may pause synchronization.

## Key numbers

- Above timings; modeled wind converter and generator each 2.5 MVA (§V).

## Methods and limits

Real-time simulation of an Ontario microgrid. Trusted local controls assumed; successful reconnection under persistent attack unproven.
