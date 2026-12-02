---
type: source
kind: post
title: "Manage and de-risk your API keys with new Security Center"
author: ["Blumenfeld, Sasha"]
issued: 2026-09-28
publisher: "OpenRouter"
link: "https://openrouter.ai/blog/announcements/security-center/"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Manage and de-risk your API keys with new Security Center

**Provenance.** Product announcement reached through OpenRouter authentication and security documentation; full article read on 2026-10-14. The published byline and date are Sasha Blumenfeld, September 28, 2026.

**Who is behind it.** OpenRouter's product author reports the vendor's own internal key audit and announces its customer dashboard. Relevant operational access, but interested product marketing and no independent audit or ground-truth agent-detection evaluation. The article does not state the author's broader expertise or funding.

## Facts

- OpenRouter's internal audit found "over 1,000 active keys for 85 employees", including 168 unused for months (1,000+ keys across 85 employees). As of 2026-09-28; original provider self-report, without underlying key inventory. ^f1
- A key's risk score is based on its "spend limit and expiration" (Key safety). Usage supplies a separate status label. Same date; original documented scoring inputs, not an operator-absence classification. ^f2
- The dashboard uses metadata, spend, limits and expiry: "It never reads your prompts or completions." (Clean up in bulk). Same date; original stated observation boundary. ^f3
- Enterprise administrators can set an IP allowlist; outside requests are rejected and "changes take effect immediately" (Lock keys to your own network). Same date; original enforcement claim, not independently timed. ^f4

## Views

- Blumenfeld recommends scheduled key cleanup, owner confirmation, checks when staff leave, limits, expirations and network restrictions (How we contain our key risk). The rationale is limiting leaked-key exposure; no detection or containment success rate is claimed. ^v1

## Summary

Security Center combines credential inventory and customer-controlled restrictions. Its risk score concerns what an exposed credential could spend and how long it remains usable. That is an exposure score, not a claim that the service can infer whether an agent has a present operator from its requests.

The internal audit is useful evidence that forgotten credentials can accumulate even at the provider itself. It is not evidence that those keys were stolen, used by autonomous agents or responsible for incidents. The article's status labels help administrators decide which credentials to review or remove, while the recommended owner confirmation remains a human organizational step.

The center's metadata boundary is explicit: prompt and completion content is not used by this dashboard. An organization can inspect key owners and usage and apply bulk restrictions, but the article supplies no definition of a current responsible operator, no absent-operator ground truth and no detection latency. Enterprise IP allowlisting can reject requests from unexpected networks; that narrows credential use locations rather than proving supervision at an allowed location.

The product documents feasible administrative surfaces for an experiment: an inventory, recorded owners, spend, last use, expiration and an enforceable network restriction. A future provider trial could test whether warnings and owner-contact processes identify abandoned delegated authority. The current announcement establishes neither that outcome nor superiority to compute thresholds. Shared workspace ownership semantics are recorded in [[Capping Shared Agent Keys - OpenRouter]].

## Key numbers

- More than 1,000 active keys, 85 employees, 168 keys unused for months (internal audit; ^f1).

## Methods and limits

First-party product description and internal inventory count. No raw audit data, adversarial trial, alert-to-action time or independently measured allowlist timing.
