---
type: source
kind: paper
title: "Persona Vectors: Monitoring and Controlling Character Traits in Language Models"
author: ["Chen, Runjin", "Arditi, Andy", "Sleight, Henry", "Evans, Owain", "Lindsey, Jack"]
issued: 2025-07-29
publisher: "arXiv"
link: "https://arxiv.org/abs/2507.21509"
arxiv: "2507.21509"
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 2
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Emergent misalignment and persona-based interventions"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Persona Vectors: Monitoring and Controlling Character Traits in Language Models

**Provenance.** Primary follow-up, found through Anthropic's August 1 post and citation search. Read arXiv v3 (September 5, 2025), especially §§3–6 and training/evaluation appendices. Bibliography verified. The arXiv page states a nonexclusive distribution license; full reproduction was not made.

**Who is behind it.** Anthropic Fellows, UT Austin, Constellation, Truthful AI, Berkeley and Anthropic. Partly developer-led interpretability research on open models.

## Facts

- Prompt-token projections correlate with subsequent trait scores, r=0.75–0.83; the authors caution correlations primarily distinguish prompt types and are weaker "when controlling for prompt type" (§3). Original, September 2025 edition. ^f1
- Fine-tuning shifts show "strong positive correlations" with trait expression, r=0.76–0.97 (§4). These are correlations, not detector recall or misaligned-answer percentages. Original, v3. ^f2
- Inference steering can reduce traits but "degrade accuracy" on MMLU; preventative steering during training better preserves capability (§5/Figure 7). Original, v3. ^f3
- Data selection works "including some which would otherwise escape LLM-based data filtering" (§1, experimentally elaborated §6). Original, v3; no blind adaptive insider audit. ^f4

## Views

- Chen and colleagues propose activation vectors for monitoring, prevention and training-data triage. They conjecture alternative feature routing can defeat a simple projection penalty (§5). ^v1

## Summary

Natural-language trait descriptions generate contrastive persona directions. Open-model experiments examine evil, sycophancy and hallucination. Data projection relative to the model's own answers predicts later trait shifts. These results complement SAE studies; they do not certify unknown-trigger detection.

## Key numbers

- Correlations above are task-specific, not rates of broad EM. Unique training-set sizes vary; none is established here.

## Methods and limits

Qwen2.5-7B/Llama3.1-8B; synthetic and LMSYS data; trait scores differ from binary EM rates. No frontier deployment test.

## Other version

[Anthropic August 1 overview](https://www.anthropic.com/research/persona-vectors).
