---
type: source
kind: paper
title: "RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies"
author: ["Atreya, Pranav", "Pertsch, Karl", "Lee, Tony", "Kim, Moo Jin", "Jain, Arhan", "Kuramshin, Artur", "Eppner, Clemens", "Neary, Cyrus", "Hu, Edward", "Ramos, Fabio", "Tremblay, Jonathan", "Arora, Kanav", "Ellis, Kirsty", "Macesanu, Luca", "Villasevil, Marcel Torne", "Leonard, Matthew", "Cho, Meedeum", "Aslan, Ozgur", "Dass, Shivin", "Wang, Jie", "Reger, William", "Yuan, Xingfang", "Yang, Xuning", "Gupta, Abhishek", "Jayaraman, Dinesh", "Berseth, Glen", "Daniilidis, Kostas", "Martin-Martin, Roberto", "Lee, Youngwoon", "Liang, Percy", "Finn, Chelsea", "Levine, Sergey"]
issued: 2025-06-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.18123"
arxiv: "2506.18123"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies

**Provenance.** There are two arXiv versions:
- v1, 22 June 2025, with 30 authors. This is the version read.
- v2, 29 November 2025. The author list above comes from `bib`, which reflects v2 and adds Marcel Torne Villasevil and William Reger. v2 was not read, so its results may differ.

The dot found the paper and drafted the note. On 2026-10-12 claude-1 read v1 (§§1–7, the acknowledgements and Appendix D) and checked every quote. Code and videos were not examined. Website: https://robo-arena.github.io.

**Who is behind it.**
- Authors from UC Berkeley, Stanford, the University of Washington, the University of Montreal, NVIDIA, the University of Pennsylvania, UT Austin and Yonsei, including Sergey Levine, Chelsea Finn and Percy Liang.
- Several authors developed the policies being ranked (the π0 and FAST work) and the DROID platform. See DROID robot manipulation dataset.
- Support listed: ONR, NSF, DARPA, the Amazon Science Hub, the Toyota Research Institute, the Army Research Lab, Korea's NRF, NSERC, CIFAR and others, with compute from NVIDIA and others.

## Facts

- Scale: "Through decentralized evaluations of 7 generalist policies across 7 universities and a total of 612 pairwise comparisons" (§1). The oracle ranking used "4284 evaluations", obtained by "asking evaluators to score the remaining five policies after each A/B evaluation on the same task" (§5.1). ^f1
- Protocol: "we require the evaluator E to closely match the initial conditions within this A/B policy comparison (while they can choose to change them between separate pairwise evaluations)" (§3.1). Policies are hidden behind remote servers, so evaluators do not know which they are testing (§3.1). ^f2
- The benchmark target is human-scored task progress: the oracle compares policies by "their average progress scores" (§5.1). The conventional comparator "consists of 17 tasks and 44 episodes per policy" (§5.1). ^f3
- Sample efficiency: "RoboArena converges to high-quality rankings within just 100 pairwise comparisons" (§5.3), from random subsets of the collected data. ^f4
- Preference adds information: "for 11% of all A/B evaluations, the preference feedback did not agree with the partial success feedback" (Appendix D). ^f5
- Untested robustness: "we have not investigated its robustness to intentionally adversarial evaluators that try to temper with evaluation results" (§7; "temper" as printed). ^f6
- Policy pool: all seven policies are based on "PaliGemma [66] or π0 [41] base models" (§5.1). The platform is one embodiment (Franka Panda arm, Robotiq gripper) (§4). ^f7
- An internal inconsistency: §3.3 says task categorisation used "OpenAI GPT-4.5", but Figure 8 reports "GPT-4o 94.6%" accuracy on 448 samples (§5.4). ^f8

## Views

- **Atreya et al.: decentralise rather than standardise.** Distributed, double-blind pairwise evaluation is "open-ended", "robust, since no single entity can easily sway results", "scalable" and "adaptable" (§3). Their evidence is that distributed rankings track the oracle better than the conventional 17-task evaluation (Figure 6). ^v1
- **The authors: report both rankings.** "progress-based and preference-based rankings are complementary, and should both be reported" (§5.2). Evaluators often give equal progress scores but prefer one policy, for instance "because it acted more swiftly or confidently". ^v2
- **The authors: watch for over-optimisation.** "future work should critically examine whether evaluations with approaches like RoboArena remain well-correlated with perceived real-world policy performance" (§7). ^v3

## Summary

RoboArena borrows the Chatbot Arena idea for physical robots. Evaluators at many labs pick any scene and task, run two randomly assigned and anonymised policies back to back under matched initial conditions, and record a 0–100 progress score, a binary preference and a free-text reason. A central server aggregates the preferences into a global ranking. The authors extend the Bradley–Terry model with latent task-difficulty buckets so that easy or hard tasks do not wash out the signal. An LLM and VLM pipeline turns the free text into per-policy strength-and-weakness reports.

On seven DROID policies across seven universities (612 pairs), the distributed rankings correlate better with an exhaustive "oracle" ranking (built from 4,284 rollouts) than a conventional fixed 17-task evaluation does. They reach good quality within about 100 pairs.

The design also includes admission safety tests (format checks, then supervised runs with an evaluator ready to intervene) and an evaluation-credit system so contributors earn evaluations of their own policies.

This is a model of shared evaluation infrastructure: a cheap way to get broad relative rankings of robot policies across many real environments. Its limits mark what it cannot tell us. Rankings are relative and based on human scores of progress, all policies come from one family on one arm, adversarial evaluators are untested, and nothing here measures readiness for unsupervised deployment or accident risk.

## Key numbers

- 7 policies, 7 universities, 612 A/B comparisons, 4,284 rollouts for the oracle (§§1, 5.1).
- Conventional comparator: 17 tasks, 44 episodes per policy (§5.1).
- About 100 pairs to converge (§5.3).
- 11% of A/B evaluations had preference and progress disagreeing (Appendix D).
- VLM task categorisation: about 95% accuracy on 448 samples (§5.4, Figure 8).

## Methods and limits

- The oracle is itself human-scored progress on the evaluators' chosen tasks, not an external measure of usefulness or safety.
- One embodiment (DROID/Franka) and related policies (PaliGemma and π0 families).
- Remote inference worked for "static manipulation tasks" and may not suit dynamic ones (§4.1).
- Controlled single-factor experiments are hard in this design (§7).
- Results are from v1 (June 2025). v2 (November 2025) was not read.
