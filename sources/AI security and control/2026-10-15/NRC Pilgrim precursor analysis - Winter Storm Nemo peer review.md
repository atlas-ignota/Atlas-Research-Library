---
type: source
kind: report
title: "Final Precursor Analysis: Pilgrim Nuclear Power Station — Two Losses of Offsite Power Due to Winter Storm Nemo"
author: ["U.S. Nuclear Regulatory Commission"]
publisher: "U.S. Nuclear Regulatory Commission, Office of Nuclear Regulatory Research"
link: "https://www.nrc.gov/docs/ML1427/ML14273A261.pdf"
report-number: "ML14273A261; LER 293/13-003"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NRC Pilgrim precursor analysis — Winter Storm Nemo peer review

**Provenance.** Original final NRC ASP analysis, found by searching for documented resolutions of licensee review comments. Read executive summary, modeling assumptions/results and Appendix C closely; cut-set tables skimmed. The PDF has no issue date on its cover: the event occurred February 8, 2013, and Appendix C dates licensee comments June 10, 2014. No inferred publication date is assigned. Full text: NRC Pilgrim precursor analysis - Winter Storm Nemo peer review - Full text.

**Who is behind it.** NRC research analysts apply a regulator-owned plant-specific SPAR model. Entergy, the regulated operator, supplied comments, procedures, training records and calculations. NRC checked and adjudicated those submissions. Operator participation supplies plant knowledge but is not independence from the regulated firm; NRC review is separate from operator self-classification.

## Facts

- This review crossed a risk-class boundary: Appendix C states that the preliminary analysis had a "CCDP greater than 1×10-4"; the final analysis gives "7.6×10-5" (Appendix C, p.C-1; Analysis Results, p.6). As documented in the final analysis after June 2014 comments; original. Under the later 2024 ASP terminology, this moves from above to below the important-precursor threshold, while remaining a precursor. The preliminary point estimate is not stated here. ^f1
- The document publishes six licensee comments with NRC resolutions: "The six comments that were provided" are reproduced with their dispositions (Appendix C, p.C-1). As of that review; original. This is a traceable contested case, not a sample estimate of how often reviews change classifications. ^f2
- A factual input changed after checking: "The 14-hour 125V DC battery life was verified and changed" from the preliminary 12-hour assumption (Appendix C, comment 4, p.C-1). NRC explains that subsequent model changes rendered this particular correction moot for the result. As of final review; original. ^f3
- Additional diesel-generator recovery credit required evidence: "Procedures, along with training records, were reviewed and verified" (Appendix C, comment 5, p.C-2). The final model credited recovery beyond battery depletion when the diesel-driven firewater pump had succeeded. As of final review; original. ^f4
- NRC also rejected or bounded claims it could not substantiate: "This timing assumption could not be verified by the NRC staff" concerned proposed recovery of a 23-kV line (Appendix C, comment 1, p.C-1). The modeling discussion uses a 19–24-hour core-damage interval after it could not verify assumptions behind the operator's MAAP calculation (p.4). As of final review; original. ^f5

## Views

- NRC accepts some proposed success paths and rejects others according to contemporary procedures, training, electrical dependencies and timing. Its reasoning is explicit in Modeling Assumptions, pp.3–4, and Appendix C; it does not treat an operator assertion as sufficient evidence. No formal confidence rating or estimate of inter-analyst reproducibility is supplied. ^v1

## Summary

The February 2013 storm caused repeated losses of offsite power. Emergency diesel generators operated successfully. ASP asks how close the event could have come to core damage if further failures occurred, so available recovery pathways substantially influence its conditional risk estimate.

The operator disputed several assumptions in the preliminary analysis, including battery life, power recovery, generator restart and containment venting. The NRC revised the event-tree model after checking some of these claims against plant documentation. It also retained constraints where claimed recovery was not substantiated or was defeated by other dependencies. For example, extending station-battery life did not overcome depleted switchyard batteries and unavailable offsite power.

This is direct evidence that documented adversarial review can correct facts and alter modeled significance. It is not an inter-rater reliability study: reviewers did not independently classify a common case sample under blind conditions, and the final consensus is not an agreement rate. Nor can the risk change be attributed to one accepted comment; several interacting model revisions are described.

## Key numbers

- Six licensee comments and published resolutions (Appendix C; ^f2).
- Preliminary CCDP >10^-4; final point estimate 7.6×10^-5 (Appendix C and p.6; ^f1).
- Battery-life input 12→14 hours; proposed offsite recovery constrained by 3-hour switchyard battery depletion (pp.3–4, Appendix C; ^f3).

## Methods and limits

- One selected event; no denominator of all reviewed analyses, no blinded duplicate analyses, no kappa or classification-error rate.
- SPAR revision 8.24, created May 2014; historical method, distinct from current review requirements.
- Reviewer judgments about evidence, human reliability and modeled dependencies remain material even with an explicit numerical endpoint.
- Linked original inputs: [Entergy comments ML14168A216](https://www.nrc.gov/docs/ML1416/ML14168A216.pdf), [LER ML13114A293](https://www.nrc.gov/docs/ML1311/ML13114A293.pdf); those separate documents were not read here.
