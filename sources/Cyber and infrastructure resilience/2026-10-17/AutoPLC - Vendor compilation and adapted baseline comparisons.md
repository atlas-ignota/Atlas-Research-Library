---
type: source
kind: paper
title: "AutoPLC: Generating Vendor-Aware Structured Text for Programmable Logic Controllers"
author: ["Yang, Donghao", "Wu, Aolang", "Zhang, Tianyi", "Zhang, Li", "Lian, Xiaoli", "Liu, Fang", "Ren, Yuming", "Tian, Jiaji", "Che, Xiaoyin"]
issued: 2025-11-16
publisher: "2025 40th IEEE/ACM International Conference on Automated Software Engineering (ASE)"
link: "https://doi.org/10.1109/ASE63991.2025.00297"
doi: "10.1109/ASE63991.2025.00297"
arxiv: "2412.02410"
accessed: 2026-10-17
license: "https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AutoPLC: compilation and adapted comparisons

**Provenance.** Read [arXiv v2](https://arxiv.org/abs/2412.02410v2) methods/results/limits; visually checked Table II and execution results, p.7. DOI bib matched; arXiv bib failed HTTP503. V1's title is *A Multi-Agent Framework for Extensible Structured Text Generation in PLCs*. Shortened for reproduction limits. Full text unavailable: displayed arXiv nonexclusive licence establishes no library republication grant.

**Who is behind it.** Beihang researchers and Siemens coauthor Xiaoyin Che; authors assess their own framework.

## Facts

- Original 2025 study: 914 tasks; AutoPLC compilation exceeds 90% on OSCAT/LGF/competition. Endpoint: "Compilation Pass Rate" (§IV-B/Table II, pp.5,7). ^f1
- LLM4PLC adaptation removes human feedback: "removing the manual interventions"; GPT-4o, three iterations (§IV-D, p.6). Original comparator implementation. ^f2
- Agents4PLC: "unable to reproduce its results" (§IV-D). Table II's Agents4PLC(paper) row copies published numbers. ^f3
- AutoPLC on 23 Agents4PLC tasks: 100% compilation, 78.30% "Valid. Rate" (Table II, p.7; rendered columns checked). Original AutoPLC evaluation, not a reproduced Agents4PLC workflow. ^f4
- Among 71 jointly compiling tasks, AutoPLC reports "full-suite success on 35 tasks", versus MapCoder's 34 (§V-A, p.7). Original conditional execution result. ^f5

## Views

- Authors favor vendor-specific retrieval and IDE feedback, while acknowledging limited semantic checks (§VI-C). ^v1

## Summary

Retrieval and compiler repair improve syntax acceptance. Conditional execution remains weaker. This external comparison modifies LLM4PLC and copies Agents4PLC's numbers; it does not reproduce their original safety outcomes.

## Key numbers

914 tasks; 35/71 conditional full-suite passes.

## Methods and limits

Different backbones; remaining semantic retrieval overlap; expert ratings are judgments. No physical validation established.
