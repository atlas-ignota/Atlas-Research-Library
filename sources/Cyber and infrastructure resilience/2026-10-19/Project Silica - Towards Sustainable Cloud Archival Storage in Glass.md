---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Long-term digital preservation and integrity checking"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Project Silica: Towards Sustainable Cloud Archival Storage in Glass"
author: ["Anderson, Patrick","Aranas, Erika Blancada","Assaf, Youssef","Behrendt, Raphael","Black, Richard","Caballero, Marco","Cameron, Pashmina","Canakci, Burcu","De Carvalho, Thales","Chatzieleftheriou, Andromachi","Storan Clarke, Rebekah","Clegg, James","Cletheroe, Daniel","Cooper, Bridgette","Deegan, Tim","Donnelly, Austin","Drevinskas, Rokas","Gaunt, Alexander","Gkantsidis, Christos","Gomez Diaz, Ariel","Haller, Istvan","Hong, Freddie","Ilieva, Teodora","Joshi, Shashidhar","Joyce, Russell","Kunkel, Mint","Lara, David","Legtchenko, Sergey","Liu, Fanglin Linda","Magalhaes, Bruno","Marzoev, Alana","McNett, Marvin","Mohan, Jayashree","Myrah, Michael","Nguyen, Truong","Nowozin, Sebastian","Ogus, Aaron","Overweg, Hiske","Rowstron, Antony","Sah, Maneesh","Sakakura, Masaaki","Scholtz, Peter","Schreiner, Nina","Sella, Omer","Smith, Adam","Stefanovici, Ioan","Sweeney, David","Thomsen, Benn","Verkes, Govert","Wainman, Phil","Westcott, Jonathan","Weston, Luke","Whittaker, Charles","Wilke Berenguer, Pablo","Williams, Hugh","Winkler, Thomas","Winzeck, Stefan"]
issued: "2023-10-23"
publisher: "Proceedings of the 29th Symposium on Operating Systems Principles"
link: "https://doi.org/10.1145/3600006.3613208"
doi: "10.1145/3600006.3613208"
license: "CC BY-NC-ND 4.0 (publisher DOI metadata)"
tier: 2
---

# Project Silica: Towards Sustainable Cloud Archival Storage in Glass

**Provenance.** Original SOSP 2023 systems paper; Microsoft-hosted 16-page author PDF read in architecture, readout and status sections. DOI verified. The PDF byline gives Truong Nguyen and Marvin McNett, correcting the helper's Trong/Mcnett spellings. No new independent lifetime experiment was extracted from this paper.

**Who is behind it.** Authors contributed while at Microsoft. This is the system developer describing its own prototype and models.

## Facts

- Reading "does not use a femtosecond laser" (§3); it uses polarization microscopy, a camera and computational decoding (§3.2). Original 2023 architecture. ^f1
- Long life is asserted with citation [50]: "lifetimes of over 1000 years" (§3). This repeats earlier optical-material research, not a newly measured thousand-year interval. ^f2
- Deployment was incomplete: "production hardware is not yet fully operational" (§1). Original status as of the 2023 paper, not a claim about 2026. ^f3

## Views

- Microsoft argues glass permits removal of periodic media-refresh and scrubbing cycles, given its retention assumptions. ^v1

## Summary

This supplies the reader/software architecture behind the archival claim. Robotics and cloud services are system choices; polarization imaging, symbol decoding and error correction are essential recovery functions. Its prototype and simulation results do not independently validate media life.

## Key numbers

- More than 1,000 years is a cited claim (§3; f2).

## Methods and limits

- Prototype and simulation; developer-authored.
- Citation [50], Zhang et al., *Seemingly unlimited lifetime data storage in nanostructured glass* (Physical Review Letters 112, 033901, 2014), was not read here.
- The newer [[Laser writing in glass for archival data storage - Silica 2026]] directly tests a different voxel/glass regime.

## Versions

[Microsoft author PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2023/09/ProjectSilica-SOSP23.pdf); [publisher](https://dl.acm.org/doi/10.1145/3600006.3613208).
