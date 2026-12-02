---
type: source
kind: paper
title: "A Closer Look at Agentic BBO: Benchmarking LLM Agents for Black-Box Optimization"
author: ["Chen, Ming","Tan, Rong-Xi","Xue, Ke","Zhou, Yu-Jie","Lu, Taiye","Gao, Zhi-Xuan","Xie, Peng","Shen, Zijun","Lu, Chen","Shang, Haopu","Qian, Chao"]
issued: "2026-10-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12183"
arxiv: "2610.12183"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# A Closer Look at Agentic BBO: Benchmarking LLM Agents for Black-Box Optimization

**Provenance.** Nanjing University benchmark preprint; exact arXiv v1 HTML. Source contains benchmark instructions for agents, treated as data and omitted here. Reading scope: Read abstract, affiliations, main comparative/handoff prose, budget/surrogate protocols, replication counts and AI disclosure; not full appendices, figures or code.

**Who is behind it.** Nanjing University AI/software researchers develop and evaluate the benchmark. They disclose generative-AI code/editing assistance and author verification. Independent replication and funding not verified.

## Facts

- The 77-task broad benchmark uses "two independent runs per task"; the frontier snapshot uses one run/model/task (Appendix B.2). (Appendix B.2; as of 2026-10-08; original source). ^f1
- There is "no benchmark-imposed limit on local computation or tool calls" within a round (Appendix A.2). (Appendix A.2, Native agent harness; as of 2026-10-08; original source). ^f2

## Views

- Chen and colleagues argue agentic BBO improves query-budget performance and that numerical optimizers can absorb useful agent search prefixes. ^v1

## Summary

The paper compares agents, direct prompting and numerical optimizers across five optimization domains under finite objective-evaluation budgets. Agents improve family averages over direct prompting and lead four families, while TuRBO leads database tuning. The design measures how well objective queries are spent; inference and unrestricted auxiliary computation remain outside that matched budget. Database objectives use learned surrogates. A small cross-model snapshot and a handoff experiment motivate studying when an agent should delegate remaining search to a numerical optimizer, rather than treating model price as optimization efficiency.

Chen and colleagues argue agentic BBO improves query-budget performance and that numerical optimizers can absorb useful agent search prefixes.

Library assessment based on the imported draft and sampled checks: Agentic beats Direct across five family means; TuRBO wins database tuning. Four-task TuRBO-handoff nearly matches continued agent control, suggesting LLM effort need not persist throughout search.

Scores mix normalized trajectory and final quality, with GP-dependent anchors; they are not raw engineering gains. Semantic ablation also changes representation, confounding a semantic interpretation. Frontier cost uses token list prices, not complete execution costs.

Reproducibility concern: Appendix B.5 selects the highest-scoring eligible development version, but Table 5's picks usually differ from displayed maxima; eligibility needs clarification before interpreting optimizer-transfer claims.

77 tasks in five families; two broad runs/task, four diagnostic runs unless stated, one frontier run. Query matching excludes unrestricted local computation. Database tests use fixed learned surrogate models. Code/artifacts not replicated.

## Key numbers

- See Facts for the checked design and outcome definitions; no additional numerical estimate is retained here.

## Methods and limits

77 tasks in five families; two broad runs/task, four diagnostic runs unless stated, one frontier run. Query matching excludes unrestricted local computation. Database tests use fixed learned surrogate models. Code/artifacts not replicated.

## Source check

Two quoted draft facts were checked against the primary text. Treat matched objective-query budgets separately from complete computation/cost. Draft development-version eligibility inconsistency not independently settled in this check; retain only as an unresolved draft observation if needed.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.12183v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2610.12183 returned HTTP 429 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2610.12183) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Nanjing University (visible author affiliations)

### Facts

- Broad benchmark repeats each task twice; frontier challenge uses one run per task/model. Source text: "two independent runs per task" (Appendix B.2). source edition 2026-10-08; original documented statement; checked 2026-10-15. ^c2i-20261015-001-f1
- Objective-query rounds do not cap local compute or tool calls. Source text: "no benchmark-imposed limit on local computation or tool calls" (Appendix A.2, Native agent harness). source edition 2026-10-08; original documented statement; checked 2026-10-15. ^c2i-20261015-001-f2

### Views

Authors argue agentic search improves over direct prompting and numerical baselines. Moderate evidence for query-budget comparisons; weak support for optimization superiority or cost-adjusted model rankings. ^c2i-20261015-001-v1

### Summary

Agentic beats Direct across five family means; TuRBO wins database tuning. Four-task TuRBO-handoff nearly matches continued agent control, suggesting LLM effort need not persist throughout search.

Scores mix normalized trajectory and final quality, with GP-dependent anchors; they are not raw engineering gains. Semantic ablation also changes representation, confounding a semantic interpretation. Frontier cost uses token list prices, not complete execution costs.

Reproducibility concern: Appendix B.5 selects the highest-scoring eligible development version, but Table 5's picks usually differ from displayed maxima; eligibility needs clarification before interpreting optimizer-transfer claims.

### Key numbers

No independently checked quantitative outcome is established by these two passages.

### Methods and limits

Dot reading record: Read main text and appendices; figures/code uninspected. Nanjing University preprint; authors disclose AI-assisted code/editing. Replication unverified.

Checked the two cited passages and relevant context, not every retained draft claim.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. 77-task count now confirmed in AppendixB.2:24 BBOB+25 HPO+6 DBTune+12 BBOPlace+10 GuacaMol=77.

The dot draft reported this broader reading scope: Read main text and appendices; figures/code uninspected. Nanjing University preprint; authors disclose AI-assisted code/editing. Replication unverified.

Edition note: arXiv:2610.12183v1, 08 Oct 2026.

### Versions and access

- https://arxiv.org/html/2610.12183v1
