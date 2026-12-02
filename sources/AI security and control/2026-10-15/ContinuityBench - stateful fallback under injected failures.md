---
type: "source"
kind: "paper"
title: "ContinuityBench: A Benchmark and Systems Study of Stateful Failover in Multi-Provider LLM Routing"
author: ["Pandey, Vishal","Singh, Gopal"]
issued: "2026-07-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.15899"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2607.15899"
license: "CC BY 4.0"
csl-type: "preprint"
---

# ContinuityBench: A Benchmark and Systems Study of Stateful Failover in Multi-Provider LLM Routing

## Provenance

Read sections 3–7 and result tables in the HTML v1 full text, plus abstract/title/affiliations and appendices for audit/configuration. Found by router/failover search. Two sequential prescribed bibliography attempts returned HTTP 429 from export.arxiv.org, so bibliographic status remains pending and page fields are retained. The paper contains an experimental model-judge instruction prompt; it is research data, not an instruction to this worker, and is not reproduced in this note.

## Who is behind it

Both authors list Metriqual affiliations. They evaluate a proposed design and discuss a separate commercial Rust data plane. The preprint is not independently reproduced in this session; commercial motivation and weak baseline limit claims about incumbent gateways.

## Facts

- Five runs of 150 synthetic conversations give 744/750 successful factual recalls with full-history forwarding versus 0/750 with a deliberately last-user-message-only baseline. This measures a specific recall probe, not complete agent-task equivalence. Exact anchor: "744 of 750" (Sections 4.1, 4.6, 5.1; Table 1). As of 2026-07-17. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Final-run treatment completion latency has median 4,457ms, p95 17,584ms and p99 19,519ms for 150 events. It includes provider response time and is not real-incident detection-to-switch delay. Exact anchor: "Run 5" (Section 5.2, Table 3). As of 2026-07-17. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- The authors report a retry storm when 100 concurrent sessions met a 15-requests-per-minute Gemini fallback; jittered backoff stabilized the harness, but the final reported chain uses only OpenAI to Anthropic. Exact anchor: "strict free-tier rate limits" (Sections 4.5, 6.2 and 7). As of 2026-07-17. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- Pandey and Singh argue continuity must be measured separately from API uptime and that history forwarding, isolation of state and jittered backoff are necessary components of reliable failover. Their claimed sub-5ms production proxy overhead is explicitly not evaluated in this paper (section 3.5). No independent confidence assessment is supplied beyond reported binomial intervals. ^v1

## Summary

The benchmark injects timeout, HTTP 502 and HTTP 429 failures at the final context-dependent probe of short synthetic conversations. It compares forwarding the complete conversation to forwarding only the final user message, using a substring fast path plus a GPT-4o judge. The final chain is GPT-4o-mini to Claude 3.5 Sonnet, at concurrency 100. Full history makes recalled facts available to the substitute, yielding high factual retention.

This does not demonstrate that ordinary commercial routers discard history: the authors deliberately implement that behavior in their baseline. Nor do the latency percentiles establish operational failover speed during a real provider outage. Conversations contain 7–11 turns and roughly 1–3KB, not long agent runs, encrypted reasoning, persistent tools or live audio. Five repetitions reuse the same 150 cases; pooled confidence intervals should not be generalized to independent production conversations. The useful result is a bounded demonstration that availability and semantic state are separate, with concrete retry/capacity failure modes during development.

## Key numbers

- 744/750 = 99.20% recall; reported Wilson 95% interval 98.27–99.63%, Table 1 (f1).
- Run 5 n=150: median 4,457ms; p95 17,584ms; p99 19,519ms, Table 3 (f2).
- 100 concurrent sessions; attempted Gemini fallback limit 15 RPM, sections 4.5/6.2 (f3).

## Methods and limits

- Synthetic single-turn fault injection, short text conversations, no streams/multimodal inputs, no rolling multi-provider failure or real outage.
- Judge calibration is 19/20 cases; final manual audit checks 10 treatment responses, not a complete human adjudication of 750.
- No code execution/reproduction here; model-ID availability at the unstated experiment date was not independently established.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed bibliography helper succeeded for `2607.15899`; its title matches this work. Bibliographic fields and the helper’s retraction result were applied. `retracted: false` records the helper result, not an independent exhaustive retraction audit. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib
