---
type: source
kind: paper
title: "GradSentry: Gradient Spectral Entropy for Backdoor Sample Filtering in Large Language Model Fine-Tuning"
author: ["Zhao, Haodong", "Xu, Tianyi", "Zhao, Tianhang", "Zhang, Zhuosheng", "Liu, Gongshen"]
issued: 2026-05-26
publisher: "arXiv"
arxiv: "2605.26574"
link: "http://arxiv.org/abs/2605.26574"
license: "arXiv perpetual non-exclusive distribution license (v3)"
tier: 1
accessed: 2026-10-13
topics: ["Backdoor scanning and poisoning forensics", "Training-pipeline access, filtering and poisoning audits"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# GradSentry: Gradient Spectral Entropy for Backdoor Sample Filtering in Large Language Model Fine-Tuning

**Provenance.** Primary fine-tuning data defense, found through gradient-signature searches. Read August 31 v3 §§3–4 and Appendices G–J: https://arxiv.org/html/2605.26574v3. arXiv marks acceptance to EMNLP 2026 Main. Bibliography helper succeeded.

**Who is behind it.** Shanghai Jiao Tong University researchers, supported by National Natural Science Foundation of China grant 62406188 (author note). They construct the attacks and evaluate their own defense.

## Facts

- Poison samples exhibit "higher spectral entropy" of per-example gradients (Abstract). August 2026; original empirical signature, default output projection module. ^f1
- Table 2 reports recall "100.00" in all sixteen main QA/attack cells; WebQA F1 is 69.74–73.43%. August 2026; original Llama2-7B/LoRA experiment at 10% poison. ^f2
- Clean-only WebQA retention is "89.36" percent (Appendix I, Table 8). August 2026; original test, implying 10.64% clean removal. ^f3

## Views

- Zhao and colleagues favor entropy screening over clustering. Their adaptive evaluation is "not exhaustive" (Appendix J.4): direct score-minimizing poisons remain future work. ^v1

## Summary

GradSentry scores individual fine-tuning examples using a subsampled output-layer gradient matrix and its singular-value entropy. An estimated distribution determines the cutoff. Unlike relational clustering, its feature construction does not depend on comparing every pair of samples. The main attacks all append a misleading URL suffix, although their input triggers differ (§4.1). Gradient-dilution adaptations were also tested.

Library assessment (inference): this is a candidate signature for inspecting retained post-training examples, or preventing their admission, rather than a fingerprint obtainable from a deployed model alone. Preserving the exact dataset version, scoring model and cutoff would make later review reproducible. Logging merely the list of removed records would omit the evidence necessary to distinguish an attack from normal task difficulty.

Perfect poison recall does not imply a negligible operational burden. The WebQA result would reject a meaningful fraction of benign data. The common malicious suffix also suggests a priority follow-up: repeat the evaluation with fluent conditional preferences, incorrect scientific conclusions and ordinary domain shifts, then allow a stronger attacker to optimize against the entropy score. A research result that catches one gradient-dilution adaptation cannot settle whether an insider with training access can conceal a different mechanism. These proposed tests are Library inference, not completed evaluations.

## Key numbers

- Main recall 100%; WebQA F1 69.74–73.43% (Table 2; f2).
- Clean-only WebQA retained 89.36% (Table 8; f3).

## Methods and limits

Data and model-gradient access are required. Default lm_head signature is more reliable than adapter gradients (Appendix H). Direct entropy-minimization attacks are untested.
