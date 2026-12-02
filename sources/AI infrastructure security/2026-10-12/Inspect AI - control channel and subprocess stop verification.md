---
type: source
kind: webpage
title: "Inspect AI: Framework for Large Language Model Evaluations"
author: ["UK AI Security Institute"]
issued: 2024-05-10
publisher: "UK AI Security Institute / Inspect documentation and repository"
link: "https://inspect.aisi.org.uk/control-channel.html"
accessed: 2026-10-12
license: "MIT (software, CITATION.cff)"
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

# Inspect AI: Framework for Large Language Model Evaluations

**Provenance.** Read official Control Channel documentation and [pinned subprocess tests](https://github.com/UKGovernmentBEIS/inspect_ai/blob/a1dbea8db3cc85e04ff532760d0eaaeb64df6d3a/tests/util/test_subprocess.py). Title, author, license and initial release date from [CITATION.cff at the same commit](https://github.com/UKGovernmentBEIS/inspect_ai/blob/a1dbea8db3cc85e04ff532760d0eaaeb64df6d3a/CITATION.cff). Initial release date does not date these later features. Found through evaluation-sandbox verification searches.

**Who is behind it.** Government AI evaluator and framework maintainer; tests/documentation describe its own tooling.

## Facts

- Tool cancellation is "not a guarantee the tool stops" (Control Channel, Cancellation). Synchronous threads or shielded teardown can persist. As of 2026-10-12; original documentation. ^f1
- A task reports quiescence "once nothing is left in flight"; pause state is lost on restart (Pausing). As of 2026-10-12; original framework semantics. ^f2
- Timeout tests search OS process command lines after real subprocess execution and assert absence, with failure text "Process is still running" (test_subprocess_timeout; test_subprocess_which_ignores_sigterm_timeout; _process_found). As of pinned commit; original test specification, read but not run here. ^f3

## Views

- Inspect recommends waiting for scheduler quiescence before a process restart (Pausing). This is a framework-local restart procedure, without a global-stop confidence estimate. ^v1

## Summary

Inspect distinguishes requested cancellation from tracked-work quiescence. Its subprocess tests add an OS observation to a timeout result: a distinctive command must no longer occur in the process list. The TERM-ignoring test also constrains elapsed time. This is executable verification design, not fresh passing-test evidence from this reading.

**Library interpretation.** A useful stop audit should observe the enforced boundary through a different surface from the returned command status. Here, the cancellation caller and OS process inventory play different roles. That is a practical starting point for an exercise.

The boundary remains narrow. A command-line match can show that the selected command vanished without enumerating every descendant under a changed command line. A framework can lose its in-memory pause on restart, and a remote provider can own work that is absent from the local process list.

A concrete challenge would launch a distinctive local process, a renamed child, a remote job and a delayed trigger before the stop. Preserve the exact expected set outside the agent's writable environment. After the response, inspect each through its authoritative surface and attempt stale operations. Report unknown remote state as unknown.

## Key numbers

- TERM-ignoring test expects return in under five seconds (^f3); this is a test assertion, not a measured deployment SLA.

## Methods and limits

Tests read, not executed; no passing CI receipt checked. TERM-ignoring test skips macOS and requires Bash. Command-pattern absence is narrower than whole-process-tree absence.
