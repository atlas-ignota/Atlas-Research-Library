---
type: "source"
kind: "webpage"
title: "Restore Confidential VM using Azure Backup (preview)"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/backup/confidential-vm-restore"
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

# Restore Confidential VM using Azure Backup (preview)

**Provenance.** Official restore page; read supported scenarios, both tier tables, criteria, key recovery and PowerShell flow. Footer date is not an original issue date.

**Who is behind it.** Microsoft's preview documentation describes its own recovery path, not investigator access.

## Facts
- Snapshot-tier restore after original-key deletion is "Not supported"; vault-tier restore can recover deleted original keys through a two-step procedure (Restores from snapshot/vault tier). As of 2026-10-15; original support distinction. ^f1
- For new wrapping keys, Azure Backup uses the original key to unwrap and the replacement to wrap the restored OS disk (Restores from vault tier). Anchor: "original key to unwrap". Same date; original key flow. ^f2
- The recovery flow says "exports the required key material" to a configured staging location, then requires restoration into a customer-controlled Key Vault (Recovering when original encryption assets are unavailable). Same date; original procedure. This does not establish plaintext export. ^f3
- Backup needs "Get and list keys" permission on replacement assets (OS disk encryption configuration). Same date; original authorization requirement. ^f4

## Views
- Library inference: deleting a live key is not proof every backup is unreadable. Recovery depends on backup configuration, tier, surviving backup key material and required permissions. ^v1

## Summary
Vault and snapshot recovery have materially different key dependencies. A snapshot relies on the original DES and key availability. A vaulted recovery can reconstruct missing keys from the backed-up material, associate replacement encryption assets and, where supported, rewrap the restored OS disk. The original unwrap key still has to be available or restored into an appropriate key vault; a replacement wrapping key alone does not decrypt old data.

The named service and customer-controlled key store participate in restoration. This is an administratively authorized encrypted-disk recovery path rather than a claim that a host operator can read an arbitrary protected VM's RAM. It also cannot remove the companion page's v6-only support limit. No authority for forensic disclosure or GPU register/memory export is granted by this technical procedure.

## Key numbers
- Two restore tiers have different deleted-key behavior (f1).
- Two-step vault restore retains an original unwrap-key dependency (f2).

## Methods and limits
Docs inspected, script not executed. "Exports" does not specify a cleartext passphrase; the staged backup blob must not be described as one.
