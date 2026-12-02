---
type: source
kind: webpage
title: "Pod Lifecycle"
author: ["Kubernetes Authors"]
publisher: "Kubernetes documentation"
link: "https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cloud cancellation and workload termination","GPU runtime freezing and state preservation","Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pod Lifecycle

**Provenance.** Read lifecycle, restart policies, force deletion and kubelet restart sections through official documentation. Publication date not assigned.

**Who is behind it.** Kubernetes project documentation; lifecycle semantics rather than incident-survival measurements.

## Facts

- The default Always restart policy "Automatically restarts the container after any termination." (Pod-level container restart policy). As of 2026-10-12; original documentation. ^f1
- After immediate API deletion a resource "may continue to run on the cluster indefinitely." (Forced Pod termination, Caution). Same date; original warning. ^f2
- Stopping/restarting kubelet does not stop existing Pods: "continue to run" (Pod behavior during kubelet restarts). Same date; original documentation. ^f3

## Views

No adversarial persistence-rate forecast. **Library inference:** controller intent, API inventory and node-level execution need separate verification. ^v1

## Summary

Killing a container can trigger legitimate restart machinery. Deleting an API object without node confirmation can hide continuing execution, and terminating the local supervisor is distinct from terminating its containers.

## Key numbers

Default restart policy is Always (restart-policy section, ^f1); this is a configuration default, not a survival probability.

## Methods and limits

Current documentation snapshot; no cluster tested. Specific restart controllers, node connectivity and configuration determine results.

## GPU-freeze interpretation — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Re-read termination and forced-deletion sections of the current original documentation. Folded a duplicate draft into this existing work; original topics and metadata retained.

### Facts

- Default deletes are "graceful within 30 seconds" (§Forced Pod termination); normal grace expiry leads the runtime to SIGKILL surviving processes (§Pod termination flow). As of2026-10-15; original configured behavior, not measured cluster completion. ^f4
- Rechecked f2: forced deletion does not wait for kubelet confirmation and "The resource may continue to run on the cluster indefinitely." (§Forced Pod termination). Same date; original warning remains current. ^f5

### Views

Library inference: Pod API deletion proves neither cessation nor intact preservation; an unreachable or compromised node requires an independent execution check. A termination grace period is not a measured many-node GPU freeze time. ^v2
