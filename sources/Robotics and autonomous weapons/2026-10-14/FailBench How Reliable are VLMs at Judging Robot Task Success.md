---
type: source
kind: paper
title: "FailBench: How Reliable are VLMs at Judging Robot Task Success?"
author: ["Navasardyan, Zaruhi","Danielyan, Tatul","Davtyan, Hrant"]
issued: 2026-09-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.03611"
arxiv: "2609.03611"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation", "Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# FailBench: How Reliable are VLMs at Judging Robot Task Success?

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text, tables and appendices A–D. Benchmark-author preprint; heterogeneous source labels and selected class distributions constrain generalization. Independent reproduction absent.

## Who is behind it

Benchmark developers; original-provider labels, with sampled manual inspection and replacement of ambiguous examples.

## Facts

- Dataset comprises 2,197 attempts from fourteen sources; outcome-only scope excludes “planning failures”. Sections 1/3. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Best baseline macro balanced accuracy is 0.77; contact-rich REASSEMBLE's best is 0.60. Macro weights sources equally; “reflect contains only failures” and is excluded. Section 4.2/Table 1–2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- All five specialists underperform their bases; Guardian is almost tied overall, but weaker after excluding its “two home subsets”. Appendix B.1/Table 7. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- RoboFAC's high published accuracy largely reflects class imbalance: an “all-failure answer” earns 0.797 on its original split. Appendix D; this is reweighting, not rerunning that split. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors favor cross-source validation and evidence localization. Strong diagnostic motivation; their qualitative success-bias explanation rests on limited, unsystematic inspection of mostly one model. ^v1

## Summary

FailBench tests vision-language judges across heterogeneous robot-manipulation recordings. It asks whether an attempted execution achieved the instruction, excluding the appropriateness of the plan and intermediate progress. Original datasets provide outcome labels; the authors sample varied sources and inspect a subset for ambiguity. Balanced accuracy avoids rewarding majority-class guesses, and the primary macro average weights each source equally. General models outperform specialized failure judges in this comparison, while contact-rich assembly remains especially difficult. A localization pipeline crops outcome-relevant evidence and improves average scores unevenly across sources. The findings motivate validating an evaluator before treating its output as ground truth for training or safety monitoring. Completed videos cannot demonstrate intervention speed, however, and the benchmark omits force and tactile evidence. Source mixture, label quality, class prevalence and inference settings remain important limits on deployed performance.

## Key numbers

- 2197 attempts/14sources;13detectors;best baseline.77;contact-rich.60.

## Methods and limits

- Completed attempts; prospective intervention untested.

Draft’s additional limits: Completed videos cannot establish timely intervention. Force/tactile signals and humanoids are untested. Cropping helps unevenly; reported baseline values vary across experiments.

## Source check — 2026-10-14

- f1: verified (Section1). Excluded; 2197 attempts from14 sources. [Primary passage](https://arxiv.org/html/2609.03611v1).
- f2: verified (Section4.2). Excluded from macro balanced accuracy; best baseline .77. [Primary passage](https://arxiv.org/html/2609.03611v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2609.03611).
- [Source edition / access route](https://arxiv.org/html/2609.03611v1).
