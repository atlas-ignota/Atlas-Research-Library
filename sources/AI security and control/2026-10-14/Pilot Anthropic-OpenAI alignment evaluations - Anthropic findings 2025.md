---
type: "source"
kind: "post"
title: "Findings from a Pilot Anthropic—OpenAI Alignment Evaluation Exercise"
author: ["Bowman, Samuel R.","Srivastava, Megha","Kutasov, Jon","Wang, Rowan","Bricken, Trenton","Wright, Benjamin","Perez, Ethan","Carlini, Nicholas"]
issued: "2025-08-27"
publisher: "Anthropic Alignment Science"
link: "https://alignment.anthropic.com/2025/openai-findings/"
accessed: "2026-10-14"
tier: 2
areas: ["AI security and control"]
topics: ["Third-party evaluation and audit of frontier AI"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Pilot Anthropic–OpenAI alignment evaluations — Anthropic findings

**Provenance.** Read introduction, scope, principal findings, scaffolding, limitations and reflections. Also read the other company's [parallel report](https://openai.com/index/openai-anthropic-safety-evaluation/) introduction and reflections: a separate evaluation report, not another edition. Embedded prompts address tested models; none are reproduced here.

**Who is behind it.** Anthropic researchers evaluating both their competitor and their own systems; developer interest and unequal model familiarity constrain comparisons.

## Facts

- June/early July 2025 exercise tested "one another’s leading public models": four OpenAI and two Claude models were compared (Introduction; Scope). Original participant account. ^f1
- Testing used a "public developer API" and relaxed some external safeguards (Scope). As of the pilot; original methods, not an audit of whole-company operations. ^f2
- They "exchanged results" before publication (Scope). Original account of private feedback followed by public reports. ^f3

## Views

- Authors expect coordinated cross-lab efforts to be a "small part of our safety evaluation portfolio" because of logistical cost; open materials offer greater scale (Reflections). Qualitative expectation, no adoption estimate. ^v1

## Summary

The pilot demonstrates reciprocal evaluation and prior feedback. Tests probed model behavior and oversight-evasion capabilities under simulations, with methodological caveats.

Library inference: rivals accepted a bounded technical exercise, which is meaningful evidence of cooperation. It does not establish willingness to accept organizational grades, compulsory corrective recommendations or executive sanctions. A next trial should specify those additional commitments explicitly. Model-level discoveries should be followed through to documented changes and retesting; publication of a comparative chart is not itself evidence of risk reduction. Neutral scaffolds and assessor independence also matter when rivals judge one another.

A further Library inference concerns independence. Reciprocal access provides another perspective, but each participant also has interests in how its own systems and its competitor are represented. Review agreements should therefore state how disagreements about methods or conclusions are handled, which findings remain private, and who can verify later corrections. A repeat exercise could test whether the relationship becomes more informative over time without making the reviewers mutually reluctant to criticize. That possibility is a hypothesis, not a claim about the participants' conduct.

Those outcomes would help distinguish a durable review institution from a useful, isolated research collaboration.

## Key numbers

- Six compared models: four OpenAI, two Claude (Scope).

## Methods and limits

Public APIs, artificial scenarios, unequal access, Claude-optimized scaffolding and missing private reasoning access limit comparability. No institutional rating regime or independently verified remediation effect reported.
