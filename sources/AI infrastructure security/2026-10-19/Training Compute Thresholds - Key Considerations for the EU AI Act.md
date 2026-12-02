---
type: source
kind: report
title: "Training compute thresholds: key considerations for the EU AI Act : collection of external scientific studies on general purpose AI models under the EU AI Act."
author: ["Erben, Alexander","Negele, Max","Heim, Lennart","Sevilla, Jaime"]
publisher: "Publications Office"
link: "https://data.europa.eu/doi/10.2760/3546833"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
issued: 2025
doi: "10.2760/3546833"
report-number: "JRC143255"
license: "CC BY 4.0"
status: unreviewed
standing: noncanonical
---

# Training Compute Thresholds - Key Considerations for the EU AI Act

**Provenance.** Read the report's methods, concordance evidence, notification and declared-compute verification discussion, especially printed pp. 22–23,30–34,40–44. Found through targeted compute-discrepancy search. DOI helper verifies this work but supplies only a corporate author; the document's four personal authors are retained, with David Fernández Llorca and Emilia Gómez as editors. JRC's page dates publication October 10, 2025; the bibliography prints issued 2025.

**Who is behind it.** External scientific study prepared for the Commission's JRC, with compute-governance and Epoch researchers among the authors. The front matter says its contents "do not necessarily reflect the position or opinion of the European Commission" (copyright page). Its proposals are expert advice, not a Commission determination that declarations were accurate. No provider telemetry audit is reported.

## Facts

- The report's empirical concordance figure compares 23 parameter/arithmetic and hardware estimates, with "a 1.4x (± 0.68) difference" and R² 0.897 (Figure 4, printed p. 23; physical PDF p. 25). The preceding paragraph calls 0.68 the "standard deviation" (p. 22). As published 2025; repeats/analyses Epoch estimates. This is not a confidence interval or a sample of 23 regulator-verified declarations. ^f1
- The sample is models "where providers disclosed the necessary details" (§3.3, p. 33). As published 2025; original explanation of the comparison. Both reconstructions may share provider-supplied inputs. The methodological citation is [[Estimating training compute of deep learning models]], whose linked historic sheet currently has nine rows rather than 23; the editions were not reconciled. ^f2
- For Llama 3.1 405B the simple calculation is 3.8e25 FLOP and the detailed one 4.06e25, with "the difference is only about 6%" (§3.2, p. 32). As published 2025; reported estimator-simplification comparison, not a false-declaration finding. ^f3
- Both methods provide "only an approximation" (§3.3, p. 34). The declared-run verification discussion relies initially on information reported by providers and discusses triangulation with other signals (§6.1, pp. 43–44). As published 2025; methodological limitation rather than tested detection performance. ^f4

## Views

- The authors recommend requiring both hardware and parameter estimates and combining them using a geometric mean (pp. 22,34). Annex A.1.1 instead says "harmonic mean" (p. 57). This internal inconsistency is preserved; neither wording is a binding reporting rule. ^v1
- They argue that agreement between methods helps check declared compute, but falsified underlying inputs require further evidence, potentially hardware access (§6.1). Their reasoning supports triangulation; the report provides no measured false-report detection rate or regulatory verdict. ^v2

## Summary

The study explains compute as a regulatory proxy, develops accounting recommendations and distinguishes verification of a declared quantity from discovering undeclared runs. Its strongest quantitative comparison is concordance between architecture-based and hardware-based estimates when public technical ingredients are available. Across 23 models the average difference is 1.4x, with standard deviation 0.68 and an R² of 0.897. These numbers assess consistency of estimation methods, not the reliability of adversarial declarations. Provider-provided inputs can be wrong in both methods.

The Llama example narrows another frequently conflated comparison. A coarse 6ND formula yields 3.8e25 FLOP and a more detailed accounting yields 4.06e25, about 6% apart. This demonstrates the effect of accounting detail. It is separate from Epoch's benchmark hold-out estimate of 2.6e25 for a 3.8e25 reference, documented in [[Over 30 AI models have been trained at the scale of GPT-4]].

The authors discuss resource commitments as a sensible early notification point and recommend documentation and triangulation. Those are proposals in an external JRC study. The formal November 2025 Commission Guidelines separately set expectations for provider notification estimates and their uncertainty. The body and annex disagree about the proposed mean for combining estimates, so neither should be silently substituted for the operative guidance. No list of actual Article 52 notifications, disclosed confidential notification values or regulator accuracy findings is provided.

## Key numbers

- Figure 4: 23 model comparisons; 1.4x average difference; SD 0.68; R² 0.897 (f1).
- Llama simplified/detailed estimate: 3.8e25/4.06e25 FLOP, approximately 6% (f3).

## Methods and limits

Selected substantive sections and front matter read; whole report archived. Retrospective public-input calculations, no privileged telemetry audit. Caption figures checked on the actual printed-p. 23 page, not the list of figures. The linked historic Epoch comparison sheet and JRC sample differ in size. Recommendations and findings are not regulator decisions.
