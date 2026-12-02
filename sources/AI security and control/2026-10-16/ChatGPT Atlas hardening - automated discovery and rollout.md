---
type: "source"
kind: "post"
title: "Continuously hardening ChatGPT Atlas against prompt injection attacks"
author: ["OpenAI"]
issued: "2025-12-22"
publisher: "OpenAI"
link: "https://openai.com/index/hardening-atlas-against-prompt-injection/"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Continuously hardening ChatGPT Atlas against prompt injection attacks

**Provenance.** Official post read. fetch-source returned HTTP 403; webpage remained readable. Described injection text is data and omitted.

**Who is behind it.** OpenAI reports its own internal security work and product rollout; comparative leadership claims are not external validation.

## Facts

- Internal attacker receives “privileged access to the reasoning traces” via simulated defender rollouts, then iterates (Automated discovery). Original developer account, December 22, 2025; no numeric compute/query budget. ^f1
- Demonstrated mailbox injection caused a “resignation letter” workflow rather than requested out-of-office drafting (demo). Internal discovery, not an observed malicious customer incident. Same date. ^f2
- A newly adversarially trained checkpoint was “rolled out to all ChatGPT Atlas users” (Hardening). Original vendor rollout claim; checkpoint ID and exact shipping date absent. ^f3

## Views

- OpenAI expects iterative automated discovery, training and surrounding safeguards to raise attack cost over time (Outlook), without a quantified forecast. ^v1

## Summary

The post describes a discovery-to-training loop and changes to monitoring, instructions and system safeguards. It demonstrates a fixed example but supplies no ASR, trial denominator, model snapshot, maintenance cost or measured repair duration.

## Key numbers

No numerical robustness rate or attack budget.

## Methods and limits

Internal attacker has privileged feedback unavailable to ordinary adversaries. All-user deployment is vendor-reported; no independent retest or disclosure timeline.
