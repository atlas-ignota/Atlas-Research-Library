---
type: "source"
kind: "webpage"
title: "Trust Model for Confidential Containers"
author: ["Confidential Containers"]
publisher: "Confidential Containers"
link: "https://confidentialcontainers.org/docs/architecture/trust-model/trust-model/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trust Model for Confidential Containers

**Provenance.** Project's trust-model page read throughout; found through architecture searches.

**Who is behind it.** Confidential Containers maintainers describe their project's intended boundary, not cloud enforcement performance.

## Facts
- Pods map to confidential VMs; "hardware measurement usually does not directly cover the workload containers" (Trusted). As of 2026-10-15; original architecture. ^f1
- The host and Kubernetes control plane are untrusted; an in-guest OPA policy filters agent API requests (Untrusted; Crossing the trust boundary). Anchor: "block malicious requests". Same date; original design. ^f2
- Host or control plane can decline scheduling: "simply not run the guest" (Out of Scope). Same date; original availability exclusion. ^f3

## Views
- Library inference: confidential containers reduce inspection/exec privileges without guaranteeing continued execution or host-readable capture. ^v1

## Summary
Guest helpers and Trustee join the trust chain. Container validation is a second stage, rooted in measured guest software. Orchestration retains lifecycle influence, while workload-provided policy constrains operations crossing into the guest.

## Key numbers
- Four measured guest components: firmware, kernel, command line and root filesystem (Trusted).

## Methods and limits
Architecture statement; no snapshot benchmark. Hardware side channels are outside scope.
