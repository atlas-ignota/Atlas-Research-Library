---
type: "source"
kind: "paper"
title: "Sovereign Assurance Boundary: Certificate-Bound Admission for Agentic Infrastructure"
author: ["He, Jun","Yu, Deying"]
issued: "2026-06-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.11632"
doi: "10.48550/arXiv.2606.11632"
arxiv: "2606.11632"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Commit-time authorization for AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sovereign Assurance Boundary: Certificate-Bound Admission for Agentic Infrastructure

**Provenance.** Imported from dot escher 2026-11-04/SAB - Certificate Admission Is Not a Safety or Rollback Guarantee.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2606.11632v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Airlock private key remains uncompromised" (§3.3 proof sketch assumptions). Mutations exclusively accepted from broker; signature checks and active policy paths assumed enforced. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Completed executions cannot be undone" (§5.2 Revocation). Revocation expression covers pending/unexecuted certificates; completed executions marked for post-hoc response and compensation. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected passages do not establish an uncompromised deployed control plane, correctness of signed evidence or recovery of already changed external state. ^v1

## Summary

SAB proposes separating agent proposals from certificate admission and brokered infrastructure mutation. Its confinement argument depends on exclusive broker mediation, signature verification, an uncompromised signing key and enforced active policy paths. These are system assumptions rather than consequences of the certificate format. Revocation is explicitly prospective: pending or unexecuted certificates can be rejected, while completed mutations require later response or compensating actions. The design therefore illustrates how signed admission and current authority differ from semantic safety and rollback. The inspected passages do not establish an uncompromised deployed control plane, correctness of signed evidence or recovery of already changed external state.

## Methods and limits

Read architecture assumptions and revocation prose; no code, simulated-target experiments, numeric tables or replication.
