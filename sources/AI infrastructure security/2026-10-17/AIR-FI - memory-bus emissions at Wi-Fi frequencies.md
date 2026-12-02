---
type: source
kind: paper
title: "AIR-FI: Generating Covert Wi-Fi Signals from Air-Gapped Computers"
author: ["Guri, Mordechai"]
issued: 2020-12-12
publisher: "arXiv"
arxiv: "2012.06884"
doi: "10.1109/tdsc.2022.3186627"
link: "http://arxiv.org/abs/2012.06884"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AIR-FI: Generating Covert Wi-Fi Signals from Air-Gapped Computers

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The sender "Requires no special privileges" (§I.D, p.2); a Wi-Fi receiver typically needs access to "the kernel driver or the ﬁrmware" (§III.B, p.3). As of December 2020; original implementation/attack-model claims, conditional on prior sender and receiver access. ^f1
- Workstation-2/DDR4 transmits "100 bit/sec" to an SDR at 210 cm with 3.75% BER; dongle triggering uses "10 bit/sec" at 0–210 cm with BER 0–4.16% (§VII.C, p.9, Tables VII–VIII). As of 2020; original laboratory measurements; official arXiv HTML tables confirm alignment. ^f2
- Overclocked DDR3 Workstation-4 is tested at 100 bits/s with SDR and 1 bit/s with Wi-Fi scanning out to 800 cm (§VII.E, Table XI). Anchor: "800" (table distance column, cm). As of 2020; original results. The table's nonzero intermediate SDR entry conflicts with the prose's blanket zero-error statement; endpoint BER is zero. ^f3

## Views

- Guri proposes receiver exclusion, shielding and monitoring/jamming, while acknowledging runtime false positives (§VIII). Feasibility does not establish practical undetected use against a monitored installation. ^v1

## Summary

Memory-bus activity emits around 2.4 GHz without a Wi-Fi transmitter on the leaking computer. The tested receivers are a Pluto SDR and an Atheros AR9271 dongle. Hardware, memory clock and scanning versus triggered reception change performance sharply. Frames contain a 32-bit payload plus protocol overhead (§V.E). Workstation-3 and -4 prose/table disagreements prevent treating every stated error-free range as reliable; this note follows table rows and flags the conflict.

## Key numbers

- DDR4 W2 SDR: 100 bits/s at 2.1 m, 3.75% BER; overclocked DDR3 W4: 100 bits/s SDR tested to 8 m. Distinct settings.

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Rate/distance table alignment was checked in official HTML, not inferred from flattened PDF extraction. The longer IEEE journal edition was not read.

## Versions

Later journal version: [AIR-FI: Leaking Data from Air-Gapped Computers Using Wi-Fi Frequencies](https://doi.org/10.1109/TDSC.2022.3186627), IEEE Transactions on Dependable and Secure Computing, 2022 in bib metadata. Its longer text was not read; all measurements above refer to arXiv v1 (2020).
