---
type: source
kind: paper
title: "LLaMA: Open and Efficient Foundation Language Models"
author: ["Touvron, Hugo", "Lavril, Thibaut", "Izacard, Gautier", "Martinet, Xavier", "Lachaux, Marie-Anne", "Lacroix, Timothée", "Rozière, Baptiste", "Goyal, Naman", "Hambro, Eric", "Azhar, Faisal", "Rodriguez, Aurelien", "Joulin, Armand", "Grave, Edouard", "Lample, Guillaume"]
issued: 2023-02-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2302.13971"
arxiv: "2302.13971"
accessed: 2026-10-15
license: "CC BY 4.0 (arXiv page)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLaMA: Open and Efficient Foundation Language Models

**Provenance.** Original Meta AI paper, found while reconstructing the March 2023 leak. Read v1 abstract, §§1–2, §3.2, §§4–5.1 and conclusion; other benchmark tables were skimmed. The bib helper verified matching identity and no retraction. The February 24 [developer announcement](https://ai.meta.com/blog/large-language-model-llama-meta-ai/) is an accompanying release record, earlier than the preprint date. Full text: LLaMA - Open and Efficient Foundation Language Models - Full text.

**Who is behind it.** Meta AI researchers evaluating their own models. This is strong evidence of architecture and training design, but benchmark comparisons and democratization claims are developer assessments. No theft or outsider deployment experiment is conducted.

## Facts

- The implementation details were published before the leak: "using the implementation from SentencePiece" (§2.1, p.2) and "add rotary positional embeddings (RoPE)" (§2.2, p.3). Original technical disclosure, 2023-02-27; Table 2 also specifies dimensions, head counts and layers. ^f1
- The paper distinguishes the base model from an instruction-tuned experiment: "the non-ﬁnetuned version of LLaMA-65B is already able to follow basic instructions" (§4, p.7). Original developer report, February 2023. This supports treating subsequent instruction tuning separately from removal of an existing chat-safety layer. ^f2
- Meta reports 13B inference on established GPU hardware: "This model runs on a single V100 GPU during inference" (§3.2, p.5). Original claim, February 2023; no latency, V100 memory variant or outsider setup time is supplied. ^f3
- The initial release had access restrictions: "Access to the model will be granted on a case-by-case basis" (accompanying February 24 announcement, access paragraph). Original policy statement, not a technical restriction inside weights. ^f4

## Views

- Touvron and colleagues argue that smaller models trained longer improve the economics of inference (§1). Their reported benchmark results motivate this direction; they do not estimate deployment costs following theft. ^v1
- The authors explicitly say their evaluations "are not sufﬁcient to fully understand the risks associated with these models" (§5, p.7). ^v2

## Summary

LLaMA was a family of pretrained language models with a public description of its architecture, tokenizer and training. This matters to interpreting the leak: a recipient did not have to infer an unknown neural architecture from an opaque checkpoint. Meta also distributed inference code through the linked repository. Public architectural knowledge, usable tokenization assets and implementation code were already part of the surrounding ecosystem.

The principal models in the paper are base models. A separate LLaMA-I experiment studies instruction tuning. Consequently the March leak and later instruction-following derivatives do not establish a measured interval for stripping safeguards from a closed, safety-trained frontier assistant. Initial access approval and the noncommercial license operated at distribution and legal boundaries.

This paper establishes prerequisites and the starting model, not the leak clock. Subsequent [[llama.cpp - March 2023 First-Day Inference Record]], [[LLaMA on a Personal Laptop - Simon Willison March 2023]] and [[Alpaca - A Strong Replicable Instruction-Following Model]] supply dated implementation, independent-use and adaptation endpoints. None identifies when a particular outsider first obtained leaked files.

## Key numbers

- Table 2, p.3: 6.7B, 13.0B, 32.5B and 65.2B parameters; respectively 32, 40, 60 and 80 layers. Marketing names round these counts.
- §3.2, p.5: reported 13B inference on one V100; no throughput measurement.

## Methods and limits

Primary developer documentation and self-evaluation. Published architecture does not prove that every required tokenizer/configuration file accompanied every leaked copy. Base-model harmful output, instruction tuning, refusal removal and completed harmful action are separate endpoints. Archived extraction has imperfect mathematical/table layout.
