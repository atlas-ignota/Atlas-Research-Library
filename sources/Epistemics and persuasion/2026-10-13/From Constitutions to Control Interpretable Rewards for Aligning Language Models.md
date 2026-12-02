---
type: "source"
kind: "paper"
title: "From Constitutions to Control: Interpretable Rewards for Aligning Language Models"
author: ["Gaebler, Johann D.", "Isley, Calvin", "Lamparth, Max", "Casper, Stephen", "Goel, Sharad"]
issued: 2026-09-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.33086"
doi: "10.48550/arXiv.2609.33086"
arxiv: "2609.33086"
accessed: 2026-10-15
tier: 1
areas: ["Epistemics and persuasion","AI policy and governance"]
topics: ["Specifying AI values and constitutions"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
csl-type: preprint
---

# From Constitutions to Control: Interpretable Rewards for Aligning Language Models

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2609.33086v1). Partial primary text: sampled Facts only; unsampled claims and draft reading assertions not independently checked.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Method-advocating preprint; Coefficient Giving and Stanford support disclosed for Lamparth. Main text and selected methods appendices read; replication package not executed. Pair with counterfactual sycophancy research.

## Facts

- Claude's constitution becomes 329 criteria, with an active set of 89 items used for reward estimation. §3.2. Each base model grades and ranks its own candidate responses. Exact excerpt checked: "active set of 89 items" (§3.2; Appendix C). [Read passage](https://arxiv.org/html/2609.33086v1). As of 2026-09-27; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Three open models undergo reward-selected supervised fine-tuning, using fixed candidate pools. §6. This is not on-policy reinforcement learning. Exact excerpt checked: "fixed candidate pools" (§6 Discussion; §4). [Read passage](https://arxiv.org/html/2609.33086v1). As of 2026-09-27; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors propose inspectable reward components as controls over competing objectives. Moderate evidence for steering within this design, not comprehensive alignment. ^v1

**Dot assessment:** synthetic preferences and automated judges leave construct validation open. One training run per setting means intervals omit training variability. Gender-bias comparisons use unequal preference samples, plus other-domain data for rubric fitting. Capability checks cover only 200 MMLU and 200 IFEval items; stability across steering settings does not erase losses against untrained baselines. On-policy reward exploitation remains untested. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Claude's constitution becomes 329 criteria, with an active set of 89 items used for reward estimation. §3.2. Each base model grades and ranks its own candidate responses. 
Three open models undergo reward-selected supervised fine-tuning, using fixed candidate pools. §6. This is not on-policy reinforcement learning. 
Penalizing user-stance dependence reduces rating differences for identical texts; poems/mathematics train, arguments test transfer. §5.1: generalizes to types of text excluded from training. Accuracy is not the outcome.

Authors propose inspectable reward components as controls over competing objectives. Moderate evidence for steering within this design, not comprehensive alignment. 

**Dot assessment:** synthetic preferences and automated judges leave construct validation open. One training run per setting means intervals omit training variability. Gender-bias comparisons use unequal preference samples, plus other-domain data for rubric fitting. Capability checks cover only 200 MMLU and 200 IFEval items; stability across steering settings does not erase losses against untrained baselines. On-policy reward exploitation remains untested.

Method-advocating preprint; Coefficient Giving and Stanford support disclosed for Lamparth. Main text and selected methods appendices read; replication package not executed. Pair with counterfactual sycophancy research.

## Key numbers

- Claude's constitution becomes 329 criteria, with an active set of 89 items used for reward estimation. §3.2. Each base model grades and ranks its own candidate responses. (Checked f1; §3.2; Appendix C.)
- Three open models undergo reward-selected supervised fine-tuning, using fixed candidate pools. §6. This is not on-policy reinforcement learning. (Checked f2; §6 Discussion; §4.)

## Methods and limits

Importer scope: Partial primary text: sampled Facts only; unsampled claims and draft reading assertions not independently checked.

## Retained draft observations

- **Dot draft; not sampled in this import.** Penalizing user-stance dependence reduces rating differences for identical texts; poems/mathematics train, arguments test transfer. §5.1: generalizes to types of text excluded from training. Accuracy is not the outcome. ^f3

## Source check

Paper includes experimental model prompts; treated as data. No code execution.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.33086) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2609.33086v1](https://arxiv.org/pdf/2609.33086v1). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2609.33086\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Gaebler, Johann D.","Isley, Calvin","Lamparth, Max","Casper, Stephen","Goel, Sharad"]. Previous issued: "2026-09-27". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
