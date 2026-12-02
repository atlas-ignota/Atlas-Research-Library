---
type: "source"
kind: "paper"
title: "She Spoofed Sea Ships by the Sea Shore: Measuring Large-Scale GPS Spoofing in Global Maritime Traffic"
author: ["Raymaker, Anna","Von Brock, Ryan","Pickren, Ryan","Chhotaray, Animesh","Li, Frank","Zonouz, Saman","Beyah, Raheem"]
issued: "2026-09-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.37676"
arxiv: "2609.37676"
accessed: "2026-10-19"
license: "CC BY 4.0 (arXiv record)"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["GNSS interference and transport navigation resilience"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# She Spoofed Sea Ships by the Sea Shore: Measuring Large-Scale GPS Spoofing in Global Maritime Traffic

## Provenance

arXiv v2 revised 12 October 2026; bibliographic helper verified the work and first issue date, not the revision date. Read abstract, dataset, detection/limitations/validation and results/case-study sections from the downloaded PDF. Found through current maritime literature search. The arXiv licence link is CC BY 4.0.

## Who is behind it

Georgia Institute of Technology research team, using Spire Global commercial AIS and NOAA/Danish public data. Preprint; peer-review status not established in the reviewed record. Vendor data access constrains reproducibility of most global zones; regional public-data checks are reported.

## Facts

- The abstract analyzes "over 367,000 vessels" during late November 2024–early February 2025 (PDF p. 1). Dataset §3.2 gives 379,416 raw unique vessel identifiers (PDF p. 3); these are distinct reported sample descriptions, not confirmed affected vessels. Original study, v2 October 2026. ^f1

- Stage-1 analysis finds "17,936 anomaly episodes across 2,663 distinct vessels" totaling 31,328 anomalous hours (§4.1, PDF p. 8). Original detector output for the study window; these episodes precede regional spoofing inference and can include non-spoofing artifacts. ^f2

- Authors grade 31 zones as "13 are corroborated spoofing, 9 are newly identified spoofing" and nine suggestive (§4.1.4, PDF p. 11). Original evidence grading, not onboard RF confirmation of every episode or government attribution. ^f3

- They explicitly say "we cannot localize transmitters, attribute interference to specific actors" (§3.5, PDF p. 6). Original stated evidentiary limit of AIS-only analysis. ^f4

## Views

- The authors infer repeated regional external spoofing from physically implausible motion correlated across diverse ships, supported by trajectory shape, independent reports and sensitivity checks (§§3.4–3.6, 4.1.4). They label actor motives and conflict explanations hypotheses requiring RF measurement or operator accounts (§3.5); the nine suggestive zones have weaker evidence. ^v1

## Summary

The study builds a vessel-motion filter and then aggregates concurrent anomalies into regional zones. Stage 1 looks for positions on land, implausible speed or large deviation from predicted motion, with persistence requirements. Stage 2 uses cross-vessel coherence and filters identity/reused-MMSI and isolated-vessel problems to distinguish plausible external interference from reporting faults or self-manipulation. The main results separate 2,663 flagged vessels and 17,936 episodes from 31 zones subsequently graded for spoofing evidence. Twenty-two zones have strong evidence under the authors’ scheme; nine remain suggestive.

This separation makes the paper more useful than a simple count of impossible AIS points. Validation includes sensitivity sweeps, checks in busy ports and reproductions using public regional feeds. It still lacks onboard RF ground truth. Small, brief or physically plausible spoofing can be missed, and commercial feed coverage and the short time window limit broader prevalence claims.

Regional cases include the Black Sea, Eastern Mediterranean, Red Sea and Hormuz. The paper relates an early-2025 Red Sea pattern to later reporting about MSC Antonia. That pattern match is evidence of recurring anomalous positioning, not an independent accident-causation investigation. Its abstract’s strong causal language about the grounding should be treated as a repeated attribution relying on cited reporting. No actor is established by AIS geometry alone.

## Key numbers

- 17,936 episodes; 2,663 vessels; 31,328 hours (§4.1, PDF p. 8).
- 31 zones: 13 corroborated, nine newly identified with strong signatures, nine suggestive (§4.1.4, PDF p. 11).
- Detection examples: 5 km deviation, >60 knots, 70% anomalous points in a 30-minute window (§3.3, PDF pp. 4–5); these are detector thresholds.

## Methods and limits

AIS positions are receiver outputs rather than raw RF signals or independent true locations. No transmitter geolocation, actor attribution or full incident causation. Thresholds omit small/brief/single-vessel interference. Tables/maps are poorly flattened in extraction; quoted totals are taken from prose rather than ambiguous cells.
