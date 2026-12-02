---
type: "source"
kind: "paper"
title: "HPCCFA: Leveraging Hardware Performance Counters for Control Flow Attestation"
author: ["Pott, Claudius","Wilke, Luca","Wichelmann, Jan","Eisenbarth, Thomas"]
issued: "2026-03-31"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.29749"
doi: "10.48550/arXiv.2603.29749"
arxiv: "2603.29749"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# HPCCFA: Leveraging Hardware Performance Counters for Control Flow Attestation

**Provenance.** Imported from dot escher 2026-11-04/HPCCFA - Offline Verification Does Not Demonstrate Live Release Control.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2603.29749v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "the sm stops the tracee’s execution, keeping the shared memory area blocked" (§III-D). The proposed workflow releases host shared-memory access only after control-flow verification. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "we have not yet integrated the verification into the tracer enclave." (§V-F). Traces are exported to a file and analyzed on another system. End-to-end deployment needs an integrated implementation. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Correct TEE/hardware assumptions and exclusion of side-channel/denial attacks limit transfer to agent containment. ^v1

## Summary

HPCCFA proposes hardware-performance-counter control-flow attestation inside trusted execution environments. A tracer verifies the tracee before host shared-memory access is released; a failed verification is intended to stop execution while memory remains blocked. However, the implemented proof of concept exports traces and analyzes them on a separate system rather than integrating verification into the tracer enclave. The paper therefore separates proposed enforcement from demonstrated offline analysis. The control-flow validity definition follows the program graph and permits arbitrary loop counts, while recursion handling remains future work. Correct TEE/hardware assumptions and exclusion of side-channel/denial attacks limit transfer to agent containment.

## Methods and limits

Selected passages; no reproduction or independent operational validation.
