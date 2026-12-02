---
type: source
kind: paper
title: "BitWhisper: Covert Signaling Channel between Air-Gapped Computers using Thermal Manipulations"
author: ["Guri, Mordechai", "Monitz, Matan", "Mirski, Yisroel", "Elovici, Yuval"]
issued: 2015-03-26
publisher: "arXiv"
arxiv: "1503.07919"
doi: "10.1109/csf.2015.26"
link: "http://arxiv.org/abs/1503.07919"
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

# BitWhisper: Covert Signaling Channel between Air-Gapped Computers using Thermal Manipulations

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The abstract reports "1-8 bits per hour" across 0–40 cm between "adjacent compromised computers" (p.1). As of March 2015; original thermal-channel laboratory result. Both computers are assumed already compromised. ^f1
- The protocol section states "THIS PART IS OMITTED IN THE DRAFT VERSION" (§VI, pp.9–11). As of this v1 edition; explicit limit on its communication-protocol evidence. ^f2
- At "30-35 cm" the receiver's temperature change is at most 1°C, and sensing ceases beyond 40 cm (§V.B.2, pp.6–7). As of 2015; original physical-channel measurement, strongly dependent on airflow, placement and ambient conditions. ^f3

## Views

- The authors propose half-duplex thermal commands or secret transfer where ordinary network links are absent; tiny capacity makes this a command/key channel, not evidence of practical bulk-file egress. ^v1

## Summary

One compromised computer varies CPU/GPU workload, producing heat; the other reads built-in temperature sensors. No special transmitter peripheral is required, but the receiver is itself a compromised neighboring computer. Office arrangements and desktop types were tested; sampling used HWInfo at 0.5 Hz. The draft supports a physical signaling effect while omitting the promised protocol implementation. A final proceedings edition is therefore a valuable follow-up rather than interchangeable evidence.

## Key numbers

- 1–8 bits/hour at 0–40 cm in the abstract; 0.5 Hz sensor sampling in evaluation.

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Nearby heat propagation is not an initial infection mechanism; both endpoints require prior compromise.

## Versions

Final proceedings version: [BitWhisper, IEEE CSF 2015](https://doi.org/10.1109/CSF.2015.26), July 2015, metadata verified with bib. The final protocol text has not been read; the omission described above is specific to the March arXiv draft.
