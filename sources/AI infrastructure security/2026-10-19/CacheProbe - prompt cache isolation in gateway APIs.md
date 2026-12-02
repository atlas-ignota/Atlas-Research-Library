---
type: source
kind: paper
title: "CacheProbe: Auditing Prompt Cache Isolation in Gateway APIs"
author: ["Fahey, Ryan"]
issued: 2026-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.30613"
arxiv: "2605.30613"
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

# CacheProbe: Auditing Prompt Cache Isolation in Gateway APIs

**Provenance.** Original Northeastern study found by forward search from Gu's production audit. Read the complete arXiv v1 PDF and checked table alignment against HTML. The bibliography helper succeeded on retry. Accepted at SAGAI 2026, May 21 workshop co-located with IEEE S&P. Full text unavailable: the first page requires permission for uses including "redistribution to servers or lists"; the arXiv nonexclusive licence does not override that notice.

**Who is behind it.** Ryan Fahey, Khoury College of Computer Sciences, Northeastern University. Single-author academic experiment with controlled accounts, not a provider's internal audit. No funding or provider affiliation was established in the text read. Several attribution and threshold inconsistencies below reduce confidence in broader claims.

## Facts

- Production testing ran between "November 12 and December 8, 2025" (§V-B, PDF p. 3), comparing direct, pooled OpenRouter and OpenRouter bring-your-own-key paths for Groq/gpt-oss-20b, Fireworks/qwen3-8b and OpenAI/gpt-4o-mini. Original controlled account tests; no unrelated customer prompts accessed. ^f1
- The paper reports cross-account cache reuse through default OpenRouter routing while direct and BYOK paths produced no such evidence in its tests (Table II, PDF p. 3; §VI, pp. 3–4). OpenAI's default-gateway metadata showed cached tokens on "4.8% of cross-account requests" (§VI-B, PDF p. 4). Original measurements; no prompt reconstruction was attempted. ^f2

## Views

- Fahey attributes the gateway effect to pooled upstream organizational credentials, and recommends identity-aware separation at the gateway rather than relying only on providers' organization boundaries (§§VI–VII). The experiment compares routing configurations; it supplies no dated provider mitigation rollout. ^v1

## Summary

CacheProbe extends direct-provider cache audits to a commercial API gateway. It uses long random prompts sharing 95% of a 4,096-token prefix and compares primed requests with controls across same-account and cross-account configurations. There are 250 pairs in each of eighteen provider/scenario combinations, approximately 9,000 calls, from an Oracle Cloud Ashburn VM with 500-millisecond delays (§V). The study reports that cross-account reuse reappears under OpenRouter's default credentials, while direct access and BYOK do not show such reuse. Metadata as well as timing is used, so the result is broader than a timing-only side channel.

The important endpoint is cache-state reachability between controlled customers. The paper does not recover unknown prompt text. It cannot establish that every route, account pair or future gateway configuration shares the same behavior. Only one model per provider is tested. It documents a disclosure exchange without a confirmed deployed fix or quantitative post-fix retest.

Two cautions matter when citing it. It incorrectly attributes demonstrated token-by-token extraction to Gu et al., whose paper explicitly says practical extraction failed. Its metadata-positive rule says more than half of primed requests, but the narrative still counts the much smaller OpenAI rate as positive. Its prose range for direct cross-account significance also disagrees with a Table II cell. This note preserves the specific observations without adopting the paper's broadest detection claims.

## Key numbers

- 4,096-token probes, 95% shared prefix, 250 pairs per eighteen settings (§V).
- OpenAI default-gateway cached-token metadata: 4.8% of cross-account requests (§VI-B, PDF p. 4).

## Methods and limits

- Controlled production account comparisons establish neither general extraction nor naturally occurring compromise.
- BYOK is a tested configuration contrast, not evidence of a shipped post-disclosure patch.
- The source's explicit IEEE redistribution restriction prevents a library full-text copy.
