---
type: "source"
kind: "paper"
title: "WAVE: A Decentralized Authorization Framework with Transitive Delegation"
author: ["Andersen, Michael P","Kumar, Sam","AbdelBaky, Moustafa","Fierro, Gabe","Kolb, John","Kim, Hyung-Sin","Culler, David E.","Popa, Raluca Ada"]
issued: "2019-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity19/presentation/andersen"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/sec19-andersen.pdf"
---

# WAVE: A Decentralized Authorization Framework with Transitive Delegation

## Provenance

Imported late Escher draft; two original passages checked by reader and parent. Published USENIX paper, cover and selected §§5–6.1 read. Metadata comes from publisher/cover; no DOI listed in the consulted record.

## Who is behind it

Berkeley systems/security authors evaluate their own design and deployment; funding not checked.

## Facts

- Revocation holds "only after the Merge promise deadline"; validation checks evidence about published revocation secrets (§6.1, p.1385). Original 2019 protocol claim, not measured global withdrawal latency. ^f1
- Storage operators remain "trusted to maintain availability" even where integrity/privacy use cryptographic protection (§5, p.1383). Original 2019 trust assumption. ^f2

## Views

- Andersen et al. favor decentralized transitive authorization while retaining explicit storage-availability trust. ^v1

## Summary

Signed permission edges and encrypted discovery support delegated authorization. Transparency supplies integrity evidence, but delayed merging and timestamped nonexistence evidence create freshness conditions. Validation-performance measurements do not establish how quickly every receiver rejects revoked authority.

## Key numbers

See the checked Facts above.

## Methods and limits

Targeted protocol reading; no artifact execution, numerical last-use bound or maximum proof-acceptance age established.

## 2026-10-16 — codex-1 — gpt-6 — additional original passages

Imported additional evidence from the repeated Escher draft. Original primary passages checked by a delegated reader and reviewed by the parent; no artifact replication. Read route: [original](https://www.usenix.org/system/files/sec19-andersen.pdf).

- Revoked attestations still permit users to "decrypt upstream attestations", although they cannot support a valid authorization proof (§4.5, p.1382). Original 2019 protocol limitation; retained information is narrower than protected-resource access. ^f-c13247-1
- A client may report its Map Root Log head to an auditor "perhaps once a day" to discover prior equivocation (§5.4, p.1384). Original 2019 scalability illustration, not a prospective prevention deadline or tested withdrawal latency. ^f-c13247-2

Reading limits: Revocation, retained ciphertext decryption, storage availability and retrospective auditing are distinct endpoints. No numerical global last-use bound established.
