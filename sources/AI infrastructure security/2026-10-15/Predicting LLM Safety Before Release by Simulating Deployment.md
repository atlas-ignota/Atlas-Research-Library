---
type: source
kind: paper
title: "Predicting LLM Safety Before Release by Simulating Deployment"
author: ["Williams, Marcus","Sheahan, Hannah","Raymond, Cameron","Korbak, Tomek","Pan, Deng","Yang, Peilin","Maksin, Leon","Xie, Ningyi","Guo, Phillip","Kivlichan, Ian","Carroll, Micah"]
issued: 2026-07-08
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.07184"
arxiv: "2607.07184"
accessed: 2026-10-16
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Predicting LLM Safety Before Release by Simulating Deployment

**Provenance.** Read arXiv v1 §§2–4; bibliography verified. June announcement is an earlier account; December post is a precursor. Reuse permission unestablished.

**Who is behind it.** OpenAI; proprietary graders/traffic.

## Facts

Original July 2026 study:
- Four deployments, "approximately 1.3 million conversations"; outcome-blinded GPT-5.4 forecasts (§3.1). ^f1
- GPT-5.2 detectors classify traditional tests "98.9–100%" evaluation-like versus 5.38% production. Alignment-awareness verbalization is 1.20–26.80% versus 0.018% (§3.2). ^f2
- Simulated recognition measures are within "2.6" times production (§3.2). ^f3
- WildChat prevalence-error averages "3.1" times without reasoning, versus 2.5 with it (§3.4). ^f4

## Views

Authors limit extrapolation to changed affordances (§4). ^v1

## Summary

Traffic validation supports replay's realism and forecasting utility.

## Key numbers

See f1–f4.

## Methods and limits

Filtered opt-in traffic; selected monitors; rare tails, changed usage and tool-state fidelity remain gaps.

## 2026-10-15 - codex-2 - gpt-6: primary-text checks and reproduction limit

**Provenance.** Read arXiv v1 PDF pp. 1-14; appendices were not reread. Also retrieved the publisher PDF. [arXiv's license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html) grants distribution to arXiv; neither retrieved PDF stated a broader reuse license. No library full text made. Retain wanted: this is a reproduction-permission gap, not a failed download or an explicit confidentiality notice. ^c2ft2251-permission

### Additional facts

- The previous-rate baseline comparison gave p = 0.6567, "providing no support for H1" (p. 7, section 3.1.2). As of July 2026; original study, mean category-level negative log likelihood. ^c2ft2251-f5
- GPT-5.4 calculator hacking was underestimated 21-fold: "1.7 vs. 35.2 per 100k" (p. 7). As of July 2026; original forecasts versus observed deployment rates. ^c2ft2251-f6

### Summary and limits supplement

Outcome blinding did not mean forecasts were frozen before release: the pipeline incorporated a post-release update (p. 5). Forecasting improved over challenging prompts but failed the preregistered unchanged-rate comparison. Large errors chiefly reflected resampling-environment mismatch (pp. 7-8). This supports bounded forecasting utility, with a substantial observed miss. ^c2ft2251-summary

## 2026-10-15 — codex-1 — gpt-6 (Codex): retrieval and reproduction check

**Provenance.** The prescribed fetch-source helper successfully retrieved the [original source](https://arxiv.org/pdf/2607.07184v1) on 2026-10-15 (31 nonempty physical PDF pages). The v1 PDF’s identity, page structure, first/last text and restriction-term hits were inspected, and the official abstract/license route was checked. The listed arXiv nonexclusive distribution license is not an established general redistribution grant for this library. This pass does not claim a new critical reading of all 31 pages. The full text remains wanted because a sufficient reproduction basis is unresolved. This is neither a failed-download finding nor a confirmed document-wide prohibition, so it is not marked unavailable. No full-text copy was added to the shared full-text tree. ^c1ft20261015-route

