---
type: source
kind: paper
title: "LED-it-GO: Leaking (a lot of) Data from Air-Gapped Computers via the (small) Hard Drive LED"
author: ["Guri, Mordechai", "Zadov, Boris", "Atias, Eran", "Elovici, Yuval"]
issued: 2017-02-22
publisher: "arXiv"
arxiv: "1702.06715"
link: "http://arxiv.org/abs/1702.06715"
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

# LED-it-GO: Leaking (a lot of) Data from Air-Gapped Computers via the (small) Hard Drive LED

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- A red HDD activity LED and Siemens photodiode achieve "4000 bit/s"; sensor positions are described as "zero to several meters away" (§VI.B, p.12). As of February 2017; original optical laboratory test, without an exact distance assigned to the peak rate. ^f1
- A separate night test receives outside a building at "a distance of 20 meters away" (§VI.C, p.14). As of 2017; original range experiment, not a verified 4000 bits/s at 20 m. ^f2
- Reception requires "line of sight" (optical-channel discussion). As of 2017; original channel prerequisite. Transmitting malware drives disk activity to control the front-panel indicator; a camera or specialized light sensor receives it. ^f3

## Views

- The authors argue that small status indicators can leak more data than their innocuous appearance suggests, proposing physical concealment and optical controls. These recommendations are not evaluated as a complete defensive system. ^v1

## Summary

The paper demonstrates optical exfiltration through an existing activity LED, including on systems with SSDs. Specialized photodiodes yield much higher rates than ordinary cameras. Implementation disables OS/HDD caching, which qualifies broad descriptions of simple user-level deployment. A peak laboratory rate, an imprecise local sensor-placement range and a separate 20 m nighttime demonstration should remain distinct.

## Key numbers

- 4000 bits/s photodiode result; separate 20 m nighttime reception test (§VI).

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Flattened camera-rate tables were not used because their row alignment was not visually confirmed. Preprint byline retained; later proceedings author-list differences were not resolved.
