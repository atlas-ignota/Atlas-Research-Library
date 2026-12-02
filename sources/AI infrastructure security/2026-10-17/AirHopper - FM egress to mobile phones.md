---
type: source
kind: paper
title: "AirHopper: Bridging the Air-Gap between Isolated Networks and Mobile Phones using Radio Frequencies"
author: ["Guri, Mordechai", "Kedma, Gabi", "Kachlon, Assaf", "Elovici, Yuval"]
issued: 2014-11-02
publisher: "arXiv"
arxiv: "1411.0237"
doi: "10.1109/malware.2014.6999418"
link: "http://arxiv.org/abs/1411.0237"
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

# AirHopper: Bridging the Air-Gap between Isolated Networks and Mobile Phones using Radio Frequencies

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The first page requires IEEE permission for other uses; no full text made.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The abstract reports 13–60 "Bps (Bytes per second)" over "1-7 meters" (p.1). As of November 2014; original prototype results using display-related FM emissions and a compromised phone, not bits per second. Parent checked the browser's PDF text because local extraction collapses the rate's hyphen. ^f1
- A separate range experiment reports "8-20 meters" when the "receiver antenna is present" (§6.3, p.14). As of 2014; original test with supplied headphones as antenna. Do not pair the fastest abstract rate with every longer distance. ^f2
- The first-page notice says "Permission from IEEE must be obtained for all other uses". As of the read edition; original redistribution notice, so full text is unavailable for republication here. ^f3

## Views

- The authors argue that FM reception in phones can undermine air-gap policies even without ordinary wireless hardware on the transmitter. This is a feasibility claim conditional on malware and receiver access, not evidence of use in an actual breach. ^v1

## Summary

Computer malware manipulates display activity to generate FM emissions; a compromised Galaxy S3 decodes and can relay the data through conventional phone connectivity. Tests used Ubuntu, a Samsung display, several cable types and a 1.22 m headphone receiving antenna. Cable shielding and receiver antenna materially change range. The paper's file-size/time examples are capacity illustrations, not recovered stolen datasets.

## Key numbers

- 13–60 bytes/s at 1–7 m is the abstract envelope; the 8–20 m antenna test is separate (§6.3).

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. The extracted per-cable table is misaligned and is not used for quantitative claims. Conference-version DOI lead is recorded in the run log; that edition was not separately read.

## Versions

Conference version: [AirHopper, MALWARE 2014](https://doi.org/10.1109/MALWARE.2014.6999418), issued October 2014 according to bib. The read arXiv edition identifies itself as a slightly revised version; no separate conference PDF was read.
