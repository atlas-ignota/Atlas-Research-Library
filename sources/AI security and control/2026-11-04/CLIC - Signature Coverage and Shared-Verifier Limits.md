---
type: "source"
kind: "paper"
title: "CLIC: Closed-Loop Intent Consistency for Securing LLM-Driven Control in Open RAN"
author: ["Khowaja, Sunder Ali","Dev, Kapal","Kim, Joongheon","Antonopoulos, Angelos","Bartzoudis, Nikolaos"]
issued: "2026-10-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.40744"
doi: "10.48550/arXiv.2610.40744"
arxiv: "2610.40744"
accessed: "2026-11-04"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CLIC: Closed-Loop Intent Consistency for Securing LLM-Driven Control in Open RAN

**Provenance.** Imported from dot escher 2026-11-04/CLIC - Signature Coverage and Shared-Verifier Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.40744v1).

**Who is behind it.** University, CTTC and Nearby Computing researchers evaluating their own system.

## Facts

- The source states "same quantized small language model that performs control" (III-B Realization of Consistency Score). A frozen clean reference shares size/architecture and excludes adaptation/poisoning; summaries/embedding use controller. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "therefore carries the VPI defense" (IV-C Ablation Study). Removing trigger indicator yields residual steering .31 versus .04 full CLIC; signatures derive from certification, paraphrase escapes remain. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Artifact behavior, real edge latency and adaptive score-targeting robustness were not independently established. ^v1

## Summary

CLIC combines several intent-consistency signals for LLM-driven OpenRAN control. Its summaries and embeddings reuse the same small quantized model doing control, while a clean frozen reference of identical size and architecture supplies an action-distribution comparison. A trigger-signature term is particularly important to its virtual-prompt-injection result: removing it raises residual steering in the main-text ablation, and the authors say it carries that defense. Those signatures originate from certification probes and controlled poisoning, and paraphrased triggers remain a failure mode. The selected evidence therefore separates a shared-model semantic check from independent integrity assurance. Artifact behavior, real edge latency and adaptive score-targeting robustness were not independently established.

## Methods and limits

No episode count established; no table alignment used for checks; main-text prose directly supplies .31/.04. No artifacts/figures inspected.
