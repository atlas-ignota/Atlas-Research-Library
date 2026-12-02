---
type: "source"
kind: "post"
title: "Data Scientists Targeted by Malicious Hugging Face ML Models with Silent Backdoor"
author: ["Cohen, David"]
issued: "2024-02-27"
publisher: "JFrog"
link: "https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/"
bib: "page"
tier: 2
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Data Scientists Targeted by Malicious Hugging Face ML Models with Silent Backdoor

## Provenance
Original security-firm investigation found through vendor scan searches. Read the article's scan method, malicious-model count, goober2 analysis, honeypot discussion and researcher caveat in the downloaded page. The count is not taken from news repetitions.

## Who is behind it
David Cohen, JFrog Senior Security Researcher, reports his company's discoveries. JFrog sells software-supply-chain/model scanning and benefits commercially from emphasizing threats and scanner limitations. Attribution of uploader intent is speculative; the article itself says the connecting address and payload patterns may reflect researchers.

## Facts
- JFrog describes examining “every new model uploaded to Hugging Face multiple times daily” (Deeper Analysis Required to Identify Real Threats). Original claimed monitoring method as of February 27, 2024. Start date, total files scanned, completeness and a hub-wide denominator are not given. ^f1
- It reports “around 100 instances” of models containing “real, harmful payloads”, explicitly excluding false positives (same section). Original vendor classifications to February 2024, largely PyTorch/Keras. This is not a 100/N prevalence estimate and not evidence of 100 victim compromises. ^f2
- The goober2 artifact reportedly opened a reverse shell when loaded; however the article later describes most payloads as “attempts by researchers and/or bug bounty” (Hugging Face is also a playground for researchers). Original payload analysis and author interpretation, February 2024. Criminal intent and the number of confirmed hostile campaigns remain unresolved. ^f3
- A separate runpy bypass example is explicitly “a model uploaded by our research team” (researcher-playground section). Original controlled demonstration, February 2024; do not count it as an independently found attacker upload. ^f4

## Views
- Cohen argues deeper inspection is needed beyond unsafe-import warnings and recommends safer formats and layered controls (Conclusion). The evidence is code extraction and example behavior, with no quantified scanner sensitivity or affected-user population. ^v1

## Summary
JFrog's original article supports the often-repeated figure of around 100 harmful-payload models, but not the stronger inference that 100 hostile actors successfully compromised users. The vendor states an ongoing new-upload scanning cadence without an auditable total or observation start date. It inspects a reverse-shell artifact and follows its endpoint into a honeypot investigation, while acknowledging that researchers and bounty hunters produced many code-execution payloads.

Its threat category differs from conservative scanners that flag all arbitrary execution. JFrog claims to exclude false positives and to identify actual payloads, yet researcher demonstrations remain within its discussion of malicious models. The article provides a useful original code-bearing-artifact count and a concrete example, not a reproducible hub prevalence study. The researchers' own bypass upload is a separate controlled test. Changes in platform scanners after 2024 and overlap with later academic/vendor datasets prevent adding their counts together as independent discoveries. No downloads-to-infections conversion or signature measure is reported.

## Key numbers
- Around 100 harmful-payload model instances; total scanned and start date absent (f1–f2).

## Methods and limits
Recurring vendor scans, payload extraction and a case-study honeypot. No public matched clean/malicious corpus or quantitative false-negative test. Intent, unique artifact identity and overlap across reports are not resolved.
