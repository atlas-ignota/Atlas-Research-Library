---
type: "source"
kind: "paper"
title: "Attested Append-Only Memory: Making Adversaries Stick to their Word"
author: ["Chun, Byung-Gon","Maniatis, Petros","Shenker, Scott","Kubiatowicz, John"]
issued: 2007-10-14
publisher: "Proceedings of twenty-first ACM SIGOPS symposium on Operating systems principles"
link: "https://doi.org/10.1145/1294261.1294280"
doi: "10.1145/1294261.1294280"
original: "https://read.seas.harvard.edu/~kohler/class/08w-dsi/chun07attested.pdf"
venue: "21st ACM Symposium on Operating Systems Principles"
accessed: 2026-10-16
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Attested Append-Only Memory: Making Adversaries Stick to their Word

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://read.seas.harvard.edu/~kohler/class/08w-dsi/chun07attested.pdf. The helper abbreviates the title to Attested append-only memory; authors, DOI and venue identify this same work, so the document’s complete title is retained.

## Who is behind it
Berkeley/Intel/ICSI researchers; authors evaluate their design.

## Facts

- Trusted non-equivocation constrains inconsistent histories, responses may remain wrong. Exact wording: "undetectably faulty" (§ 3, PDFp.4). As of 2007 paper; Original source’s study, design or operational account; not independently replicated. ^f1
- Trusted external service/hardware support malicious operator threat; software isolation variants trust server-owner-controlled layers. Exact wording: "only (a) and (e) work" (§ 3.3, PDFpp.5–6). As of 2007 paper; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors favor minimal trusted logs; conditional protocol argument, not demonstrated tamper-resistant deployment (§§ 3.3,7). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Attested append-only memory reduces equivocation by requiring participants to commit consistently to a history. The paper studies how such a component changes Byzantine protocol design and the tolerated fault boundary. The mechanism constrains incompatible statements; it does not make every committed answer correct or certify that the history includes every relevant external event. Its trust assumptions differ between a software implementation and a component intended to resist a faulty operator. The evaluated prototype is not a complete demonstration of all proposed hardware and protocol features. This makes the work valuable for separating history consistency from execution correctness, observation completeness and persistent recovery. The import checks specific original passages, rather than independently validating the proofs or rerunning the prototype.

## Key numbers

- No independently validated deployment-performance estimate is adopted. The checked claims concern response consistency and which trust mechanisms address a faulty operator (§§ 3,3.3).

## Methods and limits
Nonvolatile hardware is proposed. No explicit power-loss durability protocol or crash-recovery experiment identified; state transfer is narrower (§§ 3.3,4.2.1,6).

## Reproduction
No full-text companion: "to redistribute to lists" (first-page ACM copyright notice). The notice reserves posting to servers, redistribution and republication.
