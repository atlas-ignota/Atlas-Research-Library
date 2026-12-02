---
type: source
kind: paper
title: "LLM-based and Retrieval-Augmented Control Code Generation"
author: ["Koziolek, Heiko", "Grüner, Sten", "Hark, Rhaban", "Ashiwal, Virendra", "Linsbauer, Sofia", "Eskandani, Nafise"]
issued: 2024-04-20
publisher: "Proceedings of the 1st International Workshop on Large Language Models for Code"
link: "https://doi.org/10.1145/3643795.3648384"
doi: "10.1145/3643795.3648384"
accessed: 2026-10-17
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

# ABB retrieval: manually repaired feasibility tests

**Provenance.** Read [workshop PDF](https://llm4code.github.io/2024/assets/pdf/papers/39.pdf) methods/tests/limits and [author artifact](https://github.com/hkoziolek/LLM-CodeGen-RAG), following the earlier lead. DOI bib matches; manuscript DOI/ISBN are placeholders. Shortened for reproduction limits. No full text: server redistribution "requires prior specific permission and/or a fee" (p.1).

**Who is behind it.** Six ABB Research Germany authors; vendor research evaluating its own prototype.

## Facts

- Original 2024 evaluation: three tests, "merely spot samples and not exhaustive" (§5, p.7). GPT-4 retrieves OSCAT documentation; narrative extraction remains unimplemented (§4). ^f1
- Sampling/average test: authors "manually corrected both errors" in parameter names before compilation/simulation (§5.1, p.5). Original intervention. ^f2
- Sine/stair test: authors "corrected the error manually", replacing a falsely instantiated block with a function call (§5.2, p.6). Original intervention. ^f3

## Views

- Authors consider retrieval-assisted function-block reuse feasible and recommend systematic testing (§§5–6). No measured productivity effect. ^v1

## Summary

The prototype combines GPT-4, FAISS, LangChain and OpenPLC. Three examples demonstrate library selection; two require repairs. The PID example uses a synthetic temperature response, not a physical reactor (§5.3, p.6).

## Key numbers

Three examples; no population success-rate denominator.

## Methods and limits

Selected examples, manual prompts/repairs, simulation. Published replication materials do not establish another team's replication.
