---
type: "source"
kind: "webpage"
title: "About disk encryption"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/compute/docs/disks/disk-encryption"
accessed: "2026-10-15"
tier: 2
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

# About disk encryption

**Provenance.** Official English guide; key options, supported disk types, client-side encryption and Confidential Hyperdisk sections read.

**Who is behind it.** Google's product specification; no demonstration of forensic recovery.

## Facts
- Compute Engine uses "Google-owned and Google-managed encryption keys" by default. CMEKs protect data-encryption keys rather than directly encrypting disk data (opening). As of 2026-10-15; original key architecture. ^f1
- Standard and instant snapshots support provider keys, CMEKs and CSEKs (Supported disk types). The guide marks CSEKs "deprecated" (CSEK section). Same date; original feature status. ^f2
- Client-side encryption supplies a "second, independent layer of encryption" (Client-side encryption). Same date; original protection distinction. ^f3
- Confidential mode for Hyperdisk Balanced supports "N2D machine type" only (Supported machine types); it excludes suspend/resume and machine/custom-image creation (Limitations). Same date; original scope, not the H100 A3 or G4 configurations. ^f4

## Views
- Library inference: the key protecting CVM memory is not automatically the key protecting persistent snapshots. Host-excluded disk contents require evaluating guest/client encryption or the actual confidential-storage mode. ^v1

## Summary
Ordinary disk encryption protects the storage medium and uses a different trust boundary from confidential memory. Google owns default storage keys; CMEK adds customer governance over wrapping keys through Cloud KMS. These controls do not by themselves mean the bytes inside every filesystem were encrypted by a secret unavailable to the host.

Snapshots preserve disk data under supported storage-key options. Guest/client encryption can make the contained filesystem or saved checkpoint remain ciphertext after authorized storage-layer access. Confidential Hyperdisk adds hardware-backed protection but is restricted here to N2D, so its availability must not be silently assumed for confidential GPU VMs.

## Key numbers
- One supported confidential-Hyperdisk machine family in this guide: N2D (f4).
- Two independent encryption layers possible with client-side encryption (f3).

## Methods and limits
Documentation only; no legal conclusion about a particular disclosure. No RAM/device-state snapshot is described by the disk snapshot options.
