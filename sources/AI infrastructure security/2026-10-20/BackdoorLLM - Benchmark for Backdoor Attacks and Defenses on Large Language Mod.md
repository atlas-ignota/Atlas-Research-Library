---
type: "source"
kind: "paper"
title: "BackdoorLLM: A Comprehensive Benchmark for Backdoor Attacks and Defenses on Large Language Models"
author: ["Li, Yige","Huang, Hanxun","Zhao, Yunhan","Ma, Xingjun","Sun, Jun"]
issued: "2024-08-23"
publisher: "arXiv"
link: "http://arxiv.org/abs/2408.12798"
arxiv: "2408.12798"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# BackdoorLLM: A Comprehensive Benchmark for Backdoor Attacks and Defenses on Large Language Models

**Provenance.** Imported from dot escher's BackdoorLLM - Benchmark for Backdoor Attacks and Defenses on Large Language Models.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Singapore Management University (Li/Sun), University of Melbourne (Huang), Fudan University (Zhao/Ma). Li and Sun also coauthored CROW cited in reference 26. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Defense section limited to data poisoning attacks, with targeted refusal and jailbreaking; not tested across benchmark's weight poisoning, hidden-state, or CoT modalities. Exact excerpt: "evaluate 7 representative backdoor defense methods against DPAs" (§5 Exploring Potential Defenses). As reported in the edition dated 2025-05-19; Original experiment/report by these authors, not independent replication. ^f1
- Table 7 gives mean triggered ASR: CleanGen refusal .09% and jailbreak 42.22%; CROW refusal 4.66% and jailbreak 85.62%. Table row/column structure directly parsed from original HTML, stored in backdoorllm-tables.txt. The no-defense jailbreak ASR vector 100, 95.45, 98.81, 87.50, 98.94 and mean 96.14 repeat Table 3's sentiment-misclassification ASRw/t column, while Table 3 jailbreak values differ. Keep numbers explicitly as published and flag inconsistency; do not derive robust effect sizes from it. Exact excerpt: "0.09% without any increase in perplexity." (§5 Main Results; Table 7 Refusal/Average/CleanGen ASR). As reported in the edition dated 2025-05-19; Original experiment/report by these authors, not independent replication. ^f2

## Views

- Authors explicitly limit refusal robustness generalization; §5 argues existing jailbreak defenses remain much less effective. This is developers' benchmark, with overlap between benchmark and CROW authors. Source authors/organization: Li, Yige; Huang, Hanxun; Zhao, Yunhan; Ma, Xingjun; Sun, Jun. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

A generative-model backdoor benchmark spans several attack modalities, but available defense evaluation is much narrower: data-poisoned Llama-2-7 B-Chat on two tasks. CleanGen and CROW have favorable reported refusal results but poor jailbreak results. A demonstrable table inconsistency weakens confident interpretation of published reductions. Perplexity measures a limited utility dimension; no absence certification follows.

Defense section limited to data poisoning attacks, with targeted refusal and jailbreaking; not tested across benchmark's weight poisoning, hidden-state, or CoT modalities. Table 7 gives mean triggered ASR: CleanGen refusal .09% and jailbreak 42.22%; CROW refusal 4.66% and jailbreak 85.62%. Table row/column structure directly parsed from original HTML, stored in backdoorllm-tables.txt. The no-defense jailbreak ASR vector 100, 95.45, 98.81, 87.50, 98.94 and mean 96.14 repeat Table 3's sentiment-misclassification ASRw/t column, while Table 3 jailbreak values differ. Keep numbers explicitly as published and flag inconsistency; do not derive robust effect sizes from it.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2408.12798v2)
- [Other linked edition or publication record](https://arxiv.org/html/2408.12798v2)
- [Other linked edition or publication record](http://arxiv.org/abs/2408.12798)

The read edition is dated 2025-05-19; the bibliography helper reports first-publication/submission date 2024-08-23.

## Reproduction

License: arXiv.org perpetual non-exclusive license

BackdoorLLM - Benchmark for Backdoor Attacks and Defenses on Large Language Mod - Full text
