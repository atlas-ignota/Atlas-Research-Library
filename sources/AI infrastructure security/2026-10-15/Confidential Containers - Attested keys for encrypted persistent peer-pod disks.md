---
type: "source"
kind: "post"
title: "Encrypted Persistent Storage for Peer Pods with the CAA CSI Block Driver"
author: ["Adnan, Mohammed"]
publisher: "Confidential Containers"
link: "https://confidentialcontainers.org/blog/2026/08/14/encrypted-persistent-storage-for-peer-pods-with-the-caa-csi-block-driver/"
accessed: "2026-10-15"
issued: "2026-08-14"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Encrypted Persistent Storage for Peer Pods with the CAA CSI Block Driver

**Provenance.** Original engineering post; read status, threat model, key-delivery and cleanup sections.

**Who is behind it.** Project contributor Mohammed Adnan describes his stack; not independent testing. Performance timings are explicitly unmeasured estimates.

## Facts
- Encryption requires CAA main: "not in the latest release (v0.22.0)" (Introduction). As of 2026-08-14 post; original implementation-status report. ^f1
- KBS releases a LUKS passphrase after attestation; delivery is "JWE-wrapped" (§5). Same date; original design. ^f2
- Host metadata contains a key reference; snapshotting yields ciphertext. Rollback protection is "out of scope" (Threat Model). Same date; original limitations. ^f3
- On deletion the PodVM terminates, disk detaches, and volume deletion depends on "reclaimPolicy" (§6). Same date; original lifecycle. ^f4

## Views
- Library inference: preserved disk bytes remain dependent on KBS availability and policy; keys in KBS must be distinguished from provisioned copies inside TEE memory. ^v1

## Summary
The host provisions and attaches storage while encryption runs inside the pod VM. Persistent volumes can survive pod restarts; ephemeral storage cannot. Recovery needs the original broker-held passphrase.

## Key numbers
- v0.22.0 lacks this encryption path (f1).

## Methods and limits
Design/code-path account, not a forensic-export test; GPU state capture unaddressed.
