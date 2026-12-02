---
type: "source"
kind: "report"
title: "December 2022 Cold Weather Operations — Public Report"
author: ["Electric Reliability Council of Texas"]
issued: "2023-03-27"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2023/03/27/December-2022-Cold-Weather-Operations-Public-Report.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# December 2022 Cold Weather Operations — Public Report

**Provenance.** Original public operator report; executive summary, reserve passage, §11.1 and §12 read directly. Found while seeking evidence of actual data-center load curtailment, rather than treating a tariff or simulation as an activation.

**Who is behind it.** ERCOT reporting its own operational data. This is first-party event evidence, with aggregation and attribution limits: the load population combines Bitcoin sites and other data centers.

## Facts

- At peak demand, registered large flexible loads "curtailed their consumption from 1,530 MW to 130 MW (a 91.5% reduction)" (§12, printed p.24). As of December 22–25, 2022 event; original operator aggregate. ^f1
- Approximately 20 known sites all reduced to some extent; most curtailed around the stated price range "$70/MWh to $110/MWh" (§12, p.24). Several shut off for the event; no facility-by-facility switch path is supplied. As of event; original operator account. ^f2
- "Responsive Reserve Service was not deployed" (§11.1), while reserves remained above the EEA1 threshold (executive summary). The 75 MW of RRS capacity reported from these loads is provision, not documented emergency activation. As of event; original operator record. ^f3

## Views

- No causal claim that SB6, which did not yet exist, drove the reduction. Library inference: this is evidence of responsive customer behavior at scale, not evidence of involuntary operator remote disconnection. ^v1

## Summary

ERCOT's report establishes that computing-oriented loads have materially reduced grid demand during a real winter event. Its large-flexible-load population includes Bitcoin mining facilities and other data centers, and the aggregate demand fell from 1,530 MW to 130 MW at the system peak. All roughly 20 known sites reduced demand to some extent. Some stayed off across the event; most reductions occurred when wholesale prices rose into the report's stated range.

That result is relevant to feasible demand reduction but does not answer who could force a reluctant AI operator to comply. The report does not describe ERCOT remotely opening the sites' breakers, identify the particular load-management interface, or separate AI workloads from mining and other data-center activity. The event also predates SB6 and the approved VECL mechanism.

The reserve-service distinction matters. Loads provided 75 MW of RRS capacity during the event, but the report explicitly says RRS was not deployed. Operating reserves remained above the emergency-alert threshold. These observations make it misleading to characterize the aggregate reduction as an exercised emergency-disconnection right. Price-responsive self-curtailment, contracted reserve availability and involuntary switching are different empirical endpoints.

The report is therefore retained as a measured example of aggregate demand reduction with limited mechanism attribution. For the present question, actual records of an SB6 instruction, breaker backstop operation, refusal, test or cyber incident would add evidence that this source does not provide.

## Key numbers

- 1,530 → 130 MW, 91.5%, approximately 20 sites; typical reported curtailment price $70–110/MWh (§12, p.24; f1/f2).
- 75 MW RRS provision, with no RRS deployment (§11.1/12; f3).

## Methods and limits

Selected relevant original sections read; not a fresh full-event audit. Customer mix and actuation route are not disclosed in the aggregate account. No counterfactual or facility security test; cannot extrapolate the response to uncooperative AI operators.
