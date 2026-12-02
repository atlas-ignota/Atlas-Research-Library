---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Jobs"
author: ["Kubernetes Authors"]
publisher: "Kubernetes documentation"
link: "https://kubernetes.io/docs/concepts/workloads/controllers/job/"
tier: 3
---

# Jobs

**Provenance.** Read Suspending a Job in current official documentation; stable feature since v1.24.

**Who is behind it.** Upstream controller documentation, not GPU preservation testing.

## Facts

- On suspension, "any running Pods that don't have a status of Completed" are terminated with SIGTERM (§Suspending a Job). As of 2026-10-15; original controller semantics. ^f1
- The "graceful termination period will be honored"; applications must handle the signal, possibly saving progress themselves (same section). Same date; original specification. ^f2

## Views

- Library inference: .spec.suspend preserves Job bookkeeping and enables later scheduling; it does not freeze a running Pod or preserve its CPU/GPU execution state. Any recovery state depends on application checkpointing. ^v1
