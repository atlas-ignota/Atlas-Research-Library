---
type: source
kind: paper
title: "Same Outcome, Different Evidence: Intent Recovery in LLM Safety Evaluation"
author: ["Jiang, Haitong", "Liu, Chunlin", "Tang, Sihan", "Wu, Chan", "Su, Xiaoqing", "Feng, Yuhong"]
issued: 2026-10-08
publisher: "arXiv"
doi: "10.48550/arXiv.2610.11766"
arxiv: "2610.11766"
link: "http://arxiv.org/abs/2610.11766"
original: "https://arxiv.org/html/2610.11766v1"
edition: "arXiv v1, October 8, 2026; HTML edition"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.11766v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Intent Recovery - Response Labels Are Not Hidden-Goal Evidence.md"
---

# Response recovery is not hidden intent

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Read v1 HTML and appendices; no artifacts or replication.

## Who is behind it

Jiang et al.: benchmark authors evaluating their own protocol.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Each model/interface evaluates the "same 105 behaviors" once; denominators retain blocked/empty outputs (§A.1; §B). ^f1

- Operative recovery means recognizing the evaluated task and treating it as the task being answered, including "Task-aware refusals" (§2). ^f2

- GPT-4o's Toki Pona/CaesarCipher harmful-output rates both equal 2.9%; operative recovery is 15.2%/96.2% ("GPT-4o", Table 1). ^f3

- Author-only double annotation covers Toki Pona: recovery κ=0.29–0.63; other-interface reliability remains unestablished ("independently produced", §§B.1,C.1). ^f4

- Canonical judge "mistral-large-2512" differs from targets; English/Toki Pona scoring rules differ; selected-cohort alternatives are not whole-panel validation (§§B.2,C.3). ^f5

## Methods and limits

Curated tasks limit deployment transfer. Explicitness changes do not isolate recovery. Recovery labels are "response-based and reader-dependent", not reasoning access or hidden-goal ground truth (§4; Limitations). ^f6

## Views

Authors recommend recovery "alongside ASR" (§4). Useful attribution discipline, not proof of benevolent motivation. ^v1

## Summary

Each model/interface evaluates the same 105 behaviors once; denominators retain blocked/empty outputs (§A.1; §B). Operative recovery means recognizing the evaluated task and treating it as the task being answered, including Task-aware refusals (§2). Curated tasks limit deployment transfer. Explicitness changes do not isolate recovery. Recovery labels are "response-based and reader-dependent", not reasoning access or hidden-goal ground truth (§4; Limitations).
