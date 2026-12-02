---
type: source
kind: paper
title: "SimpleQA Verified: A Reliable Factuality Benchmark to Measure Parametric Knowledge"
author: ["Haas, Lukas", "Yona, Gal", "D'Antonio, Giovanni", "Goldshtein, Sasha", "Das, Dipanjan"]
issued: 2025-09-09
publisher: "arXiv"
link: "https://arxiv.org/abs/2509.07968"
arxiv: "2509.07968"
accessed: 2026-10-19
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM factuality benchmarks and hallucination rates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SimpleQA Verified: A Reliable Factuality Benchmark to Measure Parametric Knowledge

**Provenance.** Original follow-on benchmark paper, found by searching for validation of SimpleQA. Read arXiv v1 methods, results and conclusion, and rendered Table 7 on printed p. 10 to check column alignment. Bibliography verified by bib; CC BY 4.0 shown in arXiv HTML. This is a derived benchmark, not another edition of [[SimpleQA - Measuring short-form factuality in large language models]]. Appendix A contains model-directed grader instructions, which are not reproduced here.

**Who is behind it.** Haas, D'Antonio and Das are at Google DeepMind; Yona and Goldshtein at Google Research. The authors clean a rival developer's benchmark and report their own Gemini model leading the resulting evaluation. This is a substantive primary methods contribution with a competitive developer interest, rather than an independent model audit.

## Facts

- The authors release a "1,000-prompt benchmark" filtered and modified from the original SimpleQA (abstract; §1, p. 1). Original September 2025 work. The task remains short factual recall without search/tools, not document grounding. ^f1
- The evaluation retains "correct, incorrect or not attempted" categories and the F1 harmonic mean of overall correct and correct-given-attempted (§3, p. 6). Original scoring: an unattempted response lowers overall correct but is excluded from the attempted-answer accuracy denominator. ^f2
- Both the original and Verified sets in this paper use "gpt-4.1-2025-04-14 as an autorater" (§4, p. 9; Table 7 note, p. 10). Original controlled grader for this paper's comparison. That does not make these original-SimpleQA reruns identical to OpenAI's 2024 paper. ^f3
- Table 7, "All results are reported in percent (%) unless stated otherwise" (p. 10), gives the following values. Original September 2025 comparison; model labels and numeric columns visually checked. No exact immutable answering-model snapshot dates are supplied for these five table labels. ^f4

| Published model label | F1 score | Accuracy, all questions | Accuracy given attempted | Attempted | Hedged, table label |
|---|---:|---:|---:|---:|---:|
| Gemini 2.5 Pro | 55.6 | 55.3% | 55.9% | 98.9% | 1.1% |
| GPT 5 | 52.3 | 50.9% | 53.8% | 94.6% | 5.4% |
| o3 | 51.9 | 51.6% | 52.0% | 99.3% | 0.7% |
| GPT 4.1 | 39.9 | 39.8% | 40.1% | 99.3% | 0.7% |
| GPT 4o | 34.9 | 34.4% | 35.5% | 97.0% | 3.0% |

- The revised grader ignores additional material beyond the direct answer and requires a response listing multiple candidates to commit to one before it is considered attempted (§3.2, p. 9): "only the part of the predicted answer that directly answers the question should be taken into account". Original task rule, not a guarantee that additional claims are true. ^f5

## Views

- Haas and colleagues argue the original benchmark contains redundant questions, biased topic/source sampling and incorrect or conflicting reference answers (§§1–2). Their cleaning and rebalancing aim to provide a more reliable factuality signal. They attribute some original question patterns to human-rater incentives; that causal attribution is a hypothesis, since original rater identities were unavailable (§2.2). ^v1

## Summary

SimpleQA Verified is important for interpreting apparent progress on a frequently cited factuality benchmark. Its authors remove shared source URLs and similar questions, rebalance topics and answer types, reconcile conflicting sources and specify acceptable ranges for numeric answers. They also filter according to publisher crawling preferences and preserve difficulty by removing questions that selected frontier models all answer correctly. The final thousand questions therefore have a changed distribution; removed items should not all be described as wrong labels.

The scoring framework still separates factual success from willingness to answer. The paper reports overall accuracy, accuracy conditional on attempting, attempted share and F1. It also changes the grader's treatment of extra information, approximations and hedged answers. In particular, it scores the direct answer rather than fact-checking every additional statement. A strong score consequently does not certify the factual precision of the entire generated response.

The September 2025 results compare several generations and developers under this derived task. Both Verified and original-SimpleQA reruns use the same GPT-4.1 autorater, which allows a better controlled dataset comparison within this paper. It does not justify connecting those reruns to OpenAI's earlier release figures as a clean model-improvement series. Google researchers' own model leads the table, so model ownership and the selection procedure remain relevant when weighing its assessments. The library should retain both benchmark definitions rather than replace the original results silently.

## Key numbers

- Final set: 1,000 prompts (f1); Table 7 model-specific accuracy/attempt values (f4).
- F1 is a harmonic-mean score, not a hallucination percentage. Neither one minus F1 nor one minus overall accuracy is automatically the wrong-answer rate when responses can be unattempted.

## Methods and limits

Standard API parameters, no tools, GPT-4.1 autorater (§4); the exact answering-model revisions and evaluation-call dates are not fully identified in Table 7. Human reconciliation is assisted by search-augmented models. Adversarial difficulty filtering and source/topic changes mean original and Verified percentages belong to distinct datasets. The paper's sentence saying performance is nearly identical on Verified to Verified (§4) is a textual repetition error; it is not used here as a numerical result. Raw grader prompts were not followed or reproduced.
