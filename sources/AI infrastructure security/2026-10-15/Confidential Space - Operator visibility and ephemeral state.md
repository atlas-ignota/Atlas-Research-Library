---
type: "source"
kind: "webpage"
title: "Confidential Space security overview"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/docs/security/confidential-space"
accessed: "2026-10-15"
tier: 1
license: "https://creativecommons.org/licenses/by/4.0/"
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confidential Space security overview

**Provenance.** Official security design document, read components, trust model, hardening, threat tables and limitations in the English helper copy. No original publication date supplied.

**Who is behind it.** Google describes a system it operates. Google infrastructure, guest firmware, vTPM and attestation service remain trusted components in this account; this is not a provider-independent cryptographic proof.

## Facts
- The operator can administer instances, disks and "networking rules" while being excluded from workload data/results (Components). As of 2026-10-15; original role description. ^f1
- Attestation sends the vTPM quote, key and "full eventlog" to Google Cloud Attestation, which issues a token containing workload attributes (Attestation process). Same date; original protocol. ^f2
- The workload image and temporary data use dm-crypt with "ephemeral, per-boot keys" (attacks on measured boot process). Swap is disabled; tmp-fs uses encrypted VM RAM (Hardened image). Same date; original design. ^f3
- The attack-surface table says "Anything written to disk is visible to an attacker" and points to disk snapshots/import. Filesystem encryption is the subsequent mitigation, not removal of snapshot ability (Attack surfaces; Threats and mitigations). Same date; original threat model. ^f4
- The image disables SSH/OS Login and states "cloud logging is disabled" in the serial-secret mitigation (Attacks on workloads). Same date; description of hardened-image behavior, not a guarantee that applications never emit output. ^f5

## Views
- Google expects resource owners to authorize particular workloads through allow policies. Library inference: attestation can enable conditional workload verification, while operator exclusion can frustrate unplanned inspection. Neither outcome follows from the TEE label alone. ^v1

## Summary
Confidential Space separates workload authors, infrastructure operators and resource owners. Operators can control resource lifecycle and networking but are meant to be unable to alter approved computation or read its secrets. Resource owners decide which attested workload identities can access keys or data. Google receives measured-boot and workload evidence while acting as attestation verifier; attestation evidence is not a dump of runtime inputs, weights or task history.

The hardened image reduces ordinary administrative access. Its temporary writable area is encrypted with a new per-boot key; swap is disabled and scratch memory remains inside the confidential memory boundary. A provider can retain storage bytes without possessing a later-useful key to that temporary filesystem. The document offers no investigator-authorized reconstruction of a terminated runtime.

The design still expects encrypted external channels and careful application behavior. Confidential computing alone does not hide network endpoints, traffic size or timing. Disk snapshots remain a possible hostile-operator action, with ciphertext as the intended result. This document is about Confidential Space rather than a blanket specification for every Google confidential GPU VM; applicability and GPU support need the deployment-specific documentation.

## Key numbers
- Three mutually distrusting parties: author, operator and resource owners (Components).
- Temporary-data key lifetime is per boot (f3), not a documented retention interval.

## Methods and limits
Security-design documentation, not a deployed abuse-detection or forensic-recovery test. Google infrastructure is explicitly trusted. A side channel or a deliberate exporting workload is separate from direct host memory access.
