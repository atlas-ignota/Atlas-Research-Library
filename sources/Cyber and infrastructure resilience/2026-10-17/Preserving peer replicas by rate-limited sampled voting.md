---
type: "source"
kind: "paper"
title: "Preserving peer replicas by rate-limited sampled voting"
author: ["Maniatis, Petros","Rosenthal, David S. H.","Roussopoulos, Mema","Baker, Mary","Giuli, TJ","Muliadi, Yanto"]
issued: "2003-10-19"
publisher: "Proceedings of the nineteenth ACM symposium on Operating systems principles"
link: "https://doi.org/10.1145/945445.945451"
doi: "10.1145/945445.945451"
arxiv: "cs/0303026"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Long-term digital preservation and integrity checking"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Preserving peer replicas by rate-limited sampled voting

**Provenance.** Peer-reviewed LOCKSS protocol paper; complete author-hosted PDF read and DOI verified with bib. The PDF notice says republication/posting "requires prior speciﬁc permission and/or a fee" (p.1); no full text republished. arXiv is a related version, not independently bibliographically looked up.

**Who is behind it.** Stanford, HP, Harvard and Intel researchers designed the system evaluated. Funding acknowledgments include NSF, Mellon, Sun and DARPA. Results include simulation and developer judgment, not an independent multi-decade archive trial.

## Facts

- An earlier LOCKSS implementation was "under test since 1999" at about 50 libraries (§1,p.1). Original deployment statement as of 2003; it does not mean this revised protocol had already run there for decades. ^f1
- The study uses "up to 30 (simulated) years" with 1,000 peers (§6), exchanging sampled votes over content hashes. Results concern the modeled detection/repair process, not observed 30-year preservation. ^f2
- The modeled attrition attacker could stop 1,000 loyal peers polling using "about 60 malign nodes" (§9,p.15). Original adverse simulation result; retained alongside the protocol’s favorable security claims. ^f3

## Views

- The authors propose rate-limited voting to detect and repair damage while frustrating forged majorities; they acknowledge inadequate attrition resistance and the need for further validation. ^v1

## Summary

The protocol couples replication to continual integrity checks, repair and human alarms for inconclusive outcomes. The paper tests adversary strategies under simplified conditions and admits an important denial-of-service weakness. It cannot establish survival through an arbitrary institutional collapse.

## Key numbers

- 1,000 peers/up to 30 simulated years; about 60 adversarial nodes in the stated attrition result (§§6/9; f2–f3).

## Methods and limits

- Network model omits congestion; adversary scenarios are selected, not proven optimal.
- Simulator validation against deployment remained future work.

## Versions and related records

[PDF read](https://www.eecg.utoronto.ca/~amza/ece1747h/papers/preserving-peer-replicas.pdf); related preprint [arXiv: cs/0303026](https://arxiv.org/abs/cs/0303026).
