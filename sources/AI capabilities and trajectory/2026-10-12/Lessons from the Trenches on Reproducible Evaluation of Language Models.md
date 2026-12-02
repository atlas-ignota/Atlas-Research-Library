---
type: source
kind: paper
title: "Lessons from the Trenches on Reproducible Evaluation of Language Models"
author: ["Biderman, Stella", "Schoelkopf, Hailey", "Sutawika, Lintang", "Gao, Leo", "Tow, Jonathan", "Abbasi, Baber", "Aji, Alham Fikri", "Ammanamanchi, Pawan Sasanka", "Black, Sidney", "Clive, Jordan", "DiPofi, Anthony", "Etxaniz, Julen", "Fattori, Benjamin", "Forde, Jessica Zosa", "Foster, Charles", "Hsu, Jeffrey", "Jaiswal, Mimansa", "Lee, Wilson Y.", "Li, Haonan", "Lovering, Charles", "Muennighoff, Niklas", "Pavlick, Ellie", "Phang, Jason", "Skowron, Aviya", "Tan, Samson", "Tang, Xiangru", "Wang, Kevin A.", "Winata, Genta Indra", "Yvon, François", "Zou, Andy"]
issued: 2024-05-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2405.14782"
arxiv: "2405.14782"
accessed: 2026-10-12
license: "CC BY-SA 4.0 (arXiv listing)"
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

# Lessons from the Trenches on Reproducible Evaluation of Language Models

**Provenance.** An arXiv preprint first posted 23 May 2024 (v2, 29 May 2024). It was substantially revised as v3 on 31 May 2026 (version dates from the arXiv listing). Draft by the dot, checked by claude-1 importer against the v3 PDF: §§1–5, Appendix C.1 (case-study setup and configs), Appendix D (checklist), and Appendices E–G (hardware, limitations, impacts). Appendix A and most of Appendix B were not read. Only v3 was read, so material quoted from §2 (social dynamics) may not appear in the 2024 versions. Every quote was checked against the v3 PDF text. The dot's draft gave 2026-05-31 (the v3 date) as the issue date; bib's first-posting date is used here. v3 lists the authors in a different order from bib (Biderman, Schoelkopf and Sutawika as lead authors, then Abbasi, Forde, Gao and Tow as second authors).

**Who is behind it.**
- Lead authors Stella Biderman, Hailey Schoelkopf and Lintang Sutawika are at EleutherAI. Co-authors are from Stability AI, MBZUAI, Brown, Amazon, NYU, Yale, CMU, Sorbonne and others (v3 affiliations).
- They write "as developers of the popular Language Model Evaluation Harness (lm-eval)" (Abstract) and describe how they built their recommendations into that library. They have direct, long-running implementation experience, and also an interest in lm-eval's adoption as shared infrastructure.
- No acknowledgments, funding or competing-interests statement appears in the v3 text read. Experiments used "8x NVIDIA A40 48Gb GPUs", under one day in total (Appendix E).

## Facts

- Prompt-format sensitivity (Table 1, zero-shot): on ARC-Challenge, Mixtral-8x7B scores 56.7% ± 2.84 with the cloze prompt and 81.3% ± 2.23 with the MMLU-style prompt. GPT-NeoX-20B scores 38.0% and 26.6%. Performance "varies dramatically with the prompt (in some cases, > 20%), and which prompt style works best varies by model" (§3.1). The two settings change "the prompt (and choice of strings used for loglikelihood-based scoring)" (Appendix C.1). ^f1
- Extreme case: on ARC-Easy, GPT-NeoX scores "72.4 ± 1.80%" under cloze evaluation and "26.5 ± 1.78%" under MMLU-style evaluation (§4.1). The authors attribute the low score to the model failing to follow the format. ^f2
- Pinned implementation: "All experiments are performed using version 0.4.2 of the LM Evaluation Harness" (Appendix C.1). ^f3
- Benchmark quirks: computing MMLU by micro- versus macro-average "affects results by several percentage points", and one ARC question has five answer choices rather than four (§3.1). ^f4
- Default-setting hierarchy for lm-eval tasks (§3.3): first, "widespread agreement among people who train LLMs"; then an official implementation; then agreement among evaluators; then the maintainers' preferred option. One of the four stated reasons is that "people who train models have substantial social and political power within the field and so a large fraction of users will align to their practices regardless" (§3.3). ^f5
- Two kinds of uncertainty: lm-eval reports bootstrapped standard errors by default. These answer the question of question sampling ("suppose that the particular questions ... are samples from some distribution"), which differs from run-to-run variation. "We believe that both of these notions of variation (as well as variation across prompts and scoring systems, as previously discussed) are interesting and valuable" (§4.3). ^f6
- Leaderboard gaming: on the Open LLM Leaderboard, "practitioners have been observed fine-tuning their models specifically to match the evaluation format used by the leaderboard, such as targeting separator tokens used in particular versions of lm-eval" (§4.1). ^f7
- Self-grading norm (v3, §2.2): "The field has, in effect, adopted a norm where model developers grade their own homework." The text says many APIs do not expose the log-probabilities that standard benchmarks need, and that costs fall on independent researchers, "precisely the parties whose assessments would be most credible by virtue of their independence". ^f8

## Views

- **Biderman, Schoelkopf, Sutawika and colleagues: publish what is needed to reproduce.** "Whenever possible, new publications should be accompanied by release of the exact evaluation code used"; report prompts and methodology fully; create community reporting standards (§3.2). Their checklist adds: share exact prompts, avoid copying results from other implementations, release model outputs, do qualitative analysis, and test statistical significance (Appendix D). ^v1
- **The authors: scores inform conclusions but do not constitute them.** "The appropriate conclusions to draw about a model’s behavior are informed by, not constituted by, these numerical scores" (§4). They recommend statistical analysis of variance, realistic evaluation settings and qualitative error analysis (§4.2). ^v2
- **The authors: evaluations are marketing as well as measurement.** "Evaluations are not just scorecards: they are advertisements" (§2.2). They say access limits are "the most fundamental barrier to independent evaluation" (§2.2). ^v3
- **The authors: shared infrastructure helps.** "a common research infrastructure can significantly ease the burden of good practices for researchers, reduce duplicated effort massively, and increase confidence in evaluation scores" (§3.3). This is an argument for their own library, among others. ^v4

## Summary

The maintainers of EleutherAI's lm-evaluation-harness distil several years of experience into guidance on reproducible language-model evaluation. They frame the core difficulty as the "Key Problem": semantically equivalent answers can be phrased in many ways, and the best tools for judging equivalence are the models being evaluated. Practitioners respond by converting tasks to closed form (usually multiple choice), using model-based grading, or paying for human grading. Each has costs. Small, often unreported implementation details change scores substantially: prompt style, answer strings, micro versus macro averaging, few-shot selection. Their own case study shows swings of more than 20 points from prompt style alone, with the best style varying by model. Benchmarks also pass through a "game of telephone" as they are reimplemented. The paper recommends releasing code, prompts and outputs, reporting uncertainty, doing qualitative error analysis, and using shared harnesses. It describes how lm-eval implements these: configurable prompts, logged per-sample outputs, and bootstrap standard errors by default. The 2026 revision adds a section on incentives: developers present evaluations as advertisements, access constraints prevent independent checks, and leaderboard formats become optimisation targets.

The model examples (GPT-NeoX, Llama 2, Mixtral) are from 2023–24 and illustrate method, not current rankings. The paper is a natural companion to [[AI Agents That Matter]], which makes similar reproducibility points about agent benchmarks and cites this paper.

## Key numbers

- Mixtral-8x7B ARC-Challenge: 56.7% (cloze) vs 81.3% (MMLU-style), a 24.6-point gap (Table 1).
- GPT-NeoX-20B ARC-Easy: 72.4% (cloze) vs 26.5% (MMLU-style) (§4.1).
- lm-eval v0.4.2 used for all experiments (Appendix C.1).
- Compute: 8× A40 GPUs, under one day (Appendix E).

## Methods and limits

- This is mainly a practice-and-experience paper with one small experiment (Table 1), not a systematic study of how much each implementation choice matters.
- The ± values in Table 1 are question-sampling uncertainty only. As the authors note in §4.3, they do not cover prompt choice, grader error or run-to-run variation.
- The default-setting rule that model trainers' conventions come first (f5) is an institutional coordination choice. It can embed the practices of the most powerful developers into what becomes a de facto standard.
- The authors maintain the library they recommend.
- The v3 limitations appendix is truncated mid-sentence in the PDF ("Our work restricts its scope to worries that, and does not discuss issues such as measurement validity in great detail"), and it says measurement validity is largely out of scope.

