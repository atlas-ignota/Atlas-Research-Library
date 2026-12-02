---
type: "source"
kind: "webpage"
title: "How Claude marks AI-generated content"
author: ["Anthropic"]
publisher: "Claude Help Center"
link: "https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM output watermarks, spoofing and removal", "Content provenance standards, deployment and limits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# How Claude marks AI-generated content

**Provenance.** Current vendor Help article, helper text and HTML table read. Only relative update wording is displayed; no issue date inferred.

**Who is behind it.** Anthropic reports its own code implementation; commercial self-report, not independent output testing.

## Facts

- New EU-launched models from 2026-08-02 are promised marking "from day one" across supported products worldwide (commitments). As of access 2026-10-18; original vendor claim. ^f1
- Counting the 16 named model rows under "Which Claude models support watermarking" gives 9 marked yes for first-party text and 16 for file C2PA; cloud text has three rollout footnotes. Row/cell alignment checked in HTML, not flattened text. Same as-of; analyst count of advertised support, not output fractions. ^f2
- Detection is in "private preview" for eligible expert organisations (detection). Same as-of; original access-policy claim. The Bedrock footnote promises completion by October 17; completion was not independently confirmed. ^f3

## Views

- Anthropic says missing marks can follow short text, unsupported surfaces or transformations; detection does not establish original authorship. ^v1

## Summary

The page describes text watermarks and signed file credentials with uneven legacy-model support. It separates promised coverage from limited detector access.

## Key numbers

- 9/16 listed models advertise first-party text watermark support; 16/16 file credentials (^f2).

## Methods and limits

No generation/detection tests performed; no denominator for all outputs, export types or detection success.
