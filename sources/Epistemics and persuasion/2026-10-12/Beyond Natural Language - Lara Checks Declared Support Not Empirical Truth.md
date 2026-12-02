---
type: source
kind: paper
title: "Beyond Natural Language: An Agent-Native Language for Autonomous Science"
author: ["He, Yifeng", "Liu, Jiachen"]
issued: 2026-09-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.25421"
accessed: "2026-10-12"
tier: 1
arxiv: "2609.25421"
license: "CC BY 4.0"
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["Formal verification effort and specification intent","Validity of AI research and scientific taste evaluations","Scientific research agent integrity and verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Beyond Natural Language - Lara Checks Declared Support Not Empirical Truth.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# Beyond Natural Language: An Agent-Native Language for Autonomous Science

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: arXiv metadata; introduction, declared-support example, trust boundary and conformance passages.

**Who is behind it.** Programming-language authors introduce and evaluate their own checker; affiliations not verified.

## Facts

- Lara does not establish encoded claims' truth. "does not establish the truth of the encoded claims" (Section2.3 Scope). As of 2026-09-21. This source is original for its reported study, framework, test, or program description. [Source](https://arxiv.org/html/2609.25421v1). ^f1
- Finite conformance tests match673verdict-bearing inputs. "agrees on 673/673 verdict-bearing inputs" (Section7.2). As of 2026-09-21. This source is original for its reported study, framework, test, or program description. [Source](https://arxiv.org/html/2609.25421v1). ^f2

## Views

- He and Liu propose explicit evidence, assumptions and objections as machine-checkable research support. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2609.25421v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

Lara is a proposed formal language for representing scientific claims, evidence, objections and policies. The checked examples distinguish a program being accepted from every encoded claim being justified. Support statuses concern declared argument structure under specified rules, rather than probabilities that natural-language claims are true. Arithmetic certificates can establish a numerical relation while leaving the associated empirical comparison contested or defeated.

The supplied draft additionally reports Lean formalization counts, finite Haskell/Lean conformance tests and an exploratory machine-annotated corpus. It cautions that theorem counts, implementation agreement and corpus support statuses are different units. Human review of much of the corpus remained pending. Those results do not estimate the prevalence of false or unsupported research across the literature.

The central boundary is semantic: a correct checker cannot establish that evidence is accurate, a policy appropriate or prose faithfully translated into formal atoms. Missing encoded support differs from defeated support, and neither automatically proves falsehood. Reusing an argument in another context may introduce new objections; verdict preservation requires explicit matching conditions. Practical extraction and policy judgment remain external work. The inspected sections support a formal-methods prototype, while the importer did not compile its repository, audit proofs or validate automated literature-review performance.

## Key numbers

- 673 verdict-bearing cases and 66malformed inputs (Section7.2).

## Methods and limits

- Formal-methods prototype and finite differential testing; proofs/code not audited.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.
