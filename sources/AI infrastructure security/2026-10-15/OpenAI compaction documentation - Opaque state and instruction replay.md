---
type: source
kind: webpage
title: "Compaction; Compact conversation (OpenAI API documentation)"
author: ["OpenAI"]
publisher: "OpenAI"
link: "https://developers.openai.com/api/docs/guides/compaction"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OpenAI compaction documentation: opaque state and instruction replay

## Provenance
Read official compaction guide overview and standalone-output sections, plus the compact method's instructions field on 15 October 2026. Undated pages; issued omitted. Used OpenAI Docs skill for this narrow documentation question. Companion reference: https://developers.openai.com/api/reference/resources/responses/methods/compact .

## Who is behind it
Vendor documentation for its own API. Authoritative on intended interface semantics; no behavioral evaluation or public per-constraint retention guarantee is supplied in the sections read.

## Facts
- The guide says the retained item is "opaque and not intended to be human-interpretable" (Overview). It carries key state/reasoning rather than exposing a human-auditable list of every retained prohibition. Original specification, as of 15 October 2026. ^f1
- For standalone compaction, "do not prune /responses/compact output"; the returned window can contain retained items beyond the encrypted summary and is the canonical next input (Standalone compact endpoint). Original specification, same date. ^f2
- The method reference states prior instructions "will not be carried over" when using previous_response_id (instructions field). This is a separate API instruction-chaining rule, not evidence that compaction deletes every system/developer message. Original specification, same date. ^f3

## Views
- OpenAI presents compaction as a balance between quality, cost and latency. ^v1

## Summary
The guide specifies how to pass server-side or standalone compacted state into subsequent responses. It does not establish a measured success rate for preserving approvals, explicit denials or forbidden effects over repeated compactions.

Application instructions and model-carried conversational memory need separate treatment. Previous-response chaining has its own documented instruction semantics, while the standalone output is a complete canonical window. Neither API description proves enforcement of an outcome boundary; that requires a preserved authoritative policy record and observed action/state evidence.

## Key numbers
No retention or authorization-enforcement rate reported in the sections read.

## Methods and limits
Documentation snapshot only. No API calls, opaque-item inspection or native Codex product experiment. Do not infer CLI compaction guarantees from this API page.
