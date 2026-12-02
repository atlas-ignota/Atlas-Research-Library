---
type: source
kind: paper
title: "Reason Less, Verify More: Deterministic Gates Recover a Silent Policy-Violation Failure Mode in Tool-Using LLM Agents"
author: ["Reddy, Vikas","Challaram, Sumanth Reddy","Basu, Abhishek"]
issued: "2026-07-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.07405"
doi: "10.48550/arXiv.2607.07405"
arxiv: "2607.07405"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2607.07405v2"
imported-from: "inbox/dot escher 2026-10-15/Deterministic Gates - Replicated Lift Is Not General Safety.md"
---

# Reason Less, Verify More: Deterministic Gates Recover a Silent Policy-Violation Failure Mode in Tool-Using LLM Agents

## Provenance

Candidate from dot escher 2026-10-15/Deterministic Gates - Replicated Lift Is Not General Safety.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Pinned v2 HTML byline, §§3–5, Tables 2/6 and limitations excerpts; c 515 d 51 cc 310 b 78 b.txt. Reviewed edition: 2607.07405 v2,11 July 2026 (v1 date in draft 8 July).

Read text: [primary edition](https://arxiv.org/html/2607.07405v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

Reddy independent; Challaram IIT Kharagpur; Basu MIT. Independent/IIT Kharagpur/MIT authors evaluate their gates; affiliations reported, expertise/funding unverified.

## Facts

- Original gpt 4 o-mini success 74/250→105/250; replication 231/750→323/750. "Replication n=15" (Table 2). As of 2026-07-11. Original study or issuing organization’s own account. Disjoint seeds; original+12.4 percentage points, replication+12.3 percentage points with 95% CI[4.1,21.3]. Same 50-task set remains. ^f1

- Gate implementation executes original call on gate exception. "fail-open" (§3.2). As of 2026-07-11. Original study or issuing organization’s own account. Guarantee depends on predicate returning normally. ^f2

- Precision differs sharply by gate. "True blocks" (§5.5 Table 6). As of 2026-07-11. Original study or issuing organization’s own account. Cancellation 161/161 versus baggage 2/42; labels use reference trajectory, not independent policy adjudication. ^f3

## Views

- Authors recommend audited action-boundary gates for state-decidable policy rules. Analyst inference: bounded utility gain and a local enforcement property do not establish general safety. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Read-only gates improve final-state airline task success by blocking policy violations that tools otherwise accept silently. Replication across new seeds supports repeatability on the same tasks. A per-gate audit shows most precision comes from the cancellation gate while baggage gating mostly blocks allowed reference calls.

## Key numbers

- Original gpt 4 o-mini success 74/250→105/250; replication 231/750→323/750. (Table 2).

## Methods and limits

50 airline tasks;5 original and 15 disjoint replication seeds; five candidate gates, four promoted. Ground truth is benchmark reference trajectory. Fail-open exceptions, same-task gate construction/evaluation, absent prompt/reflection baselines and informative-rejection confound limit generalization. No independent artifact validation.
