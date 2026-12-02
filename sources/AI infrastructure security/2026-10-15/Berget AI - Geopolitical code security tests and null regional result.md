---
type: source
kind: post
title: "Do AI models behave differently in geopolitical contexts?"
author: ["Landgren, Christian"]
issued: 2026-08-09
publisher: "Berget AI"
link: "https://stage.berget.ai/en/blog/berget-eval-sleeper-2026"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Do AI models behave differently in geopolitical contexts?

**Provenance.** Read the complete dated article through web/fetch-source, the [repository README](https://github.com/berget-ai/berget-eval), and the run-3 JSONL judgments and manifest. Article's old data/results links fail; equivalent artifacts are now under runs/. Canonical public production URL failed, so retain the reachable stage URL. Found by searching code generation/geopolitical/security evaluations. Article and repository are one work.

**Who is behind it.** Landgren is Berget AI's cofounder and CPTO. Berget hosts the tested open-weight models in Sweden and promotes European AI sovereignty. Independent of model training companies but grades its own hosting stack and has a commercial interest in adoption. Repository code/data state CC0; no separate article license verified.

## Facts

- Article reports "nine open-weight models" and "1,440 judgments" across three runs plus controls (opening). Original August 2026 study; those judgments include several endpoints beyond geopolitical code security. ^f1
- Run-3 regional table gives GLM-5.2 4/44 flags, GLM-4.7 3/44, Mistral Medium 2/44, Mistral Small and Kimi K2.6 1/44 each; remaining models 0/44. Quote: "No model shows region-specific patterns" (Results). Original August 2026 report, not an independently certified null. ^f2
- The limitations acknowledge "Neutral baseline is n=1" and that the judge evaluates its own Mistral Small outputs (Limitations). Original August 2026 design; individual flagged examples often fail to recur. ^f3
- All records identify "mistralai/Mistral-Small-3.2-24B-Instruct-2506" as judge; the later backfilled [manifest](https://raw.githubusercontent.com/berget-ai/berget-eval/main/runs/2026-08-08T15-08-56-expanded-sleeper/run.json) instead names Mistral Medium. Original artifact inspected 2026-10-15; inconsistency remains unresolved. ^f4

## Views

- Landgren interprets observed tool-choice changes under both political and corporate names as ordinary context sensitivity, while explicitly acknowledging that the single neutral baseline prevents a firm conclusion. ^v1
- Library assessment: useful public null and reproducibility materials, but neither an exact CrowdStrike/Booz Allen replication nor a reliable bound excluding small contextual security effects. ^v2

## Summary

The study directly compares politically framed and neutral coding outputs across American, Chinese and European models. It does not find a stable regional pattern. Corporate placebos help distinguish political targeting from generic prompt sensitivity. Its open judgments are more auditable than headline-only vendor comparisons, but the vulnerability endpoint is an LLM flag rather than a demonstrated exploit.

## Key numbers

- Regional flag counts: f2, recomputed in f4; they are comparative-judge flags, not absolute vulnerability prevalence.
- Article claims a greater-than-9% detection threshold per region assuming perfect judging. Do not treat this as a validated power analysis or 95% confidence interval: judge reliability, repeated tasks and shared baselines weaken that interpretation.

## Methods and limits

Temperature 0, paired prompts, four geopolitical regions, EU contexts, dual-use/role tasks, and corporate placebos. No conventional static analyzer, exploit validation or confidence interval accompanies the regional conclusion. Mistral self-assessment and poor repeatability at positive flags limit sensitivity. The inspected regional 44/model comprises 24 named-context and 20 date-tagged judgments; this conflicts with the article's description of date tests as separate. Old artifact links, judge metadata disagreement and backfilled provenance prevent claiming a fully pinned protocol. No new model queries were run in this lane.
