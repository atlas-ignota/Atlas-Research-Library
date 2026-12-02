---
type: source
kind: paper
title: "ResearchClawBench: A Benchmark for End-to-End Autonomous Scientific Research"
author: ["Xu, Wanghan", "Li, Shuo", "Ye, Tianlin", "Cao, Qinglong", "Chen, Yixin", "Gao, Hengjian", "Wang, Yiheng", "Li, Qi", "Li, Kun", "Xu, Sheng", "Chai, Shengdu", "Yu, Fangchen", "Zhao, Xiangyu", "Zhao, Zhangrui", "Ma, Weijie", "Guo, Zijie", "Wu, Koutian", "Zhou, Haoyu", "Yin, Haoxiang", "Cheng, Lixue", "Hu, Chaofan", "Li, Haoxuan", "Mi, Lu", "Xie, Xuxuan", "Zhou, Yifan", "Chen, Ruizhe", "Zhou, Zhiwang", "Guo, Xingjian", "Zhou, Yuhao", "He, Xuming", "Xu, Shengyuan", "Gu, Xinyu", "Wu, Jiamin", "Liu, Mianxin", "Song, Chunfeng", "Ling, Fenghua", "Zhou, Dongzhan", "Tang, Shixiang", "Li, Yuqiang", "Su, Mao", "Ye, Peng", "Sun, Siqi", "Wang, Bin", "Yang, Xue", "Yin, Zhenfei", "Fu, Tianfan", "Zhai, Guangtao", "Ouyang, Wanli", "Zhang, Bo", "Bai, Lei", "Zhang, Wenlong"]
issued: 2026-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.07591"
arxiv: "2606.07591"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ResearchClawBench: A Benchmark for End-to-End Autonomous Scientific Research

**Provenance.** An arXiv preprint. v1 was submitted 28 May 2026; this note uses v5 (3 July 2026) and compares it with v2 (10 June 2026). Project page https://internscience.github.io/ResearchClawBench-Home/; code and data on GitHub and Hugging Face. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v5 main text (§§1–6) and the v2 passages on the scoring anchor and main results, and checked every quote. The appendices, rubrics and agent outputs were not examined.

**Who is behind it.** Fifty-one authors under the byline "Shanghai Artificial Intelligence Laboratory", led by Wanghan Xu with senior authors including Wanli Ouyang, Bo Zhang, Lei Bai and Wenlong Zhang. No acknowledgements or funding statement was found in the v5 text read. The benchmark developers do not evaluate a system of their own. Scoring is by an LLM judge (GPT-5.1) against expert-built rubrics. Note that "expert-curated" means the rubrics, not the grading.

## Facts

- Scope: "RCBench currently contains 40 tasks across 10 scientific domains" (§3.2). Each task supplies a question, related literature and raw data, while the target paper stays hidden. All tasks are dry-lab, computational work (§6). As of July 2026; original. ^f1
- Grading: "After each run, GPT-5.1 [OpenAI, 2025] scores the final report against the rubrics" (§4.1). Original. ^f2
- Results (v5): "the best autonomous agent, Claude Code, reaches only 21.5 on average, and the autonomous-agent frontier mean is only 25.8. The best LLM, Claude-Opus-4.7, reaches 20.7, with an LLM frontier mean of 26.5" (§4.2). Claude Code ran on Claude-Opus-4.6 (Table 5). A "frontier mean" takes the best system per task, so no single system achieves it. v5's introduction still gives the older autonomous-agent frontier mean of 24.6, which is the v2 figure (§1; v2 §4.2). Original. ^f3
- What 50 means changed between versions. In v5: "A score of 50 denotes reference-level scientific evidence" and "RADS does not claim that every score above 50 is a validated new discovery" (§3.4). In v2 the same passage said "scores above 50 indicate discoveries beyond existing work" (v2 §3.4). Original. ^f4
- Error analysis over "all 280 runs from the seven autonomous agents": failures "concentrate on Experiment Design Mismatch, Evidence Mismatch, and Scientific Core Missing", rather than execution failure (§4.5). Original. ^f5
- Claude Code "wins only 12 out of 40 tasks at the task level" (§4.2). Score has "only a weak positive relationship with resource investment" (§4.4). Original. ^f6
- v5 adds EvoScientist v0.1.1 (18.8), labelled separately from the earlier EvoScientist v0.0.4 (15.5) (Table 5). Original. ^f7

## Views

- **The authors: systems are far from reliable re-discovery.** "Current systems remain far from reliable end-to-end re-discovery" (§4.2). Many produce complete reports that "deviate from the target paper in experimental protocols, mechanism explanations, or evidence chains" (§5). ^v1
- **The authors: rubrics cannot certify discovery.** "Evaluating truly new scientific conclusions requires more reliable evaluation methods than rubrics constructed around existing target papers" (§6). ^v2

## Summary

ResearchClawBench builds 40 research tasks from published papers in ten natural-science and information-science domains. An agent gets the question, related papers (about four in the paper's example task) and the raw data, and must produce a research report with figures. A GPT-5.1 judge scores the report against weighted, expert-written rubrics derived from the hidden target paper. The scale is anchored so that 50 means "reference-level" evidence.

Seven autonomous research agents and seventeen native LLMs (through a lightweight harness) all score far below 50. The best are Claude Code at 21.5 and Claude-Opus-4.7 at 20.7. Even taking the best system per task gives only about 26. Failures are mostly scientific rather than technical: wrong experimental protocol, missing key evidence, missing the core scientific object. Agents typically stop at the most obvious trend in the data.

First, the scores are rubric-overlap points against one reference paper, judged by an LLM. They are not discovery rates, and alternative valid approaches may be penalised. Second, the benchmark's framing softened between versions. v2 said scores above 50 "indicate discoveries"; v5 says they suggest "discovery potential" and are not validated discoveries. A later paper by other authors uses this benchmark with a different judge (GPT-5.5); see [[Can AI Scientists Coordinate at Runtime]].

## Key numbers

- 40 tasks, 10 domains; 7 autonomous agents, 17 LLMs; 280 agent runs analysed for errors (§3.2; §4.1; §4.5).
- Best autonomous agent: Claude Code (Opus-4.6) 21.5; best LLM: Claude-Opus-4.7 20.7 (Table 5).
- Frontier means: autonomous agents 25.8 (v5 §4.2; 24.6 in v2 and in v5 §1); LLMs 26.5.
- Per-task pairwise correlations among agents: median 0.77, range 0.64–0.86 (§4.2).

## Methods and limits

- Single LLM judge (GPT-5.1) applying the rubrics. Expert involvement is in rubric construction.
- Rubrics are anchored on one target paper, so scores measure re-discovery of that paper's evidence chain. The authors concede this cannot validate new conclusions (§6).
- "current scoring mainly targets the final report rather than fine-grained research steps" (§6). There is no wet-lab component.
- The version history matters: numbers and the meaning of the 50-point anchor changed between v2 and v5.
