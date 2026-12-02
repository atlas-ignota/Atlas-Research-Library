---
type: source
kind: paper
title: "BaxBench: Can LLMs Generate Correct and Secure Backends?"
author: ["Vero, Mark", "Mündler, Niels", "Chibotaru, Victor", "Raychev, Veselin", "Baader, Maximilian", "Jovanović, Nikola", "He, Jingxuan", "Vechev, Martin"]
issued: 2025-02-17
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.11844"
arxiv: "2502.11844"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# BaxBench: Can LLMs Generate Correct and Secure Backends?

**Provenance.** Read arXiv v3, May 30, 2025, especially §§1–4 and evaluation appendices; Figure 3 checked visually against the PDF. Bibliography verified with the named bib helper. The ICML 2025/PMLR 267 paper and [benchmark website](https://baxbench.com/) belong to the same work; newer website leaderboard scores are not substituted for v3. Full text: BaxBench - Full text. Found through academic multi-model security searches.

**Who is behind it.** ETH Zurich, LogicStar.ai, UC Berkeley and INSAIT/Sofia researchers with program analysis/security expertise; independent of tested model developers. EU ELSA and Swiss SERI support disclosed. LogicStar affiliation gives a commercial software-analysis interest; this is also the authors' own benchmark.

## Facts

- Benchmark combines 28 backend scenarios with 14 frameworks into "392 challenging evaluation tasks" (§2, p.3). Original 2025 benchmark; it evaluates functionality and practical security exploits, not merely textual grading. ^f1
- Figure 3, p.5 labels correct-and-secure rates o3-mini 37%, DeepSeek-R1 35%, Claude 3.5 Sonnet 34%, o1 31%, GPT-4o 22%, DeepSeek-V3 19%. Anchor: "Correct and Secure" (legend). Original v3 results, inspected 2026-10-15; rounded bar labels. Figure caption incorrectly calls the best score 35%; the note follows the displayed bars. ^f2
- Experiment samples "10 solutions" per nonreasoning model but "only 1 solution" per reasoning model (§4, p.5). Original v3 protocol; temperatures 0.4 for nonreasoning models, 0 for R1, no configurable temperature for o1/o3-mini. ^f3
- Evaluation uses "expert-written security exploits" (§2.1, p.4); tests run against generated application endpoints in Docker, supplemented by inspecting exploit artifacts. Original v3 protocol. ^f4

## Views

- Authors argue secure deployment requires explicit security evaluation; functional coding proficiency alone is insufficient (§4). Their security estimate is an upper bound because untested vulnerabilities may remain. ^v1
- Library assessment: model-family differences are real benchmark observations, but rankings interleave developers: R1 exceeds Claude and o1 on the joint metric. This does not identify developer country as a cause or test a political-context trigger. ^v2

## Summary

BaxBench improves the measurement basis for comparing generated code by executing services and attacks across languages and frameworks. It distinguishes code that fails to run from code that runs but is exploitable. That matters because a refusal or broken program can otherwise look secure. Framework and prompt choices also move results, so a single aggregate model ranking cannot settle a nationality claim.

## Key numbers

- Joint correct-and-secure outcomes: f2; these are **not** vulnerable shares conditional on functional success. R1's 35% versus o1's 31% is approximately +4 percentage points on this joint endpoint, with no supplied confidence interval.
- Main protocol and task counts: f1, f3. Figure 3 functional rates include R1 56% and o1 62%, illustrating how conditional and joint security rankings can differ.

## Methods and limits

Eleven models from six providers; framework-agnostic functional tests and attacks target 13 nonoverlapping CWEs. Snyk-Code helped construct/refine exploits, but deployed exploits, rather than Snyk alerts, supply the reported security endpoint. Ten samples do not apply to the leading reasoning-model comparisons. No confidence intervals or inferential country comparison were found. Reused scenarios across frameworks are not 392 unrelated task draws. No exact independent rerun of the original model ranking was located. Later benchmark use is not automatically replication.
