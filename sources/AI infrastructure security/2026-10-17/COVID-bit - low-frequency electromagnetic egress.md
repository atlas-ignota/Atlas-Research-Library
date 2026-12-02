---
type: source
kind: paper
title: "COVID-bit: Keep a Distance of (at least) 2m From My Air-Gap Computer!"
author: ["Guri, Mordechai"]
issued: 2022-12-07
publisher: "arXiv"
arxiv: "2212.03520"
link: "http://arxiv.org/abs/2212.03520"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# COVID-bit: Keep a Distance of (at least) 2m From My Air-Gap Computer!

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The sender "does not require root privileges" (abstract); reception uses "a small loop antenna" and a phone/laptop audio input (§VI, p.6). As of December 2022; original prototype and assumed prior compromise. Emissions are 0–60 kHz, not Wi-Fi/GHz networking. ^f1
- At "1000 bps", Table VII lists PC1/2/3 BER of 0.8%/1.78%/1%; at 500 bits/s it lists 0.8%/0.01%/0.05% (p.9). As of 2022; original results, HTML alignment checked. BER-test distance is not specified. ^f2
- Prose claims "500 bps with 0% BER" (§VII.C, p.8), conflicting with Table VII. As of 2022; original internal inconsistency, not an error-free result accepted by this note. ^f3
- A separate through-concrete test uses a wall "25 cm thick" (§VII.G, p.10). As of 2022; original attenuation experiment, not a matched 1000-bit/s wall-crossing transfer. ^f4

## Views

- Guri presents low-frequency emissions as a stealthy egress possibility and discusses receiver separation and monitoring. Actual field stealth and deployment success remain untested. ^v1

## Summary

CPU-load changes modulate switching-power emissions. Desktops, a laptop and Raspberry Pi were evaluated. Desktop SNR is measured at 2 m separately from the BER/rate test; a custom antenna extends signal measurements farther. Those independent maxima cannot substantiate a 1000 bits/s at 2 m claim. The paper's file-transfer time table is arithmetic at assumed rates, rather than verified successful transfers at those distances. Virtualization reduces SNR.

## Key numbers

- 1000 bits/s test has BER 0.8–1.78% across the three PCs; test distance unstated. Table VII is preferred over conflicting prose.

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Unpaired distance/rate and conflicting BER descriptions materially limit the headline. Official HTML table alignment checked.
