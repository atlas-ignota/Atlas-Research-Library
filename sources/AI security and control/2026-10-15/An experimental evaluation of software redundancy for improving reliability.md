---
type: "source"
kind: "paper"
title: "An experimental evaluation of software redundancy as a strategy for improving reliability"
author: ["Eckhardt, D.E.","Caglayan, A.K.","Knight, J.C.","Lee, L.D.","McAllister, D.F.","Vouk, M.A.","Kelly, J.P.J."]
issued: 1991
publisher: "IEEE Transactions on Software Engineering"
link: "http://dx.doi.org/10.1109/32.83905"
doi: "10.1109/32.83905"
report-number: "NASA-TM-102613 (May 1990 precursor)"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An experimental evaluation of software redundancy as a strategy for improving reliability

## Provenance
Read the May 1990 NASA-TM-102613 precursor, including development/certification methods, results and conclusions. Bib verified the July 1991 journal version and identified this NASA PDF as its open submitted version. Found forward from Knight–Leveson. Journal edition was not separately compared. An experimental evaluation of software redundancy for improving reliability - Full text

## Who is behind it
NASA Langley and university/software-reliability researchers, with aerospace-industry involvement. Four geographically separate university sites produced software, with an additional independent certification stage and operational evaluation organization (§II). Authors evaluate their own research programme; not operational aircraft fleet data. NASA labels this memorandum a US government work.

## Facts
- Forty developers in pairs produced 20 versions, and another 20 people certified them: “twenty versions” and “independent certification” (§I, p.2). As of May 1990; original experiment on redundant inertial-sensor management. ^f1
- Seven of the twenty versions showed no failures in “920,746 test cases” (§IV, p.11). Six operating states combine previously failed sensors with presence/absence of an additional failure; these are not equally weighted deployment conditions. Original controlled testing. ^f2
- In state S0,0, the independence model predicted a triple/single failure ratio of “0.00022”; the dependent estimate was “0.23” (§IV, p.15/Fig.2a). Original analysis: approximately 4.3-fold improvement observed in the modeled average triple versus roughly 4,545-fold predicted, a roughly thousand-fold gap between the two estimates. Derived reciprocals are Library calculations. ^f3
- Coincident failures reached “up to 8/20” versions (§IV, p.15/Table 2). Across the four states with more uniformly reliable versions, triple redundancy improved the estimated average probability by only two to five times; states dominated by a few bad programs improved twelve and sixty-four times (§IV, pp.15–16). Original state-specific results, not a universal multiplier. ^f4

## Views
- Eckhardt and colleagues conclude independent development alone is insufficient for high reliability gains: common misunderstanding and different faults triggered by the same unusual inputs both matter (§V, pp.19–20). They call the observed gains modest and acknowledge that equal resources spent on one version would be the more complete cost-effectiveness comparator. ^v1

## Summary
The application managed eight inertial accelerometers, including calibration, noise, coordinate transformations and fault detection/isolation. Teams worked from a common mathematical specification; independent certification followed development. This strengthened the methodology relative to relying on a few casually written alternatives, while still testing a bounded university experiment.

Redundancy helped on average but fell far short of calculations based on independent failures. A particularly clear comparison is the fault-free-sensor initial state: the estimated triple/single ratio was .23 against an independence prediction of .00022. When one or two versions were much worse than the others, majority voting screened their mistakes more effectively. When the versions were individually more reliable, the remaining failures clustered and gains shrank.

Some coincidence came from common misunderstanding of nonorthogonal coordinate systems, even though the specification highlighted the issue; those six faulty versions were distributed across all four sites. Other coincidence came from logically unrelated faults. Therefore inspections that count only identical bugs can miss the operational dependence that matters.

This is evidence against assigning a reliability multiplier from independent development alone. It also supplies a positive result: redundancy can provide useful gains, with magnitude set by the actual error structure and operating state. The paper does not compare a triple with a single version given the same total engineering budget, and its average estimates across chosen versions cannot be transferred to an installed AI monitor.

## Key numbers
- 20 versions, 40 developers plus 20 certifiers; 920,746 test cases, seven versions without observed failure (§§I, IV; f1–f2).
- State S0,0 triple/single .23 dependent versus .00022 independent (§IV/Fig.2a; f3).
- Other state-specific gains: 2–5, 12 and 64; up to 8/20 coincident versions (§IV; f4).

## Methods and limits
- Controlled aerospace-program experiment, common specification, separate certification, idealized voting and six specific sensor states; no fleet exposure denominator.
- Estimates average across the particular development pool. OCR figure labels/equations are damaged; numerical claims above are also explicit in prose.
