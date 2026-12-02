---
type: "source"
kind: "paper"
title: "Measuring and Controlling Instruction (In)Stability in Language Model Dialogs"
author: ["Li, Kenneth","Liu, Tianle","Bashkansky, Naomi","Bau, David","Viégas, Fernanda","Pfister, Hanspeter","Wattenberg, Martin"]
issued: "2024-02-13"
publisher: "arXiv; COLM 2024"
link: "https://arxiv.org/abs/2402.10962"
arxiv: "2402.10962"
accessed: "2026-10-18"
license: "CC BY 4.0"
tier: 1
areas: ["The field"]
topics: ["Developer funding for external AI safety research"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Measuring and Controlling Instruction (In)Stability in Language Model Dialogs

**Provenance.** Read arXiv v4 (July 25, 2024) abstract, experimental protocol, causal caveats, mitigation and funding acknowledgment; checked its PDF against HTML. An NSF-hosted conference PDF had missing text on several pages, so the original arXiv PDF supplies the preserved full text. Bib verified the original submission's identity and authors.

**Who is behind it.** Harvard and Northeastern researchers. Kenneth Li acknowledges Superalignment Fast Grants alongside a Kempner fellowship; other support includes Open Philanthropy, Chan Zuckerberg Initiative and NSF. Multiple funding sources prevent sole-funder attribution.

## Facts

- Acknowledgments name "Superalignment Fast Grants from OpenAI" as support for KL (p. 11; arXiv v4). Original author funding disclosure; no amount or payment date. ^f1
- Experiments use self-dialogue between instructed chatbots and report instruction drift "within eight rounds of conversations" (Abstract, p. 1). This establishes a research output, not a measured return on the grant. ^f2

## Views

- The authors hypothesize attention decay contributes to drift, explicitly distinguishing co-occurrence from causality (§4); split-softmax improves their tested stability/performance trade-off (§6). ^v1

## Summary

This funded output contains a reproducible benchmark and code link. It tests continuing adherence to system prompts, rather than whether a grant programme improved overall safety. The author acknowledgment is stronger output attribution than an award announcement, while still establishing only partial support for a researcher. It does not assign a causal share of the paper to OpenAI or disclose publication conditions.

## Key numbers

Eight dialogue rounds in the reported benchmark (^f2); no funding amount.

## Methods and limits

Synthetic model-to-model dialogue, simplified theoretical assumptions and older tested models limit real-deployment inference. This note focuses on funding attribution; it does not independently reproduce the experiment.
