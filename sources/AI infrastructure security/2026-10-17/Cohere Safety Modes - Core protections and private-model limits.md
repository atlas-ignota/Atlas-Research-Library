---
type: source
kind: webpage
title: "Safety Modes"
author: ["Cohere"]
publisher: "Cohere documentation"
link: "https://docs.cohere.com/docs/safety-modes"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety Modes

**Provenance.** Read built-in protections, parameter behavior, model-version changes and disabling sections. The header contains machine-reader instructions, omitted. No publication date shown.

**Who is behind it.** Cohere describes safeguards in its own model interface. Claimed nonadjustability is an intended product property, not an adversarial robustness result.

## Facts

- Named Command models have core-harm protections said to be "always operative and cannot be adjusted" (Built-in Protections). As read 2026-10-17; original developer claim, including Command A/A+/A Vision, R7B, R/R+. ^f1
- Contextual mode is the default; tools/documents force Contextual "regardless of the specified value" (Feature Compatibility). Same date; documented interface behavior. ^f2
- Disabling Safety Modes is supported for older models but "not available with Command R7B and newer models" (How Does it Work?; Disabling Safety Modes). Same date; model-version qualification, not a universal offline-container guarantee. ^f3
- For Command A Reasoning with reasoning enabled, the page says safety modes are "not optimized" and recommends close monitoring in sensitive contexts (Reasoning Models). Same date; original developer limitation. ^f4

## Views

- Cohere presents Strict as suitable for general/enterprise use and Contextual as permitting a broader range of legitimate content while preserving core protections. No quantitative confidence or jailbreak test is supplied. ^v1

## Summary

Safety Modes provides a product-level way to alter acceptable output behavior without representing every safety mechanism as a remote classifier. Strict and Contextual differ in the range of sensitive content they permit. The guide also describes baseline harms that are supposed to remain prohibited across modes.

The model generation matters. Newer Command models do not offer the older Off mode, and RAG/tool configurations force Contextual. The separate reasoning warning shows that even an advertised safety interface has model and operating-mode limitations.

For disconnected deployments, these documented behaviors are evidence of intended embedded/prompt-based safeguards, not evidence that Cohere monitors private inference or can revoke a copied container. The guide alone does not establish that a particular air-gapped image implements this exact interface, and it supplies no independent measurement of resistance to prompt changes, fine-tuning or host tampering. Confirming an installation needs its image/version and supported API documentation.

## Key numbers

No accuracy, jailbreak rate or private-deployment coverage denominator is given.

## Methods and limits

Developer guide, no live tests. The separately read Chat v1 reference marks safety-mode compatibility with private deployment but uses NONE where this guide uses OFF; that version discrepancy is a lead, not silently resolved here.
