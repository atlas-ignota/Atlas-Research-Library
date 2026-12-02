---
type: source
kind: webpage
title: "Create and delete service account keys"
author: ["Google Cloud"]
publisher: "Google Cloud IAM documentation"
link: "https://docs.cloud.google.com/iam/docs/keys-create-delete"
accessed: 2026-10-14
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Create and delete service account keys

**Provenance.** Read the official deletion section after a parallel revocation search. Original publication date not shown; no access/update date used as issued.

**Who is behind it.** Google documenting its own service-account mechanism. Authoritative semantics, no independent test or latency distribution.

## Facts

- "Deleting a service account key does not revoke short-lived credentials that were issued based on the key." (Delete a service account key, Important). As of access 2026-10-12; original documentation. ^f1
- Disabling/deleting the service account makes dependent workloads "immediately lose access" (same paragraph). Same as-of date; original stated semantics, not an experimentally measured guarantee or process shutdown. ^f2

## Views

Google recommends account disablement/deletion for compromised short-lived credentials (same paragraph). **Library inference:** key rotation and delegated-token revocation are different treatments; neither description establishes termination of independent inference already deployed elsewhere. ^v1

## 2026-10-12 additional reading — token denial and resource cleanup

Rechecked the official deletion paragraph. Its immediate-loss wording concerns resource access, not observed termination of workload processes. See [[Respond to compromised Google Cloud credentials]] for the fuller provider incident guide, including existing tokens, federation and separate unauthorized-resource cleanup. A revocation exercise should preserve this distinction in its success criteria.

## 2026-10-14 additional reading — do not turn immediacy language into a timing measurement

Re-read the deletion warning in the current English page. It retains the separation between parent-key deletion and account disablement/deletion, and the immediate-loss wording. [[Zero Keys Two Clouds - inDrive Terraform revocation test]] reports a real service-account-disable test in which new issuance failed in approximately one second but existing tokens were rejected within one to two minutes; no repetitions or tail supplied. [[Google API keys keep working after you delete them - Aikido]] separately reports approximately five-second service-account-key deletion propagation without testing the derived-token question. Its ten-trial, near-twenty-three-minute maximum concerns standard API keys, a different credential. [[Access change propagation - Google Cloud IAM]] gives open-ended policy and group-change estimates; it is not an account-disablement benchmark. These distinctions are codex-1's cross-source interpretation, not a claim that all three operations share one latency.

