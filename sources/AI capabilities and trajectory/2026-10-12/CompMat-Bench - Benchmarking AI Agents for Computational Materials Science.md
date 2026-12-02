---
type: source
kind: paper
title: "CompMat-Bench: Benchmarking AI Agents for Computational Materials Science"
author: ["Zhang, Chenmu", "Felix, Levi", "Zhang, Jun-Jie", "Li, Xingfu", "Jiang, Xuelian", "Jiang, Tao", "Mishra, Subhendu", "Qin, Xixi", "Yakobson, Boris"]
issued: 2026-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.00636"
arxiv: "2610.00636"
accessed: 2026-10-12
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

# CompMat-Bench: Benchmarking AI Agents for Computational Materials Science

**Provenance.** An arXiv preprint (v1, 30 September 2026). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF and checked every quote. That covered the main text, limitations, reproducibility statement, AI-use statement, acknowledgements, and the Appendix A list of source studies. The supplementary material (tasks, graders, reference answers) was not opened, and no tasks were run.

**Who is behind it.**
- Nine authors from the Department of Materials Science and NanoEngineering, Rice University. Boris Yakobson is among the contacts.
- Funding: "This work was supported by the U.S. AFOSR grant FA9550-24-1-0093." No competing-interest statement was found.
- Two possible conflicts:
  - The MatClaw harness used for three of the four agents is the authors' own (Zhang and Yakobson 2026, arXiv 2604.02688).
  - The pilot source study (Li et al. 2025, Phys. Rev. B; study 1 in Table A1) is co-authored by Xingfu Li and Boris Yakobson, who are also benchmark authors.
- The AI-use statement says generative AI was used "for decomposing the source studies, drafting task prompts and graders, and failure analysis", but not for grading or final scientific decisions.

## Facts

- Construction: "a benchmark of 94 tasks derived from 15 recently published" peer-reviewed materials studies (§1). Expensive simulations are run once in advance: "our results serve as the grading references. They sometimes differ from the published values, mostly because papers do not report some inputs and we have to set them ourselves" (§3.1). ^f1
- Selection: the authors screened 1,912 articles published January–March 2026 in four journals. Filters left 72 studies, "from which we select 14 by hand, favoring methods and codes not yet covered". A fifteenth study, published in September 2025, was the pilot (§3.1). ^f2
- Grading uses fixed rules, with no LLM judge: "Analysis results must match our reference within numerical tolerances, 10% relative by default. A task scores 1 only when every check passes" (§3.1). ^f3
- Single tasks with full guidance, "one run per task" (Table 2):
  - GPT-5.6 Sol: 90.4% (85/94) in MatClaw and 91.5% (86/94) in Codex CLI.
  - Gemini 3.8 Flash: 89.4% (84/94).
  - DeepSeek V4.1 Flash: 66.0% (62/94).
  - Preparing inputs was the hardest kind of task, "with pass rates of 36.7 to 76.7%" (§5.1). ^f4
- Workflows: agents run every calculation themselves, "within a five-hour limit on one node" (§3.2). The eight workflows were run three times each, "24 runs per condition" (§5.2). Under reduced guidance, workflow pass rates were "50, 54 and 75%" for DeepSeek V4.1 Flash, Gemini 3.8 Flash and GPT-5.6 Sol (§5.2). ^f5
- Failure analysis: "In workflows, 38 of the 50 failed runs are scientific errors" (§5.3). In the CrN workflow, nine failing runs used bad Wannier settings. In each, "the anomaly is printed in the agent’s own Wannier90 output, yet the agent continues to the exchange calculation without correcting the settings" (§5.3). ^f6
- Grader and release limits: "fixed-rule grading can wrongly reject a correct answer, and although our failure analysis found and fixed several such cases, others may remain" (§6). "The intermediate files of our reproductions, about 1 TB, are not released" (Reproducibility statement). ^f7

## Views

- **The authors: agents lack tacit diagnostic knowledge.** "We speculate that such diagnostic knowledge is implicit: it is rarely documented in the literature and is instead acquired through research practice, so it is poorly represented in the training data of language models" (§5.3). Marked as speculation and based on case analysis, not a causal test. ^v1
- **The authors: longer workflows and less guidance hurt different agents in different ways.** "the strongest agent falls only when a long workflow is combined with reduced guidance" (Abstract), whereas longer workflows alone lower the weaker agents' pass rates. They "speculate" that DeepSeek V4.1 Flash "has difficulty maintaining consistency over long trajectories" (§5.2). ^v2
- **The authors: single tasks are close to saturation.** "the strongest current agents pass most single tasks under full guidance, which leaves little room to distinguish stronger models" (§6). ^v3

## Summary

CompMat-Bench turns 15 recent computational-materials papers (mostly Physical Review B, January–March 2026) into 94 graded research steps. To avoid rerunning hours-long DFT or MD simulations for every attempt, the authors reproduced the expensive steps once. Agents are then graded on two kinds of step:
- preparing the inputs for those simulations, graded without running them;
- analysing the precomputed outputs.

Lighter steps the agents run themselves. Grading is by fixed numeric rules against the authors' own reproduction, not an LLM judge.

With full method guidance, frontier agents pass most single steps: GPT-5.6 Sol about 90%, in either harness. The benchmark becomes informative when the steps are chained into workflows that the agent must run end to end, and when the method hints are removed. The strongest agent falls to 75% on that combination, and the weaker ones to about 50%. Most workflow failures are scientific, not software errors. The clearest example is an agent ignoring an anomaly printed in its own output.

This is evidence that frontier agents can do most well-specified computational-materials research steps. The open gap is diagnosis and planning over a whole workflow: noticing when something is wrong. These are steps of a known study with guidance, not discovery.

## Key numbers

- 15 studies, 94 tasks: 30 input-preparation, 29 output-analysis and 35 run-and-analyse; 12 scientific codes (§3.3).
- Single tasks, full guidance: 66.0–91.5% pass across four agents (Table 2).
- Repeat runs on a 20-task subset, 100 runs each: DeepSeek 62%, Gemini 88%, GPT-5.6 Sol 93% (Table 3).
- Reduced-guidance workflows: 50%, 54%, 75% (§5.2; Figure 4).
- Workflow failures: 38 of 50 scientific; 11 of the other 12 were DeepSeek time-outs (§5.3).
- API cost of one 94-task sweep: DeepSeek $3.86, GPT-5.6 Sol $27.00, Gemini $106.43 (§5.1).

## Methods and limits

- The references are the authors' own reproductions. These sometimes differ from published values (f1), and tolerances are author-set (10% by default).
- The source studies were hand-selected for tractability and checkable results. Studies proposing new ideas are excluded (§6).
- Agents had unequal settings. DeepSeek V4.1 Flash had 100 steps against 500, and 6 GiB of memory in 85 of its 94 single-task runs; Codex CLI had no step limit (§4).
- Most comparisons rest on one run per task. The workflow and reduced-guidance conditions have only 24 runs each.
- The workflow-versus-single-task differences compare different task sets (Figure 4 caption), so they do not isolate task length alone.
- The authors' own harness (MatClaw) and a study co-authored by two benchmark authors are part of the setup.
