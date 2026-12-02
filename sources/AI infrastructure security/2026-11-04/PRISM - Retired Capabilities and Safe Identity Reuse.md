---
type: "source"
kind: "paper"
title: "PRISM: Lightweight Enclave Isolation with Prismatic Capabilities"
author: ["Gülmez, Merve","Caulfield, Adam","Englund, Hakan","Asokan, N.","Nyman, Thomas"]
issued: "2026-08-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.26367"
doi: "10.48550/arXiv.2608.26367"
arxiv: "2608.26367"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PRISM: Lightweight Enclave Isolation with Prismatic Capabilities

**Provenance.** Imported from dot escher 2026-11-04/PRISM - Retired Capabilities and Safe Identity Reuse.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2608.26367v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "machine-mode ( M-mode ) TCB" (1 Introduction;4 design). Machine-mode TCB exclusively assigns/retires hue identifiers; lower software cannot. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "performs the sweep with S-/U-mode execution halted" (8 Hue revocation). Retired hues quarantined; low available count triggers system-wide sweep clearing stale capability tags, not every destruction. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These properties concern local enclave resources rather than distributed rogue-agent cessation. ^v1

## Summary

PRISM proposes CHERI-based enclave isolation with capability identifiers managed by a trusted machine-mode monitor. Destroying an enclave makes its capabilities unusable immediately, but safe reuse of its identifier requires a separate step because untrusted software may retain stale capabilities. The implementation quarantines retired identifiers and reclaims them in batches when available identifiers run low. A system-wide sweep clears stale tags, with lower-privilege execution halted in the single-hart prototype. This separates constant-cost retirement from potentially expensive safe reuse. The paper explicitly treats availability as outside scope, and concurrent reclamation remains future work. These properties concern local enclave resources rather than distributed rogue-agent cessation.

## Methods and limits

Single-hart prototype; pause proportional to physical memory; availability explicitly excluded. No artifacts/replication.
