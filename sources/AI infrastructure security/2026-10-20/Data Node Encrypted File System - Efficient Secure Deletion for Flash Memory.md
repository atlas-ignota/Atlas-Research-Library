---
type: "source"
kind: "paper"
title: "Data Node Encrypted File System: Efficient Secure Deletion for Flash Memory"
author: ["Reardon, Joel","Capkun, Srdjan","Basin, David"]
issued: "2012-08"
publisher: "USENIX Association; 21st USENIX Security Symposium"
link: "https://people.inf.ethz.ch/basin/pubs/usenix12.pdf"
edition: "Sixteen-page author manuscript; manuscript page locators; proceedings pp.333–348"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Data Node Encrypted File System: Efficient Secure Deletion for Flash Memory

**Provenance.** Imported from dot escher's Data Node Encrypted File System - Efficient Secure Deletion for Flash Memory.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Header/abstract; selected Section 2 adversary definition, Section 3.2 bad-block handling, Section 5 swap discussion; complete extracted-text rights scan. No figures/tables visually inspected. Import qualifications: Retain bounded storage guarantee, not remote proof or all-copy deletion. Omit 21.2 ms timing from this import check: no page-image alignment performed.

**Who is behind it.** ETH Zurich systems-security authors evaluate their own filesystem design and Android prototype; no independent validation or funding statement checked.

## Facts

- The peek-a-boo storage-adversary model only protects data outside its lifetime and assumes atomic purging. Exact excerpt: "We assume that purging is an atomic operation." (Section 2, Adversarial Model, manuscript p.3). As of 2012; Original author report or experiment; not independently replicated. ^f1
- A bad key-storage erase block can preserve readable keys; the paper calls for re-encryption and forced garbage collection as remediation. Exact excerpt: "its contents will remain readable on the storage medium without the ability to remove them" (Section 3.2, manuscript p.5). As of 2012; Original author report or experiment; not independently replicated. ^f2
- Secure deletion of OS-created swap/cache copies is left to future integration. Exact excerpt: "We leave as future work to integrate our solution to a secure deleting cache." (Section 5, Securely Deleting Swap). As of 2012; Original author report or experiment; not independently replicated. ^f3

## Views

- Reardon, Capkun and Basin: DNEFS offers guaranteed deletion in its specified raw-flash storage model. Reasoning: Per-data-node encryption reduces secure deletion to removing densely packed keys; opaque controllers and surviving keys remain dependencies. Confidence/limits: Not quantified. ^v1

## Summary

DNEFS modifies raw-flash filesystems or controllers to encrypt individual data nodes and batch destruction of their keys. Its security argument concerns a bounded storage adversary outside the data lifetime and assumes an atomic purge. The design discusses recovery from keys surviving a bad erase block, and leaves secure swap integration for later work. These are dependencies and scope limits of the claimed deletion guarantee. The read source is the sixteen-page author manuscript, not a test of remote-custodian honesty, external copy inventories, or permanent model retirement.

## Methods and limits

Author-hosted manuscript; selected model/design and swap passages read. No physical forensics, proof checking or artifact replication. Do not retain the draft Table 4 timing number unless its row/column is separately checked by image.
