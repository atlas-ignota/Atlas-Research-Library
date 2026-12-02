---
type: source
kind: paper
title: "InFACT: Benchmarking LLM Explanations Against Institutional Reasoning for Deliberation-Aware Fact-Checking"
author: ["Hoefels, Diana Constantina"]
issued: 2026-05
publisher: "Proceedings of the Language Resources and Evaluation Conference"
link: "http://dx.doi.org/10.63317/5bp93rjt27hy"
doi: "10.63317/5bp93rjt27hy"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI dialogues against misinformation and conspiracy beliefs","Validity of AI behavioural and social evaluations"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# InFACT: Benchmarking LLM Explanations Against Institutional Reasoning for Deliberation-Aware Fact-Checking

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Bib verified 2026-10-12 (not retracted); the PDF footer names the venue as Proceedings of The 2nd Workshop on Language-driven Deliberation Technology (DELITE), pages 18–28, 16 May 2026. Fulltext check 2026-10-12: whole paper read; f1–f2 confirmed; f3–f4 added from §6 and Appendix A. Full text: InFACT - Institutional Explanation Alignment Is Not Truth - Full text.

**Who is behind it.** Independent researcher; institutional-verdict benchmark derived from factual.ro. Funding not checked.

## Facts

- Processed benchmark contains 788 instances after excluding one nonstandard verdict; its labels are institutional judgments. "institutional editorial judgements produced under a documented public verification procedure" (§3.1–3.2, p. 20). As of 2026-05-16; Original source's statement or analysis. [Source](https://aclanthology.org/2026.delite-1.3/). ^f1

- Default model inputs include claim and context while withholding reference reasoning. "not the gold institutional reasoning itself" (§5, p. 22). As of 2026-05-16; Original source's statement or analysis. [Source](https://aclanthology.org/2026.delite-1.3/). ^f2

- On the matched 174-instance pilot (the first 174 processed cases), GPT-4 Turbo had lower verdict accuracy than Qwen2.5-7B (0.218 vs 0.264) but higher ROUGE-L against the institutional conclusion (0.168 vs 0.030) and a lower nuance-collapse rate (0.311 vs 0.729). "GPT-4 Turbo attains lower verdict accuracy than Qwen2.5, but aligns much more closely with institutional reasoning and preserves nuanced verdict categories substantially better" (§6, Table 4, p. 24). As of 2026-05-16; Original source's statement or analysis. [Source](https://aclanthology.org/2026.delite-1.3/). ^f3

- Zero-shot open-weight LLMs reached 0.253–0.262 six-way accuracy on all 788 cases (Table 3, p. 23), below supervised 5-fold baselines such as Random Forest on claim text (0.419, Table 6) and SVM on claim, context and scope (0.460; Appendix A, p. 28). "the strongest verdict accuracy among the reference baselines is obtained by an SVM using claim, context, and verification scope" (§6, p. 23). As of 2026-05-16; Original source's statement or analysis. [Source](https://aclanthology.org/2026.delite-1.3/). ^f4

## Views

- Hoefels argues verdict accuracy and institutional explanation alignment measure distinct capabilities. Confidence is not quantified in the checked passages. ^v1

## Summary

InFACT measures resemblance to a fact-checking institution's documented reasoning. Editorial labels and overlap metrics should not become independent truth adjudication.

The paper builds a Romanian corpus from 789 published reports by factual.ro, a fact-checking site run by the NGO Funky Citizens, covering May 2016 to February 2025. Each record keeps the claim, its context, the verification scope, the long verification narrative and the editorial conclusion, plus the original verdict. After dropping one report with a one-off verdict label, the processed benchmark has 788 cases, with the eight editorial labels mapped into six classes (True, False, Mixed, Mostly True, Mostly False, Unverifiable). The author says plainly that these labels are institutional editorial judgements, not final ground truth.

The benchmark gives a model only the claim and its context and asks for a six-way verdict plus a 3–5 sentence explanation in Romanian. Explanations are scored by ROUGE-L against the institution's conclusion and verification text and by a keyword-based overlap of evidence categories (law, statistics, authority, source, time). A "nuance collapse rate" counts how often a model turns a nuanced gold verdict into plain True or False.

On the full corpus, three small open-weight models (Llama 3, Qwen2.5-7B, Mistral 7B) reach only about 25–26% accuracy, and none leads on every measure: Qwen2.5 has the best macro-F1 but collapses 70% of nuanced verdicts. On a 174-case pilot, GPT-4 Turbo has lower accuracy than Qwen2.5 but much higher overlap with the institutional conclusion and far less collapse. Supervised lexical and encoder baselines beat the zero-shot LLMs on accuracy, and adding the verification scope as input helps the lexical baseline.

The main claim is that verdict accuracy and alignment with institutional reasoning are separate capabilities, so judging AI fact-checkers on verdicts alone hides whether they keep calibrated, evidence-based judgements. The paper also flags a shortcut risk: some prominent claimants are rated false more than 80% of the time, so models may learn who spoke rather than what was said.

## Key numbers

- 788 processed cases (§3.2).
- 789 raw reports, 231 unique claimants, 2016-05-19 to 2025-02-18 (§3.2, p. 20; §3.4, p. 21).
- Verification narratives average 443.3 words against 37.9 words for claims (Table 2, p. 21).
- Full-corpus accuracy 0.262 (Llama 3), 0.261 (Qwen2.5), 0.253 (Mistral); nuance-collapse rate 0.282, 0.702, 0.391 (Table 3, p. 23).
- Matched 174-case pilot: GPT-4 Turbo accuracy 0.218, ROUGE-L vs conclusion 0.168, collapse 0.311; Qwen2.5-7B 0.264, 0.030, 0.729 (Table 4, p. 24).
- Best reference baseline accuracy 0.460 (SVM, claim + context + scope; Appendix A, p. 28).

## Methods and limits

Romanian single-institution corpus; gold institutional reasoning is withheld from model inputs. LLMs are prompted zero-shot; the three open-weight models are 7–8B scale, and GPT-4 Turbo is run only on the first 174 processed cases, not a random sample. The paper reports no repeated runs or significance tests for the LLM comparisons. ROUGE-L and the rule-based evidence overlap measure surface resemblance to one institution's text, not correctness; BERTScore is supported by the code but not reported. There are no claimant-disjoint or time-aware splits, so claimant shortcuts are not ruled out. Supervised baselines use stratified 5-fold cross-validation, so they are not directly comparable with zero-shot LLM scores. Table 3 prints the same evidence-overlap value for Llama 3 against conclusion and verification (0.603±0.406), possibly a typo. Single author; prompts are in the released repository, not the paper.

## Reading boundary and import check

Read abstract, metadata and selected PDF §§3.1–3.2, 5. Remaining model-score claims not audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12 (bib verified; not retracted); whole paper read in the fulltext pass.

## Versions and references

DOI record: [10.63317/5bp93rjt27hy](https://doi.org/10.63317/5bp93rjt27hy). Multiple editions were not assumed to have identical results.
