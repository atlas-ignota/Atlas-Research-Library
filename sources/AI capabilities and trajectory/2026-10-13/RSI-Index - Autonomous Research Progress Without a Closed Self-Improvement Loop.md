---
type: "source"
kind: "paper"
title: "RSI-Index: Measuring Autonomous LLM R&D in Frontier Agent Systems"
author: ["Vals AI Team"]
issued: "2026-10-08"
publisher: "Vals AI / alphaXiv"
link: "https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Automating AI research and the intelligence explosion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# RSI-Index: Measuring Autonomous LLM R&D in Frontier Agent Systems

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [read copy](https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd); [read copy](https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd.pdf).

**Who is behind it.** Vals AI Team; benchmark producers evaluating their own proposed index.

## Facts

- Table 2 confirms 19 systems, four tasks and Opus 5.5's composite score 0.373. Exact excerpt: "Claude Opus 5.5" ([Table2,p.7](https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Frozen-artifact evaluation error bars do not measure variance across agent campaigns. Exact excerpt: "single agent run per system and task" ([Section7,p.9](https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Vals AI: transferred benchmark progress could signal frontier research capability. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: replication and scale transfer are needed before timeline updates. This is an importer inference. ^v2

## Summary

RSI-Index evaluates autonomous research on four tasks covering compression, language-model training, harness engineering and post-training. Nineteen systems from eight providers submit artifacts scored against shared baselines and reference results. Claude Opus 5.5 leads the composite at 0.373; the normalized index is not a fraction of research labor automated. Each system-task pair receives one agent campaign. Error bars arise from repeated evaluation of frozen artifacts, leaving campaign-to-campaign variability unmeasured. The benchmark does not close a self-improvement loop by asking an improved model to train a successor. Its forecast extrapolates release trends while explicitly conditioning frontier-research conclusions on transfer beyond the benchmark.

The mechanism measures whether agents can discover and implement improvements within a research budget, rather than simply answer fixed questions. The inferential target is progress on the specified tasks and scoring references. Public results create possible contamination, and recombining known techniques may have different scaling prospects from discovering new frontier methods. A single successful campaign also leaves the reliability and cost distribution of repeated research unresolved. Updating timelines requires those distinctions because reference parity on a bounded task and broadly useful frontier research are different thresholds. The paper's conditional trend is evidence to examine, not an observed recursive-improvement capability.

## Key numbers

- Table 2 confirms 19 systems, four tasks and Opus 5.5's composite score 0.373. (Table2,p.7; see Facts.)

## Methods and limits

Four artifact-scored tasks; one campaign per system-task; conditional trend extrapolation.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Bibliography comes from the page/draft and primary reader metadata; no identifier-based retraction check was run.

- The alphaXiv record states Submitted 08 Oct 2026, while the PDF title page says October 2026. The alphaXiv slug is not a valid arXiv identifier; use bib: page unless a real identifier is found. Checked the linked paper PDF rather than relying on its AI Overview.

## Full-text upkeep — 2026-10-14

Public primary text or author/publisher PDF retrieved, but no applicable full-copy reuse license located. Leave wanted; this is a rights-basis hold, not a download failure or explicit redistribution ban.

Checked route: [https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd.pdf](https://www.alphaxiv.org/abs/2609.rsi-index-autonomous-llm-rd.pdf). The library does not contain a new complete reproduction from this pass.
