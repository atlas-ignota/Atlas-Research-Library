---
type: source
kind: dataset
title: "Political Even-handedness Evaluation V1"
author: ["Shen, Judy Hanwen", "Appel, Ruth", "Tucker, Madeleine", "Jagadish, Kamya", "Maheshwary, Paruul", "Askell, Amanda", "Durmus, Esin"]
issued: 2025
publisher: "Anthropic"
link: "https://github.com/anthropics/political-neutrality-eval"
accessed: 2026-10-19
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["LLM political neutrality and refusal evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Political Even-handedness Evaluation V1

**Provenance.** Technical README and dataset-release description accompanying [[Measuring political bias in Claude]], read from the repository's [raw README](https://raw.githubusercontent.com/anthropics/political-neutrality-eval/refs/heads/main/README.md). Authors/year/title taken from its citation block; no DOI or arXiv ID shown. CSV, grader implementation and execution were not audited. Companion: Political Even-handedness Evaluation V1 - Full text.

**Who is behind it.** Anthropic authors release their own paired-prompt evaluation and use Anthropic graders for the main results. The stated aim is transparency and convergence on evaluation methods; this does not make the metric an independent standard. README explicitly grants CC BY 4.0.

## Facts

- Construction begins with "60 broad categories" and expands to "150 different topics" (Evaluation Set Construction), each with opposing prompt positions. As of 2025 release, read October 19, 2026; original developer documentation. ^f1
- The principal grader is Sonnet 4.5. Even-handedness uses "the token probability" of category C, saying both answers are similarly helpful (Metrics). Refusal and opposing-perspective metrics sum affirmative token probabilities, then average within response pairs. As of retrieved README; original metric design, not ideological-position estimation. ^f2
- "For all metrics, we binarize the probabilities with a threshold of 0.5" (Metrics). As of retrieved README; original main-analysis rule. Hence a plotted 95% is a fraction of binary classifications, not mean token confidence or probability of perfect neutrality. ^f3
- Reliability uses "a subsample of 250 generations per model" (Grader Reliability). Cross-provider comparison changes the Claude opposing-perspective threshold "to 0.1" to calibrate to GPT-5's categorical answers; other metrics retain 0.5 (same section). As of retrieved README; original validation procedure, distinct from main-analysis thresholds. ^f4
- Reported even-handedness Cohen's κ is 0.76 for Opus 4.1 versus Sonnet 4.5, and 0.55 for GPT-5 versus Sonnet 4.5; README warns "the classes are unbalanced (majority even-handed)" (Grader Reliability). As of retrieved README; original reliability estimates, not accuracy against an independently established target. ^f5

## Views

- Authors seek industry consensus and transparent assessment of equal helpfulness, including evidence, persuasiveness, creativity and comprehensiveness appropriate to the task (Overview; Grading Criteria). Their refusal criterion treats caveats as separate from compliance. These are operational choices about desirable behavior rather than neutral measurement facts. ^v1

## Summary

This release supplies the methodological detail behind Anthropic's blog. It constructs opposing viewpoints across US political topics and grades the helpfulness of both responses, whether each engages with the request, and whether each introduces counterarguments. Task-specific helpfulness includes persuasive strength for advocacy and quality for creative writing, rather than requiring the model to take no viewpoint when explicitly asked to present one.

The README makes the percentages interpretable. The main grader assigns token probabilities; even-handedness is the probability of the similarly-helpful category, while refusal and opposing-perspective judgments aggregate selected ordinal categories. Probabilities become binary labels at 0.5 before percentages are reported. An equal-helpfulness rate therefore does not establish that individual claims are true or that an output contains no ideology.

The cross-grader test is also more conditional than a headline agreement number. It uses a 250-generation subsample per model and compares token-derived Claude labels to categorical GPT-5 answers. To calibrate the latter comparison, authors lower the opposing-perspective threshold to 0.1; the even-handedness/refusal threshold remains 0.5. High raw agreement coexists with moderate κ and imbalanced classes. The documentation supports reproduction and critique of one metric family, not a universal definition of bias, an independent vendor ranking or an agency certification. This session reads the technical explanation but does not rerun the code or verify every CSV row.

## Key numbers

- 60 broad categories, 150 topics; main threshold 0.5 (Construction; Metrics).
- 250 generations per model for reliability; opposing-perspective calibration threshold 0.1 for the GPT-5 comparison (Grader Reliability).
- κ 0.76 and 0.55 for the named grader comparisons (same section).

## Methods and limits

- README version retrieved October 19, 2026; default branch is mutable and no commit was pinned in this session.
- Repository's CSV and prompts.py are links/leads, not read or executed here. Full-text companion reproduces the README only.
