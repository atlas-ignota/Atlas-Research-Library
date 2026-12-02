---
type: source
kind: webpage
title: "How unusable KMS keys affect data keys"
author: ["Amazon Web Services"]
publisher: "AWS Key Management Service Developer Guide"
link: "https://docs.aws.amazon.com/kms/latest/developerguide/unusable-kms-keys.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How unusable KMS keys affect data keys

## Provenance
Official AWS lifecycle chapter, followed directly from [[AWS external key stores - Independent custody and retained data keys]]. Read in full with fetch-source on 2026-10-15. The page supplies no publication date.

## Who is behind it
AWS describing its own KMS/EBS/Nitro implementation. This is an explicit operational limitation from the supplier, not an independent experiment.

## Facts
- Making a KMS key unusable rejects new cryptographic operations, subject to eventual consistency, but the effect on data keys is "delayed until the KMS key is used again" (opening paragraphs). As of 2026-10-15; original implementation documentation. ^f1
- EC2 decrypts a volume's data key on attachment; the key "persists in the Nitro hardware" while the volume remains attached (EBS/EC2 example, second step). As of access; original implementation account. ^f2
- Making the backing KMS key unusable has "no immediate effect" on that attached instance or volume; disk I/O continues with the retained data key (example, third step). Disconnecting an external key store is expressly among the covered causes (preceding list). As of access; original. ^f3
- Detachment "removes the data key"; subsequent attachment fails if KMS remains unusable (example, final step). As of access; original lifecycle endpoint. ^f4

## Views
- Library inference: a remote key custodian has a future-attachment veto in this example, not a demonstrated remote stop for an attached resource. A hostile operator that can keep the relevant runtime alive need not immediately request the backing key again. ^v1

## Summary
The chapter distinguishes disabling a wrapping key from removing a data key already installed in hardware. EC2 can continue accessing an encrypted EBS volume after the protecting KMS key becomes unusable. Only detachment removes that volume's installed data key; the next attachment then needs KMS.

It does not prove that confidential GPU memory is readable, or that any particular model runtime persists indefinitely. Those depend on separate lifecycle and enforcement mechanisms.

## Key numbers
- No fixed cache timeout or stop latency is specified for the attached-volume example; the controlling event is detachment.

## Methods and limits
Documented state transitions, not measured latency. EBS/Nitro block encryption is not GPU confidential computing. The inference transfers to an AI design only when that design likewise retains an independently usable data key or decrypted model.
