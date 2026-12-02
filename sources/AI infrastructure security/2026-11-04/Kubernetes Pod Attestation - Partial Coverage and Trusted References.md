---
type: "source"
kind: "paper"
title: "Extending Kubernetes for Pods Integrity Verification"
author: ["Zaritto, Francesco","Bravi, Enrico","Sisinni, Silvia","Lioy, Antonio"]
issued: "2025-10-25"
publisher: "Journal of Network and Systems Management"
link: "http://dx.doi.org/10.1007/s10922-025-09988-z"
doi: "10.1007/s10922-025-09988-z"
accessed: "2026-11-04"
license: "CC BY 4.0"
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

# Extending Kubernetes for Pods Integrity Verification

**Provenance.** Imported from dot escher 2026-11-04/Kubernetes Pod Attestation - Partial Coverage and Trusted References.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://link.springer.com/article/10.1007/s10922-025-09988-z).

**Who is behind it.** Politecnico di Torino researchers evaluate their own Kubernetes attestation design.

## Facts

- The source states "the infrastructure’s control-plane nodes are assumed to be trustworthy" (§5 Security Analysis). Worker TPMs are also trusted; security against malicious hosted services is outside the defined objective. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "only a partial verification of the worker node’s integrity" (§5.4). Only containerization dependencies are covered. Section 5.8 assigns infrastructure references to the provider and application references to tenants. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Matching trusted references does not establish comprehensive runtime security. ^v1

## Summary

This Kubernetes design checks TPM/IMA measurements against references supplied by providers and tenants. It trusts the control plane and worker TPMs. Worker checking covers containerization dependencies rather than the entire node, and reference collection remains manual. Functional/performance tests use two Intel NUC machines. The findings concern selected integrity checks and integration overhead; they do not validate the references themselves or measure comprehensive attack coverage.

## Methods and limits

Publisher HTML checked; the helper returned a challenge. No code, attack-coverage evaluation or replication.

**Import corrections.** Use primary HTML web route; original helper cache contains only challenge.
