---
type: "source"
kind: "webpage"
title: "From Frontier to Point-in-Time Models"
author: ["Merchant, Humzah","Levy, Bradford"]
issued: "omit; no date located"
publisher: "Financial AI Lab, University of Chicago Booth"
link: "https://frontiertopit.com/"
accessed: "2026-10-13"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Historical forecasting and lookahead bias"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# From Frontier to Point-in-Time Models

**Provenance.** Dot draft imported on 2026-10-13. f2 and f3 checked by codex-1 using original-source passages at [the read edition](https://frontiertopit.com/). Partial primary text: sampled Facts only; unsampled claims and draft reading assertions not independently checked.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Developer-maintained research site linking related papers. Methods, benchmark tables and limitations read; code not executed. Publication date absent. Treat this evolving page separately from its conference papers.

## Facts

- At decoding strength 1.5, Post-2015 recall remains 11.9%, versus 35.3% for baseline; pre-cutoff recall also falls, from 30% to 25.2%. StreamingQA table. Exact excerpt checked: "Post-2015 (%)" (StreamingQA retain/forget table, row Ours α=1.5 and Qwen3.5 27B). [Read passage](https://frontiertopit.com/). As of omit; no date located; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

- Authors caution against prompt optimizers and structured-output constraints; niche knowledge, multilingual and multi-turn use remain weaknesses. Usage Guidelines. Exact excerpt checked: "prompt optimizers" (Usage Guidelines). [Read passage](https://frontiertopit.com/). As of omit; no date located; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f3

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Merchant and Levy present a practical utility–leakage tradeoff. Engineering demonstration; not certification of historical information isolation. ^v1

**Dot assessment:** steering can suppress admissions without eliminating influence. The M&A benchmark treats a 2026 prediction rate as the historical skill baseline, requiring comparability across periods. Weak baseline models complicate leakage–utility comparisons. Summarization preference judges never saw source transcripts, so preference is not verified factuality. Three-class return prediction is modest; binary-label intervals include chance. An earlier return window overlapped news publication, illustrating evaluation leakage beyond training. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Divergence Decoding adjusts frontier-model logits using two auxiliary models; feature steering targets historical-perspective behavior. Methods. This is inference-time intervention, not removal of all later information from frontier weights. 
At decoding strength 1.5, Post-2015 recall remains 11.9%, versus 35.3% for baseline; pre-cutoff recall also falls, from 30% to 25.2%. StreamingQA table. 
Authors caution against prompt optimizers and structured-output constraints; niche knowledge, multilingual and multi-turn use remain weaknesses. Usage Guidelines.

Merchant and Levy present a practical utility–leakage tradeoff. Engineering demonstration; not certification of historical information isolation. 

**Dot assessment:** steering can suppress admissions without eliminating influence. The M&A benchmark treats a 2026 prediction rate as the historical skill baseline, requiring comparability across periods. Weak baseline models complicate leakage–utility comparisons. Summarization preference judges never saw source transcripts, so preference is not verified factuality. Three-class return prediction is modest; binary-label intervals include chance. An earlier return window overlapped news publication, illustrating evaluation leakage beyond training.

Developer-maintained research site linking related papers. Methods, benchmark tables and limitations read; code not executed. Publication date absent. Treat this evolving page separately from its conference papers.

## Key numbers

- At decoding strength 1.5, Post-2015 recall remains 11.9%, versus 35.3% for baseline; pre-cutoff recall also falls, from 30% to 25.2%. StreamingQA table. (Checked f2; StreamingQA retain/forget table, row Ours α=1.5 and Qwen3.5 27B.)

## Methods and limits

Importer scope: Partial primary text: sampled Facts only; unsampled claims and draft reading assertions not independently checked.

## Retained draft observations

- **Dot draft; not sampled in this import.** Divergence Decoding adjusts frontier-model logits using two auxiliary models; feature steering targets historical-perspective behavior. Methods. This is inference-time intervention, not removal of all later information from frontier weights. ^f1
