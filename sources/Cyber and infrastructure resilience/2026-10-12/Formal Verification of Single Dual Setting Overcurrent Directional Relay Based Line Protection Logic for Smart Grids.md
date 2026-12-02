---
type: "source"
kind: "paper"
title: "Formal Verification of Single Dual Setting Overcurrent Directional Relay Based Line Protection Logic for Smart Grids"
author: ["Ashraf, Sobia", "Evkay, Ibrahim", "Hasan, Osman", "Selamoğulları, Uğur Savaş", "Baysal, Mustafa"]
issued: 2021-10-05
publisher: "2021 3rd Global Power, Energy and Communication Conference (GPECOM)"
link: "http://dx.doi.org/10.1109/GPECOM52585.2021.9587583"
doi: "10.1109/gpecom52585.2021.9587583"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 3
bib: verified
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Formal Verification of Single Dual Setting Overcurrent Directional Relay Based Line Protection Logic for Smart Grids

**Provenance.** Read primary author-PDF indexed text from abstract, §§I/III and Table IV, with a parallel reader; [direct PDF](https://ohasan.seecs.nust.edu.pk/Journal/Journal/GPECOM_2021.pdf) retrieval timed out. Author publication list and [Yıldız's institutional record](https://impact.yildiz.edu.tr/articles/formal-verification-of-single-dual-setting-overcurrent-directional-relay-based-line-protection-logic-17541) support bibliography. Not a complete PDF read. `bib` was run on 2026-10-12: it verified the title and five authors, set issued to 2021-10-05, replaced the publisher with the conference name "2021 3rd Global Power, Energy and Communication Conference (GPECOM)" (the earlier note gave pp.227–232), lowercased the DOI, changed the link to its dx.doi.org form and added IEEE's licence-information URL; Crossref gives the fourth author without diacritics ("Selamogullari, Ugur S."), while the earlier note, from the Yıldız record, spelled the name "Selamoğulları, Uğur Savaş". The note keeps that spelling, since Crossref only drops the diacritics. No full text was sought in this pass.

**Who is behind it.** Academic protection/formal-methods researchers; PSF collaborative grant 118E307 and PSF–TUBITAK/Eng/C-NUST(13). A proposed modeling approach, with no identified relay vendor implementation.

## Facts

- PRISM checks discrete-time Markov models of “a three bus system with six relays” (§I.A). Original model experiment, 2021; no firmware proof or field deployment shown in material read. ^f1
- A dual-setting model assumes internal failure probability “taken as 0.1” (§III.A.2); other failure parameters are swept. Original model parameters, 2021, not measured field reliability. ^f2

## Views

- Ashraf and colleagues favor probabilistic checking of fault-zone isolation and primary/backup operation over sampled simulation alone (§III). The model's completeness and calibrated probabilities determine its practical relevance. ^v1
