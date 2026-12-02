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
title: "Laser writing in glass for dense, fast and efficient archival data storage"
author: ["Microsoft Research Project Silica Team","Allison, James","Anderson, Patrick","Aranas, Erika","Assaf, Youssef","Black, Richard","Caballero, Marco","Canakci, Burcu","Chattaway, John Antony","Chatzieleftheriou, Andromachi","Clegg, James","Cletheroe, Daniel","Cooper, Bridgette","Deegan, Tim","Donnelly, Austin","Drevinskas, Rokas","Feng, Zhonghe","Gkantsidis, Christos","Gomez Diaz, Ariel","Haller, Istvan","Hong, Freddie","Ilieva, Teodora","Joyce, Russell","Kapitany, Valentin","Kunkel, Mint","Lara, David","Lawson, Takashi","Legtchenko, Sergey","Liu, Fanglin","Liu, Xiaoqi","Magalhaes, Bruno","Nowozin, Sebastian","Overweg, Hiske","Rowstron, Antony","Sakakura, Masaaki","Schreiner, Nina","Smith, Adam","Snowdon, Oliver","Stefanovici, Ioan","Sweeney, David","Verkes, Govert","Wainman, Phil","Whittaker, Charles","Wilke Berenguer, Pablo","Williams, Hugh","Winkler, Thomas","Winzeck, Stefan"]
issued: "2026-02-18"
publisher: "Nature"
link: "https://doi.org/10.1038/s41586-025-10042-w"
doi: "10.1038/s41586-025-10042-w"
license: "CC BY-NC-ND 4.0"
tier: 1
---

# Laser writing in glass for dense, fast and efficient archival data storage

**Provenance.** Original peer-reviewed Project Silica experiment, Nature 650, 606–612. Found through Microsoft Research; publisher main text and complete Europe PMC JATS version read. Direct publisher/PMC downloads returned challenges; Europe PMC fullTextXML contained the article, methods, references and captions. DOI metadata verified with bib.

**Who is behind it.** Microsoft Research's own storage team; all affiliations are Microsoft Research, Cambridge. Authors disclose Microsoft patents. This is a developer's experimental paper, not independent replication or a deployed archive's centuries-long record.

## Facts

- Ageing measured an optical proxy for phase-voxel erasure in borosilicate: samples received four successive one-hour anneals at each of 440, 460, 480 and 500°C. The source says "four successive 1-h steps" (Methods, Lifetime conditions). Original 2026 experiments; diffraction efficiency, not elapsed archival service, was measured. A stretched-exponential fit and Arrhenius model gave activation energy 3.28 eV. ^f1
- The extrapolation exceeds 10,000 years at 290°C, hence longer at room temperature; it concerns isolated voxel thermal stability and excludes "mechanical stress or chemical corrosion" (Lifetime; Fig. 4e). Original 2026 conditional model prediction, not a whole-system survival measurement. ^f2
- Reading uses "wide-field transmission optical microscopy"; images pass through a CNN, symbol-to-bit mapping and LDPC error correction (Reading and decoding data). Phase read uses a custom Zernike phase-contrast microscope (Methods, Phase read). Original 2026 reader implementation; intact glass alone does not supply a reader or decoder. ^f3
- The paper distinguishes 4.84 TB per fused-silica platter from 2.02 TB per borosilicate platter (Silica system analysis: "usable capacity 2.02 TB per platter"). Original 2026 results, each for 120 mm square, 2 mm thick media with engineering overheads; the new borosilicate ageing result must not be silently attached to the higher-capacity silica configuration. ^f4

- The implementation is not fully reproducible from published code: "The code used to run our hardware and decode pipelines is not available" (Code availability). Original 2026 disclosure; the authors cite commercially sensitive information. ^f5

## Views

- The team argues that phase voxels simplify writing and reading and broaden the choice of glasses. Its expectation of millennial durability is supported by a thermal-decay model, with explicitly limited coverage of external damage. No quantified probability of successful future reconstruction of readers is offered. ^v1

## Summary

The paper provides a concrete ageing protocol behind Silica's 2026 longevity claim. Its critical distinction is between the physical glass, the written modifications and an archival system capable of recovering files. The four-temperature annealing experiment monitors diffraction as a proxy for the disappearance of written structures. The fitted decay model is extrapolated far beyond the hours actually spent in the furnace. It does not age a complete storage installation for centuries or test corrosion, fracture, institutional custody and future decoding availability together.

The authors separately demonstrate writing, imaging and error-corrected recovery of data. Optical microscopy, accurate positioning, cameras, computational decoding and preserved coding conventions are part of that recovery chain. The published hardware/decode implementation code is withheld, adding a concrete reconstruction dependency. The article therefore supports both a promising medium-life estimate and a detailed account of the equipment it assumes. It is particularly useful because the thermal-stability limitations are stated in the original paper rather than only in publicity.

## Key numbers

- Four temperatures, four one-hour steps per temperature; fitted 3.28 eV activation energy (Methods, Lifetime conditions; f1).
- More than 10,000 years at 290°C is an extrapolated thermal-modification lifetime (Lifetime; f2).
- 4.84 TB silica versus 2.02 TB borosilicate per platter (Silica system analysis; f4).

## Methods and limits

- Macroscopic diffraction proxy and Arrhenius extrapolation; no ambient-duration experiment validating thousands of years.
- Developer-authored; no independent replication established in this review.
- Mechanical/chemical destruction and reader/software continuity fall outside the lifetime experiment.

## Versions and related records

Publisher version: [Nature](https://www.nature.com/articles/s41586-025-10042-w). Same work: [PMC12916313](https://pmc.ncbi.nlm.nih.gov/articles/PMC12916313/) and [Europe PMC XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12916313/fullTextXML). Distinct earlier systems paper: [[Project Silica - Towards Sustainable Cloud Archival Storage in Glass]].
