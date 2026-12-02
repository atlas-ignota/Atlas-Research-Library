---
type: source
kind: paper
title: "I Know What You Asked: Prompt Leakage via KV-Cache Sharing in Multi-Tenant LLM Serving"
author: ["Wu, Guanlong", "Zhang, Zheng", "Niu, Jianyu", "Wang, Weili", "Zhang, Yao", "Wu, Ye", "Zhang, Yinqian"]
issued: 2025
publisher: "Proceedings 2025 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2025.241772"
doi: "10.14722/ndss.2025.241772"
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

# I Know What You Asked: Prompt Leakage via KV-Cache Sharing in Multi-Tenant LLM Serving

**Provenance.** Primary NDSS 2025 paper found by backward citation from Early Bird; read the [publisher PDF](https://www.ndss-symposium.org/wp-content/uploads/2025-1772-paper.pdf), including assumptions, evaluation, metrics and limitations. The primary paper calls the attack PROMPTPEEK; Early Bird's later manuscript calls it PROMPTLEAK. Metadata follows the successful DOI helper lookup.

**Who is behind it.** Four authors at Southern University of Science and Technology and three at ByteDance. SUSTech's computing center supplied GPU resources. ByteDance's acknowledgement of the channel is therefore not independent validation of the authors' experiment or remediation.

## Facts

- The authors explicitly say "we conduct local experiments" (§VIII, p. 13). The main setup is SGLang, Llama2-13B, one A100 80 GB, maximum running batch size 16 and deterministic generation (§VI-A, p. 9). Original lab demonstration, published 2025; practical public-cloud co-location is left for future work. ^f1
- The paper reports "success rate of 95%" for whole-prompt extraction (§VI-D, p. 12), but success **includes partial extraction**; mean reversal ratio is 81%. Corresponding input/template scenarios report success 99%/98% and mean reversal 99%/91%. Original structured-prompt dataset evaluation, not complete-prompt recovery rates. ^f2
- Cost accounting states "we solely count the number of candidate requests" (§VI-C.1, p. 10). Dummy traffic is excluded. Thus the cited sixty-request sensitive-attribute example and Table II's candidate-queries-per-token figures are not total API-call costs. Original accounting convention. ^f3

## Views

- Wu and colleagues argue that SGLang's longest-prefix-match scheduler magnifies a cache match into observable response ordering. They propose obscuring cache state, restricting query behavior, adding scheduling randomness or requiring longer matches before priority promotion (§VII). These are proposed defenses; the paper documents no dated provider deployment. ^v1

## Summary

PROMPTPEEK extracts cached prompt content by observing response order under longest-prefix-match scheduling. Matching candidate tokens receive priority relative to other requests, avoiding exclusive reliance on small absolute time differences. The attacker sends candidate batches surrounded by dummy requests, uses a local token predictor, and iterates over a guessed prefix. In the experiments, the attacker uses the same model as the victim for simplicity and must know relevant cache and scheduling policies.

All evaluated attacks are local. The datasets contain 180 cloze prompts, 153 role prompts and 1,000 instruction prompts. The main reported aggregate success rates include incomplete recoveries; the separate reversal ratio measures the fraction of text extracted. The cost-focused setup uses one user and candidate batch size one, favoring cache persistence. A separate concurrency experiment shows degradation when memory pressure removes cached state. Request counts exclude dummy batches, so they understate total traffic needed for a deployment comparison.

The paper is valuable because it identifies scheduling order as an additional amplification mechanism. It does not establish the same attack against FIFO/random scheduling or a named production API. The authors acknowledge difficulty locating a victim on public cloud infrastructure and generally attributing recovered content to a particular user. Disclosure to SGLang, OpenAI, ByteDance and Anthropic is reported without a dated shipped fix. One Table II cloze-template row has counts exceeding the stated dataset size; no new aggregate denominator is calculated from that row here.

## Key numbers

- Local A100 80 GB, Llama2-13B, maximum batch 16 (§VI-A, p. 9).
- Whole-prompt success 95% including partial recoveries; mean reversal 81% (§VI-D, p. 12).

## Methods and limits

- Response ordering under LPM scheduling is the principal signal; this is not a generic production TTFT result.
- Candidate-only costs and low-concurrency experiments should not become total serving attack costs.
- Local cache sharing is established; public-cloud co-residence and a deployed fix are not.
