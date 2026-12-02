---
type: source
kind: paper
title: "Same Operation, Different Permission: Evaluating Whether Guardrails Honor Authorization"
author: ["Jing, Huihao", "Chen, Shaojin", "Hu, Wenbin", "Liu, Yuxuan", "Shi, Haochen", "Xie, Zhongwei", "Li, Haoran", "Song, Yangqiu"]
issued: 2026-10-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.16838"
original: "https://arxiv.org/html/2610.16838v1"
doi: "10.48550/arXiv.2610.16838"
arxiv: "2610.16838"
accessed: 2026-10-15
license: "CC0 1.0"
tier: 2
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.16838v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Same Operation Different Permission - Authorization Guardrail Evaluation.md"
---

# Guardrails must preserve valid authorization

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Full v1 HTML, appendices, tables and figure captions read; artifacts unreplicated.

## Who is behind it

HKUST researchers Jing, Chen and colleagues; benchmark creators with an evaluation-design perspective.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Each scenario "keeps the request, policy and effect fixed" (§3.1): 50 scenarios, four permission contexts each; 160 test inputs, 80 lawful/80 forbidden. Effects execute locally, not in production (§3.4; Ethics). ^f1

- Structured reviews produced "format failures, not truncation" (§5.2): Qwen3.5-9B had 117–124/160 unavailable outputs across three seeds. Schema decoding restored availability but left permission errors. ^f2

- Compositions are "not live sequential inference or business execution" (App. F.1). Adding Safeguard after Qwen3.5-27B cuts incorrect approvals 1/448→0/448; lawful approvals fall 757/767→586/767 (Table 2). ^f3

## Views

Authors advocate preserving specified lawful requests alongside blocking forbidden counterparts. Useful acceptance-test framing, not deployment validation. ^v1

## Summary, methods and limits

AI-assisted scenarios, three security annotators and two unresolved issuer readings. Public native policies risk training overlap. Single reviews, model-wrapper confounds and three repeated seeds restrict generalization.

## Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.
