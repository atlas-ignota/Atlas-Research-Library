---
type: source
kind: post
title: "Traces are silently dropped in long-running workers"
author: ["kiansdi","OpenAI Agents SDK maintainers"]
issued: 2025-11-29
publisher: "GitHub - openai/openai-agents-python"
link: "https://github.com/openai/openai-agents-python/issues/2135"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Traces are silently dropped in long-running workers

**Provenance.** Read the issue, all six discussion comments, linked PR #2844 and its regression-test diff; GitHub REST snapshots retained in the run folder. Found by searching trace-loss reports.

**Who is behind it.** External users kiansdi and yuyuma; expertise unverified. Repository member seratch supplied the probe and repair. Public engineering report, not a coordinated security disclosure.

## Facts

- Original November 29, 2025 report claimed worker traces “never appear”; yuyuma said the proposed flush workaround “did not help” on November 30 (issue Description; comments). No original SDK version specified. ^f1
- On April 4, 2026, seratch’s probe on then-current main found exports “present after ~6.2s” without manual flush and “present after ~1s” with it (maintainer comment, What I observed). Vendor test, not independent reproduction of the historical setup. ^f2
- [PR #2844](https://github.com/openai/openai-agents-python/pull/2844) merged April 4, 2026 and closed the issue; it added “public flush_traces()” functionality and made force_flush wait for an in-flight export (PR body and tests/test_trace_processor.py). Original merge metadata and inspected test code. ^f3

## Views

- The maintainer attributes apparent loss in the tested setups to periodic scheduling, while supporting an explicit per-job flush boundary. ^v1

## Summary

An outside missing-traces report produced a public API and stronger flush synchronization, but its broad never-export diagnosis was disputed by a later maintainer experiment.

## Key numbers

- See f2; the checkpoints and five-second schedule are not a delivery guarantee (maintainer comment).

## Methods and limits

Probe covered FastAPI and Celery solo/prefork with a file exporter, not hosted-dashboard completeness. Inspected regression test blocks an exporter and checks flush waits; tests were not executed here. Merge is not proof of installation, customer notice or independent effectiveness. Short summary respects reproduction limits.
