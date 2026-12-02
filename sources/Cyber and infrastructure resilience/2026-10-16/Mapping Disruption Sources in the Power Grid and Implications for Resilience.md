---
type: "source"
kind: "paper"
title: "Mapping Disruption Sources in the Power Grid and Implications for Resilience"
author: ["Golan, Maureen S.","Mohammadi, Javad"]
publisher: "2022 North American Power Symposium (NAPS)"
link: "http://dx.doi.org/10.1109/NAPS56150.2022.10012247"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
issued: "2022-10-09"
doi: "10.1109/naps56150.2022.10012247"
arxiv: "2207.08146"
license: "https://doi.org/10.15223/policy-029"
status: unreviewed
standing: noncanonical
---

# Mapping Disruption Sources in the Power Grid and Implications for Resilience

**Provenance.** Entire six-page July 17, 2022 author preprint read by two delegated readers; Figure 2 checked visually. Conference DOI helper returned the matching title and byline, verified metadata and retracted:false. ArXiv bib lookup returned HTTP 429; DOI lookup succeeded. Edition read: [arXiv v1](https://arxiv.org/abs/2207.08146v1), not a claimed line-by-line comparison with the October conference version.

**Who is behind it.** University of Texas at Austin engineering researchers. Partly supported by Carnegie Mellon University's Block Center for Technology and Society (p.1). Academic resilience-method study, not a forensic incident adjudicator.

## Facts
- The authors analyze 2,286 OE-417 records for 2012–2021 and group Event Types into 46 categories (§II.A, PDF p.3). Exact fragment: "2,286 incidents". This is original analysis of DOE administrative data; Alert Criteria are available only from 2015 in their input. ^f1
- Their impact subsets retain Unknown demand/customer values because unknown "does not rule out a disruption" (§III.A footnote 1, p.4); N/A and None are excluded. This does not establish confirmed nonzero load loss or customers affected. Original inclusion method, 2022 preprint. ^f2
- Cyber propagation is an analytical mapping from event meanings and assumed probabilities, not individually verified malicious attacks (§II.B, p.3). Figure 2's Cyber Event bar has no printed exact number; no precise cyber count is extracted from it here. Original method/figure limitation. ^f3

## Views
- The authors acknowledge assumption-based mapping and that utilities may not consistently report events (§IV, pp.5–6). They recommend more delineated categories for resilience analysis. Their interpretation does not supply a validated national malicious-attack rate. ^v1

## Summary
The paper aims to map how disturbances arise and propagate through human, physical and cyber domains so that resilience measures can cover more than conventional weather or equipment failure. It starts from DOE-417 annual summaries, groups free-text event types, then assigns probabilities of disruption source and propagation pathways.

This offers a useful taxonomy and an explicit discussion of data limitations. However, a cyber propagation pathway is much broader than an intentional cyberattack, and assumed probabilities do not replace incident-specific evidence. The analysis cannot independently certify whether a particular outage was malicious, accidental or misclassified.

Records with Unknown demand or customer values remain in subsets intended to capture potential impacts, whereas N/A or None entries are omitted. Those subsets must therefore be described as possible or not-ruled-out impact, not confirmed positive losses. Likewise, the paper's cyber bar chart has no exact value label, so a count should be obtained from the original rows rather than visually guessed.

## Key numbers
- 2,286 records; forty-six grouped categories; 2012–2021: §II.A, p.3.

## Methods and limits
Event-type recoding and probabilistic pathway assignment. Consistency/completeness of utility reporting and magnitude information are not guaranteed. Manuscript pages are the six PDF pages; conference metadata is verified separately. The license field is the DOI helper's policy link, not a claim that it grants redistribution rights.
