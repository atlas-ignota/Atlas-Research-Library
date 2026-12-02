---
type: source
kind: report
title: "Neighborhood Keeper Program Review"
author: ["Hahn, Jeffrey L.", "Spirito, Christopher M.", "Cox, Justin N.", "Wellman, Lawrence R.", "Conway, Timothy"]
issued: 2021-01-13
publisher: "Idaho National Laboratory"
link: "https://inldigitallibrary.inl.gov/content/uploads/50/2026/04/Sort_28991.pdf"
report-number: "INL/EXT-21-61519-Revision-0; SPP No. 20SP860 Revision 1"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Neighborhood Keeper Program Review

**Provenance.** Original national-laboratory technical review of Dragos's utility information-sharing programme, found while searching for monitoring-pilot outcomes. Read printed pp. 1–7 and cover/method material in the original public PDF. Outer cover is January 2021 Revision 0; internal cover specifies January 13, Revision 1. No DOI shown, so bibliographic fields come from the document.

**Who is behind it.** INL Cybercore Integration Center authors; Dragos requested the review under a DOE-supported partnership and supplied platform access. This is an external laboratory's commissioned reporting/design review, not an independent blind comparison of product recall.

## Facts
- The review platform "contains simulated data" alongside sample utility reports and anonymized programme data (Introduction, printed p. 1). As of January 2021; original review scope. Not all displayed counts are observed attacks. ^f1
- INL says evaluating the most valuable detections is "a bit of an impossibility" without each participant's operating context (printed p. 2). As of the review; original assessment of evidential limits. ^f2
- A sample report's category sums do not explain its total: "arithmetic would be used" but "does not seem be the case" (printed p. 5). As of the review; original finding about sample reporting. This note does not reuse the disputed totals as operational results. ^f3

## Views
- INL recommends differentiating notifications, detections and indicators and explaining firmware-change, PLC-command, traversal and real-world-attack classifications (pp. 4–5). ^v1
- INL recommends participant investigation and closure that distinguishes misconfigurations/false positives from confirmed events (p. 6). This is a proposed adjudication workflow, not a measured false-positive rate or evidence it had been implemented. ^v2
- INL argues OT sensor placement, access to local operational context and wider programme participation are needed to make detections useful (pp. 1–3, 7). ^v3

## Summary
The review is unusually explicit about the steps needed to turn shared detections into useful utility evidence. Dragos furnished platform views with simulated data, sample reporting and anonymized utility data. INL was asked which detections are useful, how reporting could improve, and what data-sharing lessons could help the electricity sector.

INL emphasizes sensor placement inside the process network; business-edge visibility does not provide the same process context. It also says anonymized detections alone cannot establish operational significance without local knowledge of safety, system state, loads and controlled assets. Recommendations include clearer terminology, dates, denominators, more informative classification and a way for the affected participant to investigate and resolve an item as false, misconfiguration or confirmed.

This is evidence about reporting and analyst-workflow gaps in an actual utility monitoring programme, rather than a numerical efficacy validation. The reviewed platform mixes sample and observed data, and INL flags ambiguous count arithmetic. It supplies no labelled attack population, benign observation denominator, false-alarm rate, detection delay or analyst-hours measure. A national-laboratory logo should not turn this review into a detection benchmark.

## Key numbers
- No detection-performance rate is established by the reviewed sample counts; INL explicitly questions their arithmetic (p. 5; f3).

## Methods and limits
Vendor-requested technical expertise using supplied access. Main printed pp. 1–7 read; AI/ML appendices were not used for findings. Recommendations are not deployment outcomes.
