---
type: source
kind: paper
title: "KeyPooling: Measuring Where LLM API Relay Paths Collapse Prompt Cache Isolation"
author: ["Sun, Bowen", "Cai, Yixi", "Liu, Xiaogeng", "Zhao, Zhengyue", "Cao, Yinzhi", "Xiao, Chaowei"]
issued: 2026-08-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.17485"
arxiv: "2608.17485"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Prompt-cache isolation in shared LLM serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# KeyPooling: Measuring Where LLM API Relay Paths Collapse Prompt Cache Isolation

**Provenance.** Forward citation search from production cache auditing found this original relay study. Read arXiv v2, August 23, 2026; bibliography helper verified the first-posted metadata. Most authors are at Johns Hopkins, with Yixi Cai at CUHK. No public provider fix is documented.

**Who is behind it.** Academic security researchers study both local open-source gateway configurations and controlled accounts on production relays. Some relay identities are coded during disclosure. Reproducible local configuration evidence is stronger than provider-wide extrapolation from a limited account pair and latent production routing.

## Facts

- Five locally configured open-source gateways—NewAPI, uni-api, MetaAPI, LiteLLM and Sub2API—forward to real OpenAI and Anthropic upstreams and expose cross-customer reuse under shared credentials (§§IV–V, pp. 5–6). The operative condition is "under a shared credential" (Abstract, p. 1). Original local gateway experiments reported August 2026, not proof all public deployments of those projects share customer caches. ^f1
- A weekly OpenRouter ranking frame spans "July 26 through August 1, 2026" (§IV-E, p. 5). Twelve of 28 labels are positive, eleven inconclusive, one negative and four untested; positive labels carry 33.7% of eligible ranked token volume (§V-A, p. 6). Original controlled production observations; this ranking period is not an explicitly stated measurement window. Volume attached to labels is not an affected-request rate. ^f2
- On one production relay route serving `grok-4-fast-non-reasoning`, "All eight dependent commits were correct with no abstention" (§VI-A, p. 9). Each position has four known single-token candidate words: a controlled 16-bit synthetic target. Total 258 requests include 128 attack-path, two victim-formation and 128 no-victim replay requests (§VI-A). Original controlled recovery reported August 2026, exact measurement date unstated, largely using cached-input-count metadata; not arbitrary natural-language or third-party secret extraction. The relay is not named in that subsection. ^f3
- A NewAPI defense prototype uses an "HMAC namespace derived by the relay" (§VII-C, p. 11). In a 36-request real-OpenAI-upstream experiment, the prototype blocks three of three cross-user reads while retaining three of three owner hits. Original small controlled intervention reported August 2026; it is not a provider-enforced namespace guarantee or a deployed relay fix. ^f4

## Views

- The authors argue that every final lookup/write must preserve authenticated customer identity through pools, adapters, retries and nested relays (§VII). A client-chosen cache key is insufficient if it can be copied or dropped; their OpenAI routing-key prototype is explicitly conditional, not guaranteed access control. ^v1
- Their strongest external-validity limitation is "no stable production setting for general extraction" (§IX-B, p. 12). Eight low-entropy positions establish sequential composition in one favorable route, not reliable general secret recovery or practical speedup. ^v2

## Summary

KeyPooling asks where separate customer identities disappear before the provider's cache lookup. It combines source tracing, inspection of final forwarded requests and interventions that change one credential, namespace or routing element at a time. The local gateway tests use real upstream services but researcher-controlled gateway configurations; they should remain distinct from the production OpenRouter and other relay observations.

The production audit finds cross-account reuse for selected model labels. Its volume figures describe the popularity of those labels in a fixed ranking frame, not the fraction of all traffic compromised. A separate controlled production experiment recovers eight sequential unknown positions from four possible words each. The 258-request accounting includes formation and attribution controls (§VI-A, p. 9). This is unusually clear evidence of a recoverable low-entropy canary on a production route, while the paper explicitly declines a general extraction claim.

The defense work is also bounded. A relay-derived HMAC namespace blocks the tested cross-user reads while preserving same-user reuse in a small NewAPI/OpenAI experiment (§VII-C, p. 11). The underlying provider cache key is a routing primitive, so this does not supply a contractual security boundary. A reported 1.7–2.5% cost increase for separating public and private prompt regions comes from replay modeling over selected conversation events, not a production serving benchmark. No dated provider-wide remediation or independent assurance is supplied.

## Key numbers

- 12 positive / 28 production model labels; eleven inconclusive, one negative, four untested (§V-A p. 6).
- Eight positions × four known candidates = 16-bit controlled target; 258 total requests (§VI-A p. 9).
- HMAC prototype: 0/3 cross-user hits and 3/3 owner hits, 36 total requests (§VII-C p. 11).

## Methods and limits

- Cached-token metadata is a direct oracle in important experiments; do not label all results timing-only leakage.
- Account pair, route, model, cache granularity and residence time condition the findings.
- No plain all-rights-reserved or redistribution restriction was found in the arXiv PDF. Kept tier 2 because the controlled scope and independent replication remain limited.
