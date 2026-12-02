---
type: source
kind: paper
title: "SATAn: Air-Gap Exfiltration Attack via Radio Signals From SATA Cables"
author: ["Guri, Mordechai"]
issued: 2022-07-15
publisher: "arXiv"
arxiv: "2207.07413"
doi: "10.1109/pst55820.2022.9851978"
link: "http://arxiv.org/abs/2207.07413"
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

# SATAn: Air-Gap Exfiltration Attack via Radio Signals From SATA Cables

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The demonstration uses "a bit rate of 1 bit/sec" (§VI.C, p.6). PC1 BER is 1%, 3%, 5% and 15% at 30, 60, 90 and 120 cm respectively (Table VI). As of July 2022; original results; official HTML table row/column alignment checked. ^f1
- Computers had their "metal chassis closed during the experiments" (§VI, p.5). As of 2022; original setting: three Ubuntu PCs, a SATA III SSD and nearby Pluto SDR feeding a laptop. ^f2
- The channel uses "non-privileged read() and write() operations" (§VIII, p.8). As of 2022; original implementation claim, with prior malware execution and receiver proximity assumed. ^f3

## Views

- Guri recommends receiver exclusion and emission/I/O monitoring or jamming, while noting costs and false alarms. This does not establish a universally feasible field channel. ^v1

## Summary

Controlled storage operations modulate radiation near 6 GHz from internal SATA cables. The study demonstrates a small test message, with 16 payload bits per frame (§V.B); it does not transfer a large dataset. The other two computers have less than 5% BER only to 30 cm. VMware weakens the signal by about 5 dB, and heavy disk activity reduces SNR substantially. Short range and hardware dependence therefore matter alongside the closed-chassis result.

## Key numbers

- PC1: 1 bit/s at 0.3–1.2 m, BER rising from 1% to 15% (Table VI).

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Table alignment checked against official arXiv HTML. Conference-version DOI is a separate bibliographic lead, not an independently read replication.

## Versions

Conference version: [SATAn, PST 2022](https://doi.org/10.1109/PST55820.2022.9851978), issued August 22, 2022 according to bib. Metadata verified; no separate proceedings PDF read. The measurements above refer to the July arXiv v1.
