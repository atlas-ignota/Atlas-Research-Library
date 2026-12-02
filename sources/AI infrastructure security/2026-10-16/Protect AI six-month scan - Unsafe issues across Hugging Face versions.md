---
type: "source"
kind: "post"
title: "4M Models Scanned: Protect AI + Hugging Face 6 Months In"
author: ["Morgan, Sean"]
issued: "2025-04-14"
publisher: "Hugging Face / Protect AI"
link: "https://huggingface.co/blog/pai-6-month"
bib: "page"
tier: 1
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 4M Models Scanned: Protect AI + Hugging Face 6 Months In

## Provenance
Official partner update on Hugging Face, found through Protect AI scan-count searches. Read the full article, including the classification policy and numerical section, from the helper's actual page extraction; excluded comments and surrounding UI. Earlier partnership announcement is already recorded in [[Hugging Face Teams Up with Protect AI]].

## Who is behind it
Protect AI's Sean Morgan describes the company's Guardian service integrated into Hugging Face. Protect AI sells enterprise scanning and blocking; both parties benefit from presenting the integration as protective. These are vendor operational totals without a released independent ground-truth audit.

## Facts
- As of April 1, 2025 the service had scanned “4.47 million unique model versions in 1.41 million repositories” (By the numbers). Original vendor totals, not independently reproduced; versions and repositories are different denominators. ^f1
- The update reports “352,000 unsafe/suspicious issues across 51,700 models” (By the numbers). Original vendor findings as of April 2025. Issues are multiple findings, and the unit “models” is not sufficiently defined to divide it cleanly by the version or repository total. These are not confirmed malicious models. ^f2
- Its explicit policy treats arbitrary execution as “inherently unsafe, regardless of intent” (Maintaining a Zero Trust Approach). Original classifier policy, April 2025; suspicious includes execution risk even without overtly malicious payloads. ^f3
- Four added modules concern archive slip, Joblib load-time execution, TensorFlow architectural backdoors and llamafile inference execution (4 new threat detection modules launched). Exact anchor: “four new detection modules”. Original service-change account, October 2024–April 2025; not a validation of recall. ^f4

## Views
- Protect AI argues conservative execution-risk labeling is preferable to intent-only payload classification because obfuscation can hide harmful behavior (Maintaining a Zero Trust Approach). It supplies examples and vulnerability reports, but no controlled false-positive/negative benchmark here. ^v1

## Summary
This is the most useful vendor operational denominator located in the run: millions of model versions across over a million repositories, paired with counts of findings and affected models. The classification definition is as important as the numbers. Guardian deliberately flags arbitrary execution regardless of intent, so its unsafe/suspicious total includes legitimate extensibility and potential execution surfaces. Calling those findings malware would misrepresent the source.

The update describes expanded handling of nested archives, additional formats and framework extensibility. It also says enterprise customers can use automatic blocking, while the public integration presents findings to users. Those are different enforcement modes. The post does not release a sampling frame, per-format denominator, frozen artifact hashes, confirmed-malware subset or independently labeled test set. It therefore supports operational scan coverage and conservative risk-label volume, but neither malicious prevalence nor live-scanner recall. Model versions can repeat repository contents, and multiple issues can occur within one artifact; the source's counts should remain separate rather than being collapsed into a single unsafe-file rate.

## Key numbers
- 4.47M unique versions, 1.41M repositories; 352K issues across 51,700 models (By the numbers; f1–f2).

## Methods and limits
Vendor's production-service telemetry; coverage and classification semantics are reported, independent validation is absent. A timing number for API requests in the post is not model-scanning latency and is intentionally not used as one here.
