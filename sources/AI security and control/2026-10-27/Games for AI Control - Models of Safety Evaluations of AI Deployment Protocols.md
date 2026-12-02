---
type: "source"
kind: "paper"
title: "Games for AI Control: Models of Safety Evaluations of AI Deployment Protocols"
author: ["Griffin, Charlie","Thomson, Louis","Shlegeris, Buck","Abate, Alessandro"]
issued: 2024-09-12
publisher: "arXiv"
link: "https://arxiv.org/abs/2409.07985"
doi: "10.48550/arXiv.2409.07985"
arxiv: "2409.07985"
edition: "arXiv v2, 2026-05-07"
other-versions: ["https://arxiv.org/html/2409.07985v2"]
accessed: 2026-10-27
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["AI control protocols and their limits"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Games for AI Control: Models of Safety Evaluations of AI Deployment Protocols

## Provenance
Imported the Escher draft; original arXiv v2 formalization, trusted-monitor example, audit-exhaustion rule and result/limitation passages checked. Bibliography records the first arXiv issue; the read revision is dated 2026-05-07.

## Who is behind it
Oxford and Redwood Research authors develop and evaluate their own formalization. The inspected author byline establishes those affiliations; funding was not independently established in this import.

## Facts

- Red models a scheming system that is "memoryless" (section 3); the case study gives Red only a null observation, implying "I.I.D backdoor chance at each timestep" (section 4, footnote 13). Original v2 model assumptions, 2026-05-07. ^f1

- When an audit is requested after budget exhaustion, "the code is run instead" (section 4). The default human auditor is "perfectly accurate" (section 2, footnote 3), an assumption relaxed later. Original formal rules, 2026-05-07. ^f2

## Views

- Griffin and coauthors find improved modeled safety/usefulness tradeoffs from alternative auditing/defer protocols and examine audit-budget and auditor-error assumptions (section 6). These are conditional model results, not a general deployment guarantee. ^v1

## Summary
AI-Control Games distinguish an honest setting for usefulness from an adversarial setting for safety. A defender chooses how to use, defer or audit an untrusted system, while a restricted red player supplies attacks. The formalization makes finite audit resources explicit and permits analysis of protocol tradeoffs. A particularly consequential implementation rule is that trying to audit after the budget runs out instead executes the code. Human auditing is perfect by default, although the authors separately relax that premise. The general formalization gives Blue history-dependent policies while Red is memoryless; the reported trusted-monitoring results focus on memoryless blue protocols as well. The paper uses existing monitor-score data and modeled distributions to explore additional protocols, rather than independently establishing the behaviour of arbitrary future adversaries. It therefore helps identify what a safety evaluation assumes and which intervention is being evaluated, while leaving robustness to richer private-memory adaptation and changed score distributions unresolved.

## Methods and reading limits
Selected sections 2-4, 6 and contextual passages checked. Proofs, solver implementation, plots and replication not independently audited. Exact-version HTML is the full-text edition; section headings replace page numbers.
