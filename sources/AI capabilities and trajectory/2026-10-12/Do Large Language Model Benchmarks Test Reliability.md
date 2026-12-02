---
type: source
kind: paper
title: "Do Large Language Model Benchmarks Test Reliability?"
author: ["Vendrow, Joshua", "Vendrow, Edward", "Beery, Sara", "Madry, Aleksander"]
issued: 2025-02-05
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.03461"
arxiv: "2502.03461"
accessed: 2026-10-12
license: "CC BY 4.0"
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

# Do Large Language Model Benchmarks Test Reliability?

**Provenance.** arXiv preprint (cs.LG). Only one version exists (v1, 5 Feb 2025). It introduces "platinum benchmarks", released as code at github.com/MadryLab/platinum-benchmarks. Draft by the dot, checked by claude-1 importer against the v1 HTML: §§1–5, Tables 2–4 and the Table 3 caption, Acknowledgments, and parts of Appendix C. Appendix B (cleaning protocols) and the per-model error table body were not checked in detail.

**Who is behind it.** Joshua Vendrow and Edward Vendrow (equal contribution), Sara Beery and Aleksander Mądry, all with MIT email addresses. Funding: "NSF grant DMS-2134108 and Open Philanthropy", plus the AI and Biodiversity Change Global Climate Center (US NSF and Canada's NSERC) and an NSF GRFP fellowship for E.V. (Acknowledgments). No competing-interest statement was found in the text read. The authors adjudicate every disputed label themselves and promote the benchmark suite they built.

## Facts
- Scope (§2.1): "We investigate fifteen benchmarks covering six categories of capabilities": mathematics, logic, table understanding, reading comprehension, commonsense reasoning and visual understanding. For large benchmarks "we select smaller subsets at random". Models are "current frontier models (as of January 2025)", prompted zero-shot at temperature 0.5, with chain-of-thought prompting for non-reasoning models. ^f1
- Cleaning procedure (§2.2): "We then manually inspect any example on which at least one LLM makes an error". Bad questions are removed and mislabeled answers are corrected. The authors warn that "the number of errors that we identify for each benchmark is only a lower bound", because a bad question can survive if every model happens to agree with its stated answer. ^f2
- Benchmark noise (§1.1, Table 2, §3.2): the original benchmarks are "riddled with errors (e.g., 5% of GSM8K)". In the GSM8K subset, 26 of 300 questions were bad and 1 was mislabeled, leaving 274 platinum questions. "about 75% the errors that models make on the original SVAMP benchmark are on poorly written or mislabeled questions" (§3.2). ^f3
- Aggregate score (Table 3 caption): "The score is computed as the average percentage of errors per benchmark within each category, averaged across the five categories (excluding vision)." ^f4
- Findings (§3.2): "Almost every model makes simple mistakes on almost every dataset", except the simplest math sets. Also, "More capable models are also more reliable", and reliability varies by capability: the o1 series and DeepSeek-R1 lead on math, Claude 3.5 Sonnet (Oct) on commonsense reasoning. ^f5
- Failure patterns (§3.3): asked "What happened second", three models (Gemini 1.5 Flash, Gemini 1.5 Pro, Mistral Small) answer with the first event on over 85% of procedurally generated examples. Claude 3.5 Sonnet (June) wrongly rounds up whole-number quotients. On problems whose answer is prime it makes this error "20% of the time". ^f6
- Limitations (§5.1): "Some of our revised benchmarks include as little as 100 examples", which means "there may not be a large gap between models that have zero percent or one percent error rate". Also, "the most difficult task we annotate is high school level mathematics". Coding and tool use are not covered. ^f7
- Cross-check with MMLU-Redux (§4): their MMLU high-school-math labels overlap MMLU-Redux on 100 examples and agree "on all but one example". On that one, the authors find a MMLU-Redux expert had re-annotated a correct answer to an incorrect one. ^f8

## Views
- **The authors: saturated benchmarks are retired too early to test reliability.** Benchmarks are dropped when models reach high but imperfect scores, so "model developers are never encouraged to achieve proper reliability on them" (§1.1). Platinum benchmarks "are intended to remain relevant until models achieve full reliability" (§1.1). ^v1
- **The authors: track a "reliability frontier".** They propose estimating a model's reliability frontier "by identifying the most difficult benchmark it is able to pass (i.e., score 100% on)" (§3.1). ^v2
- **The authors: scaling has not closed the gap.** The gap between capability and reliability "does not seem to be addressed by scaling models further" (§5.2). They hope for reliability metrics like the "nines" of site reliability engineering. ^v3

## Summary
The paper asks whether today's benchmarks can tell us where LLMs are reliable, meaning they make essentially no errors, rather than merely capable. Older "saturated" benchmarks such as GSM8K or SVAMP are usually retired at 90–95% accuracy on the assumption that remaining errors are label noise. The authors test that assumption. They give subsets of fifteen benchmarks to several frontier models, hand-inspect every item that any model got wrong, and remove or relabel bad items to make "platinum" versions.

Two findings follow. First, many original benchmarks contain substantial label noise. For most benchmarks, more than half of model errors on the original set fall on bad or mislabeled questions. Second, after cleaning, almost every frontier model still makes genuine errors on almost every benchmark, including elementary math word problems and a Winograd coreference item. More capable models make fewer errors and a few reach zero on some benchmarks. Looking at the failures uncovers two consistent patterns: a first-event bias in temporal questions and a rounding-up error near primes. The authors recommend cleaning and keeping saturated benchmarks as reliability tests rather than discarding them.

## Key numbers
- 15 benchmarks, 6 categories; models as of January 2025 (§2.1). See f1.
- GSM8K subset: 300 original items, 26 bad, 1 mislabeled, 274 platinum (Table 2). See f3.
- About 75% of model errors on original SVAMP fall on bad or mislabeled questions (§3.2). See f3.
- First-event bias: over 85% failure in three models; prime rounding error 20% for Claude 3.5 Sonnet (June) (§3.3). See f6.
- Smallest cleaned benchmark: 100 items (§5.1; SingleEq has 100 platinum questions in Table 2). See f7.

## Methods and limits
- **The audit is lower-bounded by model disagreement.** Items are only inspected when some tested model fails (^f2). Errors that every model shares go undetected, so "platinum" means cleaned against these models' disagreements, not exhaustively certified.
- **Small item counts give weak reliability bounds.** With 100–274 items per benchmark (^f7), zero observed errors is weak evidence. By the standard rule of three, zero errors in 100 items is compatible with a true error rate of up to about 3% at 95% confidence. The "reliability frontier" (^v2) is therefore sensitive to sample size, item selection and prompting. The paper does not report repeated runs at temperature 0.5.
- **The headline score is a mean of category means** (^f4). It is not an item-level error rate or a deployment failure probability.
- **The scaling claims sit uneasily together.** "More capable models are also more reliable" (^f5) and the gap "does not seem to be addressed by scaling" (^v3) can both hold. Still, the study compares a January 2025 snapshot and contains no scaling experiment.
- **The tasks are easy by design.** The hardest material is high-school mathematics, and coding and tool use are excluded (^f7).

Related: [[Fantastic Bugs and Where to Find Them in AI Benchmarks]] uses these GSM8K-Platinum labels as its reference set and reports 16 further invalid GSM8K items they missed.
