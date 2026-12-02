---
type: source
kind: post
title: "Auditing a Frontier Model Without Seeing its Weights"
author: ["McCann-Sayles, Daniel","Verma, Tanya"]
issued: 2026-06-09
publisher: "Tinfoil"
link: "https://tinfoil.sh/blog/2026-06-09-auditing-frontier-model-without-weights"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Auditing a Frontier Model Without Seeing its Weights

**Provenance.** Read the provider's article via fetch-source, following its links to Pour Demain's proposal landing page. The linked technical brief itself was not read. Cache: fe566bfbac84d20b.txt. The performance table is not used for numerical comparisons here.

**Who is behind it.** Tinfoil supplies the confidential-computing product used by its collaborator Pour Demain. This is both an implementation account and vendor promotion; claims of guarantees need an explicit threat model.

## Facts

- The described clean room combines an evaluator's code/data and a lab's weights, with "only the results" released from the agreed computation (Verifiable Clean Rooms). As of June 9, 2026; original description of the proposed access boundary, not evidence that a named closed lab provided weights. ^f1
- The article reports use of "vllm-lens" inside confidential enclaves and a demonstration on GLM-5.1 (Verifiable Clean Rooms; Measured Interpretability Overheads). Same date; participant/vendor account repeating Pour Demain's linked technical brief, not independently reproduced here. The example is open-weight and must not be counted as access to an unreleased proprietary model. ^f2

## Views

- The authors propose attested enclaves with bounded egress for activation capture, representation steering, routing analysis and input gradients, while protecting weights and the auditor's methods (Verifiable Clean Rooms). “Guarantee” language is the provider's; no adversarial model-extraction result is supplied. ^v1

## Summary

The article illustrates a more capable interface than output-only sampling without transferring weights to an evaluator. It describes mutually agreed computation in a remotely attestable confidential environment. The provider keeps weights inside the environment while the researcher obtains outputs from approved methods. The proposed harness includes several forms of internal inspection and intervention.

Its implementation example is a collaborator's open-weight model demonstration using vllm-lens, rather than a documented proprietary pre-release evaluation. The performance discussion attributes much of its cost to the eager execution mode required by current interpretability hooks, but the underlying benchmark package and table alignment were not independently verified in this pass.

For this question, the useful content is the access design and the distinction between mutually verified execution and weight possession. The post's broad assurance language should be evaluated against code review, egress policy, hardware trust and the exact attack model. The [Pour Demain proposal](https://www.pourdemain.ngo/en/post/securing-deep-frontier-ai-evaluations) describes a governed evidence pipeline and conditional pilot commitments; it is not evidence that a closed frontier developer has deployed the arrangement.

## Key numbers

None retained; the underlying performance brief was not read.

## Methods and limits

Vendor account, separate open-weight feasibility work and proposal. No executed access contract or secret-checkpoint transfer demonstrated.
