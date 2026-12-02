---
type: "source"
kind: "report"
title: "JPMorgan Chase & Co. 2025 Annual Report"
author: ["JPMorgan Chase & Co."]
issued: "2026"
publisher: "JPMorgan Chase & Co."
link: "https://www.jpmorganchase.com/content/dam/jpmc/jpmorgan-chase-and-co/investor-relations/documents/annualreport-2025.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Financial model validation and independent challenge"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# JPMorgan Chase & Co. 2025 Annual Report

**Provenance.** Original bank annual report; read printed p. 153, Estimations and Model Risk Management, and the end-matter notice. Found through bank primary-source searches. Full text unavailable: plain "All rights reserved" and no reuse licence; end matter (PDF p. 363) states "© 2026 JPMorgan Chase & Co. All rights reserved. Printed in the U.S.A." Only the relevant disclosure is summarized here.

**Who is behind it.** Bank management's formal description of its own framework, not an independent examination finding. Presence of a financial-statement audit does not turn this governance description into a model-validation opinion.

## Facts

- The bank describes "A dedicated independent function, Model Risk Governance and Review" (MRGR), governing model-risk policies (p. 153). Reporting on 2025; original bank disclosure published in 2026. It includes methods using machine learning or AI, without enumerating specific generative/agentic systems. ^f1
- Developers/users develop, implement, test and monitor models; MRGR "analyzes and challenges the model methodology and the reasonableness of model assumptions" and may perform or require additional tests (p. 153). Same reporting period; original self-description. ^f2
- Policy calls for review and approval "prior to their use", but "exceptions may be granted" (p. 153). MRGR can require interim risk mitigations, including limitation of trading activity. Same reporting period; original bank policy account, not evidence of the frequency or quality of exception use. ^f3

## Views

- JPMorgan explains that model imprecision can increase when economic conditions or assets differ from development data, making more judgment and analysis necessary (p. 153). No confidence interval or measured validation-effectiveness claim. ^v1

## Summary

The disclosure identifies a dedicated independent function, MRGR, that sets policy, approves model tiers, assesses intended-use suitability and challenges assumptions and methodology. The bank assigns development, implementation, testing and ongoing monitoring to model users and developers. MRGR can require additional testing, including back-testing, and reviews are approved within MRGR at a level corresponding to model tier.

The pre-use approval requirement includes an exception mechanism, with MRGR able to demand temporary risk mitigation. This is a more precise organizational precedent than an assertion that every model receives an unconditional independent veto before use. The source describes how the framework is supposed to operate; it supplies neither the independent function's headcount nor the number of rejected models, exceptions, or successful mitigations. The combined-unit staffing disclosure from 2015 should not be imported into this 2025 organization as its current independent-validator count.

## Key numbers

- No model-validation staffing count, exception rate or approval/rejection rate on p. 153.

## Methods and limits

- Selected annual-report governance disclosure and end-matter notice read, not the whole report. Not an independent operational test or evidence of every stated policy being followed.
