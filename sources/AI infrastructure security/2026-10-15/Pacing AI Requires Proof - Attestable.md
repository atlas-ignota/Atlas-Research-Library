---
type: source
kind: post
title: "Pacing AI Requires Proof"
author: ["Attestable"]
publisher: "Attestable"
link: "https://attestable.com/blog/pacing-ai-requires-proof"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pacing AI Requires Proof

**Provenance.** Read the complete original public post after following current builder leads. No date is visible; issued omitted. The companion [[Proving LLMs at Scale - Attestable]] is a separate experimental announcement. No public integration artifact was linked in the post.

**Who is behind it.** Attestable, a commercial proof-system developer promoting its verification infrastructure. Its company page lists cryptography/AI researchers; claims of formal verification and near-term enforceability are developer claims, with no accompanying proof artifact or audit identified here.

## Facts

- The proposal combines approved-computation proofs with residual-capacity accounting. Its own heading states "A proof of some computation is not a proof of all computation" (same-named section). Accessed October 15, 2026; original design description. ^f1
- With insufficient legitimate inference, "additional protocol-defined work fills the shortfall" (same section). Same access date; proposed filler work, not measured utilization or overhead. ^f2

## Views

- Attestable proposes combining its proof system with matrix-multiplication proof-of-useful-work research attributed to [Pearl Research Labs](https://pearlresearch.ai/). The proposed accounting needs freshness, no double counting and resistance to shortcuts. Pearl's implementation/security was not independently read here. ^v1
- For research restrictions, a proof could certify that an agreed input classifier accepted a request. Attestable acknowledges that proving classifier execution does not establish coverage of every route to capability improvement (Inference-only is not automatically research-free). ^v2

## Summary

This is a directly relevant builder proposal for declared-workload pacing. Approved inference proofs and required-work accounting serve different purposes: one certifies credited computation, the other aims to bound remaining capacity. A model cutoff and an optional input classifier encode proposed policy.

The post supplies neither a completed accounting experiment nor an adversarial AI-R&D-classifier evaluation. It explicitly depends on credible total-compute inventory, including third-party access.

## Key numbers

No integrated performance, coverage or classifier-error figures reported.

## Methods and limits

Architecture/marketing post; formal-verification claim lacks a linked technical artifact here. No demonstration of cumulative training-FLOP enforcement, work-accounting soundness or global inventory completeness.
