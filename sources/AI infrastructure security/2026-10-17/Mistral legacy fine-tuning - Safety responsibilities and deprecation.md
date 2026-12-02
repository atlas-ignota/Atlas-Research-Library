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
title: "Fine-tuning API (legacy)"
author: ["Mistral AI"]
publisher: "Mistral Docs"
link: "https://docs.mistral.ai/resources/deprecated/customization"
tier: 2
---

# Fine-tuning API (legacy)

**Provenance.** Provider customization guide, read through its evaluation workflow. Current page is deprecated; no publication/deprecation date displayed. No redistribution license was established for a full reproduction.

**Who is behind it.** Mistral's product guidance; customer recommendations are distinct from compulsory provider controls.

## Facts

- **Status:** "This feature is deprecated and is no longer actively supported" (opening warning). As of 2026-10-17; original status, not a dated shutdown announcement. ^f1
- **Endpoint:** after training, "you can access your custom model via your own model API endpoint" (Step 5). As of access; original legacy hosted-workflow description, separate from its OSS route. ^f2
- **Customer tests:** "remember to include Safety Evals in your Eval set" after endpoint availability (Step 6). As of access; original recommendation. ^f3

## Views

- Mistral recommends safety tuning, moderation classifiers, development/assurance evaluations, red teaming, external evaluation and continuing monitoring (Steerability; Steps 6–7). No quantified confidence is supplied. ^v1

## Summary

This is evidence of a customer safety workflow, rather than a specified provider deployment veto. The page does not establish a harmful-data threshold or compulsory derivative-release test; that absence also does not prove hidden controls never existed. Its deprecation status limits present-day applicability. Open-weight Mistral attack experiments cannot substitute for tests of this hosted route.

## Key numbers

- No mandatory thresholds or measured attack success rate reported.

## Methods and limits

Provider guidance only; targeted searches found no primary hosted-Mistral safety audit. Summary shortened to avoid extensive reproduction.
