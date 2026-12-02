---
type: source
kind: report
title: "U.S. Nuclear Regulatory Commission Accident Sequence Precursor Program Summary Description, Revision 2"
author: ["U.S. Nuclear Regulatory Commission"]
issued: 2024-07
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML2417/ML24177A020.pdf"
report-number: "ML24177A020; Revision 2"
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

# NRC Accident Sequence Precursor Program — Summary Description 2024

**Provenance.** Original NRC method, found through its ASP programme page; read §§1–2, Appendix B and Appendix D closely, with other appendices skimmed. Bibliography from the cover. Full text: NRC Accident Sequence Precursor Program - Summary Description 2024 - Full text. The programme page, updated September 16, 2026, still links this revision: [NRC ASP programme](https://www.nrc.gov/about-nrc/plans-budgets-performance/evidence-building-within-the-nrc/agencywide-evidence-building-activities/research/accident-sequence-precursor-asp-program).

**Who is behind it.** NRC Office of Nuclear Regulatory Research, Division of Risk Analysis; Christopher Hunter is the listed contact. Idaho National Laboratory screens licensee reports under contract. Regulator technical guidance, with an institutional interest in evaluating its own oversight programmes; its operational trend claims are not independent causal evaluations.

## Facts

- Scope includes concurrent degraded equipment, human errors and initiating events, even without an operator performance deficiency: an unavailable structure, system or component "does not have to be attributed to a performance deficiency" (§1.3, p.3). As of July 2024; original programme specification, encompassing maintenance/testing unavailability as well as failures. ^f1
- A degraded condition is scored by the increase in core-damage probability over its exposure period: "a ΔCDP greater than or equal to 10-6" makes it a precursor (§1.4, p.4). An initiating event uses conditional core-damage probability, with a floor of 10^-6 and a higher plant-specific uncomplicated loss-of-feedwater/condenser-heat-sink threshold where applicable. When both analyses apply, the higher result is selected. As of July 2024; original. ^f2
- A significant precursor has "a CCDP or ΔCDP greater than or equal to 10-3" (§1.5, p.4). Important precursors are ≥10^-4 (Appendix B, p.B-1). These are ASP classes; the separate SDP inspection colour scale must not be substituted for them. As of July 2024; original. ^f3
- Initial screening examines roughly 100–200 licensee event reports yearly, with "Approximately 85 percent" screened out (§§2.1–2.2, pp.6–8). Security-related reports are outside this programme's review (p.6 n.4). Exposure means the full period during which a safety function was unavailable, which may predate discovery and differ from a technical-specification clock (p.8 n.5). As of July 2024; original. ^f4
- Analyses explicitly examine overlapping unavailabilities and unmodeled hazards; the latter may require a qualitative judgment because "an exact quantitative risk impact" is not expected (§2.4, p.13). Starting in 2024 all preliminary precursor analyses go to licensees for 30-day review (Appendix D, p.D-1). As of July 2024; original. ^f5

## Views

- NRC regards operational-event analysis as feedback for risk-model improvements, corrective actions and oversight (§1.1, pp.1–2). It infers long-term safety improvement from declining precursor occurrence but cautions: "ASP data alone should only be one input" (Appendix B, p.B-1). It explicitly identifies model and screening changes that complicate historical comparisons. ^v1

## Summary

ASP measures proximity to a specified endpoint, core damage, rather than counting every abnormal occurrence as equally serious. It starts with reports already received through the regulatory system, screens them using engineering criteria, then estimates risk using plant-specific Standardized Plant Analysis Risk models and SAPHIRE. A safety function can be unavailable for months without a triggering accident; that is still analyzable through excess risk integrated over the exposure period. Conversely an initiating event conditions the calculation on what actually happened, with further equipment failures postulated to complete accident sequences.

The programme's distinctive contribution is integrating concurrent conditions. A single performance-deficiency assessment can miss the combination of an actual fault with equipment already out for maintenance. ASP may reuse an SDP result only where its coverage fits; otherwise it performs independent analysis. Screening records and model assumptions matter as much as the final score.

This is a mature engineering method with a specified physical endpoint and extensively developed plant models. It does not demonstrate that raw near-miss counts forecast future accidents or that reporting caused a decline. Its historical appendix acknowledges both possible early risk overestimation from simpler models and undercounting from screening that omitted redundant single-train failures. An AI analogue should preserve the event-pathway and concurrent-barrier logic while avoiding numerical probabilities unsupported by comparable models.

## Key numbers

- ΔCDP precursor floor 10^-6; important ≥10^-4; significant ≥10^-3 (§1.4–1.5, Appendix B; ^f2–^f3).
- Approximately 100–200 initial reports annually and 85% initially excluded (§2.1–2.2; ^f4).
- Licensee preliminary-analysis review: 30 days, introduced for all precursors in 2024 (Appendix D; ^f5).

## Methods and limits

- Conditional/incremental model estimates, not observed accident frequencies. Analysis depends on report completeness, exposure estimates, modeled success paths, human reliability and hazard coverage.
- Domestic operating power-reactor scope; security exclusions make it unsuitable as an exhaustive template for AI security incidents.
- Appendix B's long-run decrease is observational, with changed screening/models and many concurrent safety initiatives; it cannot isolate ASP's preventive effect.

## 2026-10-15 — codex-2 — gpt-6 (Codex): classification review and reproducibility

**Provenance.** Re-read the archived original §§2.3–2.3.1, pp.11–12, and Appendix D, pp.D-1–D-3, specifically for who can challenge a precursor classification. This is a review procedure, not a measured inter-rater study.

### Facts

- Every potential precursor surviving initial screening receives a "2nd analyst review" whether the analysis is simplified/detailed or above/below threshold (§2.3.1, p.12). The Performance and Reliability Branch chief reviews all; Division of Risk Analyses management additionally reviews above-threshold analyses. As of July 2024; original requirement. This does not establish a double review of every event initially excluded at screening. ^c2-20261015-review-f1
- All precursor results go to the operator for "a 30-day peer review" (§2.3.1, p.12). The operator is "under no obligation to respond" (Appendix D, p.D-1); absence of feedback finalizes the preliminary analysis after the period. As of 2024; original. Operator review is a challenge/input channel, not independent external verification of itself. ^c2-20261015-review-f2
- Replication is deliberately supported: "allows licensees to recreate the analysis" using their plant-specific SPAR model (Appendix D, p.D-1). Review questions address event facts, modeling assumptions, accident sequences and cut sets. As of 2024; original. ^c2-20261015-review-f3
- Proposed changes normally require documentary support; additional recoveries that "were not in place at the time of the event will not be considered" (Appendix D, p.D-2). Required support can include procedures, diagrams, thermal-hydraulic analyses and prior operator training. As of 2024; original. ^c2-20261015-review-f4
- Detailed below-threshold analyses can be recorded as "reject" reports (§2.3, p.11); detailed rejects and precursors are publicly available in ADAMS (§2.3.1, p.12). Reject review requirements are lighter, and they are not sent to licensees. As of 2024; original. ^c2-20261015-review-f5

### Views

- NRC states that independent reviews reduce error and improve quality (§2.3). This is the program's rationale, without a published kappa, blinded paired-analysis benchmark or measured correction rate in these sections. ^c2-20261015-review-v1

### Summary and limits

The review architecture combines a second analyst, management checking, an operator challenge period and a reproducible model/assumption trail. Its strongest anti-downgrading safeguard is temporal: a claimed recovery defence must have existed and been usable at the event, with evidence for timing, dependencies and human execution. A later fix cannot lower the historical score.

None of these requirements yields an empirical agreement rate. An independent analyst checking an existing analysis can be anchored by it; operator comments are neither blind nor disinterested. For an AI compact, emulate documented assumptions, evidence requirements and challenge dispositions, then separately measure agreement on independently coded cases. The historical [[NRC Pilgrim precursor analysis - Winter Storm Nemo peer review]] shows real model changes and a threshold crossing after review.
