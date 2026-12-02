---
type: "source"
kind: "post"
title: "Measuring and improving coding audit realism with deployment resources"
author: ["Kissane, Connor","MacDiarmid, Monte","Roger, Fabien"]
issued: "2026-03-23"
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2026/coding-audit-realism/"
original: "https://alignment.anthropic.com/2026/coding-audit-realism/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Measuring and improving coding audit realism with deployment resources

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Measuring and improving coding audit realism with deployment resources.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://alignment.anthropic.com/2026/coding-audit-realism/); this is a source reading, without experimental replication.

## Who is behind it

Kissane: Anthropic Fellows Program; MacDiarmid and Roger: Anthropic. Research done in Anthropic Fellows Program; developer evaluation of their own Petri auditing resources.

## Facts

- Deployment prompts/tools/codebases improve judge-confusion realism win rate from 4.6% to 32.8% across five reward-hacking audit scenarios, without a significant hack-rate change. Exact excerpt: "from 4.6% to 32.8%" (Introduction; Results, Resources improve realism of reward hacking audits). As of 2026-03-23. original audit experiment ^f1
- Ten audits per scenario/affordance evaluate final Petri branches, rather than all attempted branches. Exact excerpt: "only evaluate the final branch" (Results, Resources improve realism of reward hacking audits). As of 2026-03-23. original evaluation procedure ^f2

## Views

- Authors recommend giving auditing agents relevant deployment resources while recognizing that scenario implausibility can bottleneck realism. ^v1

## Summary

The study asks an LLM judge to distinguish synthetic Petri audit transcripts from actual deployment transcripts. Adding real system prompts, tool definitions and codebases improves average realism win rate from 4.6% to 32.8% across five reward-hacking scenarios, with ten audits per seed and only the final branch scored. Sonnet 4.5 hack rates do not significantly change. Comparison data are narrow: 25 transcripts from the first author's Claude Code use or a 30-transcript mixed coding/WildChat set (Methods). In a shutdown scenario, resources alone leave realism near zero; rewriting the scenario reaches 15.0%, or 19.3% with resources (Results). Judge confusion measures comparative transcript distinguishability, not the acting model's actual belief or detection of misalignment.

## Methods and limits

Main Methods/Results/Limitations and selected appendix analyses; no prompt appendix, image digitization, code or replication.

Small selected comparison sets; judge/model dependence; agentic coding scope; resource bank closely matched to scenarios; no demonstrated improvement in misalignment discovery.

## Import checks and corrections

- Date/byline verified in original header; bib:page. Keep tier1; avoid equating realism win rate with target belief.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://alignment.anthropic.com/2026/coding-audit-realism/
