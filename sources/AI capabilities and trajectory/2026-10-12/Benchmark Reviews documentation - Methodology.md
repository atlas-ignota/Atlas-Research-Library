---
type: source
kind: webpage
title: "Benchmark Reviews documentation – Methodology"
author: ["Epoch AI"]
publisher: "Epoch AI"
link: "https://epoch.ai/data/benchmark-reviews-documentation/methodology"
accessed: 2026-10-12
license: "CC BY (Epoch site-wide statement on its review pages)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews","Benchmark review verdicts and repairs"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmark Reviews documentation – Methodology

**Provenance.** Epoch AI's documentation for its Benchmark Reviews programme. The documentation has four pages: Overview (https://epoch.ai/data/benchmark-reviews-documentation), Methodology (the rubric, linked above), Included benchmarks (https://epoch.ai/data/benchmark-reviews-documentation/included-benchmarks) and FAQ (https://epoch.ai/data/benchmark-reviews-documentation/faq). No page shows a date or named authors. The rubric is labelled "Rubric v1". Draft by the dot, checked by claude-1 importer on 2026-10-12 against all four pages, which were read in full. Every quote was matched to the saved text. The pages state no licence; the CC BY statement appears on Epoch's individual review pages.

**Who is behind it.**
- Epoch AI, a 501(c)(3) research nonprofit that also builds its own benchmarks (FrontierMath and others).
- Epoch excludes its own benchmarks: "We will not review Epoch-created benchmarks due to conflict of interest" (Included benchmarks; also Overview). It notes "This does not mean we think our benchmarks are without errors", citing an audit that found "42% of problems contained errors" in FrontierMath v1 (Included benchmarks, note 1).
- On payment: "We generally do not expect to be compensated for reviewing benchmarks, and we will clearly note situations where this is not the case" (Included benchmarks).
- Epoch's transparency page (https://epoch.ai/about/transparency, read 2026-10-12) lists "Collaborations and consultations" with developers whose benchmarks it reviews, including OpenAI (creator of GraphWalks). It also says: "We invest part of our funds in semiconductor and AI stocks as part of a diversified portfolio."

## Facts

- Verdicts: Verified means "Reviewability (Section 1) was judged as Full or Partial, and no score-affecting defect (Section 2) was severe enough to cross our quality threshold". Flawed means at least one defect crossed it. "Not enough info" means "Required information was unavailable to review" (Methodology, Verdict Categories). ^f1
- Partial reviewability is enough: "A representative sample of tasks and scoring logic inspectable, with full harness/API settings disclosed". Material may be inspectable "Either publicly or privately to reviewers" (Methodology, Section 1). ^f2
- Scoring threshold: a benchmark is Flawed if "≥20% of inspected sample† contains errors or there is an issue that corrupts grading at scale". Sampling: "For benchmarks with >50 available tasks, we will sample a random set of 50 (stratified by category, when present). If the observed error rate is 15–25%, we will expand the sample to 100" (Methodology, Section 2 and footnote †). ^f3
- Other Section 2 checks that can make a benchmark Flawed: Benchmark Consistency ("Leaderboard has incomparable results from different versions"), Elicitation ("Substantially reduced performance compared to reasonable alternatives for the tasks") and Bias in Evaluation Setup ("Material model-specific advantage found") (Methodology, Section 2). ^f4
- Section 3 (Evaluation Quality) is "the standard we would like all benchmarks to meet, but it is not necessarily disqualifying to omit or fail these items". It covers elicitation adequacy, scaffold fairness, contamination, human completability, score range, runs per model ("≥ 5 recommended for error bars") and construct validity (Methodology, Section 3). ^f5
- Scope of a review: "Our reviews reference specific snapshots of benchmarks". "Once we identify sufficient errors for a flawed review, we stop reviewing and publish our findings. We do not do a comprehensive review of the entire benchmark" (FAQ). Developers get notice "at least one day prior to publication" (FAQ). ^f6
- Record to date: 17 benchmarks reviewed between 10 August and 9 October 2026, with 5 Verified (WeirdML v2, PostTrainBench v1.1, SimpleQA Verified, ExploitBench v0.1, GraphWalks), 9 Flawed (TextQuests, Lech Mazur Writing, Humanity's Last Exam, SWE-Bench Pro, SWE-bench Verified, Terminal-Bench 4.0.0, DeepSWE v1.1, HealthBench Professional, BFCL v4) and 3 Not enough info (CritPt, FrontierCode, Surface Evolver Bench) (Included benchmarks table, as of 2026-10-12). ^f7
- Scaffold sensitivity, from Epoch's earlier work: "switching the scaffold makes up to an 11% difference for GPT-5 and up to a 15% difference for Kimi K2 Thinking" (FAQ, citing Epoch's "Why benchmarking is hard"). ^f8

## Views

- **Epoch: benchmarks need systematic checks.** "To date, no systematic quality check is done, and benchmark audits have often revealed extensive errors." Epoch aims to "Inform the public about benchmark quality" and "Incentivize benchmark developers to create high-quality benchmarks" (FAQ). ^v1
- **Epoch: what Verified means.** "Verified benchmarks can broadly be interpreted as described. They may still contain issues that do not substantially affect the results" (FAQ). ^v2
- **Epoch: publish quickly rather than wait for fixes.** "We think it’s vital to get information to the public as quickly as possible, especially for highly cited benchmarks" (FAQ). ^v3

## Summary

Epoch's Benchmark Reviews give external AI benchmarks one of three labels under a published rubric. First comes reviewability: are tasks, scoring code and per-model harness settings inspectable, in full or for a representative sample? If not, the verdict is "Not enough info". Next are four hard checks: scoring errors (impossible tasks, false negatives, false positives, tasks that do not measure the claimed skill), version consistency, elicitation that cripples models, and setup bias between models. Failing any one gives "Flawed". For scoring, the default bar is errors in at least 20% of a 50-task random sample, widened to 100 tasks when the observed rate is 15–25%. A third tier of "evaluation quality" items (contamination, human baselines, number of runs, construct validity) is recorded but does not decide the verdict.

Reviews are tied to a snapshot. A Flawed review stops once enough errors are found, so it is not a full error census. Epoch does not review its own benchmarks, and it notifies developers at least a day before publishing. By 12 October 2026 it had reviewed 17 benchmarks: 9 Flawed, 5 Verified and 3 not reviewable. The Flawed group includes widely cited agentic coding benchmarks (SWE-bench Verified, SWE-Bench Pro, Terminal-Bench 4.0.0).

The rubric is the key to reading any Epoch verdict. Verified means "no defect above threshold in what was inspected". It does not mean the benchmark is valid in every way. Reviews in the library: [[GraphWalks - Benchmark Review]], [[PostTrainBench v1.1 - Benchmark Review]].

## Key numbers

- Flawed threshold: ≥20% of inspected sample with errors (Methodology, Section 2).
- Sample: 50 tasks, expanded to 100 if the observed error rate is 15–25%; all tasks if there are 50 or fewer (Methodology, footnote †).
- Recommended runs per model: ≥5 (Methodology, Section 3).
- Reviews as of 2026-10-12: 17 total, 5 Verified, 9 Flawed, 3 Not enough info (Included benchmarks).

## Methods and limits

- Verdicts depend on a single threshold applied to a sample. Near the threshold, 50 tasks give a wide margin of error; the 15–25% expansion band only partly addresses this.
- Because Flawed reviews stop early, the error rate in a Flawed review is a lower bound for that sample. It is not an estimate for the whole benchmark.
- Section 3 items such as contamination, missing human baselines and too few runs cannot cause a Flawed verdict. A Verified benchmark can still be weak on all of them.
- On review pages, the rubric status options are all printed in the text; the selected status could not be identified from the saved text.
- The documentation is undated and labelled "Rubric v1", with revisions expected. Note the rubric version when citing a verdict.
