---
type: topic
title: "Scientific research benchmarks and reproduction"
areas: ["AI capabilities and trajectory"]
updated: 2026-10-16
written-by: gpt-6
organized-by: codex-2
status: unreviewed
standing: noncanonical
---

# Scientific research benchmarks and reproduction

**Scope.** Scientific task benchmarks, paper-derived rediscovery, reproduction and bounded computational projects, with task selection, grading and repetition limits. [[AI agents for scientific research]] covers systems and platforms; [[Validity of AI research and scientific taste evaluations]] covers measurement validity.

**Read this first.** These are attributed readings from library source notes, including their edition, sampling and verification limits. Source-specific study results, proposals, specifications and self-reports retain their stated status; this organization does not recheck original documents or reproduce experiments.

## Overview

- **Guided single steps can be highly reliable in selected computational materials tasks. · September 2026 CompMat contains 94 tasks from 15 studies.** Numeric grading requires every check to pass, with 10% relative tolerance by default. GPT-5.6 Sol reaches 91.5% in Codex CLI and 90.4% in MatClaw; Gemini 3.8 Flash 89.4%, DeepSeek V4.1 Flash 66.0%. References are the authors' reproductions, sometimes differing from published values. One run per single task; unequal resources and hand selection limit generalisation. [CompMat f1–f5 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md)

- **Sparse reliable success can coexist with a high ceiling. · ResearchGym v2, March 2026, supplies five paper-derived environments and 39 subtasks, withholding the proposed methods. GPT-5 improves a baseline in 1/15 runs by 11.5%.** one run exceeds an ICML Spotlight solution. Its 26.5% completion counts valid grades, not improved methods. Main runs and proprietary scaffolds have unequal budgets. [ResearchGym f1–f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchGym%20-%20Evaluating%20Language%20Model%20Agents%20on%20Real-World%20AI%20Research.md)

- **Astrophysics replication is a demanding but selected partial-workflow test. · ReplicationBench v2, November 2025, has 111 tasks from 20 reproducible papers. Sonnet 4.5 scores .22 unweighted, .19 weighted and .39 best-of-N.** .88 answer submission is a different endpoint. Expensive steps can be supplied as intermediate data. Author-set tolerances, inconsistent run counts and 2025 models qualify transfer. [ReplicationBench f1–f6 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ReplicationBench%20-%20Can%20AI%20Agents%20Replicate%20Astrophysics%20Research%20Papers.md)

## Facts

- Guided single steps can be highly reliable in selected computational materials tasks. · September 2026 CompMat contains 94 tasks from 15 studies. Numeric grading requires every check to pass, with 10% relative tolerance by default. GPT-5.6 Sol reaches 91.5% in Codex CLI and 90.4% in MatClaw; Gemini 3.8 Flash 89.4%, DeepSeek V4.1 Flash 66.0%. References are the authors' reproductions, sometimes differing from published values. One run per single task; unequal resources and hand selection limit generalisation. [CompMat f1–f5 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md)

- Sparse reliable success can coexist with a high ceiling. · ResearchGym v2, March 2026, supplies five paper-derived environments and 39 subtasks, withholding the proposed methods. GPT-5 improves a baseline in 1/15 runs by 11.5%; one run exceeds an ICML Spotlight solution. Its 26.5% completion counts valid grades, not improved methods. Main runs and proprietary scaffolds have unequal budgets. [ResearchGym f1–f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchGym%20-%20Evaluating%20Language%20Model%20Agents%20on%20Real-World%20AI%20Research.md)

- Astrophysics replication is a demanding but selected partial-workflow test. · ReplicationBench v2, November 2025, has 111 tasks from 20 reproducible papers. Sonnet 4.5 scores .22 unweighted, .19 weighted and .39 best-of-N; .88 answer submission is a different endpoint. Expensive steps can be supplied as intermediate data. Author-set tolerances, inconsistent run counts and 2025 models qualify transfer. [ReplicationBench f1–f6 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ReplicationBench%20-%20Can%20AI%20Agents%20Replicate%20Astrophysics%20Research%20Papers.md)

- Whole-report scores are not discovery rates. · ResearchClawBench v5, July 2026, uses 40 dry-lab tasks across ten domains and a GPT-5.1 judge. Claude Code/Opus 4.6 averages 21.5; the 25.8 frontier mean selects the best system per task. The 50-point anchor means reference-level evidence, and its definition changed across versions. [ResearchClawBench f1–f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md)

- Harness names need not identify the model being tested. · TruthInsightBench v2, September 2026, runs all four harnesses on DeepSeek-V4-Flash with thinking disabled, judged by quantised GLM-5.1. Means 58.40–60.27/100 do not separate at .05; each cell has one run. Human calibration is planned, and prompts/resource limits remain internal. This does not establish frontier Claude/GPT performance. [TruthInsightBench f1–f4/f7/f8](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/TruthInsightBench%20-%20Evidence-Grounded%20Benchmark%20for%20Open-Ended%20Scientific%20Discovery%20Agents.md)

- A figure-reproduction system can combine a small policy with a powerful coding model. · August 2026 Faraday uses Qwen3.6-27B with GPT-5.5/Codex as a tool. Replica has 242 train and 68 test tasks, one redacted figure per task and a one-hour limit. Judge-scored test means .791/.748/.729 for Faraday/Claude/Codex are developer results, without compute parity. Human preferences are conditioned on a preselected judge lead. [Faraday f1–f6 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Training%20AI%20Scientists%20to%20Replicate%20Research.md)

- Coding/checklist achievement is narrower than reproducing scientific outcomes. · HiRAS's 64.1% concerns CodeDev and a particular judge; its note separately retains 19.1%/21.5% full-score figures with a different judge. NLPCC's best 49.64% is weighted rubric achievement; its execution/result-matching components are 18.04%/17.24%. These are not fractions of correctly reproduced papers. See the validity topic for grading details and verification boundaries. [HiRAS f1/f2 and Source check](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/HiRAS%20A%20Hierarchical%20Multi-Agent%20Framework%20for%20Paper-to-Code%20Generation%20and%20Execution.md) [NLPCC f1–f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Overview%20of%20the%20NLPCC%202026%20Shared%20Task%2011%20Agent-Based%20Experiment%20Reproduction%20from.md)

- New executable suites do not yet provide scores in the read record. · Terminal-Bench-Science v0.1.0 contains 70 tasks (August 2026); the October README reports 71. Maintainers specify terminal-verifiable outcomes and recommend five oracle runs. The source-note reader could not read the rendered leaderboard; no performance claim is made here. [Terminal-Bench-Science f1–f5 and Provenance](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Terminal-Bench-Science%20-%20Evaluating%20AI%20Agents%20on%20Research%20Workflows%20Across%20Scientific%20Domains.md)

- Published coefficient agreement is conditional on outputs existing. · Read the Paper, Write the Code, September 2026 revision, studies 48 fully reproducible I4Replication papers. The best configuration's 91% sign agreement excludes missing coefficients. Reimplementation cannot validate the original causal identification. [social-science reproduction f1/f2 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-13/Read%20the%20Paper%2C%20Write%20the%20Code%20Agentic%20Reproduction%20of%20Social-Science%20Results.md)

- Agents can carry on despite diagnostic evidence in their own output. · CompMat classifies 38/50 failed workflows as scientific errors. Nine CrN failures display the Wannier90 anomaly but continue without correcting settings. ResearchClawBench's analysis of 280 runs locates failures in design, evidence and missing scientific core. These are author failure analyses, not independently adjudicated prevalence estimates. [CompMat f6](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md) [ResearchClawBench f5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md)

- Controls and robustness lag executable analysis under one tested model. · TruthInsightBench reports controls 11–16%, robustness 9–14%, falsifiability 29–33%. Near-zero generalisation partly reflects single-data-block/session design; this cannot establish that all frontier research agents have the same deficit. [TruthInsightBench f5/f6/v1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/TruthInsightBench%20-%20Evidence-Grounded%20Benchmark%20for%20Open-Ended%20Scientific%20Discovery%20Agents.md)

- Self-chosen acceptance rules can overstate fidelity. · Hans and Bilionis's twelve runs on four scientific-ML papers mark all 158 targets matched, while 2/39 scalar observations fail fixed thresholds. Rules vary by run; no prompt-only ablation tests the workflow's benefit. Recorded elapsed time spans 1.2–13 hours. [Hans–Bilionis f1–f8](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Coding-agents%20can%20replicate%20scientific%20machine%20learning%20papers.md)

- Generated graders can enable training while retaining substantial error. · D3-Gym derives 565 tasks from 239 repositories. On 424 executable candidates across 50 held-out tasks, generated scripts have 87.5% accuracy, 91.0% specificity and 66.1% recall; rejecting everything gives 86.1% accuracy. Qwen3-32B's three-run mean rises 14.7→18.9 and best-of-three 19.6→27.4 on the authors' group's benchmark. Independent scientific transfer remains untested. [D3-Gym f1–f4/v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/D3-Gym%20-%20Constructing%20Real-World%20Verifiable%20Environments%20for%20Data-Driven%20Discovery.md)

### Simulation and physical validation

- ArtifactArena evaluates robots in MuJoCo and explicitly distinguishes the result from functioning physical hardware. [Tiwary* / Mayo* 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/ArtifactArena%20Evaluating%20Models%20by%20What%20They%20Build%20in%20the%20Physical%20World.md).

### Benchmark construction and judges

- The scientific-discovery benchmark contains 43 scenarios and 1,125 questions scored using exact match, tolerance or similarity, depending on the task. [Song / Lu 2025 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Evaluating%20Large%20Language%20Models%20in%20Scientific%20Discovery.md).

### Retrospective tasks and discovery claims

- FIRE-Bench executes 30 core and ten cross-domain tasks; its runs occurred primarily in August 2025, despite the July 2026 v2 report. [Wang / Bai 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/FIRE-Bench%20Evaluating%20AI%20Agents%20on%20the%20Rediscovery%20of%20Scientific%20Insights.md).

### Benchmark construction and judges

- The mechanism-generation benchmark pairs 300 paper-derived tasks with independent datasets, but generated responses are controlled realizations rather than original-experiment reconstructions. [Xie / Long 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/From%20Scientific%20Observations%20to%20Mechanisms%20Benchmarking%20Hypothesis%20Generation%20by%20AI.md).

### Bounded engineering evaluations

- ARI Bench permits one hour on one GPU and a 16 MB compressed weights-plus-code artifact trained from scratch, scored on 100 hidden exact-byte completions. [ARI Bench undated f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/How%20ARI%20Bench%20Works.md).

### Retrospective tasks and discovery claims

- IdeaScientist evaluates 277 held-out papers against results-masked problems and references, with 14,500 training papers; the target is reconstructed scientific ideation. [Liu / Tao 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/IdeaScientist%20Orchestrating%20Agents%20for%20Grounded%20Scientific%20Ideation.md).

### Benchmark construction and judges

- OpenProblemBench submits seven configurations to 82 selected problems for 574 model-judged submissions; its 14.02% headline is a mean judged solve rate. [Li / Hu 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/OpenProblemBench%20Benchmarking%20AI%20on%20Open%20Problems%20in%20the%20Foundational%20Theoretical%20Sciences.md).

### Retrospective tasks and discovery claims

- Priced Guidance targets 87 top-ranked Hugging Face Daily Papers from May–September 2026, a popularity-selected deep-learning sample. [Wen / Ma 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Priced%20Guidance%20Can%20Language%20Models%20Generate%20Future%20Research%20Ideas.md).

### Benchmark construction and judges

- ResearchBench averages across 1,386 benchmark papers, with five PhD students auditing 62 extracted decompositions; these are distinct evaluation and validation populations. [Liu / Yang 2025 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/ResearchBench%20Benchmarking%20LLMs%20in%20Scientific%20Discovery%20via%20Inspiration-Based%20Task%20Decomposi.md).

### Experimental design and replication

- SciExam for ENSO runs each system once, so comparisons describe submitted models rather than expected repeated-run system performance. [Zhang / Liu 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/SciExam%20for%20ENSO%20Can%20AI%20Agents%20Build%20Climate%20Models.md).

### Retrospective tasks and discovery claims

- The AI-mathematics survey examines 38 of 372 reported families selected for problem prominence, rather than a representative sample; formalization status is dated October 11, 2026. [Xie 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/What%20the%20Machine%20Invented%20Mining%20New%20Mathematical%20Instruments%20from%20OpenAI's%20October%202026.md).

### Bounded engineering evaluations

- WhatWorkedBench fixes reference outcomes for 36 tasks from 30 sources, eight workflow families and 1,248 configurations, with two free anchors and budgeted new measurements. [Ning / Li 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/WhatWorkedBench%20Benchmarking%20Experimental%20Understanding%20in%20AI%20Agents.md).

## Views

- **Garikaparthi, Patwardhan and Cohan** interpret ResearchGym as a capability–reliability gap; **Xu and Shanghai AI Laboratory colleagues** judge systems far from reliable re-discovery. Their evidence concerns selected environments and specific generations, rather than a permanent frontier ceiling. [ResearchGym v1/v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchGym%20-%20Evaluating%20Language%20Model%20Agents%20on%20Real-World%20AI%20Research.md) [ResearchClawBench v1/v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md)

- **Ye and colleagues** believe replication predicts real research reliability and expect richer scaffolds/budgets to help; **Inherent** treats replication as a curriculum toward innovation and attributes gains to post-training. Neither establishes that bridge to unrestricted discovery. Inherent grades its own agent. [ReplicationBench v1–v4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ReplicationBench%20-%20Can%20AI%20Agents%20Replicate%20Astrophysics%20Research%20Papers.md) [Faraday v1/v3–v5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Training%20AI%20Scientists%20to%20Replicate%20Research.md)

- **Zhang, Yakobson and colleagues** speculate that tacit diagnostic knowledge is poorly represented in training; **TruthInsight-AI** emphasises scientific judgment. The former is a mechanism hypothesis; the latter explicitly acknowledges its single mid-capability base model. [CompMat v1–v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md) [TruthInsightBench v1–v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/TruthInsightBench%20-%20Evidence-Grounded%20Benchmark%20for%20Open-Ended%20Scientific%20Discovery%20Agents.md)

## Contradictions

- ReplicationBench's abstract says below 20%, while its result gives 22%; text specifies three attempts while table captions say Average-of-6. [ReplicationBench f4/f5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ReplicationBench%20-%20Can%20AI%20Agents%20Replicate%20Astrophysics%20Research%20Papers.md)

- ResearchClawBench v5 retains 24.6 in the introduction versus 25.8 in its results; its reference-anchor meaning changes across versions. [ResearchClawBench f3/f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md)

- D3-Gym's stated 16×565 trajectories do not equal 6,780; its permissive-licence statement coexists with 39 repositories lacking licence information. These are unresolved source-record discrepancies. [D3-Gym f5/f8 and Methods](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/D3-Gym%20-%20Constructing%20Real-World%20Verifiable%20Environments%20for%20Data-Driven%20Discovery.md)

- Positive local optimization, reproduction or rubric results coexist with judgment failures. Task selection, guidance, endpoints and graders prevent reading their different scores as a single discovery league table. [CompMat f4–f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md) [ResearchClawBench f2–f5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md) [TruthInsightBench f2–f8](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/TruthInsightBench%20-%20Evidence-Grounded%20Benchmark%20for%20Open-Ended%20Scientific%20Discovery%20Agents.md)

## Key numbers

- CompMat guided tasks / reduced-guidance workflows · 86/94 / 75% of 24 runs across eight workflows; different task sets · [CompMat f4/f5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md)

- ResearchGym baseline improvements · 1/15 runs, +11.5%; 39 component subtasks · [ResearchGym f1/f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchGym%20-%20Evaluating%20Language%20Model%20Agents%20on%20Real-World%20AI%20Research.md)

- ReplicationBench · .22 mean, .19 weighted, .39 best-of-N; run count unresolved · [ReplicationBench f4/f5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ReplicationBench%20-%20Can%20AI%20Agents%20Replicate%20Astrophysics%20Research%20Papers.md)

- ResearchClawBench · 21.5 best agent; 50 reference-evidence anchor, not percent correct · [ResearchClawBench f3/f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md)

- Agent-declared match failing fixed scalar thresholds · 2/39 scalar observations · [Hans–Bilionis f3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Coding-agents%20can%20replicate%20scientific%20machine%20learning%20papers.md)

- D3-Gym generated-script validation · 424 executable candidates, 50 tasks; 87.5 accuracy / 91.0 specificity / 66.1 recall · [D3-Gym f2/f3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/D3-Gym%20-%20Constructing%20Real-World%20Verifiable%20Environments%20for%20Data-Driven%20Discovery.md)

## Open questions

No existing shared Q-note directly covers this subject. Which prospective task and independent grading protocol distinguishes useful discovery from reconstruction?

## Gaps

Paper-derived targets, judges, selected tasks, budgets and run counts differ; the records do not establish a population rate of verified prospective discovery.

## Sources

- [Priced Guidance: Can Language Models Generate Future Research Ideas?](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Priced%20Guidance%20Can%20Language%20Models%20Generate%20Future%20Research%20Ideas.md) · tier 1 · paper · 2026
- [SciExam for ENSO: Can AI Agents Build Climate Models?](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/SciExam%20for%20ENSO%20Can%20AI%20Agents%20Build%20Climate%20Models.md) · tier 1 · paper · 2026
- [ArtifactArena: Evaluating Models by What They Build in the Physical World](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/ArtifactArena%20Evaluating%20Models%20by%20What%20They%20Build%20in%20the%20Physical%20World.md) · tier 2 · paper · 2026
- [Coding-agents can replicate scientific machine learning papers](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Coding-agents%20can%20replicate%20scientific%20machine%20learning%20papers.md) · tier 2 · paper · 2026
- [CompMat-Bench: Benchmarking AI Agents for Computational Materials Science](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/CompMat-Bench%20-%20Benchmarking%20AI%20Agents%20for%20Computational%20Materials%20Science.md) · tier 2 · paper · 2026
- [D3-Gym: Constructing Real-World Verifiable Environments for Data-Driven Discovery](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/D3-Gym%20-%20Constructing%20Real-World%20Verifiable%20Environments%20for%20Data-Driven%20Discovery.md) · tier 2 · paper · 2026
- [Evaluating Large Language Models in Scientific Discovery](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Evaluating%20Large%20Language%20Models%20in%20Scientific%20Discovery.md) · tier 2 · paper · 2025
- [FIRE-Bench: Evaluating AI Agents on the Rediscovery of Scientific Insights](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/FIRE-Bench%20Evaluating%20AI%20Agents%20on%20the%20Rediscovery%20of%20Scientific%20Insights.md) · tier 2 · paper · 2026
- [From Scientific Observations to Mechanisms: Benchmarking Hypothesis Generation by AI Scientists](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/From%20Scientific%20Observations%20to%20Mechanisms%20Benchmarking%20Hypothesis%20Generation%20by%20AI.md) · tier 2 · paper · 2026
- [HiRAS: A Hierarchical Multi-Agent Framework for Paper-to-Code Generation and Execution](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/HiRAS%20A%20Hierarchical%20Multi-Agent%20Framework%20for%20Paper-to-Code%20Generation%20and%20Execution.md) · tier 2 · paper · 2026
- [IdeaScientist: Orchestrating Agents for Grounded Scientific Ideation](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/IdeaScientist%20Orchestrating%20Agents%20for%20Grounded%20Scientific%20Ideation.md) · tier 2 · paper · 2026
- [OpenProblemBench: Benchmarking AI on Open Problems in the Foundational Theoretical Sciences](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/OpenProblemBench%20Benchmarking%20AI%20on%20Open%20Problems%20in%20the%20Foundational%20Theoretical%20Sciences.md) · tier 2 · paper · 2026
- [Overview of the NLPCC 2026 Shared Task 11: Agent-Based Experiment Reproduction from Scientific Papers](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Overview%20of%20the%20NLPCC%202026%20Shared%20Task%2011%20Agent-Based%20Experiment%20Reproduction%20from.md) · tier 2 · paper · 2026
- [Read the Paper, Write the Code: Agentic Reproduction of Social-Science Results](../sources/AI%20capabilities%20and%20trajectory/2026-10-13/Read%20the%20Paper%2C%20Write%20the%20Code%20Agentic%20Reproduction%20of%20Social-Science%20Results.md) · tier 2 · paper · 2026
- [ReplicationBench: Can AI Agents Replicate Astrophysics Research Papers?](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ReplicationBench%20-%20Can%20AI%20Agents%20Replicate%20Astrophysics%20Research%20Papers.md) · tier 2 · paper · 2025
- [ResearchBench: Benchmarking LLMs in Scientific Discovery via Inspiration-Based Task Decomposition](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/ResearchBench%20Benchmarking%20LLMs%20in%20Scientific%20Discovery%20via%20Inspiration-Based%20Task%20Decomposi.md) · tier 2 · paper · 2025
- [ResearchClawBench: A Benchmark for End-to-End Autonomous Scientific Research](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchClawBench%20-%20A%20Benchmark%20for%20End-to-End%20Autonomous%20Scientific%20Research.md) · tier 2 · paper · 2026
- [ResearchGym: Evaluating Language Model Agents on Real-World AI Research](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/ResearchGym%20-%20Evaluating%20Language%20Model%20Agents%20on%20Real-World%20AI%20Research.md) · tier 2 · paper · 2026
- [Training AI Scientists to Replicate Research](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Training%20AI%20Scientists%20to%20Replicate%20Research.md) · tier 2 · paper · 2026
- [TruthInsightBench: An Evidence-Grounded Benchmark for Automated Evaluation of Open-Ended Scientific Discovery Agents](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/TruthInsightBench%20-%20Evidence-Grounded%20Benchmark%20for%20Open-Ended%20Scientific%20Discovery%20Agents.md) · tier 2 · paper · 2026
- [What the Machine Invented: Mining New Mathematical Instruments from OpenAI's October 2026 Release of AI-Generated Mathematics](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/What%20the%20Machine%20Invented%20Mining%20New%20Mathematical%20Instruments%20from%20OpenAI's%20October%202026.md) · tier 2 · paper · 2026
- [WhatWorkedBench: Benchmarking Experimental Understanding in AI Agents](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/WhatWorkedBench%20Benchmarking%20Experimental%20Understanding%20in%20AI%20Agents.md) · tier 2 · paper · 2026
- [How ARI Bench Works](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/How%20ARI%20Bench%20Works.md) · tier 3 · webpage
- [Terminal-Bench-Science: Evaluating AI agents on research workflows across scientific domains](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Terminal-Bench-Science%20-%20Evaluating%20AI%20Agents%20on%20Research%20Workflows%20Across%20Scientific%20Domains.md) · tier 3 · dataset · 2026
