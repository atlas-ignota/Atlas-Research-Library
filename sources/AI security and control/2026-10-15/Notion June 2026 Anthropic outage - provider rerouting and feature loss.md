---
type: "source"
kind: "report"
title: "Anthropic's Opus 4.7 and 4.8 models are experiencing degraded performance"
author: ["Notion"]
issued: "2026-06-07"
publisher: "Notion Status"
link: "https://www.notion-status.com/incidents/01KTG57E25Q5HMD09E07VM4DQR"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Anthropic's Opus 4.7 and 4.8 models are experiencing degraded performance

## Provenance

Read the complete substantive original incident via the prescribed helper; web retrieval itself could not open the page. June 7 displayed updates run 04:25–04:43; the delegated reader checked underlying UTC timestamps. No full provider postmortem is linked.

## Who is behind it

Notion reports its own Notion AI/Agent mitigation and expected user experience. No affected-user denominator or independent quality measurement is supplied.

## Facts

- Notion reported failures for Opus 4.7/4.8, disabled all Anthropic choices and moved requests to other suppliers before the first identified update. Exact anchor: "requests have been rerouted to alternative providers" (Identified update, June 7 04:25). As of 2026-06-07. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- The operator expected most users to continue with little interruption, while model-specific capabilities were unavailable. Exact anchor: "Anthropic-specific features remain unavailable" (Identified update). As of 2026-06-07. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

## Views

- Notion expects broad continuity after rerouting, with feature loss. Its claim is most users should be able to continue, not a measured completion or success percentage. No confidence interval is given. ^v1

## Summary

This is a direct operational account of replacement-provider routing coupled with graceful loss of features. Availability of Notion AI as a whole did not imply continued access to the selected model or every feature. The first public update already described the mitigation as active, so the interval until the resolved update measures neither detection nor time to switch.

For recall planning, the case suggests that product design can preserve a generic assistant while withholding functions tied to a specific model. What it costs depends on which capabilities are lost and whether the substituted output meets workflow requirements. The source supplies no such comparison or financial valuation.

## Key numbers

- About 18 minutes between displayed identified/resolved updates; precise delegated JSON interval 18m32s. Neither is detection-to-switch latency.

## Methods and limits

- Alternative models/providers are unnamed; no raw traffic or user-completion audit.
- Disabling all Anthropic choices is broader than the initially named degraded models, but the note does not establish an industry-wide suspension.
