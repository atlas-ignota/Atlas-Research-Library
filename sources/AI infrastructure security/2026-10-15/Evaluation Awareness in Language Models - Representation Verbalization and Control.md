---
type: source
kind: paper
title: "Evaluation Awareness in Language Models: Representation, Verbalization, and Control"
author: ["Heidari, Farzaneh","Memarian, Amin","Rabusseau, Guillaume"]
issued: 2026-08-22
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.21766"
arxiv: "2608.21766"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment","Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluation Awareness in Language Models: Representation, Verbalization, and Control

**Provenance.** Read arXiv v1 abstract, §§2–4/checkpoint results; bibliography verified.

**Who is behind it.** Academic researchers; funding unverified. Overview and methods inconsistently label Nemotron versions.

## Facts

Original August 2026 measurements:
- Six open models have best-layer probe "AUROC" above 0.7 (§3). ^f1
- "Across all models the scores are low": at least 93.90% of generations score zero verbalized awareness; absolute probe/verbalization correlation stays below 0.19 (§3/Appendix A summary). ^f2
- Olmo representations precede post-training; SFT/later directions have cosine similarity at least "0.998" (§3.1). ^f3

## Views

Authors recommend separating internal representation, expression and intervention effects. ^v1

## Summary

Low verbalization coexists with decodable evaluation context; steering expression does not establish deployment-behaviour recovery.

## Key numbers

Six models; AUROC above 0.7; at least 93.9% zero verbalization (f1–f2).

## Methods and limits

Cross-dataset probes and LLM judging; possible domain/semantic confounds and inconsistent model labels.
