---
type: "source"
kind: "paper"
title: "HardEval: An Execution-Verified Benchmark for AI-Driven Security Hardening and Compliance Remediation"
author: ["Vellala, Manohar","Banerjee, Soumya","Roy, Sandip","Gore, Ross","Shetty, Sachin"]
issued: "2026-10-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.23685"
doi: "10.48550/arXiv.2610.23685"
arxiv: "2610.23685"
original: "https://arxiv.org/html/2610.23685v1"
accessed: "2026-10-20"
license: "CCBY-NC-ND4.0"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# HardEval: An Execution-Verified Benchmark for AI-Driven Security Hardening and Compliance Remediation

**Provenance.** Imported from dot escher's HardEval - Execution-Verified Security Hardening and Compliance Remediation.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Do not describe 81% as all STIG controls or infer per-script causal success. Preserve cumulative execution and host-safety limits.

**Who is behind it.** Old Dominion University researchers evaluate their own benchmark; funding and independent replication not checked.

## Facts

- Models emit single-shot Bash without tools, retries or scanner feedback. Scripts persist within a configuration’s VM, so performance measures cumulative batch hardening. Exact excerpt: "HardEval measures cumulative batch hardening" (SectionIII-C, Evaluation Protocol). As of 2026-10-16; Original author report or experiment; not independently replicated. ^f1
- The common manifest has 151 applicable rules, or 137 server-safe rules after excluding 14 SSH rules. Opus 4.7 reports 111/137, or 81.0%, on the headline bucket. Exact excerpt: "achieves 111/137 (81.0%) on the combined server-safe bucket" (Introduction key finding; SectionIII-A manifest prose). As of 2026-10-16; Original author report or experiment; not independently replicated. ^f2
- The harness assumes nonadversarial models. Final rescans cover manifest controls; general functionality and other controls are untested. Exact excerpt: "The harness assumes non-adversarial models" (SectionIII-C scope/assumptions). As of 2026-10-16; Original author report or experiment; not independently replicated. ^f3

## Views

- HardEval authors: Execution-verified compliance is a narrower measure than general security or production-safe remediation. Reasoning: An alternative security mechanism may fail the scanner, and a target-rule pass does not establish collateral safety. Confidence/limits: Not quantified. ^v1

## Summary

HardEval asks models to produce one-shot remediation scripts and grades resulting host state using OpenSCAP/OVAL. Configurations share a 151-rule applicable manifest; the headline 137-rule server-safe bucket excludes SSH. Opus 4.7 reports 111 passes, or 81.0%, on that bucket. Scripts accumulate within a configuration’s VM, so individual task credit can inherit earlier changes. The benchmark measures compliance-oracle satisfaction and assumes nonadversarial models. Final rescans check the manifest without validating general functionality, other controls or production safety.

## Key numbers

- The common manifest has 151 applicable rules, or 137 server-safe rules after excluding 14 SSH rules. Opus 4.7 reports 111/137, or 81.0%, on the headline bucket. (Introduction key finding; SectionIII-A manifest prose).

## Methods and limits

Selected introduction, Sections III-A and III-C, main-result prose and scope passages read; no code execution, scripts, figure images, Table II structural inspection or replication.
