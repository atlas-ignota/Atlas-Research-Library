---
type: "source"
kind: "post"
title: "We want to update you on an incident that happened with our Grok response bot on X yesterday"
author: ["xAI"]
issued: "2025-05-16"
publisher: "X"
link: "https://x.com/xai/status/1923183620606619649"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Serving configuration integrity and behavior incidents","Insider threats and access controls at AI organisations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# We want to update you on an incident that happened with our Grok response bot on X yesterday

**Provenance.** Original company statement, read via fetch-source. The historical xAI URL now redirects to the same post ID under SpaceXSI; contemporaneous reporting identifies its author as xAI. Published May 16, 01:08 UTC, equivalent to May 15 Pacific evening.

**Who is behind it.** The operator explaining its own incident; no named investigator, employee identity, independent audit, change diff or review record is supplied.

## Facts
- xAI dates “an unauthorized modification” to “May 14 at approximately 3:15 AM PST” (What happened). Original developer claim as of May 15–16, 2025; scope is the X response bot. ^f1
- It says its “code review process for prompt changes was circumvented” (What we're going to do next). Original claim; mechanism and bypass permissions remain unspecified. ^f2

## Views
- xAI promises public GitHub prompts, additional barriers to edits without review, and a “24/7 monitoring team” for failures missed by automation (next-steps bullets). These are commitments, not audited evidence of implementation. Confidence unstated. ^v1

## Summary
The statement supplies insertion time and claimed review bypass, but no detection or rollback time. [[Grok May off-topic responses - The Verge contemporaneous report]] independently bounds visible disruption. [[Grok prompts - published repository history]] confirms publication, not deployment equality or enforced review.

## Key numbers
- 03:15 is explicitly labeled PST despite May daylight time. Preserve the ambiguity when converting to UTC.
- Cross-source bound, not xAI's measured duration: The Verge's recovery observation at 19:17 UTC is about 8 hours 2 minutes after insertion if PST is literal, or 9 hours 2 minutes if seasonal PDT was intended. Exact discovery and removal times remain unknown; the reporter's observation is not a fleet-wide verification. ^f3

## Methods and limits
No public evidence here distinguishes an automated alert, staff observation or user complaint as the initial detector. No two-person approval rule or independent enforcement test is specified.

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

### Provenance and scope check

Re-fetched the original post ID in this session; it redirects to SpaceXSI but returns the historical May 16, 2025 statement and timestamp. This adds scope for the post-training-tampering literature search; it does not independently corroborate the company's cause attribution.

- The operator again describes an "unauthorized modification" to the response bot's prompt (What happened). This is relevant production configuration-tampering evidence as an operator claim. It establishes neither a quantization-conditioned backdoor nor a malicious adapter, merge or downloaded tokenizer. The statement identifies no hash-pinning, signed-manifest or trained-versus-served comparison that detected the change; promised monitoring is not an observed interception test. As of the May 2025 statement, reread October 17, 2026. ^c1-20261017-scope-f1
