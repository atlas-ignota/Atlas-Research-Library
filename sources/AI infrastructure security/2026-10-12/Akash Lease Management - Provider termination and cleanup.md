---
type: "source"
kind: "webpage"
title: "Lease Management"
author: ["Akash Network"]
publisher: "Akash Network"
link: "https://akash.network/docs/providers/operations/lease-management/"
accessed: "2026-10-12"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent compute purchasing and onboarding","Cloud cancellation and workload termination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Lease Management

**Provenance.** Official provider-operations documentation, read by the decentralized-compute reader and checked directly by the writing agent. Undated; accessed October 12, 2026. Complements the existing [[What is Akash Network]] rather than duplicating its overview.

**Who is behind it.** Marketplace's own documentation authors. Describes expected controls and failure handling; no independent stop test or assurance for an uncooperative provider.

## Facts

- "Closing a bid terminates the provider side of the lease and releases its capacity." (Close a provider bid). Accessed October 12, 2026; original documented mechanism, including an unspecified provider-reason category. ^f1
- The guide explicitly addresses "If a closed lease remains in Kubernetes" (Verify cleanup). Same date; original documentation of a possible difference between chain state and actual cluster cleanup. ^f2

## Views

- Akash instructs operators to verify both the ledger state and disappearance of cluster resources. This implies that an on-chain closure record alone is insufficient evidence of workload cessation; that implication is analysis, not a measured failure rate. ^v1

## Summary

Akash's decentralized marketplace does not remove control from the operator executing a workload. The provider documentation includes a way for that operator to end its side of a lease, with an unspecified provider reason among the supported categories.

The stronger finding is the separation between market state and machine state. The guide tells operators to compare active leases with Kubernetes resources and investigate cases where a closed lease remains in the cluster. A successful transaction is therefore not a sufficient observation of completed cleanup.

This identifies both an intervention point and a verification requirement. A cooperative physical provider can act on its own workload resources. Responders then need evidence that containers, routing and related resources actually disappeared, rather than relying solely on a chain event.

The documentation also describes reclamation windows that can reject an early close transaction. That constrains the documented market operation. It does not establish that the physical operator is unable to stop its own hardware or that a judicial order would be powerless.

No source located in this pass measures notice-to-stop latency for an abusive Akash deployment or survival under court orders. The existing overview establishes GPU and inference relevance, while this narrower document establishes provider control and cleanup boundaries. Neither proves that all providers cooperate, that a rogue workload can persist indefinitely, or that network-wide termination is centrally available.

## Key numbers

- Four provider reason categories (Close a provider bid); no timing or success-rate measurement.
- Reclamation deadlines can reject an early close transaction (same section); no universal duration stated.

## Methods and limits

Operational documentation only; no live lease or adverse-provider test. Execution controls, signing authority and cluster cleanup belong to the physical provider. Network-wide coordination and resistant providers remain unresolved.
