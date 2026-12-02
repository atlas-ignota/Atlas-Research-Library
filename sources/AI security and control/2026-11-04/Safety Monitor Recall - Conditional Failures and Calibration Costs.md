---
type: "source"
kind: "paper"
title: "Safety Monitors Mostly Catch What the Model Already Refuses"
author: ["Karne, Sripad"]
issued: "2026-09-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.05797"
arxiv: "2609.05797"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safety Monitors Mostly Catch What the Model Already Refuses

**Provenance.** Imported from dot escher 2026-11-04/Safety Monitor Recall - Conditional Failures and Calibration Costs.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2609.05797v3).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "WildChat threshold flags 2.0 to 3.6% of it" (AppendixH A second pool). Threshold targets1% on first benign pool; transfer to LMSYS2–3.6%; recalibrated refused/answered gap widens. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "only 12 answered requests at L3" (results on wording explicitness). Source warns broad confidence intervals at bluntest wording; original quote paraphrase L3 rests does not literally appear. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: They do not demonstrate deployed prevention, and training interventions must be interpreted together with their false-positive costs. ^v1

## Summary

The study asks whether safety monitors catch harmful requests that a protected model actually answers, rather than mainly requests it already refuses. It varies wording and compares conditional recall, while explicitly tracking benign false positives. A threshold calibrated to one percent on one benign pool flags two to 3.6 percent on a second pool; recalibration preserves and widens the refused-versus-answered gap. The bluntest wording subgroup contains only twelve answered requests, limiting precision there. The results motivate measuring failures conditional on model compliance and checking calibration transfer. They do not demonstrate deployed prevention, and training interventions must be interpreted together with their false-positive costs.

## Methods and limits

OriginalHTMLv3 checked; no Table4 alignment or artifacts replicated. Conditional recall and benign calibration distinct from operational prevention.

**Import corrections.** Replace draft exact quotation 'L3 rests on 12 answered requests' with checked substring 'only 12 answered requests at L3'.
