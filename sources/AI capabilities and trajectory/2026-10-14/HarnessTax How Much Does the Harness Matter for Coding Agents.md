---
type: source
kind: webpage
title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
author: ["Pan, Melissa Z.","Yang, S.","Arabzadeh, Negar","Chiang, Wei-Lin","Stoica, Ion","Zaharia, Matei"]
issued: 2026-09-16
publisher: "Arena / HarnessTax project"
link: "https://canary.arena.ai/blog/coding-agents-harness-tax"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

## Provenance

Imported from the dot draft `HarnessTax - Cost Comparisons Depend on Workload and Harness Definitions.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read article, methods and funding. Project landing page did not render substantive content. Academic/platform research supported by compute/API gifts; no reproduction.

## Facts

- Twenty-one combinations span seven models, three harnesses and "30 randomly sampled tasks from each benchmark", with three attempts each. Experiment Setup. Benchmarks: SWE-bench Lite and Terminal-Bench2.0. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Attempts use native high-effort configurations and a hundred-turn cap; "Turn counts and effort settings follow each harness’s own definitions". Experiment Setup. These are not equal-compute budgets. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Pan: Pan and coauthors argue minimal harnesses can preserve success while reducing spending. Moderate weight for these sampled tasks; close scores do not establish general equivalence or optimal production configurations. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered article, methods and funding. Project landing page did not render substantive content. Academic/platform research supported by compute/API gifts; no reproduction.

Twenty-one combinations span seven models, three harnesses and 30 randomly sampled tasks from each benchmark, with three attempts each. Experiment Setup. Benchmarks: SWE-bench Lite and Terminal-Bench2.0.

Attempts use native high-effort configurations and a hundred-turn cap; Turn counts and effort settings follow each harness’s own definitions. Experiment Setup. These are not equal-compute budgets.

Authors argue minimal harnesses can preserve success while reducing spending. Moderate weight for these sampled tasks; close scores do not establish general equivalence or optimal production configurations.

Task-level bootstrap intervals reflect thirty tasks, not ninety independent task draws. Public benchmark contamination is acknowledged. Native tools, prompts, turn definitions and caching differ; interactive, multi-session workflows remain untested. report costs and outcomes together, using deployment-matched tasks and safety constraints before inferring capability trajectories from harness-specific scores.

Separate performance of a configured model and workflow from general research or agent capability. The relevant follow-up is a prospective comparison with matched tasks, costs, and independent outcome checks, including the conditions excluded by the reported evaluation.

## Key numbers

- Twenty-one combinations span seven models, three harnesses and "30 randomly sampled tasks from each benchmark", with three attempts each. Experiment Setup. Benchmarks: SWE-bench Lite and Terminal-Bench2.0. (Facts ^f1)

- Attempts use native high-effort configurations and a hundred-turn cap; "Turn counts and effort settings follow each harness’s own definitions". Experiment Setup. These are not equal-compute budgets. (Facts ^f2)

## Methods and limits

Task-level bootstrap intervals reflect thirty tasks, not ninety independent task draws. Public benchmark contamination is acknowledged. Native tools, prompts, turn definitions and caching differ; interactive, multi-session workflows remain untested. Analyst: report costs and outcomes together, using deployment-matched tasks and safety constraints before inferring capability trajectories from harness-specific scores.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://canary.arena.ai/blog/coding-agents-harness-tax). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

