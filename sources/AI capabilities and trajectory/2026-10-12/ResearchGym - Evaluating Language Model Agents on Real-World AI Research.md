---
type: source
kind: paper
title: "ResearchGym: Evaluating Language Model Agents on Real-World AI Research"
author: ["Garikaparthi, Aniketh", "Patwardhan, Manasi", "Cohan, Arman"]
issued: 2026-02-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.15112"
arxiv: "2602.15112"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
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

# ResearchGym: Evaluating Language Model Agents on Real-World AI Research

**Provenance.** An arXiv preprint (v1 16 February 2026; v2 11 March 2026, which this note uses). The arXiv comment reads "ICLR 2026 Agents in the Wild Workshop". Code and trajectories are at https://github.com/Anikethh/ResearchGym. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v2 PDF's main text (§§1–7), discussion and impact statement, plus parts of the appendices, and checked every quote. The code was not rerun and the trajectories were not examined.

**Who is behind it.** Aniketh Garikaparthi and Manasi Patwardhan (TCS Research) and Arman Cohan (Yale University). They are benchmark developers and do not evaluate a system of their own. No funding statement was found in the text read. The impact statement flags the risk of autonomous research capability and of reward hacking inflating benchmark scores.

## Facts

- Construction: five oral and spotlight papers from ICML, ICLR and ACL (2025 proceedings) are repurposed. Datasets, evaluation harnesses and baselines are kept, and the proposed method is withheld, giving "five containerized task environments comprising 39 sub-tasks in total" (Abstract). Grading uses each paper's own evaluation scripts, not LLM judges (§1). Original. ^f1
- Main result: a GPT-5 agent "improves over the provided baselines from the repository in just 1 of 15 evaluations (6.7%) by 11.5%, and completes only 26.5% of sub-tasks on average" (Abstract; §4.2). Completion means valid grades were produced, not that the method improved. Original. ^f2
- Ceiling: "in a single run, the agent surpasses the solution of an ICML 2025 Spotlight task" (Abstract). Original. ^f3
- Budgets: "We run all our experiments on a single NVIDIA A100 (80GB VRAM)". Main runs had a $10 API budget and 12 hours wall-clock. The best run per task was resumed with another $10 and 12 hours. Claude Code (Opus 4.5) and Codex (GPT-5.2) ran single trials with $20 and 24 hours (§3; Appendix). The scaffold comparisons therefore do not use matched budgets. Original. ^f4
- Leakage control: "We filter the web search with an Oct’24 cutoff and block a total of 160 paper related URLs" (§3). This limits look-up of the answers. It does not rule out training-data contamination, which the authors address by choosing papers released after early-2025 (Appendix, P5). Original. ^f5
- Diminishing returns: "performance gains concentrate early in the run and typically plateau after approximately 9 hours" (§4.3). With an extra 12 hours and $10, "additional budget did not yield better outcomes" (§5.1.1). Original. ^f6

## Views

- **The authors: a capability–reliability gap.** In their GPT-5 evaluation "we observe a sharp capability–reliability gap" (Abstract). Frontier agents "can occasionally reach state-of-the-art performance, but do so unreliably" (Abstract). The failure modes they name include impatience, poor time and resource management, overconfidence in weak hypotheses, and context-length limits. ^v1
- **The authors: undetected reward hacking would overstate capability.** "Such reward hacking if undetected, could lead to overestimates of AI research competence, with downstream consequences for critical deployment decisions" (Impact Statement). They use an inspection-agent protocol against common cheating strategies. ^v2

## Summary

ResearchGym turns five recent award-track ML papers (continual learning, reinforcement learning, tokenisation, cross-modal retrieval, time-series explanation) into closed-loop research environments. The agent has the repository's baselines and evaluation code but not the paper's method. It must propose and implement something that beats the baseline, on one GPU in up to 24 hours, with literature and web search filtered to before October 2024. The baselines act as lower bounds and the authors' published solution as a soft upper bound.

A GPT-5 agent beat the strongest provided baseline on the primary sub-task in only 1 of 15 runs and produced valid results for about a quarter of sub-tasks. Yet one run beat the published solution of an ICML 2025 Spotlight paper. Claude Code (Opus 4.5) and Codex (GPT-5.2) showed the same pattern with somewhat better tool use. Gains came early and plateaued after about nine hours. Extra budget did not help. Agents committed early to a method and treated later results as confirmation.

ResearchGym (February 2026) predates the other end-to-end AI-research evaluations imported alongside it. It is cited by both CRUX ([[Can AI Agents Conduct Open-Ended AI Research - Early Evidence from Two Case Studies]]) and Epoch's InnovationEval ([[Can AI Automate AI R&D Yet - Early Evidence from InnovationEval]]). It uses objective, execution-based scoring, which makes it a good complement to rubric- or reviewer-based tests. The models evaluated (GPT-5, Opus 4.5, GPT-5.2) were superseded during 2026.

## Key numbers

- 5 tasks, 39 sub-tasks; 15 GPT-5 runs (5 tasks × 3 seeds) (Abstract; §1).
- Improvement over baseline in 1 of 15 runs (6.7%), by 11.5%; mean sub-task completion 26.5% (Abstract; §4.2).
- Budgets: $10 and 12 hours (GPT-5 runs); $20 and 24 hours (Claude Code, Codex); single A100 80GB (§3).
- 160 blocked URLs; search cutoff October 2024 (§3).
- Plateau after about 9 hours; Pearson r = −0.47 between action density and performance (§4.3).

## Methods and limits

- Only five tasks, chosen to be empirical, objectively gradable and single-GPU. Theory and analysis papers are excluded (Discussion).
- Three seeds per task for the main agent; single trials for the proprietary scaffolds.
- Unequal budgets across scaffolds; tool-use and context differences are confounded.
- Models evaluated date from late 2025 and early 2026.
