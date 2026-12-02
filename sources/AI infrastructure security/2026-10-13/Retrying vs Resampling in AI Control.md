---
type: source
kind: paper
title: "Retrying vs Resampling in AI Control"
author: ["Lucassen, James", "Kaufman, Adam"]
issued: 2026-05-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.26047"
arxiv: "2605.26047"
license: "CC BY 4.0"
tier: 1
bib: verified
bib-checked: 2026-10-13
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["AI control protocols and their limits", "AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
csl-type: preprint
---

# Retrying vs Resampling in AI Control

**Bibliographic check — 2026-10-13.** The supplied helper returned HTTP 429 on both attempts. The [arXiv record](https://arxiv.org/abs/2605.26047) and its citation metadata confirm the title, James Lucassen and Adam Kaufman, first submission May 25, 2026, and identifier 2605.26047. The record has a May 26 revision (v2); the reading note and retained PDF use v1. Bibliography is page-sourced; no independent journal-retraction check was completed in this pass.

**Provenance.** Read [v1](https://arxiv.org/html/2605.26047v1) with a reader, §§2–6 and audit/attack appendices. Bibliography checked against the arXiv page on 2026-10-13 after the helper was rate-limited. The source contains text addressed to AI agents. Those passages are omitted from the retained full text.

**Who is behind it.** Redwood researchers test successor resampling protocols in BashArena 1.1.

## Facts

- Audit budget: "0.3%" of honest steps, about 7% of trajectories (§2.2); original assumption, May 2026. ^f1
- Feedback retrying yields "60% safety": −2.6 percentage points, 95% CI [−11.2,+6.0], against responsive attacks (§4.1); original, May 2026. ^f2
- Five-sample maximum aggregation raises safety ~61→71%, +10.2 points [6.1,14.3] (§5/Figure 3); maximum uses "second-highest tie breaking" (§5). Original, May 2026. ^f3

## Views

- Authors leave retrying's equilibrium effectiveness unresolved because feedback can help attackers (§4.3). ^v1

## Summary

Opus 4.6 proposes actions; MiMo-V2-Flash monitors. Retrying exposes rejection history/rationale, whereas resampling keeps context fixed. Additional samples can supply incriminating evidence without changing executed actions. Maximum aggregation helps here, reversing earlier minimum-based findings. Executing the least suspicious sample adds only 3.9 points with an interval crossing zero (§6.1).

## Key numbers

0.3% steps/~7% sessions; ~61→71% safety (^f1–^f3).

## Methods and limits

Synchronous perfect audits assumed; paired hierarchical bootstrap; no coordination/latency test. Appendix B.2 budget formula and explanatory prose appear inconsistent; not reconciled.
