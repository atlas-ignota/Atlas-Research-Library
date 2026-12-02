---
type: source
kind: paper
title: "All that Glitters is not Gold: Uncovering Exposed Industrial Control Systems and Honeypots in the Wild"
author: ["Mladenov, Martin","Erdődi, László","Smaragdakis, Georgios"]
issued: 2025-06-30
publisher: "2025 IEEE 10th European Symposium on Security and Privacy (EuroS&P)"
link: "http://dx.doi.org/10.1109/EuroSP63326.2025.00017"
doi: "10.1109/eurosp63326.2025.00017"
license: "https://doi.org/10.15223/policy-029"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection", "Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# All that Glitters is not Gold: Uncovering Exposed Industrial Control Systems and Honeypots in the Wild

**Provenance.** Primary internet measurement traced from the deployment comparison. Parallel reader read methods/validation/limits in the [20-page author PDF](https://gsmaragd.github.io/publications/EuroSP2025-ICS/EuroSP2025-ICS.pdf); root reopened its abstract/Introduction and verified bibliography on TU Delft's repository. Page numbers below count from PDF page 1. `bib` (run 2026-10-12) gives the proceedings date 30 June 2025; the earlier draft's printed pages 133–152 were not in its output.

**Who is behind it.** Delft and NTNU security researchers; academic measurement, not vendor marketing. Funding not checked.

## Facts

- Method considers "17 widely used" industrial protocols (Abstract, PDF p.1), using Censys handshakes, signatures and network context (§4, pp.4–6). As of 2025; original analysis. ^f1
- Authors acknowledge "there are likely false positives and false negatives" (§7, p.14). Same date; original qualification, not a measured error rate. ^f2

## Views

- Authors recommend contextual and signature checks to improve exposure counts and stealthier decoys; conclusions are heuristic confidence tiers, not verified labels for every host. ^v1

## Summary

The study detects probable decoy hosts in two internet snapshots. Limited validation includes self-operated decoys and one operator-confirmed real device.

**Library assessment:** a successful industrial handshake or search-engine device label does not settle authenticity. At the same time, hosting and port heuristics can misclassify genuine remotely hosted assets and miss careful decoys. Detection of a target as a honeypot is also a different task from classifying the actor that contacted it. None of these population estimates establishes physical-process accuracy or AI attribution.

## Key numbers

- April 2024: 139,876 hosts; 20,342 suspected honeypots, including 1,713 high-confidence (Tables 5–6, p.8).
- January 2025: 156,630 hosts; 39,866 suspected (Table 8, p.18).

## Methods and limits

Confidence-tier inference, sparse operator ground truth, NAT and scan coverage. No blinded recognition cohort, full-population error rate or AI classifier.
