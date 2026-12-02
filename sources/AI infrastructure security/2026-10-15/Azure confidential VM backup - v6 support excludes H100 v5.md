---
type: "source"
kind: "webpage"
title: "Back up Confidential VM using Azure Backup (preview)"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/backup/confidential-vm-backup"
accessed: "2026-10-15"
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

# Back up Confidential VM using Azure Backup (preview)

**Provenance.** Official dedicated configuration page, read supported scenarios, prerequisites and permissions. Footer updated July 26, 2026, not treated as first publication.

**Who is behind it.** Microsoft documents its preview; more specific than its confidential-VM overview. No recovery or GPU benchmark.

## Facts
- The table says "v6-series is supported" and "v5-series isn't supported" (Supported scenarios). As of 2026-10-15; original support statement. ^f1
- Backup requires OS-disk-encrypted CVMs using PMK or CMK and an associated Disk Encryption Set (same table; Create a new Confidential VM). Quote: "OS disk encryption only". Same date; original restriction. ^f2
- Key Vault/Managed HSM permissions let the backup service "back up keys" and recover them after deletion (Assign permissions). Same date; original dependency. ^f3
- Multi-disk crash-consistent backup and Cross Region Restore are unsupported (Supported scenarios). Quote: "isn't supported". Same date; original restrictions. ^f4

## Views
- Library inference: because Azure's confidential H100 family is NCCadsH100v5, the general backup-preview announcement is not evidence of supported H100 confidential-GPU backup. ^v1

## Summary
The backup path uses disk encryption assets and provider recovery services. Customer-managed does not necessarily mean the original key's destruction eliminates every recoverable copy: this configuration explicitly permits backing up encryption keys. Such key backup must not be conflated with unrestricted plaintext key export.

This preview targets encrypted disks and restoration of supported confidential VMs. It does not document preservation of GPU device state or arbitrary RAM. Its v6-only constraint is crucial for the user question because the documented H100 confidential SKU is v5. Provider-private maintenance or evidence tools could differ, but no such forensic export is established here.

## Key numbers
- v6 supported, v5 excluded (f1).
- The page warns of issues beyond 6,000 disks per DES in a specified restore-point scenario; this is an encryption-management scaling warning, not a capture limit or benchmark.

## Methods and limits
Living product documentation; no deployed validation. The page calls a linked support matrix the source of truth; older restore-point documentation gives narrower regions and a different DES warning threshold. Do not combine those editions into one operational guarantee.
