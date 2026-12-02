---
type: source
kind: paper
title: "TruthInsightBench: An Evidence-Grounded Benchmark for Automated Evaluation of Open-Ended Scientific Discovery Agents"
author: ["Yang, Zhibo", "Zhang, Chen", "Zhang, Yuewei", "Wang, Hao"]
issued: 2026-09-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.05079"
arxiv: "2609.05079"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TruthInsightBench: An Evidence-Grounded Benchmark for Automated Evaluation of Open-Ended Scientific Discovery Agents

**Provenance.** An arXiv preprint (v1, 4 September 2026). The importer read v2, dated 8 September 2026. The task data and scoring program are at https://github.com/TruthInsight-stack/TruthInsightBench. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read §§1–7 and Appendix A (authors), skimmed the Appendix B rubric items, and checked every quote. The repository was not opened and nothing was rerun.

**Who is behind it.**
- The PDF byline is the collective "TruthInsight-AI". Appendix A names the core authors as "Zhibo Yang2, Chen Zhang2, Yuewei Zhang3, and Hao (Henry) Wang1", with affiliations "1 Computer Network Information Center, Chinese Academy of Sciences 2 Jingdong Group 3 Alibaba Cloud".
- No funding, acknowledgements or competing-interest statement was found.
- The benchmark builders evaluate their own instrument. They explicitly design it as the feedback signal for self-improving research agents (§6.2).

## Facts

- Design: "Its 40 blind tasks, derived from 40 peer-reviewed studies across 10 scientific domains" (Abstract). The studies were published 2018–2024, and 34 come from Nature Communications (§3.2). Agents get only a neutral goal and frozen data; source conclusions are hidden. ^f1
- Models: "All four systems use the same frozen base model, DeepSeek-V4-Flash [41], with thinking disabled". The judge is "GLM-5.1 [42], run in its 4-bit-weight, 8-bit-activation (W4A8) quantized configuration with thinking disabled for every run" (§4.1). The four systems are Claude Code, OpenScience, Codex CLI and DeepSeek Harness. Their names say nothing about Claude or GPT model performance. ^f2
- One run each: "Each of the 40 tasks is run once per system, yielding 160 system–task evaluation units" (§4.1). "Each system–task cell contains one frozen run" (§6.1). ^f3
- Scores (Table 4) and significance:
  - Claude Code 60.27, OpenScience 59.03, Codex CLI 58.81, DeepSeek Harness 58.40.
  - "Paired two-sided Wilcoxon signed-rank tests on the 40 per-task differences find no pair that separates at the 0.05 level" (§4.2).
  - These are rubric composites, not discovery rates. ^f4
- Profile by dimension (Table 6; §4.3):
  - evidence auditability 78–81%;
  - novelty 83–87%;
  - control testing 11–16%;
  - robustness 9–14%;
  - falsifiability 29–33%;
  - cross-dataset generalization near zero. ^f5
- The near-zero generalization score is partly built into the benchmark. Two of the three reasons the authors give:
  - "some tasks ship a single data block with no natural second source";
  - "Single-phase operational limit: the pre-specified-criteria and discovery–validation-separation sub-items require temporal guarantees that one continuous session cannot evidence" (§4.3). ^f6
- The judge has not been validated: "a human-expert calibration and a second-judge sensitivity analysis are planned" (§6.3). ^f7
- Not fully reproducible: "Per-system prompts, decoding parameters, resource and tool-call limits, network permissions, and failure-handling rules were frozen internally for this study and are not part of the public package" (§4.1). ^f8

## Views

- **The TruthInsightBench authors: judgement, not coding, is the bottleneck.** "The bottleneck is thus scientific judgment rather than coding: agents carry out analytical workflows whose conclusions they cannot adjudicate, and genuine scientific discovery remains out of reach" (Abstract). The authors also say the study, run on "one frozen, mid-capability base model", does not establish "whether identical gaps persist with frontier models" (§6.3). Their strong abstract claim therefore rests on one mid-capability model. ^v1
- **The authors: discovery evaluation must be automatic to support self-improvement.** "a discovery score that requires human experts to grade every new instance cannot scale and therefore cannot support repeated self-improvement" (§1). ^v2
- **The authors: high scores are not real discoveries.** "We do not claim that a high score constitutes a real-world first discovery" (§6.1). ^v3

## Summary

TruthInsightBench tries to measure discovery rather than replication. Each of 40 tasks gives an agent data from a published study (mostly Nature Communications, 2018–2024) and a neutral goal, with the study's conclusions hidden. An LLM judge scores the agent's own claims on 29 rubric items in six dimensions:
- evidence auditability (45 points);
- robustness;
- control testing;
- cross-dataset generalization;
- novelty;
- falsifiability.

The score is weighted toward the best one or two claims, with small bonuses, including one for matching the source's findings.

Four agent harnesses, all running the same mid-capability model (DeepSeek-V4-Flash, thinking off), scored 58–60 out of 100, with no significant differences between them. All four do well at producing traceable analyses and claims formed from the data. They rarely run controls or robustness checks, state what would falsify a claim, or hold out data for validation.

The benchmark is a useful idea: separating "can execute an analysis" from "can establish a claim". The results are thin evidence about frontier systems:
- a single weaker model;
- a quantized, non-thinking judge whose human calibration has not yet been done;
- one run per task;
- some dimensions partly unmeasurable by design.

The weights (for example, 0.60 on the best claim) are the authors' normative choices.

## Key numbers

- 40 tasks, 10 domains, 29 rubric items, six dimensions (Abstract; §3).
- Means 58.40–60.27 out of 100; no pairwise difference at p < 0.05 (smallest p = 0.118) (Table 4; §4.2).
- 724 reported discoveries (630 after de-duplication), about 2.1×10⁴ item judgements (§4.1).
- Top-two evidence quality 43.33–44.58 of 80 (Table 5).
- Dimension rates: auditability 78–81%, novelty 83–87%, controls 11–16%, robustness 9–14%, falsifiability 29–33%, cross-dataset about 0 (Table 6).

## Methods and limits

- One base model, mid-capability by the authors' own description, with thinking disabled. The results say little about frontier models.
- One LLM judge (quantized GLM-5.1) with no human calibration yet (f7). Scoring is automated, but its validity is unestablished.
- One run per system–task, so selection variance is not estimated (§6.1).
- Some dimensions are partly unmeasurable in single-session tasks (f6).
- Agent prompts and limits are not released (f8), which limits replication.
- Blinding is enforced by the protocol only. Pretraining exposure to the source papers is not excluded (§6.1).
