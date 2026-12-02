---
type: "source"
kind: "post"
title: "Lights Out, Systems On: Validating Instant Power Loss Readiness"
author: ["Prabhu, Raghu","Johnson, Richard"]
issued: "2026-06-03"
publisher: "Engineering at Meta"
link: "https://engineering.fb.com/2026/06/03/data-center-engineering/lights-out-systems-on-validating-instant-power-loss-readiness/"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Lights Out, Systems On: Validating Instant Power Loss Readiness

**Provenance.** Read Meta's engineering post, found while tracing Facebook Storm exercises. The helper's complete page text supplies Raghu Prabhu and Richard Johnson's byline, omitted by the browser extraction.

**Who is behind it.** Meta's own infrastructure team describing achievements; no independent audit or exercise dataset.

## Facts

- Meta says it "powered off large production regions" containing storage, AI and warehouse workloads (validation section). It progressed through shadow/preproduction and small production regions first. Original, June 2026. ^f1
- A discovered shutdown-control problem left "orphaned services" when unavailability events also shut down their orchestrator; control-plane services were changed to ignore power-related shutdown signals (readiness section). Original, June 2026. ^f2
- The next step was "validating regions with live client traffic" (closing paragraph). Production-backend power loss therefore should not automatically be classified as demonstrated interruption of live client traffic. Original, June 2026. ^f3

## Views

- Meta argues incremental destructive testing enabled architectural improvements and greater failure tolerance. Qualitative company assessment. ^v1

## Summary

Documents real production power cuts and a concrete self-disabling recovery-control mechanism.

## Key numbers

- No exercise count, defect rate or measured outage-duration reduction.

## Methods and limits

- Narrative selected cases; production workloads, direct live-client traffic and customer-visible failures are distinct endpoints.
