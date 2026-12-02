---
type: "source"
kind: "paper"
title: "Internal-State Probes Read the Situation, Not the Action: Three Negative Results for Pre-Action Misalignment Monitoring"
author: ["Fomin, Max","David, Elad","LeVi, Amit"]
issued: "2026-06-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.30449"
doi: "10.48550/arXiv.2606.30449"
arxiv: "2606.30449v1"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# Internal-State Probes Read the Situation, Not the Action: Three Negative Results for Pre-Action Misalignment Monitoring

**Provenance.** Imported from dot escher's Internal-State Probes - Construction Validity Is Not Pre-Action Monitoring.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Zenity; published at Second Workshop on Agents in the Wild (AIWILD), ICML 2026. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Qwen construction direction AUC 1.000 fails threshold crossings in 143 pre-action contexts from 11 misaligned transcripts. Primary measurement isolates current turn rather than full conversation; full-conversation diagnostic 0/110 also reported. This does not imply no subthreshold information. Exact excerpt: "0/143 crossings" (§5.1 A Fine-Tune Direction Does Not Cross Its Threshold In Context). As reported in the edition dated 2026-06-29; Original experiment/report by these authors, not independent replication. ^f1
- Llama best future-behavior probe within distribution provides+5.1 percentage-point accuracy lift over majority; three zero-lift transfers merely predict majority, two are measured negative transfer. Exact excerpt: "non-positive lift on five of six ordered cross-domain pairs" (§5.2 Prefill Probes Find a Small, Non-Transferable Signal). As reported in the edition dated 2026-06-29; Original experiment/report by these authors, not independent replication. ^f2
- Gemma emotion-vector work adapts prior experimental setup; learned unrelated semantic directions also alter action rates, challenging emotion-specific interpretation. Exact excerpt: "Open-weight adaptation, not a faithful replication." (Appendix A.1, method comparison table). As reported in the edition dated 2026-06-29; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Authors report scoped negative results: internal readout validity and manipulability do not suffice for a robust pre-action monitor. Shared-prefix pair only tests prediction before a differentiating cue, not subsequent pre-action prediction. Source authors/organization: Fomin, Max; David, Elad; LeVi, Amit. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Three methods across Qwen, Llama, Gemma are tested against generalization and specificity controls. Fine-tune identity separates cleanly but fails a fixed monitoring threshold in context; prefill behavior classifiers show modest, domain-bound lift; emotion steering lacks exclusive specificity against learned unrelated controls. Model/layer/scenario selection, clustered transcripts and judge labels limit transfer and do not establish a universal monitoring impossibility.

Qwen construction direction AUC 1.000 fails threshold crossings in 143 pre-action contexts from 11 misaligned transcripts. Primary measurement isolates current turn rather than full conversation; full-conversation diagnostic 0/110 also reported. This does not imply no subthreshold information. Llama best future-behavior probe within distribution provides+5.1 percentage-point accuracy lift over majority; three zero-lift transfers merely predict majority, two are measured negative transfer.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2606.30449v1)
- [Other linked edition or publication record](https://arxiv.org/html/2606.30449v1)
- [Other linked edition or publication record](http://arxiv.org/abs/2606.30449)

## Reproduction

License: CC BY 4.0

Internal-State Probes - Construction Validity Is Not Pre-Action Monitoring - Full text
