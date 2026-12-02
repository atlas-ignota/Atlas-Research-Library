---
type: "source"
kind: "paper"
title: "The False positive problem of automatic bot detection in social science research"
author: ["Rauchfleisch, Adrian","Kaiser, Jonas"]
issued: "2020-10-22"
publisher: "PLOS ONE"
link: "http://dx.doi.org/10.1371/journal.pone.0241045"
doi: "10.1371/journal.pone.0241045"
license: "http://creativecommons.org/licenses/by/4.0/"
bib: "verified"
tier: 1
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Social bot prevalence and detection"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The False positive problem of automatic bot detection in social science research

**Provenance.** Original peer-reviewed audit, found through bot-prevalence methodology searches. Read publisher HTML methods, results and limitations and checked PDF identity/licence. DOI metadata verified with bib. False positive problem of automatic bot detection - Full text.

**Who is behind it.** Communication researchers at National Taiwan University and Suffolk/Harvard/Humboldt affiliations. Taiwan Ministry of Science and Technology funded the work; the authors declare no competing interests and no funder role. They critique a widely used classifier rather than measuring Twitter's entire population.

## Facts
- Botometer v3 was queried daily March 3–June 2, 2019; 4,134 accessible accounts yielded "374,724 valid scores" (Methods). Five labeled English/German bot and politician datasets; original audit. ^f1
- In a resampling experiment assuming 15% bots and 85% humans, threshold 0.76 produced precision 0.59 and recall about 0.20: "41% false-positive humans" among flagged accounts (Results, Fig. 4 discussion). These are simulation-conditioned errors, not a measured Twitter bot fraction. ^f2
- Some accounts crossed the same classification threshold on different days (Results, RQ4), demonstrating "volatility" in score-based labels. Original repeated-measures finding for this version and sample. ^f3

## Views
- Rauchfleisch and Kaiser recommend checking language, dataset fit, precision, recall and temporal stability before using bot scores as counts. High ROC-AUC alone can obscure poor precision under class imbalance (Discussion). ^v1

## Summary
The audit illustrates why a classifier's output fraction is not automatically a prevalence estimate. At a chosen threshold, false positives can constitute a large share of flagged accounts even when many bots are missed. Resampling deliberately supplies the 15% baseline; it does not independently confirm it. English and German populations perform differently. Findings are specific to Botometer v3 and these labeled datasets; politician accounts can also have some automation, and later detector versions may change performance.

## Key numbers
- 4,134 accounts and 374,724 scores; conditional precision 59%, recall about 20% at threshold 0.76 under the assumed 15% baseline (f1–f2).

## Methods and limits
Do not use 41% as the false-positive rate among all genuine users: it is the share of flagged accounts that are human under this simulation. It is also not evidence that every historical bot estimate has that exact error.
