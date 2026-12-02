---
type: source
kind: paper
title: "America’s Next “Stop Model!”: Model Deletion"
author: ["Hutson, Jevan","Winters, Ben"]
issued: 2024
publisher: "Georgetown Law Technology Review"
link: "https://georgetownlawtechreview.org/wp-content/uploads/2024/01/Hutson_Winters_Final-Proof.pdf"
report-number: "8 Georgetown Law Technology Review 124–152"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# America’s Next “Stop Model!”: Model Deletion

**Provenance.** Final January 2024 law-review essay. Parent read author notes and pp.144–148; delegated reader read pp.143–148 closely. Earlier 2022/2023 conference presentations are versions of the same work, not independent studies.

**Who is behind it.** Hutson was an associate at Hintze Law, writing personally; Winters was EPIC senior counsel and AI/human-rights project lead. The essay favors deletion and stronger consumer-protection rules. It supplies legal-policy analysis rather than measured compliance results.

## Facts

- The authors explicitly identify interpretation risk where companies modify purchased models: "under-inclusiveness in interpreting a deletion order" (p.147). As of January 2024; original analysis of a supply-chain problem, not an observed audited deletion failure rate. ^f1
- Their ideal retirement endpoint is "gone forever and no longer usable" (p.147, Retention). As of publication; original proposed meaning, not a technical definition incorporated into the inspected FTC orders. ^f2

## Views

- Hutson and Winters recommend mandatory provenance/data mapping and "independent, government-funded entities" to trace affected products and confirm deletion (p.144). Their reasoning is that broad orders cannot be meaningfully enforced if the affected artifacts cannot be identified. No confidence interval or costed implementation is given. ^v1
- They argue enforcers should specify known affected algorithms/products and address the purchaser/pretrained-model problem (pp.145–147). They also recommend preserving historical evidence while operational models are retired (pp.147–148). These are proposals, not evidence of existing independent audit practice. ^v2

## Summary

The essay supports model deletion as a remedy that removes benefits and continuing harms left intact by source-data deletion alone. Its most relevant contribution here is its treatment of the machinery needed to make that remedy real: data mapping, provenance, explicit artifact scope and credible verification.

The authors highlight the downstream problem directly. Businesses may use a shared pretrained model unchanged or build upon it. An order directed at one participant can be interpreted too narrowly even in good faith if the lineage and affected components are unclear. Their answer is stronger provenance, testing and more specific regulatory orders, supported by resources and independent public-interest capacity. They do not supply an executed cross-provider recall mechanism or an observed copy-completeness audit.

They also distinguish destroying operational artifacts from preserving a historical record for enforcement, education and future investigations. This aligns with legal-preservation exceptions in the actual FTC orders, but their proposed escrow/history system is an additional design, not a requirement proved to have been adopted in these cases.

The essay explains why an artifact definition and a sworn statement are insufficient evidence of an exercised universal recall. Its recommendations should be treated as identified gaps and possible interventions. Existing FTC orders were checked separately rather than inferring implementation from this supportive account.

## Key numbers

- No independently measured deletion-success rate, recipient-copy denominator or audit cost in the sections read.
- pp.144–148: provenance, scope, purchasers and retention; not an empirical methods section.

## Methods and limits

Legal-policy analysis of enforcement instruments with a speculative Clearview case study in Part V. That speculative scenario is not a Clearview model-destruction order or compliance outcome.
