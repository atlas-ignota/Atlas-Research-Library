---
type: source
kind: paper
title: "Auditing Prompt Caching in Language Model APIs"
author: ["Gu, Chenchen", "Li, Xiang Lisa", "Kuditipudi, Rohith", "Liang, Percy", "Hashimoto, Tatsunori"]
issued: 2025-02-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.07776"
arxiv: "2502.07776"
accessed: 2026-10-19
license: "CC BY 4.0 on arXiv v2"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Prompt-cache isolation in shared LLM serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Auditing Prompt Caching in Language Model APIs

**Provenance.** Stanford researchers' production-API audit, found following cache-side-channel citations. Read the [ICML 2025/PMLR final paper](https://proceedings.mlr.press/v267/gu25b.html); [arXiv v2](https://arxiv.org/html/2502.07776v2) supplies matching structured tables and CC BY 4.0 licence. Metadata above follows the successful arXiv bibliography helper; the final publication is PMLR 267, 42nd ICML. Full text: Auditing Prompt Caching in Language Model APIs - Full text.

**Who is behind it.** Chenchen Gu, Xiang Lisa Li, Rohith Kuditipudi, Percy Liang and Tatsunori Hashimoto at Stanford. Liang discloses being a Together AI co-founder; the paper says the research was conducted in his Stanford capacity, with no pre-publication sharing with Together and identical audit procedures for it. The statistical tests are original experiments; architecture conclusions are external inference, not vendor-confirmed internals.

## Facts

- Tests ran in "September and early October 2024" using California clients (§4.2, p. 6). The audit found "prompt caching in 8 out of 17 API providers" and "global cache sharing in 7 providers" (§4.2, p. 6). Original controlled tests against production APIs, not merely local serving. ^f1
- The globally shared providers are Azure and OpenAI (`text-embedding-3-small`); Deep Infra, Fireworks, Lepton and Perplexity (Llama 3.1 8B Instruct); and Replicate (Llama 3 8B Instruct). Table 1, p. 5, Global cache-sharing column, checked against the structured HTML table. These describe the tested 2024 endpoints; they do not establish current policy. ^f2
- Chat endpoints differed: "per-organization cache sharing, but not global cache sharing" was detected for Anthropic Claude 3 Haiku and OpenAI GPT-4o mini (§4.2, p. 6). Original negative/positive boundary checks; do not turn OpenAI's embedding result into an assertion about its chat endpoint. ^f3
- The embedding finding "has been patched after our responsible disclosure prior to the release of this paper" (§4.2, p. 6). Original researchers' account; disclosure was in October 2024. No exact rollout date, provider release record or detailed post-fix retest is supplied. ^f4
- The researchers were "unable to execute practical prompt extraction attacks" (§4.4, p. 7). One-token discrimination was unreliable, a wrong token breaks the required prefix, and probing itself pollutes the cache. This explicitly limits what the production audit demonstrated. ^f5

## Views

- Gu and colleagues infer that `text-embedding-3-small` is decoder-only, **assuming it is Transformer-based** (§5, p. 8). A matching prefix with a changed suffix still produces a cache effect, while the changed embedding excludes a simple replay of a prior output. They reason that a bidirectional encoder cannot reuse those states in the same way. This is a model-detail inference, not disclosure of weights or vendor confirmation. ^v1
- The authors recommend transparent cache policies and protection against cross-user timing leakage, while recognizing intentional within-organization sharing (§§1, 6). They report at least five providers changed mitigation or documentation, without identifying a complete provider-by-provider fix chronology. ^v2

## Summary

This paper asks which cache boundaries production providers actually enforce. It compares response-time distributions for primed candidate prefixes and controls, then repeats the audit at same-key, organization and cross-account boundaries. The design uses 5,000 random-letter tokens, 95% prefix matches, 250 samples and a strict Kolmogorov–Smirnov significance threshold with correction for multiple tests (§4.1, p. 5). Some endpoints need multiple victim priming requests; OpenAI/Azure embedding tests use 25. This makes it more informative about real customer isolation than a same-account cache-speed demonstration.

Seven of seventeen providers show global reuse in the September–October 2024 tests. Crucially, OpenAI's result is for its embedding endpoint; OpenAI GPT-4o mini and Anthropic Claude 3 Haiku show organization-level sharing without detected global sharing. A significant cache effect demonstrates a membership/timing channel under the probe conditions. It does not by itself establish practical reconstruction of an arbitrary prompt: the authors explicitly failed at practical extraction (§4.4, p. 7). Reported average precision around 0.8 characterizes cache-hit classification, not a text leak rate.

The same prefix-versus-suffix logic supports a conditional inference about the embedding model's architecture. Responsible-disclosure results are useful but imprecise: the paper says OpenAI patched the embedding issue before release, while at least five providers changed defenses or documentation. It supplies no complete dated rollout or independent retest ledger. The record therefore anchors historical production behavior and a reported correction, rather than establishing that every current endpoint is isolated.

## Key numbers

- 17 providers audited; eight with detected caching; seven with global sharing (§4.2, p. 6).
- 250 samples, 5,000-token random prompts, 95% shared prefix (§4.1, p. 5).

## Methods and limits

- Random long probes make cache reuse statistically detectable but are not realistic user prompt distributions.
- Distinguish cross-account detection, cache-hit precision and failed extraction.
- The final PMLR PDF carries author copyright without a redistribution restriction; arXiv v2 explicitly supplies CC BY 4.0.
