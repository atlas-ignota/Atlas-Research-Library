---
type: source
kind: paper
title: Confidentiality Issues on a GPU in a Virtualized Environment
author:
  - Maurice, Clémentine
  - Neumann, Christoph
  - Heen, Olivier
  - Francillon, Aurélien
issued: 2014
publisher: Lecture Notes in Computer Science
venue: Financial Cryptography and Data Security (FC 2014)
pages: 119–135
doi: 10.1007/978-3-662-45472-5_9
link: https://dx.doi.org/10.1007/978-3-662-45472-5_9
original: https://cmaurice.fr/pdf/fc14_maurice.pdf
edition: Author-hosted FC 2014 manuscript; publisher full text not compared
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: https://www.springernature.com/gp/researchers/text-and-data-mining
---

# Confidentiality Issues on a GPU in a Virtualized Environment

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Selected scrubbing-limit and unimplemented-cloud-attack statements hold. Technicolor/EURECOM byline and NVIDIA TeslaK20 donation checked. First two table facts not used for sampled verification.

Read source: [original](https://cmaurice.fr/pdf/fc14_maurice.pdf).

## Who is behind it

Technicolor/EURECOM researchers; NVIDIA donated a Tesla K20. Own assessment, not independent certification.

## Facts

- A CUDA allocation-and-zeroing program left "a portion of the memory" recoverable in the authors’ PRAMIN dump (§7). Original Fermi/Kepler-era experiment in 2014; no byte fraction or repeat count is reported in that passage. ^f1
- For the proposed cross-tenant Amazon replacement attack, the authors state "We did not implement this attack" (§5.3). Original 2014 account; Amazon’s reported pre-provisioning cleanup was not independently validated. ^f2

## Views

- Maurice and colleagues recommend provider-controlled cleanup before accelerator reassignment, reasoning from residual data surviving tenant-visible actions (§7). ^v1

## Summary

The paper investigates historical GPU confidentiality across users and virtualized environments. The two checked passages are particularly useful for bounding stronger claims: allocating and zeroing accessible memory did not cover every recoverable region, while the proposed replacement attack against an Amazon tenant was not implemented. This is evidence about the incompleteness of a particular cleanup method and the scope of the authors' experiments. It does not by itself establish that a specific public-cloud cross-tenant attack succeeded, that present hardware behaves similarly, or that model weights remained recoverable.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Author-hosted Fermi/Kepler-era manuscript; publisher text not compared. Selected prose checked rather than table-configuration claims. No recovered-byte fraction, replication count, current fleet failure rate or model-weight experiment.
