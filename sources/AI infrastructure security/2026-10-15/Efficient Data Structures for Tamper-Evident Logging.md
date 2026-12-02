---
type: source
kind: paper
title: "Efficient Data Structures for Tamper-Evident Logging"
author: ["Crosby, Scott A.", "Wallach, Dan S."]
issued: 2009-08
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity09/technical-sessions/presentation/efficient-data-structures-tamper-evident"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Efficient Data Structures for Tamper-Evident Logging

**Provenance.** Original 18th USENIX Security Symposium paper, pp.317–334, read by delegated reader from the official [PDF](https://static.usenix.org/events/sec09/tech/full_papers/crosby.pdf). Abstract, threat model/protocol, construction overview, aggregation/deletion, experiments and conclusion read. No DOI/arXiv identifier found on the official materials.

**Who is behind it.** Rice University computer-science researchers; NSF grants CNS-0524211 and CNS-0509297 acknowledged. Authors evaluate their own prototype, not a commercial deployment or an independently audited incident.

## Facts

- The security model explicitly requires observation: "Tamper-evidence requires auditing." (§2, PDF p.2). As of the 2009 paper; original design requirement. ^f1
- It assumes "At least one auditor is assumed to be incorruptible." (§2, PDF p.2). Same version; original trust assumption. A dishonest source can also "insert garbage" before commitment. ^f2
- The prototype handles "1,750 events per second" with signing (§5.1, PDF p.11). Same version; original historical benchmark, not a modern service guarantee. ^f3
- Random membership queries across its disk-bound large log fall to "32 membership proofs per second" (§5.1, PDF p.12). Same version; original benchmark, materially different from cache-local proof throughput. ^f4

## Views

- Crosby and Wallach advocate membership proofs plus incremental consistency proofs, promptly redistributed commitments and reconciliation among auditors/clients (§2.2). Reasoning: isolated valid proofs otherwise permit inconsistent histories to different observers. Confidence is expressed through the threat model and construction, not a field incident success rate. ^v1

## Summary

The paper separates proof that an entry is in one committed history from proof that later commitments extend the same history. Outsiders must retain and compare commitments. A cryptographic tree whose only observer is its potentially dishonest operator does not create the intended assurance.

Its experiments are relevant because they use operational log content, but their endpoint is performance. Approximately four million events from 13 departmental servers over 106 hours were replayed 20 times to build an 80-million-event log. The paper did not use the system to adjudicate an actual incident narrative. Its assumptions also exclude failures before correct insertion: an omitted action or false record can survive perfectly intact.

An external auditor needs timely commitments, another route to detect inconsistent views, durable evidence access and a definition of which actions should produce records. These requirements apply to response actions as much as to agent conduct.

## Key numbers

- Four million source events; 13 servers; 106 hours; 20 replays; 80 million benchmark events (§5, PDF p.11).
- 14.0 GB logged data plus 13.6 GB tree overhead (§5.1, PDF p.11).
- Signed insertion 1,750 events/s; 10,500/s excludes/offloads signing (§5.1). Membership: about 8,600/s for high-locality requests versus 32/s for random disk-bound requests, with approximately 2,400- versus 3,100-byte proofs (§5.1, PDF pp.11–12). These are different test conditions.

## Methods and limits

Single-thread prototype on a 2.4 GHz Core 2 Duo with 4 GB RAM; SHA-1 and 1024-bit DSA. Cryptographic assumptions and hardware are historical. Mathematical construction was not independently verified in this reading. Correct initial insertion, an incorruptible auditor and access to commitments are assumptions; availability and secrecy require separate systems.
