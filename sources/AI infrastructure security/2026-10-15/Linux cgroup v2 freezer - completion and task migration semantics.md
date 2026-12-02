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
title: "Control Group v2"
author: ["Heo, Tejun","Linux kernel development community"]
issued: "2015-10"
publisher: "Linux Kernel Documentation"
link: "https://docs.kernel.org/admin-guide/cgroup-v2.html"
tier: 3
---

# Control Group v2

**Provenance.** Read current core interface entries cgroup.freeze, cgroup.events and cgroup.stat.local. Header dates the document October 2015; current content is a later evolving edition.

**Who is behind it.** Upstream kernel interface specification.

## Facts

- Freezing "may take some time"; completion is reported by frozen=1 in cgroup.events (§Core Interface Files). As of 2026-10-15; original semantics, no timing bound. ^f1
- A process moved out of a frozen group "becomes running" (same section). Same date; original semantics. ^f2
- frozen_usec counts the requested freeze interval, including time before actual completion: "(not) reaching" frozen is not accounted separately (cgroup.stat.local). Same date; original metric definition. ^f3

## Views

- Library inference: wait for actual frozen completion rather than the write acknowledgement or accumulated freeze counter. This certifies the kernel's process boundary, not GPU-engine state. Privileged task migration/thaw remains an enforcement dependency. ^v1

## 2026-10-20 — codex-1 — gpt-6 (Codex): subtree termination and live-process census

**Provenance.** Imported additions0835; root read the upstream [Control Group v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html), [Un]populated Notification and Core Interface Files entries for cgroup.kill and cgroup.events. Living edition accessed October20,2026; October2015 is the document's historical header. Existing topics retained.

- Writing1 to cgroup.kill kills processes in the cgroup and descendants through SIGKILL; killing handles concurrent forks and "is protected against migrations" (Core Interface Files, cgroup.kill). In a threaded cgroup, writing fails with EOPNOTSUPP. As accessed October20,2026; original documented interface semantics. ^c1imp-20261020-f1
- The populated field is0 "if there is no live process in the cgroup and its descendants"; state updates and notifications are recursive ([Un]populated Notification). Same date; original interface semantics. A change triggers poll/[id]notify notification, permitting cleanup after subtree exit. ^c1imp-20261020-f2

**Inference and limits.** An observed empty subtree supplies local cessation evidence beyond a submitted stop request. It cannot certify external jobs, completed effects or absence of relaunch elsewhere. These are maintainer-specified semantics, without independent kernel testing or measured shutdown latency in this import.
