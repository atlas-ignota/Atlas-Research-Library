---
type: source
kind: post
title: "Inspector Agents"
author: ["Hausenloy, Jason", "Li, Jasmine"]
issued: 2026-04-29
publisher: "Verifier Challenge"
link: "https://verifierchallenge.org/"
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

# Inspector Agents

**Provenance.** Followed Cankaya's inspector-agent citation. Read original prototype post, results and limits; delegated reader also checked linked repository and dataset card. These are companion artifacts with different tests, not interchangeable accuracy results. Code: https://github.com/jasonhausenloy/inspector-agents; dataset: https://huggingface.co/datasets/jasminexli/verifier-challenge-traces. Not executed.

**Who is behind it.** Jason Hausenloy and Jasmine Li, organizing the Verifier Challenge and seeking support. Authors built and assessed their own early testbeds. Promotional first-prototype claims have not been independently checked.

## Facts

- A scaffolded Claude reads logs to diagnose training/inference and model size; a 3.2M-parameter laptop GPT supplies the canonical cases (Our prototype; Results). The page says "correct verdict on all seven". April 29, 2026; original developer test, not prohibited-AI-R&D classification. ^f1
- Adaptive development reports "Fifteen attacks succeeded" across 60 rounds, followed by patches (Results). Same date; original iterative test, not a held-out final attack-success rate. ^f2
- For hardware attestation, the page says "None used in this prototype." (Current limitations). Same date; original scope statement. ^f3
- H100 telemetry is collected from two hosts, but the page says "will update results soon" for agent verdicts (Results). Same date; original release status, not evidence of H100 classifier success. ^f4

## Views

- Authors argue agent-on-logs inspection is a useful competition target. They explicitly leave realistic redacted logs, compound attacks, attestation and hardware generalization for subsequent work. ^v1

## Summary

This is a working small agent-based workload diagnosis demo with openly described failures. Its strong result is seven canonical laptop cases; its larger H100 contribution is primarily released telemetry and label-flip workloads. The repository's separate synthetic six-case evaluation should not be substituted for either result.

It demonstrates a possible interface for inspectors, not semantic adjudication of AI research. Log integrity and availability are prerequisites. A model that correctly recognizes obvious gradients in supplied logs cannot establish that all relevant jobs were logged or identify an inference request's research purpose.

## Key numbers

- 7/7 laptop canonical cases; 15 successful attacks in 60 development rounds (Results; f1–f2).
- 3.2M-parameter laptop model; two H100 hosts (Our prototype; f1/f4).

## Methods and limits

Self-reported small tests, adaptive patching and no hardware-rooted log authenticity. No full dataset run or independent reproduction here. Declared-label deception differs from forged raw telemetry or covert workloads omitted entirely.
