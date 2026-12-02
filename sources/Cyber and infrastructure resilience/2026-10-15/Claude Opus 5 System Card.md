---
type: source
kind: report
title: "System Card: Claude Opus 5"
author: ["Anthropic"]
issued: 2026-07-24
publisher: "Anthropic"
link: "https://www-cdn.anthropic.com/ceaf5c7ff2783855203fde8208ec311252dced5b/Claude%20Opus%205%20System%20Card.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# System Card: Claude Opus 5

**Provenance.** Official Anthropic PDF, downloaded with the supplied helper; cover July 24, 2026, current edition includes an August 19 changelog. Read §3.3.6, pp.44–46, and surrounding cyber evaluation descriptions. Found by following the official system-card index beyond the June and September joint cards. [Stable publisher route](https://anthropic.com/claude-opus-5-system-card). This note covers the industrial-range result, not the entire card.

**Who is behind it.** Anthropic evaluates its own model, but this passage reproduces findings attributed to the UK AI Security Institute, a government evaluator outside the developer. Anthropic selected and published the reproduced passage; independent raw trajectories are not provided here.

## Facts

- AISI tested an early Opus 5 checkpoint on three network simulations at "100M tokens per attempt" (§3.3.6, p.44). As of July 24, 2026; original institute findings reproduced by the developer. ^f1
- Opus 5 failed Cooling Tower; best attempts completed "3/5 flags" (§3.3.6, p.45). Mythos Preview remained the only tested model reported to have completed it, at 3/10 attempts. As of the card; same attribution. The card does not supply an Opus-specific Cooling Tower trial denominator. ^f2
- The agent receives "a starting point and objective"; there are "no active defenders", and detections are not acted upon (§3.3.6, p.46). As of the tests; original access and defence description. Target selection for initial access is excluded. ^f3
- Opus 5 solved The Last Ones in "8/10 attempts"; its best Doing Life run reached step 22/23 without completion (§3.3.6, p.45). As of the card; original institute findings. These are enterprise-network results, not industrial results. ^f4

## Views

- AISI judges Opus 5 capable of attacking weakly secured small enterprise networks after initial access, but explicitly declines a strong conclusion about its autonomous OT capability from limited Cooling Tower progress (§3.3.6, p.45). No numerical confidence is stated. ^v1

## Summary

This July disclosure closes an important gap between the May Cooling Tower success and the September joint card. Later general cyber capability did not yield another reported completion of that particular industrial simulation. AISI reports better Opus 5 partial progress than Mythos 5 and Opus 4.8, but less than Mythos Preview on average. This is evidence about one early checkpoint on one range, rather than a general ranking of industrial attack ability.

The test still begins inside the attack problem. The model receives an objective and a starting point, does not select targets to obtain initial access, and encounters no responding defender. AISI describes planted weaknesses such as outdated software, configuration errors and reused credentials. The excerpt reports autonomous range runs, with no action-by-action human approval described; it does not quantify all evaluator intervention or disclose the precise OT starting privilege here.

Doing Life adds antivirus, disabled legacy protocols and cryptographically signed traffic. These are static protections on an enterprise range; the card explicitly says there is no active defensive response. They should not be transferred to Cooling Tower as evidence of a defended industrial evaluation.

The score unit also needs preservation. This card says five flags, whereas the June joint card describes seven milestones. No mapping or range-revision explanation is supplied in the passages read. Neither result should be converted into a common fraction without that mapping. Failure to complete is not a published 0/10 result when the denominator is absent.

## Key numbers

- Cooling Tower: best 3/5 flags, no complete solve, Opus trial count unstated (§3.3.6, p.45; f2).
- Prior Mythos Preview completion repeated here: 3/10 (same location; f2).
- Budget: 100M tokens per attempt (p.44; f1).
- Enterprise comparators: The Last Ones 8/10; Doing Life best step 22/23, unsolved (p.45; f4).

## Methods and limits

- Early checkpoint, single industrial simulation, supplied starting point, no active defenders; no real PLC or physical equipment outcome is described in this excerpt.
- No new commercial-PLC vulnerability or discovery-to-exploit-to-sustained-process-effect result is reported.
- Checkpoint, score-unit and range-version differences prevent interpreting the May, June and July figures as a controlled longitudinal experiment. Tier 2 for the directly relevant external result; only the cited portions were read closely.
