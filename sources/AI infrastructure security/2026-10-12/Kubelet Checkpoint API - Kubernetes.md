---
type: source
kind: webpage
title: "Kubelet Checkpoint API"
author: ["Kubernetes contributors"]
publisher: "Kubernetes"
link: "https://kubernetes.io/docs/reference/node/kubelet-checkpoint-api/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Kubelet Checkpoint API

**Provenance.** Official API reference read on October 12, 2026; followed [Reber's 2022 introduction](https://kubernetes.io/blog/2022/12/05/forensic-container-checkpointing-alpha/). That introduction is background, not the current feature-status authority.

**Who is behind it.** Kubernetes maintainers; product documentation describes intended behavior, not forensic validation under a compromised runtime.

## Facts

- Status is "Beta since Kubernetes v1.30; enabled by default" (feature-state header). As read October 2026; original documentation. ^f1
- Scope depends on implementation: "contents of the archive depend on the underlying CRI implementation" (Operations). Same access date; original documentation. ^f2

## Views

- Maintainers advise restricting checkpoint access because process memory can expose private data and encryption keys (introduction). Confidence unstated. ^v1

## Summary

A node's kubelet can ask its container runtime to create an inspectable archive of one container's state. Runtime support and authorization are prerequisites; enabling the feature alone does not ensure acquisition. The API does not document a synchronized GPU-cluster evidence image.

## Key numbers

- Memory use governs acquisition duration; no latency bound supplied (Parameters).
- HTTP 500 includes an unimplemented checkpoint API (Response).

## Methods and limits

Implementation contract, not a benchmark. CPU/container memory coverage must be checked against GPU-specific acquisition mechanisms.
