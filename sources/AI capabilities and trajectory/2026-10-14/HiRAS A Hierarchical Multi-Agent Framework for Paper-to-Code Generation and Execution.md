---
type: source
kind: paper
title: "HiRAS: A Hierarchical Multi-Agent Framework for Paper-to-Code Generation and Execution"
author: ["Hong, Hanhua","LI, Yizhi","Chen, Jiaoyan","Ananiadou, Sophia","Li, Xiaoli","Kim, Jung-jae","Lin, Chenghua"]
issued: 2026-04-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.17745"
arxiv: "2604.17745"
accessed: 2026-10-14
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations","Benchmark review verdicts and repairs","Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HiRAS: A Hierarchical Multi-Agent Framework for Paper-to-Code Generation and Execution

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read v2 main text and limitations. Academic method-author preprint; authors also propose the revised evaluation protocol. Code not executed.

## Who is behind it

Manchester, A*STAR and Singapore University of Technology and Design researchers evaluate their own agent and proposed evaluation protocol.

## Facts

- Headline 64.1% with Sonnet concerns the “PaperBench–CodeDev subset”, judged by o3-mini-high, not complete reproduction. Table 1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Full PaperBench scores with GPT-4o-mini judging are 19.1% for Qwen and 21.5% for DeepSeek: “full PaperBench benchmark”. Table 2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The original reference-free judge awards an empty repository 3.89/5 and configurations-only 4.67/5; revised prompts reduce these to 1.0/2.68. Section 5.2/Table 3: “empty repository”. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- P2C-Ex correlates 0.72 with expert judgments on 30 papers, versus 0.77 for reference-based judging. Table 4: “human expert annotations”. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors credit hierarchical supervisors with correcting propagated errors. Moderate evidence from their ablations and matched backbones; benefits are not established at equal compute/time cost. ^v1

## Summary

HiRAS organizes paper reproduction through specialized agents and supervisory managers that inspect artifacts, diagnose failures and re-invoke earlier stages. Matched-backbone comparisons favor the hierarchy, but code-development scores are much higher than full reproduction scores. The headline Sonnet result evaluates only a rubric subset, while fuller assessments include execution. The paper also demonstrates severe reference-free judging failures: empty or configuration-only repositories receive high original scores. Revised prompts add repository structure and improve alignment with reference-based evaluation. Neither score alignment nor author-led ablations establish independent replication, equal-cost advantage or faithful recovery of every published experimental outcome.

## Key numbers

- Table1: 64.1% CodeDev. Table2: full scores Qwen 19.1%, DeepSeek 21.5%.

## Methods and limits

- LLM judges, subset/full rubric changes and unestablished compute-cost parity.

Draft’s additional limits: Changing both rubric scope and judge complicates comparisons between headline and full scores. Reference-free improvements do not establish flawless evaluation; configuration-only artifacts still receive credit.

## Source check — 2026-10-14

- f1: verified (v2 Table 1). 64.1% Sonnet result uses o3-mini-high and a code-development-only rubric subset. [Primary passage](https://arxiv.org/html/2604.17745v2).
- f3: verified (v2 §5.2/Table 3). Original reference-free scores are 3.89 for empty and 4.67 for configuration-only repositories. [Primary passage](https://arxiv.org/html/2604.17745v2).

- No selected fact repair. v2 Table4 confirms P2C-Ex Pearson .72, reference-based .77 on 30 papers; prose's claim that .72 is highest excludes the stronger reference-based metric and should be qualified. Source contains reproduced agent prompts; treat them as data.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2604.17745).
- [Source edition / access route](https://arxiv.org/html/2604.17745v2).
