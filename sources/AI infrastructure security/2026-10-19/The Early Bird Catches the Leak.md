---
type: source
kind: paper
title: "The Early Bird Catches the Leak: Unveiling Timing Side Channels in LLM Serving Systems"
author: ["Song, Linke", "Pang, Zixuan", "Wang, Wenhao", "Wang, Zihao", "Wang, XiaoFeng", "Chen, Hongbo", "Song, Wei", "Jin, Yier", "Meng, Dan", "Hou, Rui"]
issued: 2024-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2409.20002"
arxiv: "2409.20002"
accessed: 2026-10-19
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

# The Early Bird Catches the Leak: Unveiling Timing Side Channels in LLM Serving Systems

**Provenance.** Original research, found by the requested title; read the complete arXiv v5 dated October 21, 2025, with tables checked in the arXiv HTML. First posted in 2024. Another edition is [IEEE TIFS 20, pp. 11431–11446](https://ieeexplore.ieee.org/document/11206380/), DOI 10.1109/TIFS.2025.3622954, published October 17, 2025; this note's experimental account is specifically v5. The arXiv bibliography helper succeeded on retry. Full text: The Early Bird Catches the Leak - Full text.

**Who is behind it.** Researchers at the Chinese Academy of Sciences/UCAS, USTC, Nanyang Technological University and Indiana University. Disclosed support includes Chinese public research grants and Huawei funding. The authors designed the attacks and prototypes. Their broad introduction's commercial-vulnerability language is stronger than several individual tests, which establish cache support or application-level sharing rather than absent cross-organization isolation.

## Facts

- The main prompt-recovery experiment uses "SGLang v0.3.0" with FastChat and quantized Llama-3.1-70B (§IV-A, printed p. 6). Original **local serving experiment**, reported in v5 as of October 2025; not recovery against a named provider's production model. It uses a trained next-token predictor and 200 held-out system prompts. ^f1
- Local end-to-end recovery requires "112.72 attack queries needed per recovered token" (§IV-A, p. 7). The same passage reports token-recovery success 89.0%, FPR 0.04 and 5.64 guesses per recovered token with ten repeated timing measurements. This is a per-token result, not recovery of 89% of complete prompts; only 11.32 tokens on average were recovered among the best 100 prompts (§IV-A, p. 8). Original experiment, v5. ^f2
- A separate researcher-built summarizer uses "the same developer’s API key" for attacker and victim application users (§IV-C, p. 11). It calls public Deepseek-chat; the authors report "average accuracy of 89%" and FPR 0.05 over document-membership tests involving 200 candidate documents and five repetitions (§IV-C, p. 11). This is a **controlled production-API-backed application** test using known candidate documents/prefixes, not extraction of unknown text across independent developer accounts. Exact test dates are unstated; the metric's self-caching/reset details are not fully clear. ^f3
- The provider-cache survey is explicitly dated "08/29/2024" (Table IV, p. 12). It marks system- and user-role prompt reuse for GPT-4o-mini, Deepinfra, Deepseek-chat, Claude-3.5, Moonshot, Fireworks.ai and SiliconFlow. Original timing probes, with HTML row/column alignment checked. No distinct-account boundary is established by that table. Table V's Azure OpenAI semantic-cache entry is a documentation review, not a measured Azure exploit. ^f4
- Disclosure is reported "in September 2024" (Responsible disclosure, p. 2). The authors describe a positive SGLang response and work toward a resolution, without a shipped fix date. Original author account, not a provider release record. ^f5

## Views

- Song and colleagues propose a minimum shared-prefix length and privacy-attribute de-identification before semantic-cache lookup (§VI). Longer shared blocks raise guessing costs but also make timing hits easier to distinguish, so this is not a proof of complete defense. These are proposed/tested research mitigations, not documented provider deployments. ^v1

## Summary

The paper studies timing differences created by exact-prefix KV-cache reuse and semantic response caching. An attacker guesses a prefix or related question and uses faster time to first token to infer whether another request has already populated a cache. A predictor narrows the otherwise enormous next-token search space. The strongest token-recovery numbers come from a local SGLang/FastChat deployment with known access paths for triggering and directly probing a cached system prompt. Under the tuned-predictor setup, the authors report 89.0% per-token recovery at 112.72 attack queries per recovered token (§IV-A, p. 7). Recovery often stops early; the best 100 of 200 prompts average 11.32 recovered tokens (§IV-A, p. 8).

A separate LangChain/GPTCache chatbot backed by GPT-3.5-turbo tests whether a name–medical-condition association is present in a semantic cache. The authors identify 407 of 500 target cases with one query and 477 with five, with reported average FPRs 0.045 and 0.056 (§IV-B). This is association detection in a constructed application, rather than verbatim recovery of arbitrary conversations.

The remote document test is more operationally relevant but narrower: controlled users share a developer key for a Deepseek-chat summarizer and probe known documents. Its author-reported 89% average accuracy and 0.05 FPR (§IV-C, p. 11) should not be generalized to unrelated customer accounts. Similarly, the August 2024 commercial survey tests reuse, and its semantic-cache table partly surveys documentation. The paper supplies no dated commercial mitigation rollout. Publicly known prompt templates, predictor quality, cache pollution, short cache lifetimes and limits on repeated probes all constrain practical extraction.

## Key numbers

- Local tuned-predictor token recovery: 89.0%; FPR 0.04; 112.72 queries/token (§IV-A p. 7).
- Best 100 held-out prompts: mean 11.32 recovered tokens (§IV-A p. 8).
- Production-API-backed document test: author-reported 89% average accuracy, FPR 0.05; 200 candidates; five repetitions (§IV-C p. 11).

## Methods and limits

- The 2024 survey date does not date the later-added document experiment.
- Table III repeats a Type-3 column label; surrounding narrative distinguishes the final unrelated Type-4 controls. No disputed cell is used above.
- The arXiv edition has a nonexclusive distribution licence, not a CC licence; no redistribution restriction or plain all-rights-reserved notice was found in its PDF. Full text follows the library's freely published preprint rule.
