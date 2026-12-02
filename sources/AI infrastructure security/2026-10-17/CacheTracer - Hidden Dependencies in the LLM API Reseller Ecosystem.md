---
type: "source"
kind: "paper"
title: "Uncovering and Understanding Hidden Dependencies in the LLM API Reseller Ecosystem via Prefix-Cache Side Channels"
author: ["Ji, Zimo","Wei, Xin","Xu, Congying","Jiang, Wenyuan","Yang, Xin","Li, Zongjie","Gao, Yudong","Wang, Shuai"]
issued: "2026-08-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.20732"
arxiv: "2608.20732"
accessed: "2026-10-17"
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent compute purchasing and onboarding"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Uncovering and Understanding Hidden Dependencies in the LLM API Reseller Ecosystem via Prefix-Cache Side Channels

**Provenance.** Original measurement, found through forward literature searching around API audits. Read v1 HTML and matching PDF, especially introduction, measurement method, §IV-A/B/D and §V. Bibliography verified with bib. Full text: CacheTracer - Hidden Dependencies in the LLM API Reseller Ecosystem - Full text.

**Who is behind it.** Researchers at HKUST, ETH Zürich and Zhejiang University. They propose a new measurement method and supply-chain transparency. No reseller cooperation, privileged internal telemetry or independent replication. Funding not established in the read sections.

## Facts

- Screening retained "39 endpoints" accepting test payments and reporting usable cached-token telemetry (§IV-A.2). As of v1 August 21, 2026; original selection from FOFA New API deployments, a relay directory and TokenAPI Scan. This is a selected market segment. ^f1
- The main gpt-5-nano-2025-08-07 experiment used 1.1 million requests across 636 pairs "over 7.2 hours" (§IV-B.1/abstract). As of v1; original experiment. Another 105 of 741 candidate pairs were pruned. Exact calendar run date is not supplied in the read passage. ^f2
- Shared cache reach appears in "236/636" measured pairs, or 37.1% (§IV-B.2, PDF prose). As of v1; original positive cross-endpoint cache evidence. There were 147 inconclusive pairs and 253 without an observed relation at 5% resolution (§IV-B.1). Non-results do not prove independence. ^f3
- The graph "spans seven layers" (§IV-B.3). As of v1; original inferred cache-containment order, explicitly not seven confirmed commercial reseller hops. Equivalence contraction leaves 34 nodes; one node's reach is contained within at least 31 others. ^f4
- A second model preserved containment in "only two" of 22 decisive retests (introduction, Finding 4). As of v1; original cross-model comparison. GPT-nano results do not automatically map Claude supply. ^f5

## Views

- Ji and colleagues infer that shared upstream paths can create correlated prompt/response exposure (§IV-B.4/§V). They propose an authenticated, encrypted end-to-end context protocol requiring provider cooperation. This is a design proposal, without deployed-security measurements. ^v1

## Summary

CacheTracer uses ordinary paid API calls to test whether nominally separate reseller endpoints reach common provider cache domains. It floods one endpoint with a fresh prefix and probes whether another reuses that state. Previously unqueried prefix extensions help exclude hits caused by the probes themselves. Bidirectional tests distinguish overlap, containment and equivalence, creating a partial order.

The method provides empirical dependency evidence without recovering contracts or complete routing paths. The observed depth and concentration leave open whether endpoints are suppliers, customers of a common supplier, or another arrangement with the same cache behavior. Cold-prompt/consistency checks test assumptions; eight deliberately configured topologies test recovery. Those controlled supply graphs were designed to align with containment, which does not remove real-market ambiguity.

The main model is a cheap GPT endpoint chosen to reduce cost and substitution risk. Results describe services with functioning cache telemetry, not flagship traffic volume, regional user identity or turnover. The paper tests no account suspension or access cutoff. It supplies a possible way to find dependencies hidden behind separate storefronts.

## Key numbers

- 39 endpoints, 636 pairs, 1.1 million requests, 7.2-hour main run (§IV-B.1).
- 236 sharing pairs (37.1%), 147 inconclusive, 253 without observed relation (§IV-B.1–2).
- Seven containment layers; 34 contracted nodes (§IV-B.3).

## Methods and limits

Results depend on cache telemetry, model-specific behavior and sufficiently stable routing. Low-probability paths can be missed. Recovery under-approximates observable cache relations, without identifying operators or supplier edges. No customer census, unsupported-region share, spending or enforcement endpoint. Key figures were checked in same-edition prose, not inferred from flattened tables.
