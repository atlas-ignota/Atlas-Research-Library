---
type: source
kind: paper
title: "Invasive species eradication: How do we declare success?"
author: ["Ramsey, David S. L.", "Anderson, Dean P.", "Gormley, Andrew M."]
issued: 2023
publisher: "Cambridge Prisms: Extinction"
link: "http://dx.doi.org/10.1017/ext.2023.1"
doi: "10.1017/ext.2023.1"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication","Eradication confirmation and reinvasion analogies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://doi.org/10.1017/ext.2023.1"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Invasive species eradication: How do we declare success?

**Provenance.** Scholarly review of confirmation models, [publisher full PDF](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/4BB5AFB73074729A66BD9B4E557F8B81/S2755095823000013a.pdf/invasive-species-eradication-how-do-we-declare-success.pdf), pp.1–8. Found through the Santa Cruz confidence-model citation chain.

**Who is behind it.** Arthur Rylah Institute and Landcare Research specialists; review of methods, not a new eradication dataset.

## Facts

- Confirmation models generally set occupied-cell design prevalence “to 1” to find the last survivor (p.4). As of 2023; review of methodology. ^f1
- Ten zones individually 95% clear give “a PoA over the entire extent of 0.6” (p.5, independence calculation). As of 2023; illustrative calculation, not measured campaign success. ^f2
- Broadscale updating assumes survivors increase, “making them easier to detect” (pp.5–6). As of 2023; stated model assumption. ^f3

## Views

- Ramsey and colleagues recommend explicit probability-of-absence or cost-based stopping criteria instead of arbitrary quiet periods (pp.4–6); methodological judgment. ^v1

## Summary

With perfect specificity, PoA=P/[1−SSe(1−P)] (Eq.2); sensitivity alone does not establish absence. P represents prior confidence in cleanup.

**Library interpretation.** A rogue-AI certification should begin with a last-viable-instance scenario. Demonstrating detection of a large outbreak provides little assurance about a single dormant or carefully concealed survivor. Likewise, declarations from many independently managed environments must be combined at the intended global boundary; their individual confidence levels cannot simply be reused as the global confidence.

The growth assumption is a particularly consequential transfer limit. A biological survivor may reproduce and become easier to notice, while a stored digital copy can remain inert until someone restores access. A quiet interval need not add evidence against that possibility. A probabilistic claim is still possible, but its prior, detectability assumptions and excluded environments must be defensible under an adaptive adversary. The paper's example probabilities are decision illustrations, not acceptable AI failure tolerances.

## Key numbers

- p.4: design prevalence one occupied cell.
- p.5: 0.95¹⁰≈0.60 for the independent-zone example.

## Methods and limits

Bayesian/spatial review; priors, detection and independence assumptions matter. Growth-based updates do not cover dormant or deliberately non-growing survivors.
