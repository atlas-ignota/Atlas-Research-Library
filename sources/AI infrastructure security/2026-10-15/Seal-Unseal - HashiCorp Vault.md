---
type: "source"
kind: "webpage"
title: "Seal/Unseal"
author: ["HashiCorp"]
publisher: "HashiCorp Developer"
link: "https://docs.hashicorp.com/vault/docs/concepts/seal"
edition: "Vault v2.x (latest) documentation, retrieved October 15, 2026"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Seal/Unseal

**Provenance.** Imported from Escher’s dot draft (Vault Seal-Unseal - Threshold Unlocking and Live-Host Trust Boundaries.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://docs.hashicorp.com/vault/docs/concepts/seal); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

HashiCorp describes and promotes its secrets-management product.

## Facts

- Shamir seals reconstruct the unseal key from a "threshold of shares"; an unlocked node remains unlocked until resealing, restart or unrecoverable storage error (§§Shamir seals, Unsealing). As of 2026-10-15; original publisher documentation. ^f1
- Sealing "deletes the root key from memory" and requires only one root-privileged operator (§Sealing). As of 2026-10-15; original publisher documentation. ^f2
- Auto-unseal recovery shares "cannot decrypt the root key"; loss of the required external seal prevents recovery. Enterprise seal HA can unseal with "one of the configured seals" available (§§Auto unseal, Seal high availability). As of 2026-10-15; original publisher documentation. ^f3
- The companion excludes "memory analysis" and hostile host execution from its threat model; after unsealing, ordinary ACLs govern requests (§§Threat model, Internal threat overview). As of 2026-10-15; original publisher documentation. ^f4

## Views

Vendor favors auto-unseal convenience. Its documented lifecycle dependency and alternative HA seals qualify that recommendation: redundancy is not an all-party veto. ^v1

## Summary

Vault documents threshold shares as a bootstrap mechanism that reconstructs the unseal key, after which ordinary access policies govern a running node. Sealing removes the process root key, while auto-unseal and optional multiple external seals change startup dependencies; the security model excludes host code execution and memory inspection, so this is not continuous multiparty control against a seized host.

## Key numbers

One root-privileged operator can seal; a running unsealed node does not require renewed share consent (Sealing/Unsealing; f1–f2).

## Methods and limits

Documentation states behavior, without adversarial trials or measured response latency. Removing Vault's key does not establish erasure of downstream cached secrets or stopped workloads.
