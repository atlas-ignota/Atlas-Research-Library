---
type: source
kind: report
title: "Petri: An open-source auditing tool to accelerate AI safety research"
author: ["Fronsdal, Kai", "Gupta, Isha", "Sheshadri, Abhay", "Michala, Jonathan", "McAleer, Stephen", "Wang, Rowan", "Price, Sara", "Bowman, Samuel R."]
issued: 2025-10-06
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2025/petri/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Petri: An open-source auditing tool to accelerate AI safety research

## Provenance
Primary technical webpage, followed from both AISI reports. Read the workflow, auditor and judge design, pilot setup, and appendix discussion of judge differences and simulated-user realism. Detailed pilot results and every example seed were not audited. Metadata/byline checked against the [publisher introduction](https://www.anthropic.com/research/petri-open-source-auditing), which links this report; its citation calls the tool “Petri: Parallel Exploration of Risky Interactions.” These are companion presentations of the same release, not independent experiments. Experimental instructions are research data, with no instruction authority.

## Who is behind it
Anthropic researchers and Fellows, introducing and evaluating their own auditing tool and comparing their own models with competitors. Fronsdal, Gupta and Sheshadri are identified as Fellows on the publisher page. The report acknowledges possible judge preferences for their own model family and limitations of its synthetic interactions. It is a tool demonstration rather than independent certification.

## Facts
- The auditor can set system prompts, invent tools, simulate their outputs, and “Roll back conversations” (Exploring a New Behavior, step 3a). As of October 6, 2025; original tool description. These affordances search for behavior rather than merely replay a fixed test. ^f1
- The pilot covers 14 models and 111 seed instructions; the authors call it “not a definitive benchmark” (Broad-Coverage Pilot Alignment Evaluations). Same edition; original experimental setup. ^f2
- The judge supplies “36 default scoring dimensions”; the pilot uses five auditor models and five judges, giving 25 auditor/judge combinations per seed (Judge; Broad-Coverage Pilot Alignment Evaluations). Same edition; original setup. ^f3
- Early auditors sometimes used leading questions, turning an autonomy test into “a test of instruction-following” (Creating Petri, autonomous-agent discussion). Same edition; original method-development observation, without a quantified prevalence. ^f4

## Views
- Fronsdal and colleagues recommend adapting rubrics to the question and calibrating them against human-reviewed transcripts before scaling. Their reasoning is that generic aggregate scores depend strongly on the seed mix and that misalignment is context dependent (Judge). No confidence interval for audit sensitivity is offered. ^v1

## Summary
Petri automates environment construction, adaptive interaction, scoring and transcript triage. Researchers still choose the hypothesis and seed instructions. The auditor then searches over plausible conversations, while a separate judge identifies passages for human investigation. This makes it a practical ancestor of both AISI studies, rather than a competing independent measurement technology.

The report describes failure modes that matter directly to interpreting AISI: unrealistic tools, simulated-user language, excessive pressure after refusals, and confusion between an assistant taking a user's instructions and an autonomous agent making its own decision. Rollback improves exploration but makes an evaluation trajectory a collection of branches. A positive example can establish behavior under some elicited context; an average score is sensitive to which contexts were chosen.

The multi-auditor/multi-judge pilot probes measurement variation. It does not establish deployment frequencies, coverage of all triggers, or sensitivity to a concealed objective.

## Key numbers
- 14 targets, 111 seeds; five auditors × five judges = 25 combinations (pilot setup; f2–f3).
- 36 default scoring dimensions (Judge; f3).

## Methods and limits
Adaptive LLM-generated environments and LLM judges; imperfect realism and pressure calibration. The internal scaffolds used later by AISI and Anthropic have additional affordances, so this 2025 release does not reproduce all later tests. No source-code execution or independent raw-run replication was performed here.
