---
type: "source"
kind: "webpage"
title: "Sandboxing"
author: ["OpenClaw contributors"]
publisher: "OpenClaw documentation"
link: "https://docs.openclaw.ai/gateway/sandboxing"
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

# Sandboxing

**Provenance.** Current official sandboxing guide, read through fetch-source. Undated October 17, 2026 snapshot, not proof of February incident settings. AI-facing documentation-navigation instructions were ignored and omitted.

**Who is behind it.** Project documentation of intended deployment behavior, not an independent assessment.

## Facts

- "Sandboxing is off by default" (Sandboxing). As of access; original project documentation. ^f1
- The gateway "always stays on the host" while "only tool execution" moves into the sandbox (intro). Same date/provenance. ^f2
- Elevated execution "runs exec outside the sandbox" (Tool policy and escape hatches). Opting managed GitHub identity into supported sandboxes exposes the credential profile read-only; the page expressly says this prevents profile edits, not credential reads (Managed GitHub identity). Same date/provenance; specific deployment settings required. ^f3

## Views

- The project treats sandboxing as blast-radius reduction rather than a complete solution; its controls should be read together with tool policy and elevated execution (intro/related controls). ^v1

## Summary

Self-hosting does not itself imply isolation. The guide places tool execution in a configured backend while retaining the gateway on the host. Optional workspace modes and bind mounts preserve meaningful authority inside the boundary. Approval policy is another control: an approved elevated command can cross the container boundary.

## Key numbers

- No measured escape rate or versioned damage test.

## Methods and limits

- Current documentation only; no incident configuration reconstruction. A read-only credential mount still reveals credentials, and writable mounts remain damageable. Generic VMs/accounts were not compared experimentally here.
