---
type: source
kind: report
title: "An Evaluation of Generated/Manipulated Image Detection"
author: ["Gorriz-Blanch, Marc", "Bayliss, Woody", "O’Brien, Sinead", "Horak, Danijela", "Ahmed, Maryam", "Healy, Blathnaid", "Sock, Juil"]
issued: 2024-04
publisher: "BBC Research & Development"
report-number: "WHP 414"
link: "https://downloads.bbc.co.uk/rd/pubs/whp/whp-pdf-files/WHP414.pdf"
accessed: 2026-10-19
tier: 2
bib: page
retracted: false
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
status: unreviewed
standing: noncanonical
---

# BBC WHP 414

## Provenance

Original PDF read; Table 2 rendered. Full text unavailable: “No copies of this document may be published” (PDF p. 3), requiring distribution permission.

## Who is behind it

BBC R&D and News staff evaluating tools for newsroom verification; independent of detector vendors.

## Facts

As of April 2024.

- Seven methods appear in Table 2: four open and three commercial. “All the methods tested are anonymised” (§1, p. 1). Original early-2024 tests; names withheld for legal reasons. ^f1
- BBC concludes “none of the deepfake detectors tested perform effectively” across all evaluated instance types (§8, p. 25). Original finding; concerns still images. ^f2

## Views

- BBC recommends broader in-the-wild testing (§8). ^v1

## Summary

Tests use generated and manipulated datasets, with compression, resizing and platform processing. These simulate distribution conditions; they are not a prospective sample of newsroom submissions. Fully generated, partially edited and face-altered images require different detectors. Strong performance on selected generators does not establish generalization (§7.2).

## Key numbers

- Seven anonymized systems (Table 2, p. 18).

## Methods and limits

Balanced classes; metadata stripped. Commercial quotas prevent complete comparisons; training overlap is unknown. Published plots emphasize precision/recall; additional F1/confusion data are available only on request (§7, pp. 17–18; §9, p. 25).
