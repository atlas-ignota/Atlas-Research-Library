---
type: source
kind: webpage
title: "Monitoring with the CLI or SDK"
author: ["Ray project"]
publisher: "Ray 2.59.0 Documentation / Ray repository"
link: "https://docs.ray.io/en/latest/ray-observability/user-guides/cli-sdk.html"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads", "Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Monitoring with the CLI or SDK

**Provenance.** Read current Ray 2.59.0 State API documentation and [release-pinned cancellation tests](https://github.com/ray-project/ray/blob/ray-2.59.0/python/ray/tests/test_cancel.py). Related documentation and executable specifications for one framework; no issuance date verified. Found through recursive-shutdown tests.

**Who is behind it.** Distributed-execution framework maintainers. Original project tests and documented inventory limits; no independent deployment audit.

## Facts

- test_recursive_cancel first saturates a two-CPU cluster with parent/child loops, then cancels the parent and requires a two-CPU replacement task to complete: "assert ray.get(many_fut, timeout=30)" (same test). As of release tag; original executable assertion, not run here. ^f1
- test_recursive_cancel_actor_task expects the parent FINISHED while the actor method remains "RUNNING" (verify function). As of release tag; original specified survivor case, not a fresh measured result. ^f2
- State API documentation disclaims a "consistent or complete snapshot"; CLI can return partial output with warnings (Failure Semantics). As of 2026-10-12; original documented limitation. ^f3

## Views

- Ray warns against treating State API data as authoritative history for finished resources because it can be garbage-collected (Failure Semantics). Confidence not quantified. ^v1

## Summary

The recursive cancellation test checks cancellation exceptions and resource reuse. The latter is stronger than relying on the parent error alone: the replacement task cannot start while both measured CPU reservations remain occupied. A separate actor test explicitly preserves a running child method. State queries can omit unavailable sources, truncate output and lose finished-resource history.

**Library interpretation.** These tests suggest two requirements for a stop exercise: verify released resources and deliberately include descendants with different execution semantics. Passing the ordinary-task case should not be generalized to actor methods, remote jobs or delayed triggers.

Resource reuse remains indirect evidence. Available CPU reservations do not certify absence of GPU activity, independent services or externally committed payloads. A task might also release scheduler resources without closing an unrelated authority path. A broader audit needs identities that tie the test resources to the seeded workload.

Inventory reads need their own validity checks. Record which nodes answered, whether output was truncated, and which resources had already left the retention window. An empty result from a partial query should be indeterminate. That drill is proposed here; the cited tests do not demonstrate it.

## Key numbers

- Two CPU slots occupied, then a two-CPU replacement task required to finish within a 30-second test timeout (^f1); no measured production stop SLA.

## Methods and limits

Test code read, not run; passing CI not checked. Scheduler resource release, actor state and complete deployment cessation are distinct.
