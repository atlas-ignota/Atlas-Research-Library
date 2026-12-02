---
type: source
kind: paper
title: "Spec-Harness: Assessing and Guiding LLM-Synthesized Formal Specifications Beyond Verifiability"
author: ["Misu, Md Rakib Hossain","Lopes, Cristina V.","Ma, Iris","Li, Yuangang","Lahiri, Shuvendu"]
issued: 2026-03-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.00280"
arxiv: "2604.00280"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Spec-Harness: Assessing and Guiding LLM-Synthesized Formal Specifications Beyond Verifiability

## Provenance

Imported from the dot/escher draft `Spec-Harness - Measuring Behavioral Adequacy of LLM-Synthesized Formal Specifications.md`. Two fact blocks were independently checked in [retrieved source text](https://arxiv.org/pdf/2604.00280v2). Earlier reading scope and additional analysis below are inherited and remain unreviewed. Unread topic gap in Formal verification effort and specification intent. Read [v2 HTML](https://arxiv.org/html/2604.00280v2), methods, results and validity sections.

## Who is behind it

UC Irvine researchers evaluating their own framework; relevant expertise, no independent reproduction here.

## Facts

- Datasets retain 120 and 662 Java tasks: "662 tasks from FormalBench" (§III-B). Original experiment, v2 2026-09-08; read 2026-10-14. ^f1

- Measures are "test- and mutation-based approximations, not formal guarantees" (§VII). Original limitation; same dates. ^f2

## Views

- Misu et al. argue verifier acceptance can reward inadequate contracts. Credible construct warning; quantitative uplift needs clarification. ^v1

## Summary

The framework tests contract correctness/completeness using examples, mutations and symbolic checks, then feeds adequacy results into synthesis and coding agents.

Distinguish a control design and narrow test result from effective oversight under deployment conditions. Independent checks should follow the complete pathway from evidence collection to decision, intervention, and successful recovery.

## Key numbers

- Datasets retain 120 and 662 Java tasks: "662 tasks from FormalBench" (§III-B). Original experiment, v2 2026-09-08; read 2026-10-14. (Facts f1)

- Measures are "test- and mutation-based approximations, not formal guarantees" (§VII). Original limitation; same dates. (Facts f2)

## Methods and limits

§VI-B/VI-C leave adequacy denominators ambiguous. §III-B describes boundary-generated invalid inputs; §V-C describes supplied invalid inputs. Artifacts must resolve both.

The important decision is whether a specification expresses the intended requirement, not merely whether code satisfies it. A benchmark based on an existing program can find weak descriptions without establishing that the program itself embodies the user's intended policy.

Before treating improvements as a scalable assurance result, recompute conditional and unconditional rates: adequate among verified submissions, and adequate among all attempted tasks. Otherwise an agent that submits fewer answers can appear stronger because difficult cases disappear from the denominator. Preserve failure and abstention counts alongside accepted contracts.

A reproduction should also establish how input invalidity was judged. A crashing or unusual input is not automatically outside the legitimate specification. The evaluation should distinguish failing a reference implementation from violating an independently stated requirement.

These are reader-identified reporting and construct concerns, not a reproduced falsification.

## Source check

Checked ^f1 and ^f2 on 2026-10-14. Other draft fact blocks were omitted.

## Versions

Checks and reporting cautions refer to [v2](https://arxiv.org/abs/2604.00280v2), dated 2026-09-08 in the draft. Current v3 (2026-10-09 PDF header) has the registered title above. The current revision was not reassessed for the v2 reporting concerns.

