---
type: source
kind: paper
title: "Audio Deepfake Detectors vs. Real Fraud - the Fall of Benchmarks"
author: ["Gajewska, Joanna", "Martinek, Alicja", "Bartuzi-Trokielewicz, Ewelina"]
issued: 2026-03
publisher: "2026 IEEE/CVF Winter Conference on Applications of Computer Vision Workshops (WACVW)"
doi: "10.1109/wacvw68408.2026.00031"
link: "http://dx.doi.org/10.1109/wacvw68408.2026.00031"
accessed: 2026-10-19
tier: 2
bib: verified
retracted: false
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
status: unreviewed
standing: noncanonical
---

# Audio detectors versus real fraud

## Provenance

[CVF open PDF](https://openaccess.thecvf.com/content/WACV2026W/SAFE-2026/papers/Gajewska_Audio_Deepfake_Detectors_vs._Real_Fraud_-_The_Fall_of_WACVW_2026_paper.pdf) read; Table 1 rendered. DOI verified; compound surname restored from byline because helper splits it incorrectly.

## Who is behind it

NASK National Research Institute and AGH researchers, collaborating with national CSIRT. Own incident collection and adaptation experiments; not commercial-API testing.

## Facts

As of March 2026 publication; experiment dates unspecified.

- IBD contains “352 verified fraudulent videos” plus 590 real clips, 12.5/19.3 hours synthetic/real audio, 327 identities (§4.1, p. 253). Analyst/OSINT labels; not generator logs. ^f1
- ASVspoof-2021-only baseline EER spans “36.47% to 63.70%” (p. 255; rendered Table 1). Five-second test segments: 978 fake/2,276 real (§4.3). Original incident-domain evaluation, March 2026 publication. ^f2
- Incident-data adaptation yields AASIST “4.18%” EER, 98.87% AUC and 93.18% F1 (Table 1, p. 255; §5.3). Same source's speaker-disjoint incident holdout, not prospective future fraud. ^f3

## Views

- Authors recommend current incident-aligned training and deliberate segment aggregation (§6). ^v1

## Summary

Benchmark-trained models degrade on circulated scam advertisements. Older in-the-wild training helps unevenly; adding current incident data improves discrimination substantially.

## Key numbers

- 942 full recordings versus 3,254 five-second test segments: distinct units.

## Methods and limits

Speaker-disjoint 80/20 split; F1 at EER threshold. No operational-threshold FPR or randomized deployment estimate. Authors themselves flag possible AASIST overfitting (§5.3).
