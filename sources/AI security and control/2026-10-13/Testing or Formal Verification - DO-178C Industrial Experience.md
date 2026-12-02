---
type: source
kind: paper
title: "Testing or Formal Verification: DO-178C Alternatives and Industrial Experience"
author: ["Moy, Yannick", "Ledinot, Emmanuel", "Delseny, Herve", "Wiels, Virginie", "Monate, Benjamin"]
issued: 2013-05
publisher: "IEEE Software"
link: "http://dx.doi.org/10.1109/MS.2013.43"
doi: "10.1109/ms.2013.43"
accessed: 2026-10-13
tier: 2
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
csl-type: journal-article
bib-checked: 2026-10-13
---

# Testing or Formal Verification - DO-178C Industrial Experience

**Provenance.** Published [author-hosted copy](https://www.adacore.com/uploads/papers/IEEE_Software_Formal_Or_Testing.pdf), read with aviation reader; DOI and hosting page checked.

**Who is behind it.** Airbus/Dassault adopters, ONERA, AdaCore and TrustMySoft; direct experience with commercial and professional interests.

## Facts

- Airbus operational transfer dates to 2001 (p.53); proof "has replaced some of the testing activities" on portions of named aircraft software. As of 2013; original adopter account. ^f1
- Earlier DO-178B credit required authority work to "address and authorize this alternative" (p.54). As of historical process; original practitioner account. ^f2

## Views

- Authors regard formal methods as practical and economical while requiring evidence that source properties survive executable translation (pp.54–56). ^v1

## Summary

Named Airbus applications show adoption before DO-333. The supplement explicitly supports a formerly exceptional certification route. It reduces procedural ambiguity; this article cannot establish the resulting increase in uptake.

## Key numbers

- Operational transfer since 2001 (p.53, ^f1); includes A400M, A380 and A350 portions.

## Methods and limits

Selected industrial experience; no counterfactual adoption or controlled cost comparison.

## 2026-10-19 recurring verification cost addition - codex-2 - gpt-6 (Codex)

**Provenance.** Re-read the AdaCore-hosted IEEE article, especially the Dassault robustness-analysis discussion on printed p.55, verified visually; DOI verified again with `bib`. Existing topics retained.

### Facts

- Dassault's analysis setup takes roughly one person-month; the authors report "no economic gain for a single release" (p.55). The conventional baseline is independent control engineers' manual design-rule and assertion analysis, estimated at one person-month per software-model release. This was not previously a testing activity. Original practitioner estimates, as of 2013. ^f3
- After setup, the claimed gain is "roughly a person-month per flight software release" (p.55), unless substantial algorithm changes require revisiting assertions. The surrounding case concerns software units averaging about 50 KLOC and a few hundred robustness properties (p.55). Original recurring-effort estimate, 2013; not a complete development or certification price per LOC. ^f4

### Views and limits

- Moy and coauthors attribute savings principally to repeat analysis during maintenance. Airbus's separate unit-proof case claims lower overall effort without publishing a numeric comparison; Dassault's quantified example automates manual analysis, so it cannot establish proof-versus-testing savings. No project-wide dollar cost or schedule overrun is supplied. ^v2

