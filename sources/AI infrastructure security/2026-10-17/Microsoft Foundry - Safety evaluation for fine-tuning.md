---
type: "source"
kind: "webpage"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Safety evaluation for fine-tuning (preview)"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning-safety-evaluation"
tier: 2
---

# Safety evaluation for fine-tuning (preview)

**Provenance.** Current provider article, read despite a generic authorization banner above the complete content. Last updated 2026-07-31; first-publication date unverified. No redistribution license was established for a full-text copy.

**Who is behind it.** Microsoft documents its own service; this is a control declaration, not an outside audit or a quantified provider attack evaluation.

## Facts

- **Input gate:** "Before training starts, the service evaluates your data for potentially harmful content" (Data evaluation). As of 2026-10-17; original statement. ^f1
- **Release gate:** model evaluation precedes deployment and uses simulated conversations; a failed derivative is undeployable (Model evaluation). Exact quote: "before the fine-tuned model is available for deployment". As of access; original description. ^f2
- **Configuration:** thresholds "can't be modified by customers" through serving-filter configuration; a separate request form permits applications for modified fine-tuning thresholds (opening/Next steps). As of access; original documentation. ^f3
- **Retention:** "Only the resulting assessment (deployable or not deployable) is logged by the service" (Model evaluation). As of access; original statement, not an audited retention finding. ^f4

## Views

- Microsoft presents these checks as risk mitigation grounded in its Responsible AI Standard (opening); no adversarial-evasion confidence estimate is supplied. ^v1

## Summary

Data-import rejection and model-release rejection are distinct enforcement endpoints. The configurable serving filter should not be confused with either. The exception request also matters: describing the evaluation thresholds as universally immutable would overstate the documentation. Neither the existence of the gates nor their privacy arrangements demonstrates that encoded or conditional fine-tuning attacks are detected.

## Key numbers

- No numerical gate threshold, test-set size or attack-detection rate supplied.

## Methods and limits

Provider documentation only; no raw job/events or approved exception inspected. Summary shortened; permitted full text remains wanted.
