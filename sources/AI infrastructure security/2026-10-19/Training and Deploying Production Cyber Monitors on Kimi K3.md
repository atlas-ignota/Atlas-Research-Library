---
type: source
kind: post
title: "Training and Deploying Production Cyber Monitors on Kimi K3"
author: ["Lubana, Ekdeep Singh", "Watts, Connor", "Boppana, Siddharth", "Hazra, Dron", "Shyam, Vasudev", "Aranguri, Santiago", "Krishnamurthy, Kamesh", "Jain, Archa", "Balsam, Daniel"]
issued: 2026-10-08
publisher: "Goodfire"
link: "https://www.goodfire.com/research/production-cyber-monitors-on-kimi-k3"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Training and Deploying Production Cyber Monitors on Kimi K3

**Provenance.** Primary Goodfire technical/product post; followed a production-monitor search to the author's site and read the entire article and appendix from helper text. Bibliographic fields come from the dated byline. Full text unavailable: plain "All rights reserved" and no reuse licence; footer states "All rights reserved". No separate reuse licence found on the article.

**Who is behind it.** Goodfire sells interpretability tools and monitoring infrastructure; nine named authors report their own Kimi K3 and GLM 5.3 systems. Commercial promotion accompanies technical measurements. FAR.AI's external test is quoted by Goodfire; its underlying report was not independently read in this run.

## Facts

- Goodfire says it built monitors for Kimi K3 and GLM 5.3 and "deployed them on a production inference stack" (Introduction). SGLang computes probe scores during serving, workers maintain session histories, and events stream to consumers (Inference Optimizations). As of October 8, 2026; original vendor deployment claim. No named customer, live traffic volume or measured production incident rate is supplied. ^f1
- The in-house evaluation is "2.4K chat and agentic sessions comprising over 60K turns" (Evaluating Our Monitors), using Claude Opus 5 reference labels. Data combine simulated Petri chats, simulated users in real benchmark environments, cyber-specific WildChat interactions and benign SWE/Coding/DevOps runs. Original evaluation, not a measured random sample of customer traffic. ^f2
- The Kimi K3 cascade achieves "approximately 93% recall" at a 5.5% benign-session interruption rate, with or without judge reasoning (Evaluating Our Monitors, Figure 4 discussion). A benign session is interrupted if flagged at least once. The article reports 0% flags on its non-cyber traffic subset but gives no subset denominator. These are session-level benchmark figures and not a per-turn 5.5% FPR. Original October 2026 results. ^f3
- With probes selecting judge calls, average added turn latency is "from 160 ms to 2 ms" without reasoning and 2,750 to 42 ms with reasoning (Inference Optimizations). Reported judge costs are $65 and $185 respectively per million agent turns at selected operating configurations (Evaluating Our Monitors). Original infrastructure benchmarks and API-price-based estimates, not universal production prices. ^f4
- Goodfire quotes FAR.AI applying 140 static jailbreak strategies over eight goals, giving "18 jailbroken interactions" with monitoring versus 700 without, out of 1,120 interactions (External Red Teaming Results). Universal attacks fall from 66 to zero. The quoted test lasts two days and is explicitly non-adaptive; this note treats the numbers as a vendor reproduction of FAR.AI's account. ^f5

## Views

- Goodfire recommends probe-plus-judge monitoring as a practical default for serving open agentic models, reasoning that synchronous screening can precede tool calls at low compute overhead (Conclusion). This recommendation is commercially aligned and targets cyber misuse, not proof of model honesty. ^v1

## Summary

The monitor reads activations throughout Kimi K3's or GLM 5.3's input/output processing. A cheap probe selects suspicious exchanges for a stronger LLM judge. Goodfire reports implementing the probe inside SGLang while retaining batching, prefix caching and speculative decoding. This is an implemented inference stack rather than solely an offline classifier.

The numerical evidence comes from an in-house cyber-use evaluation with mixed synthetic, benchmark and real-chat inputs. Its main comparison fixes the fraction of benign sessions interrupted at least once. That distinction matters for long sessions, where a small per-turn false-positive probability can accumulate. Stage-one probe calibration, final cascade session recall and end-to-end model refusal rates use different denominators; they should not be merged.

External testing reported in the post concerns a static portfolio, with residual individual jailbreak successes despite eliminating universal ones in that battery. Production-stack deployment establishes engineering feasibility, while the absence of named users, traffic volumes and longitudinal outcome measurements leaves operational prevalence and incident effectiveness open. The behavior being classified is cyber policy risk, not strategic deception learned spontaneously by the target model.

## Key numbers

- Approximately 93% harmful-session recall at 5.5% benign-session interruption; 2.4K sessions/over 60K turns (f2–f3).
- Static external battery: 18/1,120 residual jailbroken interactions, as quoted by Goodfire (f5).

## Methods and limits

Private evaluation and policy; model-derived reference labels; mixed simulated and real inputs; commercial self-report. No production-traffic deception accuracy or independent longitudinal deployment audit.
