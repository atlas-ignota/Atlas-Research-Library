---
type: source
kind: paper
title: "Software-Based Memory Erasure with relaxed isolation requirements: Extended Version"
author: ["Bursuc, Sergiu", "Gil-Pons, Reynaldo", "Mauw, Sjouke", "Trujillo-Rasua, Rolando"]
issued: 2024-01-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2401.06626"
original: "https://arxiv.org/html/2401.06626v1"
doi: "10.48550/arXiv.2401.06626"
arxiv: "2401.06626"
edition: "arXiv v1, submitted January 12, 2024; extended version, not the separate proceedings edition"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2401.06626v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/PoSE-DB - Local Erasure Is Not Global Copy Deletion.md"
---

# Local erasure is not global copy deletion

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Original preprint's definitions, security bounds and prototype limitations read. Bibliography helper unrun; metadata from arXiv.

## Who is behind it

Luxembourg and Rovira i Virgili researchers; authors evaluate their own construction.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
As of January 2024; original results:

- Identification assumes an "out-of-the-band authentication channel"; timed replies exclude distant assistance within each round (§3.1–3.2). ^f1

- External attacker "is unbounded"; only on-device response state is memory-bounded, with assistance allowed between rounds (§3.2, Definition 3). ^f2

- Formal guarantees erase memory "except for a small part"; graph protocols use random-oracle and query-budget assumptions (§3.2, Corollary 2, §9). ^f3

- Desktop simulation erased 32KB in 0.25s; authors "did not directly test" fast-phase speed (§8, performance discussion). ^f4

## Views and limits

Analyst assessment: the proof bounds successful cheating within specified device memory, not retained external copies. Known memory capacity, identity and timing assumptions matter; erasure-program overhead remains. This is neither forensic sanitization assurance nor a GPU deployment test, and establishes no universal deletion-impossibility theorem. ^v1

## Summary

Identification assumes an out-of-the-band authentication channel; timed replies exclude distant assistance within each round (§3.1–3.2). External attacker is unbounded; only on-device response state is memory-bounded, with assistance allowed between rounds (§3.2, Definition 3). Analyst assessment: the proof bounds successful cheating within specified device memory, not retained external copies. Known memory capacity, identity and timing assumptions matter; erasure-program overhead remains. This is neither forensic sanitization assurance nor a GPU deployment test, and establishes no universal deletion-impossibility theorem.

## Methods and limits

Analyst assessment: the proof bounds successful cheating within specified device memory, not retained external copies. Known memory capacity, identity and timing assumptions matter; erasure-program overhead remains. This is neither forensic sanitization assurance nor a GPU deployment test, and establishes no universal deletion-impossibility theorem.
