---
type: "source"
kind: "post"
title: "Guarding AI memory"
author: ["Isak, Natalie","Cooley, Sarah"]
issued: "2026-06-22"
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2026/06/22/guarding-ai-memory/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guarding AI memory

**Provenance.** Primary vendor explanation, found while following deployed Copilot disclosures. Read memory creation/storage/observability and availability caveats. Hypothetical attack story is not counted as an additional incident.

**Who is behind it.** Microsoft software engineer Natalie Isak and Principal AI Security Program Manager Sarah Cooley, describing their employer's product. Credits MSRC cases from Rehberger, Måløy and Zror. No independent efficacy test is supplied.

## Facts
- Microsoft says classifiers inspect writes and M365 Copilot runs "Task Adherence checks on every explicit memory write" (Memory Creation). Original vendor implementation claim, as of 2026-06-22; this aligns tool use with user intent rather than trusting page instructions. ^f1
- Copilot "records when a memory is updated" in organizational audit logs, and analysts can join the "MemoryUpdated" field in Defender/Sentinel analytics (Observability). Original vendor availability claim, as of 2026-06-22; no individual rollout day given. ^f2
- Described controls are "capabilities available today", subject to "configuration, licensing, and service availability" (paragraph following capability table). Original vendor claim, June 22, not a dated assertion that every tenant had every feature earlier. ^f3

## Views
- Microsoft frames memory as a governed lifecycle requiring controlled writes, storage, retrieval, expiration and auditability; it describes protection as iterative rather than a final solution (guiding framework). ^v1

## Summary
This source supplies vendor-side implementation evidence to pair with the researcher disclosures. It identifies write-time sanitization and tool-intent checks, then treats durable memory as enterprise data requiring policy and investigation support. Audit events can help trace memory changes; availability depends on the stated service conditions.

## Key numbers
- June 22, 2026 is the publication/as-of date, not an exact patch or rollout date. No detection rate, adaptive attack result or false-positive estimate.

## Methods and limits
- Product-owner description. A claim that every explicit write is checked does not independently establish complete coverage, successful removal of prior poison, or protection of every inferred-memory path.
- The article's exfiltration scenario is explicitly hypothetical.
