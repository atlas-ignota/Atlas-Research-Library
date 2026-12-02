---
type: "source"
kind: "paper"
title: "Secure Memory Erasure in the Presence of Man-in-the-Middle Attackers"
author: ["Trujillo-Rasua, Rolando"]
issued: 2019-05-31
publisher: "arXiv"
link: "https://arxiv.org/abs/1905.13474v1"
doi: "10.48550/arXiv.1905.13474"
arxiv: "1905.13474"
original: "https://arxiv.org/html/1905.13474v1"
edition: "arXiv v1, submitted May 31, 2019; not the later journal edition"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Secure Memory Erasure in the Presence of Man-in-the-Middle Attackers

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/1905.13474v1.

## Who is behind it
Deakin security researcher analyzes his construction.

## Facts

- Formal agreement neglects term size; sufficiency to exhaust memory assumed and outside introduced symbolic model. Exact wording: "the size of the term" (§ 5, afterDefinition3; text lines735–736). As of 2019 preprint v1; original formal model scope statement ^f1
- Determining and analyzing optimal fraudulent provers remains open; authors analyze simpler subtree-removal strategy. Exact wording: "left for future work" (§ 7.2, immediately before§ 7.3). As of 2019 preprint v1; original theoretical analysis limitation ^f2

## Views

- Author favors distance bounding against collusion. Stronger protocol modeling does not itself establish physical memory exhaustion. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The paper models secure memory erasure when an attacker can relay communications or cooperate with another participant. Distance and timing assumptions form part of the proposed defense. A protocol transcript about message events is not automatically evidence that a physical device's memory was exhausted or that every secret was removed. The checked model boundary and future-work statement preserve that distinction. The construction also requires key setup and a particular attacker geometry. The imported draft flags an apparent textual inconsistency in a theorem statement; no independent proof validation was performed to resolve it. This work is useful for defining what remote-erasure claims assume, without supplying a practical inventory of hidden copies or a universal recovery test.

## Key numbers

- No physical-memory coverage percentage or validated fraudulent-prover optimum is adopted. Definition3 omits term size (§ 5), and optimal fraud analysis remains future work (§ 7.2).

## Methods and limits
Theorem 1's construction includes key disclosure but concludes no prover send/receive events; this apparent text inconsistency remains unresolved (§ 5.2, pp.17–18). Do not treat it as independently validated impossibility. Shared-key setup and timing assumptions are not arbitrary-host recovery guarantees.
