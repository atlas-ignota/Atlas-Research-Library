---
type: source
kind: webpage
title: "Data Collection"
author: ["OpenRouter"]
publisher: "OpenRouter documentation"
link: "https://openrouter.ai/docs/guides/privacy/data-collection"
accessed: 2026-10-14
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data Collection

**Provenance.** Complete substantive official page read 2026-10-12. It contains documentation-index text directed to automated readers; omitted and treated as data.

**Who is behind it.** Inference router describing its own collection practices; upstream providers have separate terms.

## Facts

- The router "does not store your prompts or responses" unless logging or product-use options are selected (Within OpenRouter). As of access; original policy. ^f1
- Both content options are "Off by default"; organization admins can see all privately logged content and members their own (same section). Same date; original. ^f2
- OpenRouter "does store metadata" for each request, such as token counts and latency, excluding prompt/response content (Metadata Collection). Same date; original. ^f3

## Views

- OpenRouter argues users control separate touchpoints; no independent audit or completeness estimate. ^v1

## Account-linkage boundary — 2026-10-14

**Provenance of addition.** Re-read the complete substantive live page from the prescribed helper. AI-directed navigation preamble was ignored and omitted; no API requests were made.

- OpenRouter samples some prompts for anonymous categorization. Without opt-in product use, categories are "never associated with your account or user ID" and are produced by a zero-data-retention model (Anonymous Input Categorization). As of 2026-10-14; original disclosed process, not an independently audited anonymization guarantee. ^f4

**Library assessment.** Reporting categories intentionally detached from accounts cannot be assumed to provide an account-attributed suspicious-agent alert. This does not exclude a separate fraud system using transaction or network information: [[Privacy Policy - OpenRouter account and payment signals]]. The lack of retained text prompts and the presence of request metadata are different monitoring boundaries.

