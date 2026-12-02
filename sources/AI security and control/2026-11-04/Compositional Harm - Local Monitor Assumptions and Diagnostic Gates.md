---
type: "source"
kind: "paper"
title: "When Local Monitors Miss Compositional Harm: Diagnosing Distributed Backdoors in Multi-Agent Systems"
author: ["Hu, Yibo","Wang, Ren"]
issued: "2026-07-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.11751"
arxiv: "2607.11751"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When Local Monitors Miss Compositional Harm: Diagnosing Distributed Backdoors in Multi-Agent Systems

**Provenance.** Imported from dot escher 2026-11-04/Compositional Harm - Local Monitor Assumptions and Diagnostic Gates.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2607.11751v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "no local detector separates them by more than" (§2, Proposition1 discussion). Explicit condition: attack and benign fragments within epsilon total variation; no local detector separates by more than epsilon. Not an unconditional impossibility from semantic benignness. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "not a deployable defense but a diagnostic blocking ceiling" (§2, decoded-view gate description). Gate receives encoding family, decodes candidate assemblies before execution; all-test blocking is codec-aware diagnostic, not deployable guarantee. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Controlled tests, redacted payloads and unresolved natural-language or adaptive variants limit claims about general monitoring failure or complete containment. ^v1

## Summary

The preprint formalizes an observability limit for distributed backdoor fragments. The bound requires closeness between attack and benign observation distributions in total variation; it is not an unconditional result from calling a fragment benign. A decoded gate receives the encoding family and therefore serves as a diagnostic upper bound rather than a deployable discovery mechanism. Its successful blocking demonstrates what becomes possible when the relevant representation is supplied. The remaining operational problem is finding that representation from realistic traffic. Controlled tests, redacted payloads and unresolved natural-language or adaptive variants limit claims about general monitoring failure or complete containment.

## Methods and limits

Read abstract, formal-condition discussion, gate definition and ethics; no artifact or replication. Controlled testbed/public benchmarks, natural-language covert variant unresolved.
