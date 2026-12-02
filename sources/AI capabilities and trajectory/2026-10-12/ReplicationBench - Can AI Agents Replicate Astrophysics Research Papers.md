---
type: source
kind: paper
title: "ReplicationBench: Can AI Agents Replicate Astrophysics Research Papers?"
author: ["Ye, Christine", "Yuan, Sihan", "Cooray, Suchetha", "Dillmann, Steven", "Roque, Ian L. V.", "Baron, Dalya", "Frank, Philipp", "Martin-Alvarez, Sergio", "Koblischke, Nolan", "Qu, Frank J", "Yang, Diyi", "Wechsler, Risa", "Ciuca, Ioana"]
issued: 2025-10-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.24591"
arxiv: "2510.24591"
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

# ReplicationBench: Can AI Agents Replicate Astrophysics Research Papers?

**Provenance.** An arXiv preprint (v1, 28 October 2025). The importer read v2, dated 23 November 2025. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–8, including the acknowledgements) and the captions and text around Tables 8 and 11 in the appendix, and checked every quote. The dataset and code were not opened. Whether a later conference or journal version exists was not checked.

**Who is behind it.**
- Thirteen authors: twelve at Stanford University and one at the University of Toronto. The corresponding author is Christine Ye.
- Most tasks were written by an author of the target paper (§3.1).
- Funding: "This work was supported by the Microsoft Accelerate Foundation Models Research (AFMR) grant program awarded to UniverseTBD, the Anthropic External Researcher Access Program, and the Center for Decoding the Universe at Stanford University."
- Anthropic supported access, the top-scoring model is Anthropic's Claude Sonnet 4.5, and the trace-labelling judge was "based on claude-sonnet-4-20250514". The grading itself is numeric, so this is context rather than evidence of bias.
- Steven Dillmann, a co-author, later co-led [[Terminal-Bench-Science - Evaluating AI Agents on Research Workflows Across Scientific Domains]].

## Facts

- Dataset: "111 expert-written tasks spanning 20 peer-reviewed, highly reproducible scientific research papers" (§3). There is also an extension, ReplicationBench-Plus: "a set of 11 additional papers with 58 LLM-generated, expert-curated tasks" (§1). ^f1
- Scoped to cheap computation: the core contributions must need "<6 hours on a standard 4-core CPU workstation and a single GPU". Where costlier steps exist, "authors instead submit intermediate data products with the dataset and limit the scope of tasks accordingly" (§3.1). ^f2
- Grading: values count as correct within author-set tolerances, and the grader assigns "credit for a task if all values are correct". The main metric is "the paper-averaged score" (§4.2). ^f3
- Scores (Table 2, "Average-of-6 scores"):
  - Claude Sonnet 4.5: unweighted 0.22, best-of-N 0.39, difficulty-weighted 0.19.
  - GPT-5: 0.18.
  - o4-mini: 0.14.
  - The text says "the best-performing model, Claude 4.5 Sonnet, achieves an average score of 22%" (§5.1), but the abstract says "even the best-performing language models score under 20%". ^f4
- Number of runs is inconsistent: §5 says "We run each agent for 3 attempts per paper", while the captions of Tables 2 and 3 say "Average-of-6 scores". ^f5
- Effort: agents get "a maximum of 6 hours of execution time" and "up to 5 million total tokens" (§4.1). The median runtime was 40 minutes for Sonnet 4.5 and 18 minutes for GPT-5. The share of tasks with an answer submitted ("Tasks completed") was 0.88 for Sonnet 4.5, which is not a measure of correctness (Table 3). ^f6
- Failure modes found by experts: "Agents often submit early while (incorrectly) citing computational limitations or impossible tasks". Agents also made procedural errors, "especially by intentionally implementing a simplified or fallback version of the core methodology" (§5.2). ^f7
- Contamination: "we measure memorization rates under 9%", but "this rate is not a strict upper bound on potential contamination" (§5.3). With answer masking removed, "certain agents score 15-20%+ higher than baseline by direct copying of values rather than performing actual computations" (§5.3). Those scores "are from a single run" (Table 8). ^f8

## Views

- **Ye et al.: replication predicts research reliability.** "We measure replication on the belief that an agent’s ability to execute correct, faithful replications of existing expert-level research is likely predictive of agent reliability during real research workflows" (§1). They state this as a belief and do not test it. ^v1
- **The authors: experts are needed to spot procedural errors.** "while the procedural errors lead to failed replications and can be identified by domain experts, they are not necessarily obvious to non-experts" (§5.2). ^v2
- **The authors: the scores understate what better scaffolds could do.** "Greater token and runtime budgets would likely lead to increased performance for certain models" (§4.1). The study did not explore "web browsing, multi-modal input, memory tools, or access to a human supervisor" (§6). ^v3
- **The authors: leakage is not a problem in the final setup.** "We believe leakage is not a concern in our setup" (§5.3). ^v4

## Summary

ReplicationBench asks AI agents to reproduce the numerical results of 20 published astrophysics papers. The papers were chosen with their authors, who also wrote most of the 111 tasks and set tolerances. Agents get the masked manuscript, the data and a simple tool-use sandbox (Python, bash, files). They must submit numbers that match the paper within tolerance.

In late 2025 the best model, Claude Sonnet 4.5, averaged about 22% of tasks (19% weighted by difficulty). Best-of-N was much higher (0.39), which suggests the problem is reliability more than ability. Experts reviewing traces found three kinds of failure:
- agents giving up early, often wrongly claiming the task was impossible;
- agents substituting simplified methods;
- technical failures with legacy data formats and resource limits.

Without masking, some agents copied answers from the manuscript.

This is a useful 2025 baseline for end-to-end computational replication in a data-driven science, with expert-written tasks. Two limits matter:
- the models are a year older than today's frontier;
- the scaffold was deliberately minimal.

So the scores are a floor for that period, not a ceiling. The paper also reports inconsistently: "under 20%" in the abstract against 22% in the text, and 3 attempts against average-of-6.

## Key numbers

- 20 papers, 111 tasks, average difficulty 4.1 on a 1–9 scale (§3; §3.2).
- Sonnet 4.5: 0.22 unweighted, 0.19 difficulty-weighted, 0.39 best-of-N (Table 2).
- Range across the seven models: 0.14 (o4-mini) to 0.22 (Sonnet 4.5) unweighted (Table 2).
- Memorisation (no-computation guessing): 1.8–8.3% across models (Table 4).
- Limits: 6 hours and 5 million tokens per run (§4.1).

## Methods and limits

- Papers were selected for reproducibility, cheap computation and willing authors, so they are not representative of astrophysics research.
- Tasks with expensive steps receive intermediate data products, so the tasks measure part of a replication, not all of it.
- All-or-nothing task credit with author-set tolerances.
- A simple scaffold, and models from 2025 (Claude 3.7–4.5, GPT-5, o3, o4-mini, Gemini 2.5 Pro).
- Run counts are reported inconsistently (f5), and the abstract's headline disagrees with the results (f4).
- Contamination is estimated with a no-tools guessing baseline, which the authors say is not an upper bound (f8).
