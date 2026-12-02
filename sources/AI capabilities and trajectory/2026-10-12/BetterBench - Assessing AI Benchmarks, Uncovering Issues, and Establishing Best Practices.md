---
type: source
kind: paper
title: "BetterBench: Assessing AI Benchmarks, Uncovering Issues, and Establishing Best Practices"
author: ["Reuel, Anka", "Hardy, Amelia", "Smith, Chandler", "Lamparth, Max", "Hardy, Malcolm", "Kochenderfer, Mykel J."]
issued: 2024-11-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.12990"
arxiv: "2411.12990"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# BetterBench: Assessing AI Benchmarks, Uncovering Issues, and Establishing Best Practices

**Provenance.**
- arXiv preprint v1 (20 November 2024). The PDF is headed "38th Conference on Neural Information Processing Systems (NeurIPS 2024) Track on Datasets and Benchmarks".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv PDF: the main text (§§1–10) and Appendices C, F, H and I. Not every Appendix J criterion was read, and the ratings were not reproduced.
- The living repository at betterbench.stanford.edu was not visited.
- The dot's draft marked this tier 1. It is set to tier 2 here.

**Who is behind it.**
- Reuel, A. Hardy, Lamparth, M. Hardy and Kochenderfer are at Stanford University, and Smith is at Northeastern University. Reuel and A. Hardy contributed equally.
- No acknowledgments, funding or competing-interest statement appears in the text read.
- The authors built the rubric they then apply, and they run the repository that publishes the scores. The paper also scores its own assessment against its own criteria (App. I.2), which is a self-check rather than outside validation.

## Facts

- Scope: "we develop an assessment framework considering 46 best practices across an AI benchmark’s lifecycle and evaluate 24 AI benchmarks against it" (Abstract). These are "16 foundation model (FM) and 8 non-FM benchmarks" (§1), chosen as "commonly used benchmarks" (§3, Step 4). Original study, 2024. ^f1
- Criteria sources: a literature review plus "unstructured interviews with representatives of all stakeholder groups, including 20+ policymakers, model developers, benchmark developers, model users, and AI researchers" (§3, Step 1). ^f2
- Rating procedure: "At least two authors independently reviewed each benchmark. They subsequently had to reach a consensus on the final score". A third reviewer was available but the case "did not occur" (§3, Step 4). Only developer-published material counts: "We do not consider third-party information that was not released by the benchmark developers themselves" (footnote 3). ^f3
- Scoring: each criterion gets 0, 5, 10 or 15 points (§3, Step 5; App. F). Within each stage, criteria are weighted equally: "We do not differentiate the importance of criteria or effort to address them within each lifecycle stage, weighting them equally in the average" (App. F). The usability score weights stages by their number of applicable criteria (App. F, Eq. 1). A mean of 10 or more is treated as "a reasonably good benchmark" (§3, Step 5). ^f4
- Statistics: "14 out of 24 benchmarks did not perform multiple evaluations of the same model or report statistical significance or uncertainty of results" (§7). ^f5
- Reproducibility: "17 out of 24 benchmarks do not provide easy-to-run scripts to replicate the results reported in the initial paper, and 4 out of 24 only provide scripts to replicate part of the results" (§7). ^f6
- Quality spread: "MMLU benchmark scored the lowest in our assessment (weighted average: 5.5), while GPQA scored significantly higher (weighted average: 11.0)" (§7). ^f7
- Scope limit: assessing construct validity "would presumably require in-depth analysis by domain experts in the respective fields, which is beyond the scope of this assessment" (§9). ^f8

## Views

- **Reuel, Hardy and colleagues: quality varies widely, and model developers report scores without flagging it.** They note that GPT-4, Claude 3 and Gemini launches report both MMLU and GPQA "without explicitly acknowledging their limitations or quality differences", and that this "may lead to incorrect conclusions about a model’s performance" (§7). ^v1
- **The authors: report variance across repeated runs.** Developers should "re-run their evaluation ... and report the mean and variance for these intra-model evaluations" so users can tell real differences from noise (§7). ^v2
- **The authors: the checklist is a floor, not a certificate.** Their assessment "only provides minimum quality assurances and is not sufficient to assess the suitability of a benchmark for a concrete use case" (§10). They also concede that criteria such as involving domain experts "may unequally impact researchers based on their access to resources and connections" (§10). ^v3
- **The authors on gaming:** equal weighting lets developers "game" the score with easy criteria. They argue that even then "the resulting benchmark will still be of higher quality than one not meeting any criteria" (§9). ^v4

## Summary

BetterBench is a rubric for judging how well an AI benchmark is designed, implemented, documented and maintained. It is not a test of whether a benchmark's items are correct.

The authors drew 46 criteria from the literature and from more than 20 stakeholder interviews. They kept only criteria that the benchmark developer controls and on which the authors and interviewees reached "a normative consensus". Two authors scored each of 24 well-known benchmarks (16 for foundation models, 8 for other AI) using only the developers' own materials.

The headline findings:
- Implementation scores were the lowest.
- Most benchmarks reported no uncertainty or repeated runs (14 of 24).
- Most lacked easy replication scripts (17 of 24, with 4 more partial).
- Widely used benchmarks scored very differently: MMLU 5.5 against GPQA 11.0.

The paper offers a checklist for developers and a living website of scores.

BetterBench is useful as a procurement and review checklist: ask for versioned artifacts, run-to-run variance, replication scripts, a scope statement and a feedback channel. It says nothing about whether a benchmark's tasks or answer keys are correct, or whether the benchmark measures the intended capability. The task-level audits in [[Berkeley Function Calling Leaderboard (BFCL) v4 - Benchmark review]] and [[Establishing Best Practices for Building Rigorous Agentic Benchmarks (2025)]] cover that ground. A high BetterBench score is compatible with a high item error rate.

## Key numbers

- 46 criteria; 24 benchmarks (16 FM, 8 non-FM) (Abstract; §1).
- 20+ unstructured stakeholder interviews (§3).
- 0/5/10/15 scale; a mean of 10 or more counts as reasonably good (§3; App. F).
- 14/24 benchmarks without repeated runs or uncertainty; 17/24 without easy replication scripts, plus 4/24 partial (§7).
- MMLU 5.5 vs GPQA 11.0 (§7).
- Build-status check implemented by 3/24 (§7).

## Methods and limits

- The 24 benchmarks were chosen as commonly used, not sampled, so the shares describe this set only (as of 2024). Many of these benchmarks have since changed.
- Scores depend on what developers published, not on what the benchmark actually does.
- Consensus between two authors is not an inter-rater reliability measure, and none is reported.
- Averaging lets strong documentation offset a missing core practice. A mean of 10 or more does not mean every criterion is met.
- Construct validity and item correctness are explicitly out of scope (§9).
