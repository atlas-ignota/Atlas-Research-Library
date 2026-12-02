---
type: "source"
kind: "paper"
title: "API-TAIL: Detecting Model Substitution in LLM APIs through Temperature-Aligned Likelihood Tails"
author:
  - "TokenRhythm Technologies"
issued: "2026-10-27"
publisher: "arXiv"
arxiv: "2610.36801"
link: "http://arxiv.org/abs/2610.36801"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2610.36801v1"
---

# API-TAIL: Detecting Model Substitution in LLM APIs through Temperature-Aligned Likelihood Tails

## Provenance
The arXiv v1 article was checked against methods and original HTML row/header cells for Tables 1, 2, 5 and 6. Found through the dot draft. The actual displayed byline is TokenRhythm Technologies. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05. The bibliographic helper matches the title/identifier but lists Mei, Tian, Yuan, Xu, Chen, Han and Wang; the inspected v1 displays TokenRhythm Technologies alone. The displayed byline is retained; the authorship disagreement is unresolved.

## Who is behind it
TokenRhythm Technologies evaluates its own auditing method and references its own earlier endpoint-profiling work. No independent replication or artifact inspection. Institutional expertise/funding beyond displayed corporate byline not established.

## Facts
- Collected 143,955 API responses are reused in 4,000 simulated audits per honest endpoint and 1,000 per substitution setting; substituted responses are mixed with locally generated claimed-model responses. Exact excerpt: "simulate 4,000 audits per honest endpoint and 1,000" (§4, Substitutes and simulated audits).  As of 2026-10-27 v1. Original study protocol; not observed provider cheating or independent live attacks. ^f1
- With 200 requests, maximum FAR across 17 Qwen and 9 Gemma plain endpoints reaches 0.069; a designated system-prompt endpoint Q21 has FAR 0.788 P30 and 0.993 P-user, outside the plain-endpoint headline. Exact excerpt: "the largest false-alarm" (§5 Validity on real providers; Table 1 and Table 5/Q21).  As of 2026-10-27 v1. Original simulated-audit results; table header/cell alignment confirmed directly in original HTML DOM. ^f2
- Qwen3.6-27B developer-platform substitution at 10% and 200 requests has P-user power 0.00; omitting penalty configurations raises the developer endpoint's FAR to 0.269 in Qwen P30. Exact excerpt: "developer’s own endpoint rises to 0.269" (Table 6 Qwen P-user/developer/ρ0.10/N200; §6 Covering legitimate penalties).  As of 2026-10-27 v1. Original simulation and calibration ablation; row/column alignment confirmed in HTML, corroborated Table 2. ^f3

## Views
- TokenRhythm Technologies: Temperature alignment and composite-null calibration are presented as necessary to separate substitution from legitimate serving variation; authors claim improved validity/power over their calibrated baselines. (§§5-6, Conclusion). ^v1

## Summary
API-TAIL scores responses with local access to an advertised model, aligns temperature across an audit batch and counts atypical response tails against a calibration pool of legitimate deployment configurations. It combines real collected API responses into simulated honest and mixed-substitution audits. Plain endpoints show low false-alarm rates under the selected calibration, while special configurations and low-rate close substitutes expose important coverage limits. The exact same-family developer endpoint that is easy to accept as honest can be difficult to distinguish under a long-response substitution protocol. Removing legitimate penalties sharply raises false alarms. Thus the experiment tests compatibility with a modeled deployment family and calibrated sensitivity to selected substitutes; it does not cryptographically establish served-model identity or prove commercial dishonesty.

The dataset contains 143,955 responses, reused in 4,000 simulated audits per honest endpoint and 1,000 per substitution setting (§4). At 200 requests the maximum false-alarm rate among designated plain endpoints is 0.069 (Table 1), while one system-prompt configuration reaches 0.788/0.993 under the two protocols (Table 5). A 10% developer-platform substitute has zero observed power under the specified P-user condition (Table 6). These are selected simulation results, dependent on calibration and protocol. An adaptive provider, complete identity guarantee and real-world fraud determination are outside the evidence.

## Key numbers
- Collected 143,955 API responses are reused in 4,000 simulated audits per honest endpoint and 1,000 per substitution setting; substituted responses are mixed with locally generated claimed-model responses. (§4, Substitutes and simulated audits).
- With 200 requests, maximum FAR across 17 Qwen and 9 Gemma plain endpoints reaches 0.069; a designated system-prompt endpoint Q21 has FAR 0.788 P30 and 0.993 P-user, outside the plain-endpoint headline. (§5 Validity on real providers; Table 1 and Table 5/Q21).
- Qwen3.6-27B developer-platform substitution at 10% and 200 requests has P-user power 0.00; omitting penalty configurations raises the developer endpoint's FAR to 0.269 in Qwen P30. (Table 6 Qwen P-user/developer/ρ0.10/N200; §6 Covering legitimate penalties).

## Methods and limits
- Real response collection, simulation over finite response pools, local claimed-model scoring, composite calibration and two request protocols. Special endpoints excluded from headline FAR. No adaptive commercial provider, custody test or independent replication. False-alarm and power are per simulated audit, not per response.

## 2026-11-06 — codex-1 — gpt-6

Archived API-TAIL - Substitution Detection and Calibration Limits - Full text from https://arxiv.org/html/2610.36801v1. Preserved the recorded arXiv v1 body and its TokenRhythm Technologies byline; the unresolved disagreement with landing metadata remains in the source note. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
