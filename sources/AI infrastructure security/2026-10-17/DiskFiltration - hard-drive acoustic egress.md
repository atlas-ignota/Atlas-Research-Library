---
type: source
kind: paper
title: "DiskFiltration: Data Exfiltration from Speakerless Air-Gapped Computers via Covert Hard Drive Noise"
author: ["Guri, Mordechai", "Solewicz, Yosef", "Daidakulov, Andrey", "Elovici, Yuval"]
issued: 2016-08-11
publisher: "arXiv"
arxiv: "1608.03431"
link: "http://arxiv.org/abs/1608.03431"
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

# DiskFiltration: Data Exfiltration from Speakerless Air-Gapped Computers via Covert Hard Drive Noise

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The abstract gives reach "up to two meters (six feet)" (p.1). As of August 2016; original HDD-acoustic prototype result, using a receiving smartphone. ^f1
- Fastest signaling is "3 bit/sec = 180 bit/min" "in quiet places" (§7.2, p.20), with near-zero BER. As of 2016; original result. The exact distance for this fastest-rate paragraph is not supplied; the explicit two-metre waveform test uses slower symbols. ^f2
- Implementation states "we turned off the OS disk cache" (§6.1, p.11); HDD write-back caching is also disabled. As of 2016; original experimental setup, qualifying broad unprivileged-operation descriptions. ^f3

## Views

- The authors argue that removing speakers does not eliminate acoustic egress when mechanical storage remains. This channel does not apply to SSD-only storage. ^v1

## Summary

Malware induces mechanical HDD actuator movements whose sound a Galaxy S4 application records and decodes. Tests include five internal drives and an external drive in enclosed machines, with seven workstations and air conditioning in the lab. The paper supports short-range signaling and a quiet-setting 180 bits/min result, but does not establish that peak rate at the abstract's maximum distance. Cache settings and acoustic environment materially affect applicability.

## Key numbers

- Up to 2 m reach; 3 bits/s fastest quiet-setting result; these are separate measurements.

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Requires mechanical HDD/SSHD hardware and microphone access near the machine.
