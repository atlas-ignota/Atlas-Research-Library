---
type: "source"
kind: "webpage"
title: "CommitLLM — Verifiable execution for LLM inference"
author: ["CommitLLM"]
publisher: "CommitLLM"
link: "https://commitllm.com/"
other-versions: ["https://ccsd.uba.ar/en/blog/posteo-04-commitllm/"]
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CommitLLM — Verifiable execution for LLM inference

## Provenance
Imported the Escher draft and checked the official homepage's workflow and guarantee-boundary passages. Also read the CCSD announcement dated 2026-04-10; the homepage itself is undated.

## Who is behind it
The Center for Cryptography and Distributed Systems and LambdaClass promote their own research. The announcement names Federico Carrone, Diego Kingston, Manuel Puebla and Mauro Toscano. Project descriptions establish claimed design properties, not independent validation.

## Facts

- The verifier "challenges token positions and layers after commitment" (How it works, Step 2: Open on challenge). Original project description, accessed 2026-10-27. ^f1

- The site says attention verification at "arbitrary token positions is an open problem" (Guarantee boundary: What is verified, what is open). Original project boundary statement, accessed 2026-10-27; routine prefix/KV checks are statistical and a deep audit opens the retained window. ^f2

- Deep audit openings can reveal "intermediate activations" (FAQ, Privacy). Original project statement, accessed 2026-10-27. ^f3

## Views

- CommitLLM recommends treating missed openings or trace-retention failures as policy violations (FAQ, Availability). That is its proposed enforcement rule, with no observed enforcement outcome supplied. ^v1

## Summary
CommitLLM separates a provider's commitment to an inference trace from a verifier's later selection of positions and layers to open. The timing is intended to prevent the provider choosing the opened evidence after learning the challenge. The homepage nevertheless draws a guarantee boundary: routine sampling is not exhaustive proof of correct computation, and arbitrary-position attention verification remains open on the stated stock-GPU path. A deeper audit opens more of the retained trace, with corresponding disclosure of activations. This creates separate questions about binding commitments, what computation is covered, privacy of openings and what happens if the provider cannot supply retained data. The project recommends an availability policy, but the inspected material does not show an operator enforcing it or an independently validated deployment. The companion announcement establishes who is developing the protocol and its April 2026 announcement date. The undated homepage should not inherit that date as its own publication date.

## Methods and reading limits
Complete homepage and short announcement read. Paper, repository, proofs, benchmarks and deployments not independently inspected.
