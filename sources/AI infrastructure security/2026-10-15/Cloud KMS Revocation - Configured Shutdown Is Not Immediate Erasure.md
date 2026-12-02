---
type: source
kind: webpage
title: "Protect resources with Cloud KMS keys"
author: ["Google Cloud"]
updated: 2026-10-14
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/compute/docs/disks/customer-managed-encryption"
original: "https://docs.cloud.google.com/compute/docs/disks/customer-managed-encryption"
edition: "Living Compute Engine documentation; visible last-updated date, not publication date"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://docs.cloud.google.com/compute/docs/disks/customer-managed-encryption"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Cloud KMS Revocation - Configured Shutdown Is Not Immediate Erasure.md"
---

# Configured shutdown is not immediate erasure

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f2, f3 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Relevant sections read; examples inspected, not executed. Linked references uninspected.

## Who is behind it

Google Cloud's provider documentation: authoritative for advertised behavior, not independent validation. Visible update: 2026-10-14.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Scope: manually-created CMEKs for Compute Engine storage; keys encrypt "data encryption keys", not data directly (Introduction; Encryption specifications). ^f1

- After revocation, an attached disk remains accessible "until the VM shuts down" (Disable or destroy a CMEK). ^f2

- Disabling/destroying keys leaves encryption/decryption usability for "up to an hour" (same section). ^f3

- Automatic VM shutdown requires an enabled policy, with "within 7 hours" of revocation; creation examples set keyRevocationActionType to STOP (Impact; Configure VM shutdown). ^f4

## Views and limits

Analyst assessment: a meaningful configured dependency cutoff, not cryptographically instantaneous runtime control. Timing is provider-documented, not independently measured. This is not a guarantee for all Google confidential-computing services. ^v1

## Summary

Scope: manually-created CMEKs for Compute Engine storage; keys encrypt data encryption keys, not data directly (Introduction; Encryption specifications). After revocation, an attached disk remains accessible until the VM shuts down (Disable or destroy a CMEK). Analyst assessment: a meaningful configured dependency cutoff, not cryptographically instantaneous runtime control. Timing is provider-documented, not independently measured. This is not a guarantee for all Google confidential-computing services.

## Methods and limits

Analyst assessment: a meaningful configured dependency cutoff, not cryptographically instantaneous runtime control. Timing is provider-documented, not independently measured. This is not a guarantee for all Google confidential-computing services.

## Confidential saved-state custody — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading of the English helper copy 457627946c293bf2.txt, encryption specifications and disable/destroy/impact sections.

**Facts.**
- CMEKs are "key encryption keys"; they wrap disk DEKs rather than encrypting application bytes directly (Encryption specifications). As of 2026-10-15; original architecture. ^c2cc-f1
- Revoking a disk key blocks snapshot creation and reuse of snapshots/images to create disks; existing attached-disk access can continue until shutdown (Impact of key revocation; Disable or destroy). Anchor: "can't attach a disk". Same date; original behavior. ^c2cc-f2

**View — Library inference.** Storage-key governance, in-guest encryption and ephemeral CPU memory keys are distinct custody layers. Provider handling of a disk snapshot is not proof it can decrypt a guest-encrypted checkpoint; key revocation is not a reliable immediate freeze of running compute. ^c2cc-v1

