---
type: "source"
kind: "paper"
title: "Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations"
author: ["Chen, Yanda","Zhong, Ruiqi","Ri, Narutatsu","Zhao, Chen","He, He","Steinhardt, Jacob","Yu, Zhou","McKeown, Kathleen"]
issued: "2023-07-17"
publisher: "arXiv"
link: "https://arxiv.org/abs/2307.08678"
arxiv: "2307.08678"
original: "https://arxiv.org/html/2307.08678v1"
version: "Read v1 dated 2023-07-17; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 3
areas: ["AI security and control"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Do Models Explain Themselves - Counterfactual Simulatability of Natural Language Explanations.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2307.08678v1); this is a source reading, without experimental replication.

## Who is behind it

Columbia, UC Berkeley and NYU researchers evaluate their own metric. OpenAI supported GPT-4 inference; acknowledgements list DARPA CCU and ODNI/IARPA HIATUS support, plus Chen's Avanessians Doctoral Fellowship. No independent replication checked.

## Facts

- Precision is evaluated only on counterfactuals simulatable from the explanation; generality measures diversity within that selected subset, not coverage of all relevant inputs. Exact excerpt: "filter out the unsimulatable counterfactuals" (§3.1, Simulation Generality). As of 2023-07-17. original metric and filtering definition ^f1
- GPT-3.5 and GPT-4 generate candidate counterfactuals; subsequent analysis mixes their candidates. StrategyQA uses human simulation; SHP uses GPT-4 (§5.1). Exact excerpt: "ten counterfactuals per explanation for StrategyQA and six for SHP" (§4.3, Counterfactual Generation). As of 2023-07-17. original experiment design ^f2

## Views

- Authors argue plausible explanations need not help users predict model behavior on related inputs, so human approval alone may not improve explanatory usefulness. Their evaluation concerns behavioral simulatability, not direct access to internal causes. ^v1

## Methods and limits

Actual fetched v1 header, §1–§5.2, §6/§8/§9 and HTML Table4 cells. No annotation-image inspection, PDF, code/artifacts or replication. Identifier/title/canonical-link search across library sources and shared10sources found no same-work note.

LLM-generated and filtered counterfactual distribution; moderate/fair human agreement; GPT-4 used as both explanation/candidate generator and SHP simulator; English classification only. No downstream debugging or teaching benefit tested. Exact evaluated example counts/API snapshots not established in inspected text.

## Import checks and corrections

- Table 4 and the comparison prose give conflicting directions for the small CoT versus post-hoc differences. Preserve the inconsistency and omit a directional claim; no reconciliation was established.

## Source and versions

- https://arxiv.org/html/2307.08678v1
