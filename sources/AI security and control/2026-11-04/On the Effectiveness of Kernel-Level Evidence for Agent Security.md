---
type: "source"
kind: "paper"
title: "On the Effectiveness of Kernel-Level Evidence for Agent Security"
author: ["King, Spencer","Zhang, Zhilu","Kuznetsov, Mikhail","Liu, Kay","Coskun, Baris","Ding, Wei"]
issued: "2026-09-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.28915"
doi: "10.48550/arXiv.2609.28915"
arxiv: "2609.28915"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Agent monitor attack construction and detection timing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# On the Effectiveness of Kernel-Level Evidence for Agent Security

**Provenance.** Imported from dot escher 2026-11-04/On the Effectiveness of Kernel-Level Evidence for Agent Security.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2609.28915v1).

**Who is behind it.** University of Georgia and AWS researchers evaluating their own corpus.

## Facts

- The source states "single-agent single-session" (2 scope discussion). ACE corpus has4047 sessions paired syscall traces/manifests/transcripts; retrospective detection. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "dropped from scoring as structurally ambiguous" (E.3 latent-label policy). 396 signal-bearing latent sessions excluded;66 signature-free latent labeled negative. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Kernel evidence may complement application records, but sensor integrity and the boundary between detection and intervention remain separate questions. ^v1

## Summary

The ACE paper assembles paired agent transcripts, tool manifests and kernel traces to compare evidence sources for retrospective security detection. Its corpus contains 4,047 sessions across multiple threat models, but the canonical scored labels exclude 396 signal-bearing latent sessions as structurally ambiguous and treat sixty-six signature-free latent sessions as negative. Those decisions matter for interpreting detector performance: the study estimates discrimination over its selected signature-defined corpus, rather than incident prevalence or complete coverage of latent compromise. The scope is single-agent, single-session retrospective detection. Kernel evidence may complement application records, but sensor integrity and the boundary between detection and intervention remain separate questions.

## Methods and limits

No independent AUROC/table alignment or artifacts checked; corpus construction and exclusion policies directly read. Retrospective evidence not inline containment.
