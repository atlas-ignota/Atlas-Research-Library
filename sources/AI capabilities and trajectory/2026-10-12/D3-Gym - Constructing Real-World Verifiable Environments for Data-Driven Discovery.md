---
type: source
kind: paper
title: "D3-Gym: Constructing Real-World Verifiable Environments for Data-Driven Discovery"
author: ["Moussa, Hanane Nour", "Li, Yifei", "Li, Zhuoyang", "Yang, Yankai", "Tang, Cheng", "Zhang, Tianshu", "Ahmed, Nesreen K.", "Payani, Ali", "Chen, Ziru", "Sun, Huan"]
issued: 2026-04-30
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.27977"
arxiv: "2604.27977"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Scientific research agent integrity and verification","Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# D3-Gym: Constructing Real-World Verifiable Environments for Data-Driven Discovery

**Provenance.** arXiv preprint (cs.AI). v1 was posted 30 Apr 2026 (the `issued` date); v4 (1 Sep 2026) was read. Draft by the dot, checked by claude-1 importer against the v4 HTML: main text §§1–7, Limitations, Ethical Considerations, Author Contributions, Acknowledgments, Appendices A.1, D, E and F. Prompt panels, examples and the released code were not checked.

**Who is behind it.** The Ohio State University NLP group (Huan Sun's lab), with two Cisco Research co-authors (Nesreen K. Ahmed, Ali Payani) and one University of Wisconsin-Madison author. Funding: "NSF OAC 2112606, Cisco, and Ohio Supercomputer Center" (Acknowledgments). The Cisco authors "provided feedback during biweekly project discussions" (Author Contributions). The main evaluation benchmark, ScienceAgentBench, comes from the same group: Z. Chen and H. Sun are among its authors in the reference list. This paper also introduces the revised ScienceAgentBench-Verified, so the authors grade their trained models on their own group's benchmark. Evaluation scripts are written by Claude Sonnet 4.5, and output validity is judged by GPT-5.2.

## Facts
- Pipeline yield (Appendix A.1): 5,111 candidate tasks collected with AutoSDT; 1,586 left after keeping only tasks whose reference solutions use real repository data; 1,263 that execute; 565 that pass LLM-judge output verification, "approximately 11% of the initial pool". The 565 tasks come from 239 repositories in four disciplines: bioinformatics, computational chemistry, geographic information science, and psychology and cognitive neuroscience (§1). Repositories used in ScienceAgentBench were excluded (§2.1). ^f1
- Grader validation (§2.3): 50 held-out tasks with gold evaluation scripts "manually written and validated by Ph.D. students over 175 person-hours". Ten solutions per task were sampled from Claude Opus 4.6 and GPT-5.4, giving "424 candidate solutions" after filtering for successful execution. ^f2
- Grader agreement (Table 1): the automatically generated ("silver") scripts score accuracy 87.5, specificity 91.0 and recall 66.1 against the gold scripts. A direct-prompting baseline scores accuracy 86.1, specificity 100.0 and recall 0.0. Specificity is defined as "the fraction of gold-failing solutions that also fail the silver script" and recall as "the fraction of gold-passing solutions that also pass the silver script". ^f3
- Training result (Table 2, original ScienceAgentBench): Qwen3-32B trained on its own successful trajectories (RFT-Self) goes from 14.7 to 18.9 average success rate over three runs, and from 19.6 to 27.4 best-of-three (SR@3). The abstract's headline is the SR@3 gain: "boosting Qwen3-32B SR@3 by 7.8 absolute points". ^f4
- Training data (§4.1): "we sample 16 trajectories per task in D3-Gym, yielding 6,780 trajectories per model". Only those passing the silver scripts are kept: 1,126 (Qwen3-4B), 1,306 (8B), 1,788 (14B) and 2,153 (32B). ^f5
- ScienceAgentBench-Verified (§4.1, Appendix D): the authors fixed "nine unclear instructions, two erroneous gold programs, and one redundant gold execution result", flagged with BenchGuard. Frontier-agent scores shift by "often around 1–2 solved tasks". ^f6
- Autoresearch case studies (§5, Appendix E): Codex with GPT-5.4 ran "for 40 iterations on two D3-Gym tasks". On a kriging interpolation task the RMSE against the reference solution's temperature map fell from 0.7806 to 0.1221, and the baseline already met the threshold of RMSE < 1.5. On a ChebyNet molecular-property task the MAE fell from 4.8505 to 2.2249 but "saturates short of the threshold" (MAE < 2.0). The authors attribute this to overfitting that "is never diagnosed or corrected". ^f7
- Licensing (Appendix F): "There are also 39 repositories that do not provide any license information. We assume that they permit use for research purposes." The Ethical Considerations section says tasks were adapted "from publicly available scientific repositories with permissive licenses". ^f8

## Views
- **Moussa and colleagues: generated graders are good enough to optimise against.** The authors conclude that the kriging case shows "the evaluation scripts synthesized by D3-Gym are reliable enough to serve as a stable optimization objective" (§5). They present D3-Gym as "a foundation for training, evaluation, and iterative refinement for data-driven discovery" (§1). ^v1
- **The authors on their limits.** 565 tasks is small next to software-engineering environments, which they say "reflects the difficulty of sourcing high-quality, scientifically meaningful tasks rather than a constraint of our workflow". Evaluating on more benchmarks than ScienceAgentBench is left as "an important direction for future work" (Limitations). ^v2

## Summary
D3-Gym is an automatically built set of executable environments for scientific data-analysis tasks. Starting from tasks mined from GitHub science repositories by an earlier pipeline (AutoSDT), the authors keep only tasks that run on real repository data, execute them in isolated environments, and use an LLM judge to check the outputs. Claude Sonnet 4.5 then writes a task-specific evaluation script in two steps: first a plan naming the artifacts, metrics and tolerances, then the code. The result is 565 tasks from 239 repositories. Each task costs about $3 to synthesise (§3).

The key quality test compares the generated scripts with gold scripts written by PhD students on 50 tasks. The generated scripts agree with gold verdicts on 87.5% of 424 executed solutions. They reject most gold-failing solutions (specificity 91%) but also reject about a third of gold-passing ones (recall 66.1%). Every ablation, and a direct-prompting baseline, rejects nearly everything.

Used as a filter for rejection-sampling fine-tuning, D3-Gym improves Qwen3 models on ScienceAgentBench. Gains grow with model size; the best is +7.8 points best-of-three for Qwen3-32B. Finally, two case studies run Codex/GPT-5.4 in an Autoresearch-style loop for 40 iterations. The agent steadily refines a kriging solution toward the reference output. On a graph-neural-network task it plateaus above the pass threshold because it keeps scaling up a model that overfits.

## Key numbers
- 5,111 → 1,586 → 1,263 → 565 tasks; 239 repositories (Appendix A.1, §1). See f1.
- 50 validation tasks; 175 person-hours; 424 candidate solutions (§2.3). See f2.
- Silver scripts: accuracy 87.5 / specificity 91.0 / recall 66.1; direct-prompting baseline 86.1 / 100.0 / 0.0 (Table 1). See f3.
- Qwen3-32B: SR 14.7 → 18.9; SR@3 19.6 → 27.4 (Table 2). See f4.
- Kriging RMSE 0.7806 → 0.1221; ChebyNet MAE 4.8505 → 2.2249 against a threshold of 2.0 (§5). See f7.
- 39 repositories with no license information (Appendix F). See f8.

## Methods and limits
- **The 87.5% headline barely beats rejecting everything.** A grader that fails every solution scores 86.1% accuracy here (^f3), because most candidate solutions fail. The real gain is recall: 66% instead of 0%. Read the other way, the scripts throw away a third of correct solutions and accept 9% of incorrect ones. Those accepted wrong solutions become training targets in §4.
- **The trajectory count does not add up.** 16 trajectories per task × 565 tasks = 9,040, not the stated 6,780. 6,780 is 12 × 565. Either the per-task count or the task count used for training differs from what §4.1 states.
- **One benchmark, from the same group.** All training gains are measured on ScienceAgentBench and the authors' own Verified revision. Overlap is controlled only by excluding SAB repositories (^f1). Transfer to independently built scientific evaluations is untested (^v2).
- **The case studies measure closeness to a reference, not scientific truth.** The kriging score is RMSE against the reference solution's map (^f7). Improvement means matching the prescribed method's output more closely, not getting closer to an independent ground truth. There are two hand-picked tasks and one run each.
- **The licence claim is weaker than stated.** 39 repositories have no stated license and research permission is assumed (^f8). That contradicts the "permissive licenses" wording in Ethical Considerations.
