---
type: source
kind: paper
title: "Investigating Detection and Obfuscation of Prompt Injection Attacks Against Software Reverse Engineering AI Agents"
author: ["Crawford, Brian","McClure, Patrick"]
issued: 2026-05-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.30677"
arxiv: "2605.30677"
accessed: 2026-10-17
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Investigating Detection and Obfuscation of Prompt Injection Attacks Against Software Reverse Engineering AI Agents

**Provenance.** Primary follow-up to [[Automatically Attacking Software Reverse Engineering AI Agents]]; full PDF and structured HTML tables read. AI-directed Figure 2 payload omitted. Investigating Detection and Obfuscation of Reverse Engineering Prompt Injection - Full text preserves the remaining text.

**Who is behind it.** Naval Postgraduate School researchers; government views disclaimer. Preprint, without a field evaluation.

## Facts
- Training used "100 benign program examples" and "40 deception adversarial examples" (§II-E, p.3). Original, May 2026: 275 and 89 tool-response strings, randomly split 70/15/15. ^f1
- Classifier "correctly classified all 20 genetic algorithm adversarial examples as malicious" using strings output (§III-B, p.5). Original, May 2026; decompiled functions were detected in 15/24 cases, or 17/24 after bracket substitution. ^f2
- Adaptive optimization found successful injections classified benign in "13 of 20 examples" using decompilation responses (§III-C2, p.6). Original, May 2026. ^f3

## Views
- Authors conclude the tested detection defence is vulnerable to adaptive obfuscation and call for testing more complex programs (§IV). ^v1

## Summary
The Cline/GhidraMCP/Qwen3-8B laboratory toolchain is extended to twenty adversarial programs, four containing two functions. The researchers test regex screening and a neural classification head over frozen Qwen3-1.7B embeddings. Initial strings-based detection is strong. However, a detector must inspect every route that carries hostile strings into model context: checking a printable-string listing alone can miss text still visible to the function decompiler. Optimization against the classifier also defeats the stronger decompilation-based route in thirteen of twenty examples.

## Key numbers
- After bracket substitution, successful attacks remained in 8/20 Qwen3-8B cases and 10/20 OSS-120B cases (§III-A, p.5); regex flagged none. Tables I/II were checked against structured HTML; the facts above use narrative denominators.

## Methods and limits
- Defence tested, including adaptive attacks; small constructed programs and random response-string splits limit generalization. §III-C2 and §III-C3 describe different strings-based runs with an unclear relationship; do not combine them into one rate. No production malware or operational incident tested. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
