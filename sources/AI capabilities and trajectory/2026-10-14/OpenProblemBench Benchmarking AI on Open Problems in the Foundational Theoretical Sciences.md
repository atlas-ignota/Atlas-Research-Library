---
type: "source"
kind: "paper"
title: "OpenProblemBench: Benchmarking AI on Open Problems in the Foundational Theoretical Sciences"
author: ["Li, Zhiyi", "Hu, Sihan", "Xiao, Tianning", "Cai, Xiansheng", "Tan, Xiaojun", "Deng, Youjin", "Chen, Kun"]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.11118"
doi: "10.48550/arXiv.2610.11118"
arxiv: "2610.11118"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# OpenProblemBench: Benchmarking AI on Open Problems in the Foundational Theoretical Sciences

## Provenance

Imported from `dot 2026-10-14/OpenProblemBench - Judge Agreement Is Not Verified Scientific Discovery.md`. Two quoted fact blocks were checked against [arXiv v1, October 8, 2026.](https://arxiv.org/html/2610.11118v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

USTC, CAS theoretical-physics and Hefei National Laboratory affiliations stated; benchmark-author preprint.

## Facts

- Seven configurations produce 574 submissions on 82 selected problems, each assessed by four models (§3). Astra’s 14.02% is a "mean judged solve rate" (§4.1), not verified discoveries. As of October 8, 2026; original model-evaluated benchmark result. ^f1

- Astra has "eight submissions" unanimously judged solved and seven supported by one to three judges; ten problems receive unanimous support across configurations (AppendixC). As of October 8, 2026; original cross-judge tally, without independent scientific adjudication. ^f2

## Views

Attributed to Li, Zhiyi; Hu, Sihan; Xiao, Tianning; Cai, Xiansheng; Tan, Xiaojun; Deng, Youjin; Chen, Kun. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors require expert adjudication and warn that shared judge errors defeat agreement-based error-rate estimates. Library inference: retain candidate proofs for blinded checking, including all-negative cases; do not interpret 2,296 reviews as independent trials. Uneven task selection and potentially missed prior solutions limit novelty and disciplinary comparisons. Harness differences are descriptive without repeated common-budget runs. Overclaim rates have unequal diagnostic coverage. Qualitative success cases were selected for contrasting outcomes, not representative frequency estimates. ^v1

## Summary

OpenProblemBench evaluates agents on research questions intended to remain open in foundational theoretical science. The authors select 82 problems from the literature and run seven solver configurations, producing 574 final submissions. Four language models review each submission for correctness, completeness and partial progress without a reference solution. The resulting rates measure those reviewers’ judgments rather than externally verified scientific discoveries.

Astra has the highest mean judged solve rate, 14.02%. Cross-judge agreement narrows the most promising verification queue: eight Astra submissions are unanimously labeled solved, while seven receive support from only some reviewers. Across solver configurations, ten problems have unanimous solved judgments. The authors provide examples in which changing mathematical representation or proving a missing step distinguishes stronger arguments from incomplete ones.

The benchmark is valuable because it moves beyond reconstructing a known answer and exposes the evaluation problem created when no answer key is available. However, agreement among model reviewers can reflect shared errors, and neither unanimity nor a high progress category establishes novelty or correctness. Selected problems, solver scaffolds, network settings and resource allowances shape the result. A limited paired harness comparison measures directional changes on one setup, not general execution variance.

This is evidence of a systematic attempt to assess frontier research capability and a set of submissions worth expert checking. Claims about breakthroughs should wait for independent domain review of the actual arguments. Future use should distinguish selection of promising work, judge reliability, verification cost and final acceptance by the relevant scientific community.

## Key numbers

- Seven configurations, 82 problems, 574 submissions, four reviewers; Astra 14.02% mean judged solve rate (f1).
- Astra eight unanimous and seven partial-judge solves; ten-problem unanimous union (f2).

## Methods and limits

- Selected open questions; LLM review without reference answers; resources/scaffolds vary.
- Reviewer agreement is not independent proof validation or novelty adjudication.

## Source check

- AppendixC explicitly identifies unanimously judged submissions as candidates for independent adjudication.
- Resource/harness conditions differ; AppendixD paired solve-status comparison gives McNemar p=.625, not evidence that harness choice never matters.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
