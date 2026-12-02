---
type: "source"
kind: "paper"
title: "Divergence Decoding: Inference-Time Unlearning via Auxiliary Models"
author: ["Merchant, Humzah", "Levy, Bradford"]
issued: 2026-05-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.31293"
arxiv: "2605.31293"
accessed: "2026-10-13"
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Historical forecasting and lookahead bias"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# Divergence Decoding: Inference-Time Unlearning via Auxiliary Models

**Provenance.** Dot draft imported on 2026-10-13. f1 and f3 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2605.31293v1). Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Academic method developers, declared no conflicts. Main text, experimental tables and cost portions read; no replication or legal-compliance assessment.

## Facts

- Two auxiliary models approximate the target/retrained distribution difference; Linear DD adjusts logits while rank-based DD suppresses divergent tokens. §3.1. Distillation transfers behavior into one model. Exact excerpt checked: "Linear DD" (§3.1 lines103–111; §3.3 lines135–140). [Read passage](https://arxiv.org/html/2605.31293v1). As of 2026-05-29; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Main results describe weaker performance on MUSE Verbatim Memorization, despite strong TOFU results. §4.2. Benchmark conclusions are task-dependent. Exact excerpt checked: "MUSE Verbatim Memorization" (§4.2, lines162–164). [Read passage](https://arxiv.org/html/2605.31293v1). As of 2026-05-29; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f3

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors propose inexpensive unlearning that preserves utility, including historical-analysis applications. Benchmark evidence for behavioral intervention; no guarantee of complete information removal or valid counterfactuals. ^v1

**Dot assessment:** matching finite tests does not establish distributional equivalence to retraining. Gradient activity throughout a distilled network is not proof stored facts disappeared. Inference-only steering leaves weights available if the controller is removed. Over-suppression can distort historical expectations as much as recall. Latency claims depend on parallel GPUs and synchronization assumptions; low elapsed-time overhead is not zero compute cost. Synthetic forgetting tasks do not directly validate open-ended temporal unlearning. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Two auxiliary models approximate the target/retrained distribution difference; Linear DD adjusts logits while rank-based DD suppresses divergent tokens. §3.1. Distillation transfers behavior into one model. 
TOFU's target is LLaMA-3.1-8B-IT with 1B auxiliaries. Tables 4–5: linear DD and retraining share aggregate score .78, but privacy scores differ, .95 versus .98. 
Main results describe weaker performance on MUSE Verbatim Memorization, despite strong TOFU results. §4.2. Benchmark conclusions are task-dependent.

Authors propose inexpensive unlearning that preserves utility, including historical-analysis applications. Benchmark evidence for behavioral intervention; no guarantee of complete information removal or valid counterfactuals. 

**Dot assessment:** matching finite tests does not establish distributional equivalence to retraining. Gradient activity throughout a distilled network is not proof stored facts disappeared. Inference-only steering leaves weights available if the controller is removed. Over-suppression can distort historical expectations as much as recall. Latency claims depend on parallel GPUs and synchronization assumptions; low elapsed-time overhead is not zero compute cost. Synthetic forgetting tasks do not directly validate open-ended temporal unlearning.

Academic method developers, declared no conflicts. Main text, experimental tables and cost portions read; no replication or legal-compliance assessment.

## Key numbers

- Two auxiliary models approximate the target/retrained distribution difference; Linear DD adjusts logits while rank-based DD suppresses divergent tokens. §3.1. Distillation transfers behavior into one model. (Checked f1; §3.1 lines103–111; §3.3 lines135–140.)
- Main results describe weaker performance on MUSE Verbatim Memorization, despite strong TOFU results. §4.2. Benchmark conclusions are task-dependent. (Checked f3; §4.2, lines162–164.)

## Methods and limits

Importer scope: Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** TOFU's target is LLaMA-3.1-8B-IT with 1B auxiliaries. Tables 4–5: linear DD and retraining share aggregate score .78, but privacy scores differ, .95 versus .98. ^f2

## Source check

Two sampled Facts only; no independent replication.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2605.31293) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2605.31293\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Merchant, Humzah","Levy, Bradford"]. Previous issued: "2026-05-29". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
