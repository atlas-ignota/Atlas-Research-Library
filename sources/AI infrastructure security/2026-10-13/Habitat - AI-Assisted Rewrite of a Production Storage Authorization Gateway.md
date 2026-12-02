---
type: source
kind: article
title: "Rapidly scaling online storage to serve over 1 billion ChatGPT users"
author: ["Lee, Jon","Yu, Chaomin","Ries, Ben"]
issued: 2026-09-11
publisher: "OpenAI"
link: "https://openai.com/index/scaling-storage-one-billion-users-part-one/"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Rapidly scaling online storage to serve over 1 billion ChatGPT users

**Provenance.** Primary engineering article, found through agent-written production-infrastructure searches; read service architecture and migration sections. First part of a two-part series; no DOI/arXiv. Public account rather than released service source.

**Who is behind it.** Three OpenAI Members of Technical Staff describe their own system. Vendor self-report, including positive efficiency claims; no independent security audit or proof reproduction here.

## Facts

- Two engineers with Codex and GPT-5.5 could "rewrite the entire service in Rust" in Q2 2026 (Migrate from Python to Rust). As of September 11; original engineers’ account. It does not quantify which individual code blocks were agent-authored. ^f1
- Rust was handling "95% of our production requests" (same section). As of publication; original migration-stage measurement. ^f2
- The service can "centrally enforce access control policies" and supplies audit logging and limits underlying-storage access (Build a service to better support multiple, complex products). As of publication; original responsibility declaration, explicitly including agent actors. ^f3

## Views

- Lee, Yu and Ries favor centralized storage control and a constrained API to reduce coordination and operational failures; their account frames the rewrite as a successful efficiency transition. ^v1

## Summary

Habitat mediates online data access for OpenAI products. Moving from a distributed client library to a service creates a single place for authorization, auditing and storage access control. The later AI-assisted Python-to-Rust rewrite reached the production share in f2. The article describes performance engineering rather than formal assurance, and provides no machine-checked contract or verification artifact.

Library inference: this is a particularly strong verification-priority candidate because it joins observed AI-assisted rewriting, deployed code and an explicit security enforcement responsibility. A narrower first task would specify authorization preservation across the request path, with audit completeness and limits on backend access stated separately. The accepted property should include failure modes and identity/policy inputs, not just functional output equivalence on ordinary requests.

A further inference is that the public example should widen the infrastructure inventory beyond Redwood’s low-level shortlist. A high-level gateway may protect data and privileges more directly than a faster arithmetic kernel. Its priority depends on what the actual deployment protects; this product-storage account does not establish custody of training weights or internal R&D control. No source access sufficient to rank its particular internal modules was available.

## Key numbers

Q2 2026 rewrite with two engineers; 95% of service production requests on Rust at September publication (f1–f2). Article’s 70M requests/s and 500PB concern the Habitat platform, not a separately measured verified Rust component.

## Methods and limits

Engineering self-report; no public code/proof inspected. Agent contribution fraction, security-test coverage and policy-equivalence evidence are unreported.
