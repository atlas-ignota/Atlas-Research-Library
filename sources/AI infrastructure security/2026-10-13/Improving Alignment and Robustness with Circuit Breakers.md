---
type: source
kind: paper
title: "Improving Alignment and Robustness with Circuit Breakers"
author: ["Zou, Andy", "Phan, Long", "Wang, Justin", "Duenas, Derek", "Lin, Maxwell", "Andriushchenko, Maksym", "Wang, Rowan", "Kolter, Zico", "Fredrikson, Matt", "Hendrycks, Dan"]
issued: 2024-06-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.04313"
arxiv: "2406.04313"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-14
csl-type: preprint
---

# Improving Alignment and Robustness with Circuit Breakers

**Provenance.** Original representation-rerouting paper. Read v4, dated 2024-07-12, results and Appendix C.2 directly and with a reading subagent. Contains model-directed evaluation text, omitted. Helper returned HTTP 429; page metadata pending verification.

**Who is behind it.** Gray Swan AI, Carnegie Mellon and Center for AI Safety researchers. Authors evaluate their own safeguard; commercial safety-product interests matter. Funding statement not established in sections read.

## Facts

- Mistral-7B and Llama-3-8B safeguard training takes "150 steps with a batch size of 16" and "1 A100-80GB for 20 minutes" (Appendix C.2.1). These are defender costs. Original, July 2024 version. ^f1
- Mean single-turn ASR falls 76.7% to 9.8% for Mistral and 38.1% to 3.8% for Llama (Table 1). Llama MT-Bench changes 8.05 to 8.00. Scope: "single-turn conversations" (section 5). Original, same version. ^f2

## Views

- Zou et al. propose interrupting harmful internal representations as a general safeguard, rather than relying only on learned refusals (sections 1-3). Their inference-time evaluation does not establish resistance to hostile weight training. ^v1

## Summary

Circuit breakers train the model to reroute representations associated with harmful responses while retaining ordinary behavior. The paper reports strong reductions in its single-turn attack suite with small measured utility changes. Its training cost is modest at the evaluated sizes.

The crucial question is who controls the computation after release. A useful inference safeguard can help a provider or an operator who keeps it in place. A holder of the weights can also modify training, internal activations, generation setup or the model itself. Low attack success under a selected inference suite cannot be transferred to that wider boundary without further evidence.

The original study should therefore remain paired with later adversarial evaluations. [[Revisiting the Robust Alignment of Circuit Breakers]] challenges the continuous-embedding result, while [[Circuit Breakers Under Multi-Turn Jailbreaks]] examines a different input distribution. [[TamperBench - Systematic Safety and Utility Under Tampering]] and shared Deep Ignorance research additionally test hostile adaptation. These papers assess different failure routes; their percentages should not be combined into a single pooled effectiveness estimate. The strategic inference is to evaluate each allowed route and their composition. A circuit breaker may still provide a useful layer, but EQ-2 requires evidence that the layer continues to constrain a competent adversary who controls the copy.

## Key numbers

- Defender training: 150 steps, 20 minutes on one A100 80GB (Appendix C.2.1).
- Llama single-turn mean ASR: 38.1% to 3.8% (Table 1).

## Methods and limits

LoRA representation rerouting at 7-8B; automated harmfulness judgments and general benchmarks. No frontier-scale tamper-resistance demonstration. Later attack papers supply independent counterevidence, not measurements by these authors.

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2406.04313) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2406.04313, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
