---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "TSM-Bench: Detecting LLM-Generated Text in Real-World Wikipedia Editing Practices"
author: ["Quaremba, Gerrit","Black, Elizabeth","Vrandečić, Denny","Simperl, Elena"]
issued: "2026-05-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.31113"
arxiv: "2605.31113"
license: "CC BY 4.0"
tier: 2
bib: "verified"
edition-read: "v1; published as ICLR 2026 conference paper"
---

# TSM-Bench: Detecting LLM-Generated Text in Real-World Wikipedia Editing Practices

**Provenance.** Full v1 PDF read via fetch-source; header identifies ICLR 2026. [Conference record](https://openreview.net/forum?id=zimuL7ZmIi). Found by following later Wikipedia detection research. Related prior work is [WETBench](https://aclanthology.org/2025.wikinlp-1.6/), DOI 10.18653/v1/2025.wikinlp-1.6, an earlier separate benchmark by this group.

**Who is behind it.** King's College London authors and Wikimedia Foundation's Denny Vrandečić; EPSRC/Responsible AI UK and UKRI Safe and Trusted AI doctoral support. The Foundation affiliation brings domain expertise and an institutional interest in detection. Authors evaluate a benchmark they developed.

## Facts

- The benchmark contains "152,910 LLM-written texts", three languages, four tasks, six generators and twelve detectors (Figure 2, p. 2; §3). Original synthetic dataset, 2026. These are generated test instances, not a sample of AI text discovered on Wikipedia. ^f1
- For four off-the-shelf detectors, the prose reports "near-perfect accuracy of >93%" on generic generation, but "between 47% and 73%" across editing tasks (§5.1, p. 7). Original benchmark result. Accuracy depends on task/length and these figures are not false-positive rates. ^f2
- The limitation is explicit: "we cannot guarantee that all editors employ LLMs in these ways" (Limitations, p. 10). Original validity qualification, 2026. ^f3

## Views

- Quaremba and colleagues argue that generic article-generation tests overstate detector reliability for constrained writing assistance; task-specific training improves generalization more than the reverse. They recommend evaluation on realistic editing tasks before automated use. ^v1

## Summary

The study tests whether text classifiers that perform well on unconstrained generated articles also work on Wikipedia-like assistance. It generates introductory paragraphs, paragraph continuations, summaries and neutral style transformations in English, Portuguese and Vietnamese. The generated outputs are contextualized by human text and often resemble it more closely than generic model output.

Four ready-made detectors perform above 93% on generic text but substantially worse across the editing tasks. The paper also evaluates supervised and zero-shot systems, cross-task transfer and training distribution effects. Training on task-specific material transfers better to generic text than generic-only training transfers to constrained tasks.

This is evidence about detector validity, not observed Wikipedia prevalence. Its tasks are motivated by editing practice, but the individual test cases are simulated. It does not independently validate or refute Brooks's 2024 population estimate, nor establish that a particular flagged editor used AI.

## Key numbers

152,910 generated texts; 3 languages; 4 tasks; 6 generators; 12 detectors; off-the-shelf accuracy >93% generic versus 47-73% across tasks (f1-f2).

## Methods and limits

Controlled synthetic generation and classifier evaluation. Actual editor workflows, translation and human post-editing are incompletely represented; short style-transfer sentences have length-related detection difficulty. Earlier WETBench and this extension are related research, not independent replications.
