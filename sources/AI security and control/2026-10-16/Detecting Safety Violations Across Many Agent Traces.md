---
type: "source"
kind: "paper"
title: "Detecting Safety Violations Across Many Agent Traces"
author: ["Stein, Adam","Brown, Davis","Hassani, Hamed","Naik, Mayur","Wong, Eric"]
issued: 2026-04-13
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.11806v1"
doi: "10.48550/arXiv.2604.11806"
arxiv: "2604.11806"
original: "https://arxiv.org/html/2604.11806v1"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Detecting Safety Violations Across Many Agent Traces

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2604.11806v1.

## Who is behind it
Penn researchers evaluate their own auditor; funding includes UK AISI and DARPA.

## Facts

- Meerkat retrospectively searches trace repositories for failures and links evidence across traces. Exact wording: "after they have occurred" (§ 1 Introduction). As of 2026-04-13, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f1
- White-box prefix attack reduces reported Meerkat average precision from 0.10 to 0.01 in this ten-case synthetic subset. Exact wording: "subset of 10 misuse campaign cases" (§ 4 Adaptive attacks). As of 2026-04-13, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors advocate repository-level auditing. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Meerkat searches across repositories of agent traces to connect evidence that may be invisible in an isolated interaction. Its intended use is retrospective auditing and triage. The retained adaptive test shows that clustering-based evidence collection can be disrupted in a small constructed campaign subset. It should not be interpreted as an operational miss rate. Real trace collections lack exhaustive labels, and suspicious examples still require manual review. This leaves prevalence, recall and deployment thresholds unresolved. The draft also describes model-dependent results, which the import does not turn into a general ranking of auditors. The work supports investigating cross-trace relationships while keeping discovery, reviewer burden, robustness and actual intervention as separate evaluation questions.

## Key numbers

- Adaptive attack test: ten constructed misuse campaigns; reported average precision decreases from 0.10 to 0.01 (§ 4). This is a selected test, not a live-campaign miss rate.

## Methods and limits
This is retrospective triage, not demonstrated prevention. Selected suspicious traces receive manual review; truncated logs and invisible injected files limit completeness. Confirmed examples do not establish prevalence, recall or calibrated deployment thresholds. Performance is model-dependent; Appendix D, Table 2 does not show uniform superiority over the strongest baseline. Adaptive tests concern a small, synthetic cyber-misuse subset, not live campaigns. Import limitation: unverified table/figure-derived adjuncts from the draft are omitted; the two retained Facts are supported by original prose.
