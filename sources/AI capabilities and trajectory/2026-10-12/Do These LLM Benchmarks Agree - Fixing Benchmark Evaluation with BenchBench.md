---
type: source
kind: paper
title: "Do These LLM Benchmarks Agree? Fixing Benchmark Evaluation with BenchBench"
author: ["Perlitz, Yotam", "Gera, Ariel", "Arviv, Ofir", "Yehudai, Asaf", "Bandel, Elron", "Shnarch, Eyal", "Shmueli-Scheuer, Michal", "Choshen, Leshem"]
issued: 2024-07-18
publisher: "arXiv"
link: "https://arxiv.org/abs/2407.13696"
arxiv: "2407.13696"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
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

# Do These LLM Benchmarks Agree? Fixing Benchmark Evaluation with BenchBench

**Provenance.** arXiv preprint (cs.CL). v1 was posted 18 Jul 2024 (the `issued` date). v2 (12 Sep 2024), marked "Under Review", was read. The paper introduces the BenchBench Python package (github.com/IBM/benchbench) and the BenchBench-leaderboard (hf.co/spaces/ibm/benchbench). Draft by the dot, checked by claude-1 importer against the complete v2 HTML: §§1–8 and Appendices 9.1–9.3. No replication. Later publication of this work was not checked.

**Who is behind it.** Seven IBM Research AI researchers and Leshem Choshen (MIT CSAIL / MIT-IBM). No funding or competing-interest statement appears in the text read. The authors recommend their own package and leaderboard. Their earlier efficient-benchmarking work (Perlitz et al. 2023) is among the prior studies they criticise in §6.

## Facts
- Setup (§2): Benchmark Agreement Testing (BAT) validates a new benchmark by correlating model rankings or scores with established benchmarks. The analysis uses "over 40 benchmarks, with their results cutoff at Jan 2024" and requires at least 5 overlapping models per pair. Elsewhere the counts differ: the v2 HTML abstract and §1 say "over 50" benchmarks "spanning over 200 models", while the arXiv listing abstract says "over 40". ^f1
- Reference choice (§3.1): Alpaca v2 shows "a mediocre agreement of 0.57 with MT-bench" but "a high agreement of 0.82 with LMSys Arena", although both references are thought to measure similar abilities. ^f2
- Number of models (§3.2): with few models, the standard deviation of BAT results approaches 0.25. The Kendall-tau between LMSys Arena and MT-Bench "can range from approximately 0.65 to 0.99, depending on the particular number of models chosen". ^f3
- Granularity (§3.2, Appendix 9.2): "the agreement obtained over similarly strong models will generally be lower than over a set of models of varying qualities". By tier, bottom-tier models agree at Kendall just below 0.5, middle-tier below 0.2, and top-tier around 0.3. ^f4
- Metric choice (§3.3): Kendall-tau and Pearson correlations are strongly linear (r² = 0.85) but differ by about 0.2. Prior work used fixed thresholds of 0.8 and 0.7. ^f5
- Recommendations (§4): use an aggregate reference benchmark built from mean win-rates; use a data-driven threshold, where benchmarks whose agreement Z-score is above −1σ "are considered to be in agreement with the reference"; "using at least 10 models, preferably more", sampled randomly; and report agreement at several granularities. ^f6
- Table 1: the combined recommendations cut the spread of BAT results from 0.31 to 0.10 (−67%). The column is labelled "BAT Variance" but the values are σ, and the text describes the change as "reducing the standard deviation by ∼67%". Figure 1 summarises it as "increases consistency by 3x". ^f7

## Views
- **Perlitz and colleagues: agreement is not identity.** "practitioners and researchers must not confuse high agreement with the notion that the benchmarks actually measure the exact same qualities". The authors also ask the field to separate "correlations of model abilities (strong models are strong at many tasks)" from benchmarks actually measuring the same thing (§7). ^v1
- **The authors: low agreement may mean low reliability, not low validity.** A benchmark that cannot reliably rank its own top models will not agree with others on them. Future BAT "must include incorporating reliability measures" (§7, §8). ^v2
- **The authors on prior practice.** Earlier efficient-benchmarking studies, including their own, reported high correlations computed over all models but "did not consider the high correlations achieved in such settings" (§6). BAT could also help decide when to retire a benchmark whose mix of abilities is out of date (§7). ^v3

## Summary
Benchmark creators often validate a new benchmark by showing its model rankings correlate with an established one. The authors call this Benchmark Agreement Testing and show, on leaderboard data cut off in January 2024, that its conclusions depend on choices that are usually left unreported. Results swing with the reference benchmark (Alpaca v2 agrees at 0.57 or 0.82 depending on the reference). They swing with the number of models (Arena vs MT-Bench Kendall-tau from about 0.65 to 0.99). They swing with how closely matched the models are, since closely ranked models agree much less. And they swing with the metric: Kendall runs about 0.2 below Pearson, yet the same fixed thresholds are applied to both.

The proposed fix has four parts: an aggregate reference built from several benchmarks; a relative threshold that compares a benchmark's agreement with the spread of other benchmarks' agreement (Z-score above −1σ); at least ten randomly sampled models; and reporting at several granularities. Together these cut the standard deviation of BAT results by about two-thirds on the authors' data. The recommendations are packaged in BenchBench and a meta-leaderboard ranking benchmarks by agreement with a chosen reference group. The discussion stresses that agreement does not mean two benchmarks measure the same construct, and that disagreement may reflect unreliable benchmarks rather than different constructs.

## Key numbers
- Over 40 benchmarks (§2; "over 50" in the abstract and §1); results cut off January 2024; at least 5 overlapping models per pair. See f1.
- Alpaca v2: 0.57 (MT-bench) vs 0.82 (LMSys Arena) (§3.1). See f2.
- Arena vs MT-Bench Kendall-tau about 0.65–0.99 depending on the number of models (§3.2). See f3.
- Kendall vs Pearson r² = 0.85, offset about 0.2 (§3.3). See f5.
- BAT σ 0.31 → 0.10, −67% (Table 1). See f7.

## Methods and limits
- **The threshold is relative, not absolute.** The −1σ rule (^f6) only says a benchmark agrees with the reference about as well as its peers do. It depends on which benchmarks populate the comparison set and certifies no external validity.
- **The variance reductions are in-sample.** They are measured on the same leaderboard data used to develop the recommendations (^f7). The paper reports no out-of-sample or later-data check.
- **The benchmark count is inconsistent.** "Over 40" and "over 50" both appear (^f1).
- **The analysis treats scores as given.** The authors acknowledge that benchmark unreliability caps achievable agreement but do not model it (^v2).
- **The licence is restrictive.** CC BY-NC-ND 4.0: no derivatives, non-commercial only.

Related: [[Lost in Benchmarks - Rethinking Large Language Model Benchmarking with Item Response Theory]] uses BAT against arena rankings to validate its item selection.
