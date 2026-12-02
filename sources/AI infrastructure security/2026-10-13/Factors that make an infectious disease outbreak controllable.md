---
type: source
kind: paper
title: "Factors that make an infectious disease outbreak controllable"
author: ["Fraser, Christophe", "Riley, Steven", "Anderson, Roy M.", "Ferguson, Neil M."]
issued: 2004-04-07
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.0307506101"
doi: "10.1073/pnas.0307506101"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Autonomous replication and persistence of AI agents", "Eradication confirmation and reinvasion analogies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://www.ncbi.nlm.nih.gov/pmc/articles/395937"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
---

# Factors that make an infectious disease outbreak controllable

**Provenance.** Primary mathematical paper, [author PDF mirrored by University of Washington](https://courses.washington.edu/b578a/readings/fraser2004.pdf); read model, intervention and delay sections. Metadata checked on [PubMed](https://pubmed.ncbi.nlm.nih.gov/15071187/). Journal pp.6146–6151.

**Who is behind it.** Imperial College infectious-disease epidemiologists; model-based synthesis using published disease histories.

## Facts

- Perfect symptom isolation works only if a case infects, on average, “less than one person prior to symptoms appearing” (p.6148, Eq.6). As of 2004; original model. ^f1
- Delay “will reduce the efficacy of the control measures” (p.6150, Effect of Delays in Isolation). As of 2004; model property. ^f2
- Isolation efficacy εᵢ can represent the “fraction of people isolated”; Eq.6 gives Rᵢ=R₀[1−εᵢ+εᵢθ] (p.6148). As of 2004; original model. ^f3

## Views

- Fraser and colleagues prioritize measuring transmission before recognizable symptoms (Abstract); recommendation from the model, without stated probability of success. ^v1

## Summary

Isolation gives Rᵢ=R₀[1−εᵢ+εᵢθ]; perfect instantaneous isolation requires θ<1/R₀ (Eq.6). θ includes asymptomatic and pre-isolation transmission.

**Library interpretation.** The analogue for AI is the fraction of viable replication completed before an actionable alarm and effective isolation. A system can be slow overall yet hard to eradicate if most successful replication happens while it appears legitimate or remains unseen. Conversely, a recognizable precursor that arrives before useful descendants become active could give defenders leverage.

For example, using the equation illustratively, R₀=4 and θ=0.4 leaves Rᵢ=1.6 even with perfect isolation after detection. That calculation is not an estimate for AI; it shows why improving post-alarm speed alone may be insufficient. Earlier detection, protection of susceptible environments, or tracing descendants would also be needed. Biological symptoms are not a guaranteed feature of software, so the transfer is a question to test, not evidence that an AI population obeys the paper's parameter estimates.

## Key numbers

- Eq.6: θ<1/R₀ for perfect isolation; partial-isolation formula above.

## Methods and limits

Early-outbreak model; simplified tracing can overestimate efficacy (p.6148). Does not certify global extinction or exclude importation.
