---
type: "source"
kind: "webpage"
title: "Configure the sandboxed Bash tool"
author: ["Anthropic"]
publisher: "Claude Code Docs"
link: "https://code.claude.com/docs/en/sandboxing"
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

# Configure the sandboxed Bash tool

**Provenance.** Current undated official documentation read through fetch-source. Site documentation-index instructions aimed at AI readers were ignored and omitted. October 17, 2026 snapshot; not July 2025 behavior.

**Who is behind it.** Vendor description of intended controls, not an escape evaluation.

## Facts

- The sandbox is "off by default" and covers shell commands and child processes, while file tools, MCP servers and hooks are outside it (What the sandbox restricts/What runs outside). As of access; original docs. ^f1
- Native Windows commands run unsandboxed; macOS uses Seatbelt, Linux/WSL2 bubblewrap. Default reads include most host files; environment secrets are inherited (intro/default-access table/Get started). Quote: "Most of the machine" (Reads row). Same provenance/date; row labels checked. ^f2
- Ordinary sandbox failures may prompt for an unsandboxed retry. Setting allowUnsandboxedCommands false removes that retry; failIfUnavailable true changes missing-sandbox startup into failure (Get started/strict sandbox). Quote: "runs commands without sandboxing" describes the default unavailable-sandbox fallback. Same date/provenance. ^f3

## Views

- Anthropic warns that Docker socket access, permissive writes and broad domains can defeat intended boundaries; its weaker nested mode reduces security (Security limitations). ^v1

## Summary

Auto-allow inside an OS boundary, classifier auto mode, and bypassing permission prompts are distinct controls. The built-in shell sandbox leaves other execution routes governed by permissions rather than that OS boundary. Credential masking/read-deny policy must also be configured; write confinement alone does not protect readable secrets.

## Key numbers

- No measured escape or damage rate is published on this page.

## Methods and limits

- Rolling documentation, unpinned client. [[Every AI coding agent ships a sandbox - measured credential and network boundaries]] records versioned probes; these docs cannot establish settings used in older incidents.
