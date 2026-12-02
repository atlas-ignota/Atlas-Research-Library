---
type: source
kind: paper
title: "Fantastic Bugs and Where to Find Them in AI Benchmarks"
author: ["Truong, Sang", "Tu, Yuheng", "Hardy, Michael", "Reuel, Anka", "Tang, Zeyu", "Burapacheep, Jirayu", "Perera, Jonathan", "Uwakwe, Chibuike", "Domingue, Ben", "Haber, Nick", "Koyejo, Sanmi"]
issued: 2025-11-20
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.16842"
arxiv: "2511.16842"
accessed: 2026-10-12
license: "arXiv.org perpetual non-exclusive license"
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

# Fantastic Bugs and Where to Find Them in AI Benchmarks

**Provenance.** arXiv preprint (cs.AI). Only one version exists (v1, 20 Nov 2025). Code is at github.com/sangttruong/fantastic-bugs and data at huggingface.co/datasets/stair-lab/fantastic-bugs. Draft by the dot, checked by claude-1 importer against the v1 HTML: §§1–5, Table 1 and Acknowledgement. Appendices B–D and the code were not checked.

**Who is behind it.** Stanford University researchers: Sang T. Truong, Yuheng Tu and Michael Hardy (equal contribution), advised by Benjamin W. Domingue (education measurement), Nick Haber and Sanmi Koyejo. Funding (Acknowledgement): Koyejo acknowledges "NSF 2046795 and 2205329, IES R305C240046, ARPA-H, the MacArthur Foundation, Schmidt Sciences, HAI, OpenAI, Microsoft, and Google". Haber acknowledges the National AI Institute for Exceptional Education (IES/NSF). The model responses come from Stanford's HELM leaderboard. The authors promote their own auditing framework. One benchmark (AIR-Bench) was reviewed by one of its own original authors (§4.2).

## Facts
- Core assumption (Abstract, §3): the method starts from "a core assumption commonly used in AI evaluations that the mean score sufficiently summarizes model performance". The authors show that if the sum score is sufficient, the Rasch model follows, so inter-item (tetrachoric) and item-total correlations should be non-negative. Items whose statistics fall outside the expected range are flagged for expert review. ^f1
- Data (§4, Table 1): binary responses from the HELM leaderboard for nine benchmarks, for example GSM8K (90 LLMs, 997 items), MedQA (91, 998), AIR-Bench (41, 5,693) and ThaiExam (40, 560). "Our experiment takes one minute to run for a single benchmark with around 1,000 questions." ^f2
- GSM8K test (§4.1): GSM8K-Platinum annotations from Vendrow et al. "label 88 out of 997 questions as invalid". The authors' methods beat two baselines on sensitivity, but "No single method uncovers all invalid questions" (Figure 1 caption). The Platinum labels "should not be treated as ground truth but rather as a biased subset of all invalid questions". ^f3
- Expert review (§4.2, Figure 1 right): tetrachoric correlation flags 50 questions per benchmark for review, "For each benchmark, we report precision@50". The best result is that "up to 84% of the flagged questions exhibit substantive flaws". In the figure "2% corresponds to one question", so 84% is 42 of 50. ^f4
- Who reviewed (§4.2): ThaiExam by "a native Thai-speaking expert"; MedQA and the two medical MMLU subsets by "two licensed medical professionals"; GSM8K and MMLU high-school math by "an experienced psychologist specializing in mathematics assessment"; "AIR-Bench was examined by one of its original authors"; OpenBookQA and five MMLU subjects "verified using publicly available resources, such as Wikipedia". ^f5
- Bug types found (§4.2): on GSM8K, "the expert uncovered 16 additional invalid questions that prior revisions (Vendrow et al., 2025) had not detected". Problems include answer keys that treat exponential processes as linear, and a grader that does not match "15.0" to "15" or "$7.00" to "$7". ^f6
- LLM first pass (§4.3): prompting "ChatGPT O1" on the first 100 GSM8K questions, which "exhibits severe grading issues in HELM". Human inspection found about 30% invalid, of which 93.3% were grading issues. The LLM "identified invalid questions with 98% precision". ^f7
- Diversity of test-takers (§4.1): Precision@50 rises with the number and diversity of LLMs (by organisation, size and release date). The authors recommend "LLMs from at least ten organizations", "60 to 80 LLMs and large LLMs", and refreshing the pool quarterly. ^f8

## Views
- **Truong and colleagues: audit continuously, using test-taker behaviour.** "benchmark quality cannot be assumed based on domain expertise alone; it must be inferred from test-taker behavior" (§5). They want a shift "from 'publish-and-forget' to continuous stewardship" and recommend benchmark developers run the framework before release. ^v1
- **The authors on limits.** "statistical anomalies may not align perfectly with human judgments of invalid questions", for example cultural ambiguity. Content and consequential validity "remain unaddressed" (§5). Under a multidimensional model, negative inter-item correlation can arise from legitimately different skill loadings: "The utility of these statistics for benchmark revision ultimately depends on the validity of the assumptions" (§3). ^v2

## Summary
The paper turns a habit of AI evaluation, reporting a single mean score, into a testable measurement assumption. If the mean score is a sufficient summary of ability, item responses should follow a Rasch model, and every item should correlate non-negatively with the others and with the total score. Items that violate this are candidates for being broken. Using HELM response matrices for nine benchmarks (40–91 models each), the authors rank items by anomaly score and send the top 50 to domain reviewers.

Reviewers confirmed real flaws in up to 84% of flagged items on the best benchmark. The flaws include ambiguous questions, wrong answer keys, missing referents, culturally loaded items in a Thai exam, OCR errors, and, frequently, grading problems where a correct answer in a different format is marked wrong. On GSM8K the method found 16 invalid items that the earlier Platinum cleaning had missed. Detection improves with more, and more varied, models. An LLM first pass (o1) on 100 GSM8K items flagged invalid items with 98% precision, mostly HELM grading failures, which the authors present as a way to cut expert time. They frame the result as a triage tool for expert review, not an automatic filter.

## Key numbers
- 9 benchmarks; 40–91 LLMs per benchmark (Table 1). See f2.
- GSM8K reference: 88 of 997 items invalid per GSM8K-Platinum (§4.1). See f3.
- Precision@50 up to 84%, i.e. 42 of 50 (§4.2, Figure 1). See f4.
- 16 additional invalid GSM8K items (§4.2). See f6.
- LLM first pass: about 30% of 100 GSM8K items invalid (93.3% grading issues); 98% precision (§4.3). See f7.

## Methods and limits
- **Precision@50 is yield in a short list.** It is not prevalence, recall or an average across benchmarks (^f4). The 84% figure is the best benchmark, not a typical one.
- **The sensitivity reference is incomplete.** GSM8K sensitivity is measured against a reference set the authors themselves call biased and incomplete (^f3). Recall against the full set of invalid items is unknown.
- **The LLM-judge test is narrow.** It covers only the first 100 items of one saturated benchmark where almost all problems were grading-format errors (^f7). No recall figure for the judge was found in the main text.
- **A single, sometimes interested reviewer per benchmark.** Each benchmark had one reviewer or reviewer pair (^f5), and AIR-Bench's reviewer is one of its authors. No inter-reviewer agreement is reported in the main text.
- **A flag is not a verdict.** The method assumes unidimensionality (^f1). Items measuring a legitimate second skill, or answered alike by closely related model families, can be flagged without being invalid, and errors that all models share can go unflagged (^v2).
