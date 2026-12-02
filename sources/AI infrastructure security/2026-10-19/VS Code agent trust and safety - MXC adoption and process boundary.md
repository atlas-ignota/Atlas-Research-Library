---
type: "source"
kind: "webpage"
title: "Understand trust and safety for AI agents"
author: ["Microsoft"]
publisher: "Visual Studio Code documentation"
link: "https://github.com/microsoft/vscode-docs/blob/main/docs/agents/concepts/trust-and-safety.md"
tier: 2
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Understand trust and safety for AI agents

**Provenance.** Original public vscode-docs Markdown read through fetch-source on October 19, 2026; its metadata says DateApproved 10/14/2026, which is not assumed to be first publication. Template product names are left as repository data. Found while tracing an adopting product beyond Microsoft's platform-launch partner list.

**Who is behind it.** Microsoft documents its own agent application, its safety limits and platform integration. This corroborates implementation-level intent beyond a launch roster, but is not an independent coverage test or exact shipped-binary audit.

## Facts

- The Windows row says "Microsoft MXC process containers apply file system and network policies to the command process." (Agent sandboxing, How sandboxing works). As read October 19, 2026; original adopting-product documentation. It requires the applicable Windows security update. ^f1
- Default Copilot-tool sessions sandbox shell/children and can sandbox managed MCP/language servers with corresponding settings, but "Turning on sandboxing does not block outbound network access by default." (Agent sandboxing). Same snapshot; product-specific documented configuration, not evidence MXC's stable omitted-network default itself is allow. ^f2
- "Built-in and other non-process tools are not covered by the process sandbox." Read/edit/write tools use the application's permission system directly (What sandboxing does not cover). Same snapshot; original scope limitation, so the entire agent is not demonstrated inside the MXC command-process boundary. ^f3
- The guide says "The sandbox does not protect credentials that you explicitly inject." It also names allowed paths, tool configuration/caches, network access and unsandboxed fallback/bypass as limits (What sandboxing does not cover). Same snapshot; vendor caveats, not newly discovered exploits. ^f4
- "Stopping a request or restoring workspace files doesn't reverse completed terminal commands, network requests, deployments, or changes to external services." (Stay in control). Same snapshot; original scope statement about cancellation and side effects. ^f5

## Views

- Microsoft recommends reviewing generated output and configuring sandboxing and approval as separate controls, since process resource restrictions and session confirmation govern different things (Stay in control; Agent sandboxing). No quantitative assurance claim. ^v1

## Summary

The adopting application's own manual identifies Windows MXC process containers as the execution mechanism for commands. It describes a process boundary rather than universal tool coverage: in-process read/edit/write tools use application permissions, and custom/local harness sessions can behave differently. Supported managed MCP and language-server process isolation also depends on settings.

This is stronger adoption documentation than a partner name, while still falling short of a checked release binary or deployed endpoint. It warns that injected credentials, developer caches, permitted routes and fallback can broaden authority. Its statement that sandboxing alone does not default to blocking outbound network concerns the application's policy choices, and should not be conflated with the SDK contract's defaults. Cancellation cannot undo effects already completed elsewhere.

## Key numbers

- No exposure denominator, attack-success rate or stop-latency benchmark in this guide.

## Methods and limits

Rolling product documentation only. No version-pinned executable or default-policy inspection, adversarial test or independent deployment verification performed.
