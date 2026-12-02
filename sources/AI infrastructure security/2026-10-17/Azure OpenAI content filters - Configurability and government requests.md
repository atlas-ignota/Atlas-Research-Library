---
type: source
kind: webpage
title: "Configure content filters (classic)"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/content-filters"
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

# Configure content filters (classic)

**Provenance.** Read the substantive official configuration guide, including default filtering, the configurability table and footnote, other filters and request overrides. The old Azure AI Services URL redirects here. An authorization banner appears, but the article text is readable. This is a changing guide, not a classified service agreement.

**Who is behind it.** Microsoft documents its own hosted content-safety system. No independent effectiveness test or government tenant configuration is supplied.

## Facts

- The filters are external to the generative model: "runs alongside the core models" (opening paragraph). Four harm classes are assessed; medium/high severity is blocked by default on prompts and completions. As read 2026-10-17; original vendor documentation. ^f1
- Completion-filter removal requires approval; the table lists "If approved" for both no filters and annotate-only completions. The footnote supplies a distinct "Azure Government - Request Modified Content Filtering" route (Understand content filter configurability). Same date; documented available configuration, not evidence that any agency obtained approval. ^f2
- Annotate-only "Disables the filter functionality" while returning annotations (configuration table). Same date; original configuration semantics. ^f3
- Direct-attack prompt shields and protected-material controls are default-on; indirect-attack detection is default-off (Understand other filters). Same date; guide defaults, not verified classified defaults. Exact status fragment: "Off". ^f4

## Views

- Microsoft recommends iterative red teaming and stress testing to choose filter settings rather than promising perfect coverage (Follow best practices); no numeric confidence supplied. ^v1

## Summary

The guide documents a Microsoft-operated safety layer rather than OpenAI receiving traffic. It describes multiclass harm filters alongside the core models and additional binary classifiers. Customers can adjust harm thresholds independently for input and output. Current wording permits input filtering changes more freely, while removing completion filtering requires modified-filter approval. Approved customers can select no filtering or annotation without blocking. The Government-specific application link matters because a configuration exception process exists; it does not identify which government deployments use it.

Other controls have different defaults and purposes. Direct prompt attacks, indirect prompt injections, protected text/code, grounding and personal information should not be collapsed into one generic safety switch. Nor does a filter setting establish storage of prompts, human misuse review, or a developer's ability to revoke service; those are separate service features and terms.

This page is specifically for the classic Foundry portal and does not describe the new portal's full behavior. Most importantly for the research question, it does not say which controls are present or compulsory in Azure Government Secret or Top Secret. The note supplies the general documented mechanism and the Government exception route, preserving the remaining classified-scope uncertainty.

## Key numbers

- Four harmful-content classes and four severity levels; default threshold blocks medium/high (opening paragraphs).
- No detection-accuracy measurement or classified deployment denominator.

## Methods and limits

Configuration documentation and table/footnote read; no portal/API experiment or classified authorization inspection. Table labels were checked in their surrounding configuration descriptions.
