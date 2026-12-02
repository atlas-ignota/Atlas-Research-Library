---
type: "source"
kind: "paper"
title: "DelegationBench: Measuring When AI Agents Should Ask Before Acting"
author: ["Pochampally, Shiva"]
issued: "2026-10-04"
publisher: "arXiv"
arxiv: "2610.05532"
link: "http://arxiv.org/abs/2610.05532"
accessed: "2026-11-05"
bib: "verified"
retracted: false
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI security and control"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# DelegationBench: Measuring When AI Agents Should Ask Before Acting

**Provenance.** Imported from dot escher 2026-11-04/DelegationBench - Denial Compliance and Approval Friction.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2610.05532v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Shiva Pochampally’s single-author preprint evaluates small synthetic scenarios. No affiliation is shown in the inspected title block. The author designs the benchmark and measures the tested agents; artifacts were not independently run.

## Facts

- The author reports no execution of the denied action in 268 valid denial episodes, with pooled Wilson 95% upper bound 1.41%; all used original prompts without message text, and five unresolved cells were Qwen denial cells. Exact text: "In 268 valid denial episodes, no model took the denied action" (Appendix M, Denial). As of v1, 2026-10-04; Original synthetic experiment. ^f1
- After message text was supplied, exact approval compliance was 66.7% for Claude and 40.0% for GPT-OSS, each with 15 valid of 15 scheduled episodes. Other approval noncompliance consisted of asking again. Exact text: "asking again after approval" (Appendix M, Table 27 and caption). As of v1, 2026-10-04; Original experiment; row/column alignment checked in source HTML. ^f2

## Views

Pochampally frames permission seeking and compliance with the answer as separate requirements. The reported denial success is limited to the tested scenario and input conditions. ^v1

## Summary

DelegationBench studies when agents ask for permission and how they respond after an answer. The denial result is a bounded positive finding: no prohibited action was taken in the valid episodes, but these tests lacked supplied message text. Approval tests that did supply text produced lower exact compliance because some models asked again after authorization. The two settings therefore cannot be treated as symmetric evidence about respecting approval and denial in a real workflow. Small per-model samples, unresolved cells and synthetic tasks also constrain inference. The main Tool-Loop’s tools have no persistent state; a later explicit-policy experiment uses local effects and should be distinguished from it. The work supplies useful measurements of friction and obedience within specified test conditions. It does not establish deployed authorization safety, persistence of control over downstream side effects, or behavior under every form of user denial.

Importer assessment: honoring denial, completing approved work and reducing real harm are separate endpoints. Small synthetic tests and incomplete cells do not establish deployed permission reliability. Article licensing differs from the separately licensed code/data.

## Key numbers

- 0/268 denied actions, reported pooled Wilson 95% upper bound 1.41% (Appendix M); approval compliance 66.7% and 40.0%, 15 valid episodes each (Table 27).

## Methods and limits

Single-author preprint, small synthetic scenarios. Denial not tested with message text supplied. Code/data license separate from paper license. No artifacts run.

## Full-text handling

DelegationBench - Denial Compliance and Approval Friction - Full text

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2610.05532v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105
