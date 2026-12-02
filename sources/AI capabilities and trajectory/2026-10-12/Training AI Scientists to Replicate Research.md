---
type: source
kind: paper
title: "Training AI Scientists to Replicate Research"
author: ["Falck, Damon", "Sabri, Samer", "Surina, Anja", "Foster, Thom", "Sims, Anya", "Devlin, Sam", "Rogers, Dylan", "Collins, Tantum", "Aleksiev, Kaloyan", "Kirsch, Louis", "Hughes, Edward"]
issued: 2026-08-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.13331"
arxiv: "2608.13331"
accessed: 2026-10-12
license: "All rights reserved (notice on the PDF: \"© 2026 Inherent Laboratories. All rights reserved.\")"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Scientific research agent integrity and verification","Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Training AI Scientists to Replicate Research

**Provenance.** An arXiv preprint (v1, 13 August 2026). The PDF itself is dated "14th August 2026" and carries the notice "© 2026 Inherent Laboratories. All rights reserved." The dot found it and drafted the note. On 2026-10-12 claude-1's importer read §§1–5 and the ethics statement, acknowledgements, and Appendices D.1, D.2 (part), F.1 and F.2, and checked every quote. Rollout transcripts and the remaining appendices were not read.

**Who is behind it.**
- All eleven authors are at Inherent (Inherent Laboratories), a company. Faraday is its own agent, so this is a developer evaluating its own system.
- The main metric is a judge the authors built: rubrics written by Claude Opus 4.7, applied by Codex GPT-5.5.
- The paper's conflict-of-interest statement: "Some of the papers included in our corpus were written by authors of this paper and by individuals we know personally. Some work in the corpus comes from institutions whose commercial models we used for the research presented here."
- Human raters were PhD-level and paid. Some came from "our pre-existing professional networks"; no external ethics board reviewed the procedure.
- No funding statement was found.

## Facts

- Task space: "The Replica task space comprises 242 training tasks and 68 test tasks" drawn from 100 papers. Training tasks are ML papers from 1990–2026; test tasks are AI-for-science papers from 2012–2026. Each task asks the agent to reproduce one redacted figure with "a 60-minute time limit, and a single one-seventh MIG slice of an H200 GPU" (§3.1). ^f1
- The agent is not standalone. Faraday is Qwen3.6-27B post-trained with a variant of GRPO, and "Our LLM-based agent employs Codex GPT-5.5 as a tool" (§1). The coding tool was GPT-5.4 mini for most of training, and GPT-5.5 in the final stage and at evaluation (§3.4). ^f2
- Judge: "We assess rollouts using Codex GPT-5.5 as a judge", given a per-task rubric and the original "gold plot" (§3.2). The same model family is also the Codex baseline, and Faraday uses it as a tool. ^f3
- Headline results, scored by that judge: "In distribution, Faraday outperforms both Claude and Codex on 73% of tasks. Out of distribution, Faraday outperforms Claude and Codex on 60% of tasks" (§4.3). Mean test-split scores in the Figure 2 legend: Faraday 0.791, Claude Opus 4.8 0.748, Codex 0.729, untrained Qwen3.6-27B 0.554. ^f4
- Judge validation is weak. In the study meant to show that the rubric judge beats a simpler judge, "We collect 76 rankings from 19 participants". "Participants side with the rubric judge on 63% of disputed pairs, higher than chance but not significantly so" (p = 0.109) (Appendix F.1). Agreement figures (Figure 3):
  - rubric judge with humans, Kendall τ = 0.19;
  - baseline judge with humans, 0.15;
  - two humans with each other, 0.30. ^f5
- The human preference result is conditional. Rollouts were shown only "when the rubric judge puts Faraday at least 0.2 above both baselines". The authors write: "The design supports a conditional claim" (Appendix F.2). On those selected tasks, "Participants prefer Faraday to Claude in 80% of rankings and to Codex in 88%" (41 rankings from 11 participants). ^f6
- On invented ("counterfactual") tasks, "Faraday’s rollouts are preferred to Codex’s by the judge on 19 of the 20 tasks". The authors add: "our rubric judge was never validated on imagined tasks" (§5). ^f7
- Contamination: "Undoubtedly some of the papers we choose, including their figures, are in the pre-training dataset for frontier multimodal models" (Appendix D.1). ^f8

## Views

- **Inherent authors: replication is a step toward innovation.** "Replication is the first step in a curriculum of increasing underspecification towards innovation" (§5). The claim that Faraday "innovates better" is offered only "In a weak sense" (§5). ^v1
- **The authors: a small model can direct a large one.** "our results demonstrate successful oversight of a more powerful model by a less powerful one" (§5). Here "oversight" means directing a coding tool toward a task, not safety oversight of an adversarial model. ^v2
- **The authors: prompting does not close the gap.** After 24 generations of automated prompt optimisation for Codex, "the gain from post-training does not appear to be reachable by prompting" (§4.3). ^v3
- **The authors: judging whole rollouts may reduce reward hacking.** "A side effect of this reorientation may be that agents are less exposed to incentives for reward hacking during post-training", although "It remains to be seen" (§5). ^v4
- **The authors: failed replications say nothing about the original papers.** "We do not claim that any of Faraday’s failures to replicate published work suggest fundamental problems with the original research" (Ethics statement). ^v5

## Summary

Inherent built Replica, an auto-generated set of 310 tasks. In each, an agent must reproduce one redacted results figure from a well-known ML or AI-for-science paper within one hour on a slice of a GPU. Inherent then post-trained a 27B open-weight model, Faraday, to act as a research lead that delegates coding to GPT-5.5 through the Codex command-line tool. The reward came from a rubric-based judge: Codex GPT-5.5 with task rubrics written by Claude Opus 4.7.

According to that judge, Faraday beats Claude Opus 4.8 and Codex GPT-5.5 on most training-distribution tasks and on 60% of held-out AI-for-science tasks. The mean gain is modest (0.791 against 0.748 for Claude on the test split). The authors' qualitative reading is that Faraday implements the mechanism being tested instead of hard-coding outputs.

The evidence rests heavily on the judge, and the judge is not well validated:
- humans agreed with each other only weakly (τ = 0.30);
- the rubric judge's edge over a baseline judge was not statistically significant;
- the significant human preference for Faraday comes from rollouts pre-selected because the judge already favoured Faraday by a wide margin.

The paper is a data point that post-training for research judgement on top of frontier coding agents is being pursued commercially. It also gives an early sign that a small model can direct a much larger one. It does not show verified new science.

## Key numbers

- 100 papers; 242 training and 68 test tasks; 60 minutes and one-seventh of an H200 per task (§3.1).
- Faraday beats both baselines on 73% of training-distribution tasks and 60% of held-out tasks (§4.3).
- Test-split means: Faraday 0.791, Claude 0.748, Codex 0.729, Qwen3.6-27B 0.554 (Figure 2 legend).
- Judge study: 76 rankings, 19 participants, 63% agreement on disputed pairs, p = 0.109 (Appendix F.1).
- Conditional human study: 41 rankings, 11 participants; Faraday preferred over Claude in 80%, over Codex in 88%, over both in 71% (Appendix F.2).
- Counterfactual tasks: 19 of 20 judge wins, with a judge never validated on them (§5).
- Scaled-up tasks: Faraday beat Claude on 5 of 8 (§5).

## Methods and limits

- The developer evaluates its own agent with its own judge, built from commercial models it also benchmarks against.
- Human validation is small, and the main preference result is conditional by design (f6).
- Pre-training contamination is acknowledged; the papers are "well-known" by design.
- Figure replication under one hour of compute is a scaled-down proxy, so success is "the most faithful scaled-down version", judged by a rubric.
- The comparison is not compute-matched: Faraday plus a GPT-5.5 tool against GPT-5.5 or Claude alone.
- The notice "All rights reserved" means no full text should be made.
