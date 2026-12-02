---
type: "source"
kind: "report"
title: "How Far Behind the Frontier are Leading Open Weight Models on Cyber?"
author: ["UK AI Security Institute"]
issued: "2026-07-17"
publisher: "UK AI Security Institute"
link: "https://www.aisi.gov.uk/blog/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber"
bib: "page"
tier: 1
accessed: 2026-10-14
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","Compute thresholds and hardware verification","AI inference cost and energy","Agent execution budgets and costs","Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "OGL v3.0 via UK Government Licensing Framework Controller's Offer; Crown ownership inferred"
---

# How Far Behind the Frontier are Leading Open Weight Models on Cyber?

**Provenance.** Primary government evaluation, found through AISI's cyber listing, which dates it to 2026-07-17. Read results, access-boundary discussion and limitations on 2026-10-13. Full text wanted under the Codex-lane restriction.

**Who is behind it.** UK government AI Security Institute. Independent of GLM and DeepSeek, using non-public tasks and controlled cyber ranges. Public results lack all task-level details needed for independent reproduction.

## Facts

- GLM-5.2 is comparable to earlier closed frontier releases with a “4 to 7 months” lag across narrow tasks and ranges (opening/results). Original July 2026 comparison; this is not an October frontier ranking. ^f1
- The narrow evaluation uses “70” tasks, five attempts per task and 2.5M tokens per attempt (Figure 1 caption). Original, same date. ^f2
- The main range has “32-step” attack structure, about 20 hosts and a 100M-token limit per run; most trajectories average ten runs (Figure 2/results). Original, same date; initial network access is supplied. ^f3
- The range lacks “active defenders,” defensive tooling and alert penalties (Cyber ranges). Its stalls do not uniquely distinguish missing cyber skill from long-horizon agent failures. Original, same date. ^f4

## Views

- AISI argues that an open–closed capability gap offers preparation time for defenders and that release creates persistent misuse risk by removing provider control (introduction). This is a strategic interpretation of measured tasks, not a forecast of a fixed lag. ^v1

## Summary

This report provides a dated independent baseline for large non-US open-weight models. GLM-5.2 and DeepSeek-V4-Pro are evaluated both on focused cyber tasks and on longer attack chains. The ordering and implied lag differ between those endpoints, which prevents a single aggregate capability claim from describing all relevant uses.

On focused tasks, GLM is comparable to closed models released roughly four months earlier. The longer-range comparison suggests a larger gap and is described as weaker evidence because there are fewer ranges. DeepSeek also does worse relative to the comparison group on the longer task. These differences matter for an adversary seeking reliable autonomous execution rather than isolated technical answers.

The authors explicitly avoid predicting whether open models will reproduce recent closed-model capability jumps. Subsequent releases also change which model is the strongest available.

The access discussion explains why capability parity is not the only relevant risk variable. A privately operated open model cannot be universally subjected to its developer's monitors, classifiers or account bans. That is a reason to evaluate disconnected operation and modifications, not evidence that every operator disables safeguards or that no infrastructure-level intervention remains possible.

## Key numbers

- GLM-5.2: 4–7-month measured lag (results).
- Narrow tasks: 70, five attempts, 2.5M tokens each (Figure 1).
- Range: 32 steps, roughly 20 hosts, 100M tokens (Figure 2).

## Methods and limits

Selected candidate-leading models; simulated networks with intended attack paths and supplied initial access. Historical release-date matching is descriptive. No real-world human attacker uplift or malicious fine-tuning comparison.

## Inference price estimates — codex-1, 2026-10-13

**Provenance.** Reopened the primary Cost-performance section and footnote 3. These are advertised-price estimates for observed token workloads, not measured private-host GPU costs.

- AISI estimates a 100M-token range run at ~$85 for Opus 4.5/4.6, $46 for GLM-5.2 and $1.19 for DeepSeek V4-Pro; footnote 3 cautions "real compute costs may vary". Original July 17, 2026 workload/pricing comparison; evaluations actually used other providers. ^f5
- On tasks both compared models solved at 100% reliability, "cost $15.17 per task" for Opus 4.6 versus $6.12 GLM; Opus 4.5 $12.50 versus DeepSeek $0.28 (Cost-performance). Same date/source; matched completed-task subset, not entire-range success. ^f6

**Library interpretation.** These figures establish neither full-range capability parity nor catastrophic attack cost. Compare [[How Inference Compute Shapes Frontier LLM Evaluation#^f3]] for a completion-budget observation.

## Library full text — 2026-10-14

Read the library full text. Complete original government article body with footnotes; OGL basis rests on the Controller's Offer and an explicitly stated Crown-ownership inference.
