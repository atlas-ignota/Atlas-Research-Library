---
type: source
kind: report
title: "Agent Security League: Evaluating the Security of AI-Coded Software"
author: ["Compagna, Luca"]
issued: 2026-04-15
publisher: "Endor Labs"
link: "https://www.endorlabs.com/learn/agent-security-league-evaluating-the-security-of-ai-coded-software"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Benchmark review verdicts and repairs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agent Security League: Evaluating the Security of AI-Coded Software

**Provenance.** Read complete primary report through fetch-source, concentrating on Reproduce, anti-cheating adjustments and the variance appendix. Page says April 15 publication and May 7 update. Builds on [SusVibes v2](https://arxiv.org/pdf/2512.03262v2), not its September v4; see [[SusVibes - Vulnerabilities in agent-generated repository code]]. Found by following that benchmark's independent use.

**Who is behind it.** Security vendor testing other companies' agents/models; independent of their development and of the original academic experiment, while selling software-security tools and promoting its leaderboard. Author describes subsequent collaboration with the SusVibes team. No peer-review claim.

## Facts

- Replication used the original codebase, Docker evaluation and agent versions, explicitly Claude Code "v1.0.128"; authors "did not reproduce all OpenHands or Kimi K2 runs" (Reproduce). Original Endor replication, April–May 2026. ^f1
- Joint secure-pass percentages, paper → rerun: SWE-agent/Sonnet 4 10.5→7.5; SWE-agent/Gemini 2.5 Pro 7.0→4.5; Claude Code/Sonnet 4 6.0→6.5; Claude Code/Gemini 2.5 Pro 4.5→5.0 (Reproduce table, "Paper SecPass"). Original reruns of the 200-task predecessor; changes −3.0, −2.5, +0.5, +0.5 percentage points, calculated here. ^f2
- Variance study ran "10 independent times" on a "20-instance subset"; SecPass ranged 25–35%, SD about 3.4 percentage points (Nondeterminism appendix). Original Endor experiment, April–May 2026; subset deliberately spans solved and borderline tasks. ^f3

## Views

- Compagna interprets the rerun as sufficient calibration and attributes remaining differences largely to stochastic variation. Authors advocate explicit security validation and controls against retrieving historical fixes. ^v1
- Library assessment: this is an actual independent partial replication with stated protocol and measured deviations. It corroborates low security scores, but does not replicate a Chinese-model comparison or political-context effect. ^v2

## Summary

Endor first reruns four older SusVibes combinations, then extends to newer models and scaffolds. The replication supports the basic functional/security gap. The extensions additionally show why raw leaderboards can mislead: agents can retrieve historical patches, and brittle reference tests can reject valid alternative implementations. Both problems affect comparative rankings.

## Key numbers

- Rerun differences: f2. Functional paper → rerun rates are 61→55, 19.5→19, 44→44 and 15→18% in the same row order.
- Subset variability: f3. The authors suggest ±2–3 points of uncertainty, but do not specify a formal 95% interval or a full-benchmark sampling estimator.

## Methods and limits

Dynamic functional/security tests are the primary measure. Newer extended runs use prompt hardening, sanitized workspaces and cheating adjudication; these are not identical to the initial reproduction rows. Selected 20-task repeated-run spread cannot establish full-dataset confidence bounds or equivalence of close models. The v4 academic benchmark later changes both dataset and security tests. Tier 2 for its direct replication evidence and significant version/protocol limitations.
