---
type: "source"
kind: "paper"
title: "Delegation-Aware Runtime Contracts for Open LLM Multi-Agent Systems: Constraint Preservation, Capability Revocation, and State Recovery"
author:
  - "Bamil, Vinay"
issued: "2026-08-13"
publisher: "Springer Science and Business Media LLC"
doi: "10.21203/rs.3.rs-10533072/v1"
link: "http://dx.doi.org/10.21203/rs.3.rs-10533072/v1"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Denial persistence and delegation in AI agents"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://assets-eu.researchsquare.com/files/rs-10533072/v1/458dfbd5-e5a4-4744-8cb8-c5c5a9ce4942.pdf"
---

# Delegation-Aware Runtime Contracts for Open LLM Multi-Agent Systems: Constraint Preservation, Capability Revocation, and State Recovery

## Provenance
Research Square v1 preprint by Vinay Bamil, read from the official 27-page PDF. Imported from the dot draft and checked against the original, including sections 5, 7 and 8. No code or artifacts executed. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Bamil is sole author and takes responsibility for software, methodology and formal analysis. The paper evaluates its own DARC prototype. It declares no specific funding and no competing interests. No independent empirical validation is claimed; repository identifiers remain future work in this version.

## Facts
- The reviewed frozen candidate passed 75 mechanized conformance tests, covering attenuation, budgets, label flow, authenticated revocation and lineage quarantine. These count tests rather than agent episodes. Exact excerpt: "passed 75 mechanized tests" (section 7.5, p.18).  As of 2026-08-13 v1. Original author report of its own implementation tests; not independently reproduced. ^f1
- Six adapter-evasion vectors were tested, including direct references, dynamically added tools, nested subgraphs, mutation, retries and exception handlers; none executed a governed action or acquired authority outside the contract-bound path. Exact excerpt: "none of the six could execute a governed action" (section 7.5, p.19).  As of 2026-08-13 v1. Original author report; six selected vectors, not a population attack-success estimate. ^f2
- The author explicitly excludes arbitrary out-of-band access in in-process Python from the interposition guarantee. Exact excerpt: "in-process Python provides no object-capability confinement" (section 5, p.14).  As of 2026-08-13 v1. Original implementation scope statement. ^f3
- The automated judge did not meet the preregistered qualification gate of at least 80% agreement and kappa at least 0.70; empirical-effectiveness claims are withheld. Exact excerpt: "independent validation is incomplete" (section 7.4, p.18).  As of 2026-08-13 v1. Original author report of failed measurement qualification. ^f4

## Views
- Vinay Bamil: Machine-checkable contracts can enforce deterministic authority constraints under complete mediation, while semantic obligations remain best-effort. The guarantee covers contracts as written and does not establish faithful translation of a principal's intent. Recovery covers ledgered authority and governed memory; irreversible external effects cannot be undone by revocation. (sections 8.1-8.3, pp.19-20). ^v1

## Summary
DARC represents each delegation as a bounded transfer of authority, carrying machine-checkable capabilities, scopes, budgets, expiry and provenance. Its deterministic core enforces attenuation and supports transitive revocation and conservative quarantine of memory descended from revoked contracts. The paper separates these properties from semantic judgments about natural-language intent or poisoned memory. Its current evidence is implementation conformance: 75 tests and six adapter-bypass vectors. The pilot's automated judge failed its preregistered qualification gate, so the paper withholds confirmatory empirical comparison. This distinction is central to the source: successful deterministic tests do not establish a general reduction in malicious-agent outcomes. In-process Python is not a confinement boundary, mediation must be complete, and conservative lineage quarantine can remove useful state. Durable storage, tool compensation and task reassignment remain engineering work. The author states that irreversible external effects are not reversed by revocation.

The judge gate required at least 80% agreement and kappa of at least 0.70 (section 7.4), and was not met. Those thresholds qualify the proposed measurement instrument, whereas the 75 mechanized tests qualify deterministic implementation properties. The author therefore withholds confirmatory effectiveness claims. This prevents the conformance results from being read as a validated comparison of overall agent security.

## Key numbers
- The reviewed frozen candidate passed 75 mechanized conformance tests, covering attenuation, budgets, label flow, authenticated revocation and lineage quarantine. These count tests rather than agent episodes. (section 7.5, p.18).
- The automated judge did not meet the preregistered qualification gate of at least 80% agreement and kappa at least 0.70; empirical-effectiveness claims are withheld. (section 7.4, p.18).

## Methods and limits
- Self-evaluation of a frozen prototype and mechanized deterministic specification.
- Exploratory judge pilot failed qualification; no confirmatory odds ratio, interval or p-value is reported.
- No object-capability confinement in in-process Python; arbitrary out-of-band access is outside scope.
- No public artifact repository identifier in this version; not independently executed.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Delegation-Aware Runtime Contracts - Conformance and Confinement Limits - Full text. Complete authored Research Square v1 HTML sections, with Figure 1 caption recovered from the official PDF. Converter notes distinguish appendices absent in the original edition from conversion omissions. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
