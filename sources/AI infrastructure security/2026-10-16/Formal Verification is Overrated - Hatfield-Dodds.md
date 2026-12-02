---
type: "source"
kind: "post"
title: "Formal Verification is Overrated"
author: ["Hatfield-Dodds, Zac"]
issued: "2024-10-23"
publisher: "FAR.AI — Bay Area Alignment Workshop"
link: "https://www.far.ai/event-recordings/zac-hatfield-dodds-formal-verification-is-overrated"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Formal Verification is Overrated

**Provenance.** Read the complete speaker transcript on FAR.AI's recording page, found via Ammann's response and the FAR recording archive. Event date is 23 October 2024; the YouTube upload is dated 18 January 2025. The recording and transcript are one work. No video-only material was reviewed.

**Who is behind it.** The speaker identifies himself as Hypothesis's maintainer, with PhD work on testing, verification and abstraction. He explicitly presents personal views. His practical software-verification experience is relevant; this is a short argument, not a benchmark or programme audit.

## Facts

- He distinguishes "properties", "specification", "implementation" and "reality" in describing successive assurance gaps (transcript, opening third). As of October 2024; original conceptual distinction. ^f1

## Views

- Hatfield-Dodds considers direct reasoning over large model weights intractable with current tools, and warns that replacing floating-point computation with reals can invalidate claims (middle third). ^v1
- His GSAI-specific objection is that assurance has "just moved it around": world-model fidelity and verifier soundness remain to be justified. He favors explicit threat modelling (middle third). ^v2
- He supports verified tools in a portfolio, but expects residual tasks where explicit software is uncompetitive and notes that a tool can be wrapped into an agent (final third). ^v3

## Summary

The talk separates three proposed theories of change: verifying network internals, verifying a model-mediated architecture, and replacing agency with verified tools. Its strongest GSAI-relevant question concerns the gap between the verified model and operational reality. Large-network intractability alone does not refute checking outputs of an untrusted model. The talk offers no independent test of funded ARIA artifacts and no quantitative impossibility proof.

## Key numbers

No measured assurance or effort figures.

## Methods and limits

Short practitioner critique; transcript location labels are relative to its continuous body.
