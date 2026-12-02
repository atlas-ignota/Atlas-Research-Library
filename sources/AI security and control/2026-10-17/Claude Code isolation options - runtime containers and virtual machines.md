---
type: "source"
kind: "webpage"
title: "Choose a sandbox environment"
author: ["Anthropic"]
publisher: "Claude Code Docs"
link: "https://code.claude.com/docs/en/sandbox-environments"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Sandbox containment of AI agents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Choose a sandbox environment

**Provenance.** Official undated comparison page, read through fetch-source. Its AI-directed documentation-index text was ignored and omitted.

**Who is behind it.** Anthropic's architectural guidance; no controlled cross-environment experiment.

## Facts

- Comparison table distinguishes per-command isolation from wrapping "The whole Claude Code process, including file tools, MCP servers, and hooks" with sandbox-runtime (Compare sandboxing approaches). As of October 17, 2026; original documentation, row/column checked. ^f1
- Dev containers/custom containers isolate the development environment; a VM isolates the "Full operating system" (same table). Same date/provenance. ^f2
- Writable project mounts still allow modifications and egress can leak readable data (text below table). Quote: "can still modify that code". Same date/provenance. ^f3

## Views

- Anthropic recommends whole-process runtime/container/VM isolation for skipped permissions, and a dedicated VM for untrusted repositories. Its reasoning is coverage of hooks and MCP as well as shell tools (Choose an approach/How isolation relates). ^v1

## Summary

The page compares boundary scope and setup effort, not security success rates. Whole-process sandbox-runtime uses Seatbelt/bubblewrap without Docker. Containers add an outer environment boundary; dedicated VMs add a separate kernel. The Linux runtime constructs some protected-path denies at startup, leaving new later-created copies outside that initial discovery. Write grants therefore remain material even within an outer boundary.

## Key numbers

- No measured damage, escape probability, overhead trial or reliability denominator.

## Methods and limits

- Undated, evolving documentation. The page does not compare dedicated OS accounts or claim isolation preserves writable project data. Stronger-separation recommendations are vendor judgments, not incident-specific counterfactual tests.
