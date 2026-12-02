---
type: "source"
kind: "webpage"
title: "Lifetimes of a User-Spawn Process"
author: ["The Ray Team"]
publisher: "Ray"
link: "https://docs.ray.io/en/latest/ray-core/user-spawn-processes.html"
edition: "Ray 2.59.0 living documentation; no publication date shown"
accessed: "2026-10-20"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Lifetimes of a User-Spawn Process

**Provenance.** Imported from dot escher's Lifetimes of a User-Spawn Process.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Add the documented setsid() exclusion, omitted from the draft. Keep issued absent because the page is undated. Ray 2.59.0 is the current page header.

**Who is behind it.** Ray maintainer documentation describes intended process cleanup behavior; no implementation test, independent validation or funding checked.

## Facts

- Direct-child cleanup is nonrecursive and does not work if the worker crashes. Exact excerpt: "This is NOT recursive, in that grandchild processes are not killed by this mechanism." (Introduction, directchildcleanupconfiguration). As of Ray 2.59.0 livingdocumentation, accessed 2026-10-20; Original author report or experiment; not independently replicated. ^f1
- Default-enabled POSIX process-group cleanup is preferred, but a process that deliberately detaches with setsid() is outside that cleanup. Exact excerpt: "Processes that intentionally call setsid() will detach and not be killed by this cleanup." (Introduction, RAY_process_group_cleanup_enabled). As of Accessed 2026-10-20; Original author report or experiment; not independently replicated. ^f2
- Deprecated Linux subreaper cleanup defaults off and documents recursive cleanup within ten seconds of worker death, including crashes; neither mechanism applies on Windows. Exact excerpt: "The killing happens within 10 seconds after the worker death." (Introduction, RAY_kill_child_processes_on_worker_exit_with_raylet_subreaper; platformparagraph). As of Accessed 2026-10-20; Original author report or experiment; not independently replicated. ^f3

## Views

- Ray maintainers: Orphan cleanup is a last resort and does not replace deliberate lifecycle management. Reasoning: Documented mechanisms differ by configuration, platform, crash handling and descendant coverage. Confidence/limits: Not quantified. ^v1
