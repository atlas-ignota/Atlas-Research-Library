---
type: "source"
kind: "paper"
title: "When Agent Evaluation Becomes Unreliable: An Empirical Study of Oracle Failures and Configuration-Dependent Measurement in an LLM Agent Benchmark"
author:
  - "Chen, Junjie"
issued: "2026-10-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.16067"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Benchmark integrity, grading and contamination"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
arxiv: "2610.16067"
original: "https://arxiv.org/html/2610.16067v2"
edition: "Read v2 dated 2026-10-21; issued is first posting 2026-10-12."
written-by: "gpt-6"
---

# When Agent Evaluation Becomes Unreliable: An Empirical Study of Oracle Failures and Configuration-Dependent Measurement in an LLM Agent Benchmark

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.16067v2. Source artifacts and independent replication were not audited.

## Who is behind it
Junjie Chen’s author-run preprint audits benchmark scoring software and a downstream integration; tests were read but not independently executed.

## Facts
- Eight checks detect 54 of 57 behaviourally distinct injected combinations; counting six unresolved combinations gives a separate conservative result of 56 of 63. Exact excerpt: "the full suite detects 54 of 57" (§4.1, primary and conservative denominators). As of 2026-11-05. Original source findings/account. ^f1
- The exception-swallowing oracle evades detection on all three targets because the affected check records the destroyed path as inapplicable. Exact excerpt: "not applicable rather than as a violation" (§4.1, common miss). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Junjie Chen: Junjie Chen argues that checks can conceal a defect when that defect destroys the check’s own precondition; the study reports this miss rather than relying on a coarser class-level success summary. (§4.1). ^v1

## Summary
This preprint audits benchmark oracle software and its integration with a separate scoring harness. Eight checks detect 54 of 57 injected variant–target combinations established as behaviourally distinct; a conservative denominator including six unresolved combinations gives 56 of 63. The shared miss is an exception-swallowing path that makes its own validity check inapplicable. The paper also describes state mutation that leaves a reference solution in the environment, causing a later scoring read to overstate agent success. It explicitly says the benchmark’s native runner is unaffected because it consumes the correct returned value without rereading state; the author’s separate scoring integration creates the wrong label. Constructed fault detection does not estimate recall over unknown defects, and replay-based repair requires faithful calls and resettable environments.

## Key numbers
- Eight checks detect 54 of 57 behaviourally distinct injected combinations; counting six unresolved combinations gives a separate conservative result of 56 of 63.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
A full-text conversion is now available; the inspected edition and reproduction basis are recorded in its Converter notes.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

Agent Evaluation Oracle Failures - Full text reproduces the [inspected edition](https://arxiv.org/html/2610.16067v2). The substantive publisher HTML article is included with section headings. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-oracle
