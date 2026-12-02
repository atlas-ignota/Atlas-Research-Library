---
type: source
kind: paper
title: "Language models scale reliably with over-training and on downstream tasks"
author: ["Gadre, Samir Yitzhak", "Smyrnis, Georgios", "Shankar, Vaishaal", "Gururangan, Suchin", "Wortsman, Mitchell", "Shao, Rulin", "Mercat, Jean", "Fang, Alex", "Li, Jeffrey", "Keh, Sedrick", "Xin, Rui", "Nezhurina, Marianna", "Vasiljevic, Igor", "Jitsev, Jenia", "Soldaini, Luca", "Dimakis, Alexandros G.", "Ilharco, Gabriel", "Koh, Pang Wei", "Song, Shuran", "Kollar, Thomas", "Carmon, Yair", "Dave, Achal", "Heckel, Reinhard", "Muennighoff, Niklas", "Schmidt, Ludwig"]
issued: 2024-03-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.08540"
accessed: "2026-10-12"
tier: 1
arxiv: "2403.08540"
revised: 2024-06-14
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory"]
topics: ["AI progress measurement and forecasting"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Language Models Scale Reliably - Average Performance Is Easier to Predict Than Individual Tasks.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# Language models scale reliably with over-training and on downstream tasks

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract metadata and Section 4 overtraining/downstream extrapolation passages.

**Who is behind it.** Large academic/industry collaboration evaluates its own scaling testbed; publication version not compared.

## Facts

- Loss prediction for 1.4 Bparameters trained on 900 Btokens has 0.7% relative error using fitting experiments 300 times cheaper. "0.7% relative error" (Section 4, Over-trained performance is predictable). As of 2024-06-14. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2403.08540v2). ^f1
- Removing the 1.4 Bdownstream fitting model changes one 6.9 Bprediction error 0.05%→10.64%. "from 0.05% to 10.64%" (Section 4, Average top-1 error is predictable). As of 2024-06-14. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2403.08540v2). ^f2

## Views

- Authors argue small-scale experiments predict overtrained loss and average downstream error; individual tasks are noisier. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2403.08540v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

The abstract's 104 models span approximately 11M–6.9B parameters across C4, RedPajama and RefinedWeb. Section 3.2 describes a separate 435-model configuration search before this testbed; the headline extrapolation budgets are not the full research project's compute. Section 4 reports 0.7% relative error predicting C4 validation loss for a 1.4B model trained on 900B RedPajama tokens, using fitting runs about 300× cheaper. This is a prediction-error result, not a 300× reduction in the compute needed to train an equally capable model. The default downstream target is a 17-task subset selected because a 154M model exceeded chance by ten percentage points. Gadre and colleagues argue carefully chosen small-scale experiments can predict overtrained loss and aggregate downstream performance. Substantial evidence across three datasets in the tested family; weaker evidence for specific tasks, out-of-distribution code, frontier-scale models or post-training. Their own failure cases and limitations support this narrower reading. A smooth average capability curve does not establish predictable emergence of the particular ability a safety intervention depends on. That selection matters when judging how automatically scaling reliability emerges.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- 0.7% relative loss error; 300 times cheaper fit (Section 4).
- 0.05%→10.64% after removing fit point (Section 4).

## Methods and limits

- Scaling-law fits and held-out model extrapolation; no independent training replication.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against the primary text read in this session.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.
