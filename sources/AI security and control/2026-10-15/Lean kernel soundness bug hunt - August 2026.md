---
type: source
kind: post
title: "Postmortem for the Kernel Soundness Bug Hunt"
author: ["de Moura, Leonardo"]
issued: 2026-08-24
publisher: "Leonardo de Moura"
link: "https://leodemoura.github.io/blog/2026-8-24-postmortem-for-the-kernel-soundness-bug-hunt/"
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

# Postmortem for the Kernel Soundness Bug Hunt

## Provenance
Complete follow-up post read via fetch-source; supersedes the August 1 account’s classification of subsequent findings.

## Who is behind it
Lean FRO chief architect/co-founder; collaboration with Daniel Selsam using unpublished OpenAI models. Authoritative first-party account, without independently measured search coverage.

## Facts
- The July 30–August 20 hunt found exploitable kernel defects. For is_prop, "The bogus proof was accepted by nanoda" (New Soundness Bugs); lean4lean and ind-models rejected it. Original account, as of 2026-08-24. ^f1
- Reference-count overflow and old GMP arithmetic yielded False; "Both bogus proofs are rejected by nanoda" (Runtime Soundness). Original account, as of 2026-08-24. ^f2
- Fixes shipped in "Lean v4.33.1" on August 21 (introduction). Other reported bugs were caught during export or were not soundness defects (Other bugs). Original account, as of 2026-08-24. ^f3

## Views
- De Moura favors diversity beyond verified Lean implementations, which retain runtime dependencies (Verified kernels). ^v1

## Summary
Different kernels caught different mistakes. Export checks caught some earlier-stage attacks; a different runtime caught memory/arithmetic failures.

## Key numbers
- July 30–August 20 search; August 21 fix release.

## Methods and limits
Reproducer-based maintainer report, not an adversarial rejection-rate estimate. Planned lake tooling is superseded by the October 12 release linked in [[Validating a Lean Proof - adversarial acceptance]].
