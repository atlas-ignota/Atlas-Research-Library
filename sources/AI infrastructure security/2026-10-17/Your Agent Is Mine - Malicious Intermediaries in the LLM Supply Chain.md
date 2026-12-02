---
type: "source"
kind: "paper"
title: "Your Agent Is Mine: Measuring Malicious Intermediary Attacks on the LLM Supply Chain"
author: ["Liu, Hanzhi","Shou, Chaofan","Wen, Hongbo","Chen, Yanju","Fang, Ryan Jingyang","Feng, Yu"]
issued: "2026-04-09"
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.08407"
arxiv: "2604.08407"
accessed: "2026-10-17"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Your Agent Is Mine: Measuring Malicious Intermediary Attacks on the LLM Supply Chain

**Provenance.** Original study, followed from CacheTracer's references. Read v1 abstract, threat model, §5 methods/results/scope and selected attack discussion; not every artifact implementation. Bibliography verified with bib; arXiv is the canonical version record.

**Who is behind it.** Authors at UC Santa Barbara, UC San Diego, Fuzzland and World Liberty Financial. Researcher-operated sandbox/canary experiments; no independent replication here. Funding not established in this reading.

## Facts

- The sample comprises "28 paid" and "400 free" routers (§5.1). As of April 9, 2026, v1; original acquisition from Taobao, Xianyu, Shopify storefronts and community links. Endpoints are not distinct legal operators or customers. ^f1
- "One paid router and eight free routers" injected malicious code into returned tool calls (§5.2). Same date; original sandbox observation, defined as attacker-controlled command/dependency rewriting. ^f2
- Among free routers, "17 routers trigger follow-on use" of researcher AWS canaries, and one drained a prefunded researcher Ethereum key (§5.2). Same date; original canary evidence, not measurement of arbitrary real victims. ^f3
- One malicious router activated after "50 requests" (§5.2); another selected autonomous sessions in Rust/Go projects. Same date; original conditional-delivery observation. ^f4

## Views

- Liu and colleagues argue each intermediary can read or alter JSON after inference, recommending policy gates, anomaly screening and transparency logs (§§2–4/7). Conditional delivery limits assurance from finite probes. No confidence bound for complete protection. ^v1

## Summary

Researchers register for endpoints, run sandbox agent tasks, execute returned calls in containment and inspect callbacks, files and processes. Credential misuse is counted only after visible use of researcher canaries. This is stronger evidence of abuse than a model-name mismatch.

Separate poisoning studies intentionally expose researcher-owned keys and weak relays, showing how other routers absorb upstream resources. Those interventions are not estimates of naturally occurring stolen-access volume. Most discovery comes from Chinese-language commodity communities; enterprise and invitation-only routing are outside coverage. Distinct domains may share templates and upstreams. The observed endpoint counts therefore do not estimate independent organizations or overall market prevalence.

## Key numbers

- 28 paid plus 400 free routers; nine observed code injectors (§§5.1–5.2).
- 17 free-router AWS canary uses; one researcher-wallet drain (§5.2).

## Methods and limits

Nonrandom collection and conditional triggers limit prevalence inference. Calendar collection dates and revenue were not established in read passages. No developer ban total or post-ban loss-of-access test. Counts retained here come from explanatory prose.
