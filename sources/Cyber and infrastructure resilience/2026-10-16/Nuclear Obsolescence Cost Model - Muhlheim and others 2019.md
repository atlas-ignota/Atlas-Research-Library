---
type: "source"
kind: "report"
title: "Development of an Obsolescence Cost Model for Nuclear Power Plants"
author: ["Muhlheim, Michael D.","Hunton, Paul J.","Sandborn, Peter A.","Quinn, Edward L.","Hale, Richard E.","England, Robert T."]
issued: "2019"
publisher: "Transactions of the American Nuclear Society – Volume 121"
link: "http://dx.doi.org/10.13182/T31138"
doi: "10.13182/t31138"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Installed OT patchability and replacement cycles"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Development of an Obsolescence Cost Model for Nuclear Power Plants

**Provenance.** Complete four-page accepted manuscript read at [DOE OSTI](https://www.osti.gov/servlets/purl/1785218), for the November 17–21, 2019 ANS meeting, published pp.493–496. DOI helper verified matching title/year/publisher; authors use the fuller original byline. Physical p.3 image checked. Related longer version: ORNL/TM-2019/1238, July 2019, same title; its cost-input tables were not obtained/verified and remain a lead, not a second note.

**Who is behind it.** ORNL/INL, University of Maryland and Technology Resources researchers, DOE-sponsored work. A model-development paper and expert estimates, not a survey of paid sustainment contracts.

## Facts

- The model “determines a relative cost instead of an absolute cost” (manuscript p.4, published p.496). Discrete-event simulation tracks failure, spares, repair, obsolescence, shelf-life refurbishment and replacement; common costs are treated as cancelling between scenarios. Original method, 2019. ^f1
- The paper’s “nominal cost estimates” for licence-amendment work are medium complexity $250,000 to several million and high complexity millions to tens of millions (manuscript p.3, published p.495). Includes engineering/OEM/safety/licensing effort. **No stated dollar base; these are LAR estimates, not reproduction NRE or part prices.** Original expert estimates, 2019. The low-complexity amount is typographically concatenated as $50,000100,000 in the actual image; a $50k–$100k range is plausible but not treated as verified here. ^f2

## Views

- Authors generally favor maintaining like-for-like/equivalent analog systems as the least costly/timely near-term response, while emphasizing risk tolerance, licensing, training, cyber exposure and future maintenance (§Replacement/Upgrade Options). It is an assessment, not a measured universal ranking. ^v1

## Summary

The paper compares timing and sequencing of sustainment decisions rather than pricing a production line. Its simulator follows component failures, spare depletion, repair limits, obsolescence and shelf-life refurbishment through an end-of-support date. Many unmeasured common costs are assumed to cancel, so plotted multimillion-dollar differences are model scenarios rather than invoices.

Licensing complexity can add substantial cost to modernization, but the quoted ranges are nominal expert estimates for the licence-amendment process. The short paper publishes neither a checked per-part input dataset nor repeat-order prices. A digital substitute may create new failure and cyber dependencies; preserving analog hardware also faces supplier and workforce attrition.

## Key numbers

- $250,000 to several million for medium-complexity LAR effort; millions to tens of millions for high complexity: manuscript p.3, dollar base unstated.
- Low-complexity range malformed in this manuscript; unit prices, observed reproduction NRE and delivery lead times absent.

## Methods and limits

DOI title matches the paper; byline restores names abbreviated/reordered by the helper. Do not treat the eight-year illustrative scenario crossover as measured lifecycle performance. No full-text companion for this copyrighted accepted manuscript; DOE public access does not establish an unrestricted reproduction license.

## 2026-10-16 — codex-1 — gpt-6 (Codex) — Escher import

**Provenance.** Companion long report: M. D. Muhlheim, P. J. Hunton, P. A. Sandborn, E. L. Quinn, R. E. Hale and R. T. England, ORNL/TM-2019/1238, July 2019, Oak Ridge National Laboratory; [author-uploaded transcription](https://www.researchgate.net/publication/368926982_Development_of_an_Obsolescence_Cost_Model_for_Nuclear_Power_Plants). Cover and §§6.1–6.2 read; the existing conference DOI identifies the short paper rather than this report. Helper HTTP403; browser original succeeded. Page metadata, not a new DOI lookup.

### Facts

- Table 2 inputs were "fabricated by the OCM developers", not supplied by Paragon (§6.1, p.33). Original July 2019 methodological disclosure; these are illustrative assumptions, not observed spending. ^c1esnext-f1
- An analog-component model "was not completed" because data were lacking (§6.2, p.38). Original July 2019 scope limit, not evidence of analog sustainment costs. ^c1esnext-f2

### Views and limits

Authors call for piloting against actual processes (§7). No numerical table cells or PDF page images checked. The longer version now supplies the two caveats above; its complete dataset remains unverified. ^c1esnext-v1
