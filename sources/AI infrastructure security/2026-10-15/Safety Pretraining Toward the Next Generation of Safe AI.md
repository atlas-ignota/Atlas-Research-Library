---
type: "source"
kind: "paper"
title: "Safety Pretraining: Toward the Next Generation of Safe AI"
author: ["Maini, Pratyush","Goyal, Sachin","Sam, Dylan","Robey, Alex","Savani, Yash","Jiang, Yiding","Zou, Andy","Fredrikson, Matt","Lipton, Zacharcy C.","Kolter, J. Zico"]
issued: "2025-04-23"
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.16980"
doi: "10.48550/arXiv.2504.16980"
arxiv: "2504.16980"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safety Pretraining: Toward the Next Generation of Safe AI

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Worker lead; v2 HTML §§3–8 and selected appendices read. First submitted April 23, 2025; metadata follows September revision. Lipton spelling follows paper byline rather than abstract-record typo. No replication.

**Who is behind it.** Carnegie Mellon; DatologyAI; Center for AI Safety; Gray Swan AI. CMU/DatologyAI/CAIS/Gray Swan authors developing and evaluating their own safety pipeline; relevant expertise with method-promotion incentives.

## Facts

- Models have 1.7B parameters . After benign GSM8K adaptation, data-intervention ablation attack-success rate (ASR) is 38.8% raw, 43.8% safest-only, 20.0% with all data interventions . Source text: "1.7B parameters" (§5, Pretraining). source edition 2025-04-23; original documented statement; checked 2026-10-15. ^c2i-20261015-141-f1
- Decoder evaluation uses 100 instances from JailbreakBench ; adversarial suffixes were not adapted to SafeBeam. Source text: "100 instances from JailbreakBench" (§6.2, Adversarial Jailbreak Evaluations). source edition 2025-04-23; original documented statement; checked 2026-10-15. ^c2i-20261015-141-f2

## Views

Maini and colleagues advocate safety throughout pretraining (§8). Comparative evidence supports testing this direction, not their broadest claims of native safety. ^c2i-20261015-141-v1

## Summary

The pipeline combines filtering, recontextualization, native refusals/moral education and harmfulness tags. SafeBeam adds a separate inference-time intervention. Base, instruction-tuned and benign-finetuned evaluations are different conditions (§§5–7). The cited ablation percentages are not GSM8K accuracy; the passage does not give their pooled evaluation denominator. Benign adaptation and decoder-unaware prompting do not establish resistance to arbitrary adversarial weight modification.

## Key numbers

- Models have 1.7B parameters . After benign GSM8K adaptation, data-intervention ablation attack-success rate (ASR) is 38.8% raw, 43.8% safest-only, 20.0% with all data interventions . (§5, Pretraining).
- Decoder evaluation uses 100 instances from JailbreakBench ; adversarial suffixes were not adapted to SafeBeam. (§6.2, Adversarial Jailbreak Evaluations).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://arxiv.org/html/2504.16980v2
