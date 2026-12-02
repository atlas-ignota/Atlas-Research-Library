---
type: source
kind: paper
title: "When Validation Stops Learning: Auditing Update Admission for Continual Embodied Agents"
author: ["Ma, Qinzhen", "Wu, Ruihai"]
issued: 2026-09-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.10873"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.10873"
version-read: "v1"
license: "CC0"
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot policy evaluation", "Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/When Validation Stops Learning - Admission Power and Lost Opportunities.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# When Validation Stops Learning: Auditing Update Admission for Continual Embodied Agents

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Main contribution, retention gate and AppendicesA/B

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- AppendixB says all experiments are synthetic and excludes physical-robot trials. "physical-robot trials" (AppendixB). As of 2026-09-09. Original source account. [Source](https://arxiv.org/html/2609.10873v1). ^f1
- For the specified old-task zero-disagreement retention example, paired-binomial and Hoeffding rules require 117 and 4,229 pairs respectively; this is not new-task gain certification. "117" (§2 and AppendixA). As of 2026-09-09. Original source account. [Source](https://arxiv.org/html/2609.10873v1). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Qinzhen Ma and Ruihai Wu argue that evaluation should audit worthwhile update opportunities at the round level rather than classify every unselected good candidate as a failure. They distinguish refreshed proxy samples from independent environment evidence. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2609.10873v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

A diagnostic paper asks whether an update-checking process can detect worthwhile improvements within its available testing budget, as well as avoid accepting regressions. A gate admitting nothing can look perfectly safe while preventing learning. All experiments are synthetic; Appendix B explicitly excludes physical-robot trials. The scalar one-step environment omits contact geometry, perception and multi-step planning. Thirty-two evaluation seeds are separated from four pilot seeds. In a specified zero-disagreement retention example, a paired-binomial interval requires 117 pairs versus 4,229 for a range-based Hoeffding interval (§2; Appendix A). This is a limitation of this rule (§2), not a lower bound for all valid evaluation methods. Authors argue audits should count update opportunities at the round level, not classify every unselected good candidate as a failure. Strong logical point: selecting one of four valid options is not a 75% missed-opportunity rate. They also distinguish refreshed samples from an inaccurate proxy from genuinely independent environment evidence. Their experiment supports neither superiority over replay nor the necessity of multi-agent screening. It does not establish the cost of certifying new-task improvement.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. All-synthetic scope and 117vs4229 retention counts match; update-gain assurance is separate.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.
