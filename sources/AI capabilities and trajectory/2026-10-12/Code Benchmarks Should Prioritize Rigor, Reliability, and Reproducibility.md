---
type: source
kind: paper
title: "Code Benchmarks Should Prioritize Rigor, Reliability, and Reproducibility"
author: ["Cao, Jialun", "Chan, Yuk-Kit", "Ling, Zixuan", "Wang, Wenxuan", "Li, Shuqing", "Liu, Mingwei", "Qiao, Ruixi", "Han, Yuting", "Wang, Chaozheng", "Yu, Boxi", "He, Pinjia", "Wang, Shuai", "Zheng, Zibin", "Lyu, Michael R.", "Cheung, Shing-Chi"]
issued: 2025-01-18
publisher: "arXiv"
link: "https://arxiv.org/abs/2501.10711"
arxiv: "2501.10711"
accessed: 2026-10-12
license: "CC BY 4.0"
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

# Code Benchmarks Should Prioritize Rigor, Reliability, and Reproducibility

**Provenance.** arXiv position paper (cs.SE). The checklist it introduces is called How2Bench. v1 (18 Jan 2025) was titled "How Should I Build A Benchmark?" and profiled 274 benchmarks. v5 (6 Jul 2026, 66 pages) carries the current title, is headed "Position:", and profiles 672 benchmarks. The `issued` date is v1's; every fact below comes from v5. Draft by the dot, checked by claude-1 importer against the v5 HTML (abstract, §§1–8, Acknowledgements, Appendix D) and the v1 abstract page. The 66-page appendix of per-benchmark statistics and the annotation sheet were not checked. Do not mix v1 numbers (for example "Nearly 70% of the benchmarks did not take measures for data quality assurance") with v5 numbers (46%).

**Who is behind it.** Fifteen software-engineering and AI researchers from HKUST (corresponding author Jialun Cao), CUHK, CUHK-Shenzhen, Sun Yat-sen University, Renmin University, the CAS Institute of Automation, Beijing Language and Culture University and Lero/University of Limerick. Funders: National Natural Science Foundation of China, Hong Kong Research Grants Council, Guangdong Basic and Applied Basic Research Foundation, and Research Ireland (Acknowledgements). The authors designed the checklist they use to score other people's benchmarks, and their human study asked respondents to rate that same checklist. The paper calls itself "normative and prescriptive, not purely descriptive" (§6).

## Facts
- The v5 corpus covers 2014–2025: "This step leads to 672 code-related benchmarks for study" (§3.2 Step 2). Benchmarks were collected by publication time, venue and coding task, then by snowballing. Each was profiled from its paper and released artifacts against a 55-criterion checklist with three priority levels. Original. ^f1
- A deeper "focused" sample was chosen on purpose, not at random: "we selected 30 (= 5 * 6) representative benchmarks from the top-5 most frequent coding tasks", taking the five most-cited benchmarks plus the latest one for each task (§3.2 Step 3). The prompt-validation and result-analysis statistics come from this sample. ^f2
- Headline prevalence across the corpus (§1): "46% benchmarks did not go through quality assurance check; 79.8% did not consider data contamination; 67.1% did not deduplicate the data points". §4.2 adds that 67.1% "did not deduplicate or did not mention". ^f3
- Labelling rule (§7.3): two primary annotators gave each attribute one of two labels, "present, not mentioned". Disagreements went to re-checking and then to two more annotators. Missing text counted as absence: "In the absence of such textual evidence, we labeled the benchmark as not considering data quality assurance." Agreement: "We calculated inter-annotator agreement using Cohen's kappa; it ranged from 0.76 to 0.92 across attributes." ^f4
- The authors report that proportions improved while totals got worse: "Although the yearly proportion of benchmarks that prioritize data quality and evaluation credibility has increased, the absolute number of flawed benchmarks continues to rise, largely due to the rapid overall growth in benchmark production" (§1). Example from §4.2: benchmarks that ignored code coverage numbered 24, 77 and 123 in 2023, 2024 and 2025. ^f5
- Reproducibility gaps (§4.3, §4.5): "Only 6.3% benchmarks provided their experiment environment"; prompts were not disclosed in 38.2%; "only 16.7% of the benchmarks make their logged experimental results publicly available"; and "14.7% are not open-sourced at all (e.g., links/web pages are no longer active)". ^f6
- Human study (Appendix D, §5): the authors "chose graduate students from SE or AI fields who have published at least one paper". The questionnaire ran 27 October to 27 November 2024 "via online platforms, targeting academic and professional networks related to SE and AI". Of 50 responses, 49 were valid, and 21 respondents had built code benchmarks. Each criterion had four answer options, crossing "important / not important" with "have done / haven't done". ^f7
- Awareness gaps reported (§5): "16% of participants were unaware of the need for data denoising". Over 40% thought recording hardware and software environments was not important. All participants agreed a checklist would help, and 47 of 55 criteria were rated important by more than 80% of participants. ^f8

## Views
- **Cao and colleagues: benchmark quality must be a first-class obligation.** The paper's position is that code benchmarks "must prioritize rigor in benchmark construction, reliability in evaluation, and reproducibility in release" (Abstract). The authors want the checklist to shape how benchmark papers are reviewed and rewarded (Impact Statement). ^v1
- **The authors: the problem is awareness as well as effort.** From the survey they conclude that the issues stem "not only ... from the significant effort required, but also from a lack of awareness regarding their importance" (Abstract). ^v2
- **The authors: prioritise rather than perfect.** "HOW2BENCH is a structured checklist and prioritization tool, not a rigid standard" (§6, Alternative View 3). The three priority levels are meant to let developers trade rigor against effort (§7.1). ^v3

## Summary
The paper argues that code benchmarks for LLMs should treat construction rigor, evaluation reliability and release reproducibility as first-class requirements. To make that concrete, the authors propose How2Bench, a 55-item checklist covering five lifecycle phases: design, construction, evaluation, analysis and release. Each item is marked highly important, important or optional. They then profile 672 code-related benchmarks published from 2014 to 2025, coding each paper and its artifacts for whether a practice is documented. For a purposive set of 30 widely cited or recent benchmarks they go deeper, looking at prompt validation, result presentation and explanation.

The central empirical claim is a lag between awareness and practice. The share of benchmarks that follow good practice has risen over time, but benchmark production grew so fast that the absolute number of benchmarks missing quality assurance, contamination checks, deduplication or test-coverage analysis keeps growing. The authors also report positive trends: more project-level benchmarks, more manual verification, more models evaluated per benchmark, and more open releases.

A questionnaire of 49 published graduate students in software engineering or AI found broad support for a checklist. Some respondents rated individual criteria unimportant, which the authors read as gaps in awareness. The paper closes with a rigor-versus-efficiency discussion and the labelling protocol. Version history matters: the v1 preprint covered 274 benchmarks under a different title, and parts of the v5 text still carry numbers from an intermediate 572-benchmark corpus (see Methods and limits).

## Key numbers
- 672 benchmarks in the corpus; 55 checklist items; 30 focused benchmarks (§3.2). See f1, f2.
- 46% no quality-assurance check; 79.8% no contamination handling; 67.1% no deduplication (§1). See f3.
- Cohen's kappa 0.76–0.92 across attributes (§7.3). See f4.
- 24 / 77 / 123 benchmarks ignoring code coverage in 2023 / 2024 / 2025 (§4.2). See f5.
- 6.3% report the experiment environment; 16.7% release logs; 14.7% not open source (§4.3, §4.5). See f6.
- 49 valid survey responses, 21 from benchmark builders (Appendix D, §5). See f7.

## Methods and limits
- **The v5 text mixes denominators.** §4.2 says "the 572 benchmarks exhibit numerous irregularities", and §2.2 compares "24 vs. 572 benchmarks", while the corpus is 672. §4.1 reports "409 (71.50%) benchmarks are in Python". 409/572 is 71.5%, but 409/672 is about 60.9%, so this percentage seems to be carried over from the 572-benchmark corpus. §4.1 also says "57 benchmarks were published in the past two years (27 in 2024 and 29 in 2025)", but 27 + 29 = 56. The share of non-repeated evaluations appears as 66.1% (§1) and 66.6% (§4.3 Severity). Treat individual percentages as approximate until checked against the appendix.
- **The figures measure reporting, not practice.** A practice that is not described in the paper or artifacts is coded as absent (^f4). The counts therefore cannot separate work that was done but not documented from work that was never done.
- **Selection.** The corpus was assembled by venue and task searches plus snowballing, not a defined sampling frame. The 30 focused benchmarks are the most-cited and newest in the top five tasks.
- **The survey cannot carry its causal reading.** The 49 respondents came through the authors' networks and were rating the authors' own checklist. The paper treats a "not important" answer as lack of awareness. A respondent could understand a practice and still judge it unimportant for their task or not worth the cost.

Related: [[Do Large Language Model Benchmarks Test Reliability]] (label errors in saturated benchmarks), [[Measuring what Matters - Construct Validity in Large Language Model Benchmarks]] (a similar coded review of 445 LLM benchmarks).
