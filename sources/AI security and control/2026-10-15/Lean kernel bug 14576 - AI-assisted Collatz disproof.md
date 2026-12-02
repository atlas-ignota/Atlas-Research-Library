---
type: source
kind: post
title: "Postmortem for Kernel Soundness Bug #14576"
author: ["de Moura, Leonardo"]
issued: 2026-08-01
publisher: "Leonardo de Moura"
link: "https://leodemoura.github.io/blog/2026-8-1-postmortem-for-kernel-soundness-bug-14576/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Postmortem for Kernel Soundness Bug #14576

## Provenance
First-party postmortem found through soundness-bug searches; read the author’s complete public post. Later findings are reclassified in [[Lean kernel soundness bug hunt - August 2026]].

## Who is behind it
Lean FRO chief architect/co-founder and AWS distinguished scientist: direct expertise and institutional interest.

## Facts
- On July 25 an AI-assisted, sorry-free Collatz disproof appeared; Gopinathan reduced it to False on July 28. Phantom nested-inductive parameters escaped checking: "they disappear from the generated auxiliary type" (What happened). Original account, as of 2026-08-01. ^f1
- Old nanoda independently had a projection-check bug; both flaws were needed. "there are two unrelated bugs involved" (Why nanoda did not catch it). Original account, as of 2026-08-01. ^f2
- lean4lean shared the inductive implementation defect; verification "does not cover inductive types yet" (Verification). Original account, as of 2026-08-01. ^f3

## Views
- De Moura recommends isolated kernel rejection rather than relying on elaborator restrictions (On removing metaprogramming). ^v1

## Summary
Human scrutiny and minimization exposed a counterexample that two different implementations accepted. Checker independence reduced, but did not eliminate, joint failure.

## Key numbers
- Two unrelated defects; reported fix within one hour (What happened; Why nanoda did not catch it).

## Methods and limits
First-party chronology; no local reproduction. Does not establish whether AI knew nanoda’s earlier bug report.
