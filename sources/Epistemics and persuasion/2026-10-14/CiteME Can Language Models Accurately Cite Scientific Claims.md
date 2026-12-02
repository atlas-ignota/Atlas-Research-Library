---
type: "source"
kind: "paper"
title: "CiteME: Can Language Models Accurately Cite Scientific Claims?"
author: ["Press, Ori","Hochlehnert, Andreas","Prabhu, Ameya","Udandarao, Vishaal","Press, Ofir","Bethge, Matthias"]
issued: "2024-07-10"
publisher: "arXiv"
link: "https://arxiv.org/html/2407.12861v2"
arxiv: "2407.12861"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# CiteME: Can Language Models Accurately Cite Scientific Claims?

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinnedv2datasetconstruction,humanprotocol,searchrules,Tables4–5;rawbenchmark/codeunread.

**Provenance.** arXiv v2 construction, human protocol and selected tables checked; code/data unread.

**Who is behind it.** Benchmark developers curate difficult citation-recovery examples; model-specific selection affects comparisons.

## Facts
- Curators filtered "124 samples" after five GPT-4o attempts, leaving130(§2; v2read2026-10-14; original construction). ^f1
- Humans had "a maximum of two minutes" per question on a100-item subset and scored69.7%(§2; same edition; original human protocol). ^f2

## Views
- Authors suggest tool-free o1 success reflects memorization; actual training inclusion was not established. ^v1

## Summary
CiteME tests recovery of an original referenced paper from a scientific claim excerpt. It differs from checking whether any retrieved paper supports that claim. Its dataset is selected using repeated failures of one model, making that model's baseline especially unsuitable as a general citation-accuracy estimate. Humans face an explicit time limit, so their result is also conditional on protocol rather than a maximum achievable ceiling. The inspected revision reports newer model results beyond the headline figure in its abstract. Library inference: comparing search tools, model versions and demonstrations requires attention to exposure, selection and resource budgets. Tool-free success can raise contamination questions without proving memorization in any specific case. Search rules exclude the excerpt's own source paper and later publications, which makes the retrieval task deliberately different from unconstrained literature searching. A useful downstream audit would check both original-citation recovery and independent evidentiary support, including whether the original citation was appropriate. It should separate familiar excerpts, genuinely novel claims and paraphrases, while recording latency, failed searches and human review time. The source is valuable for identifying attribution difficulty and protocol dependence, while leaving broad research competence, causal reasoning improvement and claim-verification reliability unresolved.

## Key numbers
- 124removed/130retained; 69.7%time-limitedhumanaccuracy;§2.

## Methods and limits
- Model-specificfiltering; limitedhumanbudget; citationrecoverynotentailment; code/dataunchecked.
