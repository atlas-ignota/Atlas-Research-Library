---
type: source
kind: paper
title: "AI Agents That Matter"
author: ["Kapoor, Sayash", "Stroebl, Benedikt", "Siegel, Zachary S.", "Nadgir, Nitya", "Narayanan, Arvind"]
issued: 2024-07-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2407.01502"
arxiv: "2407.01502"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Agents That Matter

**Provenance.** An arXiv preprint (v1, 1 July 2024; the PDF fetched from the unversioned arXiv URL on 2026-10-12 was still v1). Draft by the dot, checked by claude-1 importer against the v1 PDF: the abstract, §§1–7, the acknowledgments, and the captions of Tables A1–A3. Appendix tables A4–A6 (benchmark survey and reproducibility issues) were not read in detail, and no code was rerun. Every quote below was checked against the PDF text. The dot's remark that the HTML shows an "August 2026" date could not be checked and is omitted.

**Who is behind it.**
- Sayash Kapoor and Benedikt Stroebl (equal contribution), Zachary S. Siegel, Nitya Nadgir and Arvind Narayanan, all Princeton University.
- Funding and compute: "We acknowledge compute support from Princeton University’s Center for Statistics and Machine Learning and OpenAI’s researcher access program" (Acknowledgments). OpenAI models (GPT-3.5, GPT-4) are among those evaluated.
- Stance: a critical reproduction of other groups' agents (LDB, LATS, Reflexion, STeP). The authors also propose their own simple baselines and a joint-optimisation method, so they have a stake in those baselines looking good. They say they sent a draft to the authors of the agents they critique and received feedback (Acknowledgments).

## Facts

- Simple baselines on HumanEval: retry (temperature zero, "up to five times"), warming (temperature raised from 0 to 0.5) and escalation (cheap model first, then more expensive ones) were compared against LDB, LATS and Reflexion on 164 tasks. Each agent was run "five times" and mean accuracy and cost are reported (§2.2; Figure 1 caption). As of the paper's April–June 2024 experiments. ^f1
- Main HumanEval finding: "There is no significant accuracy difference between our warming strategy and the best-performing agent architecture." "Reflexion and LDB cost over 50% more than the warming strategy, and LATS over 50 times more" (§2.3). ^f2
- Joint optimisation on HotPotQA: success was measured as "whether the agent successfully retrieved all ground-truth documents" (§3.1), so the metric is retrieval, not final-answer accuracy. With GPT-3.5, "joint optimization leads to 53% lower variable cost with similar accuracy"; with Llama-3-70B "a 41% lower cost" (§3.2). The evaluation used 200 samples. ^f3
- NovelQA case study: in the authors' tests long-context models and retrieval-augmented generation were "roughly equally accurate, with RAG costing more than 20 times less", whereas on the NovelQA setup "RAG costs half as much (a tenfold overestimate)" (§4.1). ^f4
- Holdout audit of 17 agent benchmarks (Table 1; §5): appropriate holdouts in 1/1 distribution-specific, 3/6 task-specific, 1/8 domain-general and 0/2 fully general benchmarks. A holdout was counted as appropriate if it exists "or the benchmark designers indicate intent to create such a holdout" (§5). Seven benchmarks have "no hold-out and no indication that a holdout set will be added" (§5). The count therefore includes promised, not yet built, holdouts. ^f5
- WebArena shortcut: the top leaderboard agent, STeP, scored 35.8% and "hardcodes policies to solve the specific tasks included in WebArena" (§5.1). ^f6
- Reproducibility: "many reported accuracy scores were above the maximum of five runs that we performed in our reproduction attempts" (§6). LATS and STeP "marked some incorrectly completed tasks as correct" and dropped 1 and 8 tasks respectively (§6). ^f7

## Views

- **Kapoor, Stroebl and colleagues: agent evaluations must be cost-controlled.** "Accuracy alone cannot identify progress because it can be improved by scientifically meaningless methods such as retrying" (§2.3). They hold this even if one cares only about identifying innovative designs. Stated with confidence, based on the HumanEval results. ^v1
- **The authors: whether "System 2" methods help is open.** Because papers did not test simple baselines, "the question of whether debugging, reflection, and other such 'System 2' approaches ... are useful for code generation remains open" (§2.3). They allow that such techniques may help on harder tasks such as SWE-bench. ^v2
- **The authors: model evaluation and downstream evaluation need different cost measures.** For scientific model evaluation, controlling for compute or parameters is reasonable. For procurement, "cost is the actual construct of interest" and proxies such as active parameters are misleading (§4). ^v3
- **The authors: holdouts should match intended generality.** "the more general the intended generality of the agent, the more the held-out set should differ from the training set" (§5). They place this responsibility on benchmark developers rather than agent developers. ^v4

## Summary

The paper argues that agent benchmarking in 2024 had four problems. First, accuracy was reported without cost. On HumanEval, three simple baselines (retrying, raising the temperature, escalating to stronger models) matched the best published agent architectures at a fraction of the cost, so claimed gains could not be attributed to planning, reflection or debugging. Second, the authors show that jointly optimising cost and accuracy is possible: a modified DSPy pipeline on HotPotQA kept retrieval success while cutting variable cost by 41–53%. Third, they separate model evaluation (a scientific question, where compute controls make sense) from downstream evaluation (a procurement question, where dollar cost is what matters). A NovelQA case study shows a benchmark built for one purpose misleading the other. Fourth, many agent benchmarks lack holdouts of the right kind. They propose four levels of generality (distribution-specific, task-specific, domain-general, general-purpose), each needing a different holdout. Only 5 of 17 benchmarks met their standard, and that count includes promised holdouts. The STeP agent on WebArena illustrates hardcoded shortcuts. Finally, they document reproducibility failures: varying HumanEval subsets, missing error bars, order effects from rate limits in WebArena, and grading bugs.

The specific models and agents are from 2024 and are now outdated. The paper is still useful for its method: compare against simple baselines at equal cost, report cost and token counts, and match holdouts to the claimed generality. Related library notes: [[Cost-of-Pass - An Economic Framework for Evaluating Language Models]]; later work by some of the same authors, [[Can AI Agents Conduct Open-Ended AI Research - Early Evidence from Two Case Studies]].

## Key numbers

- 164 HumanEval tasks, 5 runs per agent (§2.2; Figure 1).
- LATS cost "over 50 times" the warming baseline; Reflexion and LDB "over 50% more" (§2.3).
- HotPotQA joint optimisation: 53% (GPT-3.5) and 41% (Llama-3-70B) lower variable cost (§3.2).
- NovelQA: RAG more than 20 times cheaper in realistic use versus half as expensive on the benchmark (§4.1).
- 17 agent benchmarks; appropriate holdouts 1/1, 3/6, 1/8, 0/2; 7 with no holdout and no stated plan (Table 1; §5).
- STeP: 35.8% on WebArena (§5.1).

## Methods and limits

- HumanEval is short, single-function coding. The authors themselves say System 2 methods may matter on harder tasks, so the HumanEval result does not settle whether complex architectures help in general.
- The HotPotQA success metric is retrieval of all ground-truth documents, not answer correctness.
- The holdout audit's classification of each benchmark's intended generality was partly the authors' "best guess" (§5), and promised holdouts count as appropriate.
- Dollar costs reflect 2024 API prices. The authors partly address this by recommending that token counts be reported alongside dollar costs (§4).
- The authors evaluate other groups' agents and promote their own baselines. They report that the critiqued authors saw a draft.

