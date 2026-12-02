---
type: "source"
kind: "paper"
title: "Backdoor Attribution: Elucidating and Controlling Backdoor in Language Models"
author: ["Yu, Miao","Zhou, Zhenhong","Aloqaily, Moayad","Wang, Kun","Huang, Biwei","Wang, Stephen","Jin, Yueming","Wen, Qingsong"]
issued: "2025-09-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.21761"
arxiv: "2509.21761"
accessed: "2026-10-15"
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "v2; registry title has Backdoor, while the body title has Backdoors"
csl-type: "preprint"
reviewed-url: "https://arxiv.org/html/2509.21761v2"
---

# Backdoor Attribution: Elucidating and Controlling Backdoor in Language Models

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete v2 HTML text, tables and appendices read; graph pixels and code uninspected.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2509.21761v2>). Bibliographic helper date: 2025-09-26; the supplied draft used 2025-09-30. Reviewed edition: v2; registry title has Backdoor, while the body title has Backdoors.

## Who is behind it
Academic and industry authors evaluating their own attribution method.

## Facts
- Across Llama-2-7B-chat, Qwen-2.5-7B-Instruct and three constructed backdoors, labelled probes report "90% to 100%" test accuracy (§§4.1–4.2.2). As of 2026-10-15 reading; original source account. ^c2i1209-09-f1
- With "32" heads ablated, jailbreak ASR fell 75.78→3.52% for Llama2 but 78.91→54.30% for Qwen2.5 (§5.1.2, Table 1). As of 2026-10-15 reading; original source account. ^c2i1209-09-f2
- Best-layer suppression yielded 0.39%/55.86% jailbreak ASR; success means "none of the refusal keywords" appeared, not demonstrated harmful efficacy (§5.2.2, Table 2; Appendix B.2). As of 2026-10-15 reading; original source account. ^c2i1209-09-f3

## Methods and limits
White-box probes require labelled clean/triggered inputs; their 6:2:2 split lacks an explicit total. ASR experiments sample 256 triggered inputs; label-flip rates use a class subset. No post-intervention clean-utility benchmark or unknown-trigger transfer is reported; tabled rates lack uncertainty intervals.

## Views
Authors present strong backdoor control. Library inference: selected-layer results and large cross-model variation support bounded intervention, not unknown-password discovery or intentional-loyalty detection. ^c2i1209-09-v1

## Summary

The authors use labelled clean and triggered examples to locate internal backdoor features and construct interventions. Detection probes achieve high test accuracy, while suppression varies substantially across models and backdoor types. In particular, the Qwen jailbreak backdoor remains frequent after head ablation or vector suppression. The jailbreak score only checks refusal keywords. This is useful evidence about controlled white-box interventions, with no demonstrated transfer to unknown triggers or real-world harmful completion.

## Key numbers

- Labelled-probe accuracy 90–100% across two models and three constructed backdoors (§4.2.2).
- At 32 ablated heads, jailbreak ASR 75.78% → 3.52% for Llama2 and 78.91% → 54.30% for Qwen2.5 (Table 1).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §4.2.2, Observation1 and Table 1; §5.1.2. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

