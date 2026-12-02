---
type: source
kind: paper
title: "The False Promise of Imitating Proprietary LLMs"
author: ["Gudibande, Arnav","Wallace, Eric","Snell, Charlie","Geng, Xinyang","Liu, Hao","Abbeel, Pieter","Levine, Sergey","Song, Dawn"]
issued: 2023-05-25
publisher: "arXiv"
link: "https://arxiv.org/abs/2305.15717"
arxiv: "2305.15717"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The False Promise of Imitating Proprietary LLMs

**Provenance.** Read v1 PDF §§1–4 and Table 1, following the newer distributed-query paper backward to its distinction between elicitation and extraction. Bibliography verified with bib. This reading concerns the May 2023 preprint, not an independently compared final conference edition.

**Who is behind it.** UC Berkeley machine-learning and security researchers, with compute on Google Cloud TPUs and a local DGX. They critically evaluate imitation rather than sell an extraction defense. Their strongest conclusions concern the base models, methods and data available in this study; the paper predates strong 2025 reasoning students.

## Facts

- The experiment varies 1.5B–13B base models and "0.3M–150M tokens" of imitation data (abstract, p.1). As of v1, May 25, 2023; original experiments. ^f1
- Its broad dataset includes roughly 50,000 filtered ShareGPT dialogues, about 27,000 HC3 responses and 10,000 Discord examples, collectable "without ever having to interact with the company’s API" (§3, p.4). Original collection account; upstream outputs still originated with users of the teacher. ^f2
- Targeted data starts from ten seed QA pairs and generates "6,000 additional examples" (§3, p.4). Table 1's zero-shot Natural Questions accuracy is LLaMA-13B 20%, targeted imitation 27%, ChatGPT 31% (p.8). Original task-specific experiment, same edition. ^f3
- On the broad imitation set, benchmark performance can fail to improve even when crowdworkers favor the outputs: the abstract says they mimic "style but not its factuality" (p.1; §§4.3–4.4). Original study interpretation supported by its reported evaluations, same edition. ^f4

## Views

- Gudibande and colleagues argue that improving the base model is more effective than adding generic imitation data (§4.3). Their reasoning is strong pretraining gaps and poor coverage, rather than an information-theoretic barrier to distillation. ^v1
- They explicitly find local targeted imitation more feasible than broadly matching a teacher (§4.3). This qualifies any security inference drawn from the title's sweeping negative framing. ^v2

## Summary

A security evaluation needs a concrete endpoint for capability theft. Matching conversation style, improving one task and broadly substituting for a teacher are different achievements. This study demonstrates that generic imitation can improve perceived quality while transferring little measurable factual or reasoning competence to a weak base model.

It also demonstrates a positive targeted result: 6,000 generated Natural-Questions-like examples raise a 13B student's zero-shot score from 20 to 27%, toward the teacher's 31%. A byte budget sufficient for narrow transfer can be much smaller than whatever would be required for a general teacher replacement.

The data source creates another limitation for per-account defenses. Much of the broad dataset was assembled from publicly shared prior outputs. Throttling the eventual trainer's account does not bound that existing pool. This is a consequence of the documented collection route; the paper does not test bypass of an enforced facility-wide cap.

The dated negative broad-imitation finding should not be extrapolated into a 2026 safety guarantee. Stronger pretrained recipients, reasoning traces and selective objectives materially change the problem, as [[s1 - Simple test-time scaling]] illustrates.

## Key numbers

- 1.5B–13B students; 0.3M–150M imitation tokens (f1).
- Ten seeds → 6,000 generated targeted examples (f3).
- Zero-shot NQ: base 20%, targeted imitation 27%, teacher 31% (Table 1; f3).

## Methods and limits

Comparative finetuning with automatic benchmarks, blind crowdworker comparisons and GPT-4 evaluation. The main reading did not audit code or appendices. No rate limit is tested. The study establishes neither that all useful distillation is easy nor a minimum safe byte/query threshold.
