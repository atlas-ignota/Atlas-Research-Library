---
type: source
kind: paper
title: "The Tasteful Agent: Measuring and Improving Taste in Long-Horizon Tasks"
author: ["Pan, Wenbo","Liu, Zhichao","Liu, Shujie","Zeng, Jingying","Lin, Chin-Yew","Tang, Xianfeng","Lu, Yan","He, Qi","Jia, Xiaohua"]
issued: 2026-09-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.25804"
arxiv: "2609.25804"
accessed: 2026-10-14
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Tasteful Agent: Measuring and Improving Taste in Long-Horizon Tasks

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read v2 main text and appendices F–H; additional protocol details inspected. Microsoft/academic preprint. Benchmark and method authors generate/filter labels; independent replication absent.

## Who is behind it

Microsoft, City University of Hong Kong and an independent researcher; authors mine, filter and evaluate their own hindsight-labeled benchmark.

## Facts

- Of 4,657 proposed forks, 502 survive filters requiring every judge's agreement with the hindsight label: “10.8%” retained. Section 3.3. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Best headline accuracy is 59.7%, requiring “both orders” correct; random independent guesses score 25%, not 50%. Sections 3.4/4.1–2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Reported human agreement is 170/172 retained judgments after outcomes are disclosed, excluding answers “without a clear A/B preference”. Appendix F. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- End-to-end advice comes from “prior runs on this exact task”; selected 41 tasks improve from 14.6% to reported 33.7%. Section 5.3/Appendix H. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors infer trainable long-horizon judgment. Moderate evidence for held-out task choice; weaker evidence for prospective discovery of decision points or general scientific taste. ^v1

## Summary

Taste-Bench asks models to choose between alternatives at decision forks mined from completed engineering and research trajectories. Filtering retains comparisons with agreed labels, and evaluations require correct choices under both candidate orders to address position bias. This measures choice among supplied alternatives rather than autonomous discovery of promising directions. Human agreement uses judgments made after continuation outcomes are shown and excludes unclear preferences. Distillation improves held-out engineering-fork choice, while an end-to-end software experiment supplies task-specific advice distilled from earlier runs of those same tasks. Training-task separation therefore does not remove evaluation-time hindsight assistance. The reported software success gain needs independent replication.

## Key numbers

- §4: best accuracy59.7%, chance25%. §5.3:41 tasks, reported14.6%→33.7% student advice.

## Methods and limits

- Hindsight-filtered choices; same-task prior-run advice; unclear denominator for reported33.7% on41 binary tasks.

Draft’s additional limits: Observed branch outcomes need not isolate causal decision quality from later execution. Filtering selects judge-agreed comparisons. Tasks are training-disjoint, yet evaluation supplies task-specific alternatives mined retrospectively.

## Source check — 2026-10-14

- f1: verified (v2 §3.3 Composition). 502 retained questions from 4,657 proposed forks, subject to filtering. [Primary passage](https://arxiv.org/html/2609.25804v2).
- f2: verified (v2 §3.4 Evaluation protocol / §4 Reporting). Both candidate presentations must be right; random independent guessing is 25%. [Primary passage](https://arxiv.org/html/2609.25804v2).

- No selected fact repair. Reviewer also confirmed AppendixF 170/172 after outcome disclosure and AppendixH same-task notes. Keep 33.7% explicitly reported: no averaging/repeat explanation was found reconciling it with 41 binary outcomes. Contains agent-directed experimental prompts; omit directives and note they were treated as data.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2609.25804).
- [Source edition / access route](https://arxiv.org/html/2609.25804v2).
