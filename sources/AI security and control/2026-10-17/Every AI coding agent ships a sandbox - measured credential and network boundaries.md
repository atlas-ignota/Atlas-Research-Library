---
type: "source"
kind: "post"
title: "Every AI Coding Agent Ships a Sandbox Now. Your Credentials Still Get In."
author: ["Kracser, Nandor"]
issued: "2026-10-05"
publisher: "Riptides"
link: "https://riptides.io/blog/ai-coding-agent-sandboxes-compared/"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Every AI Coding Agent Ships a Sandbox Now. Your Credentials Still Get In.

**Provenance.** Original comparison, as of September 30, 2026; original text and selected public [probe artifacts](https://github.com/bonifaido/agent-sandbox-lab) read. Table row/column labels checked. No tests rerun.

**Who is behind it.** Riptides sells credential isolation; commercially interested primary experiment. Gemini/Cursor entries are documentation review, not measurements.

## Facts

- Ubuntu 26.04 tests used sandbox-runtime 0.0.78, Codex CLI 0.144.6 and Copilot 1.0.89. "The script never prints a secret" (What we measured); repository README specifies dummy credential canaries. As of September 30; original probe results. ^f1
- Runtime and Codex blocked outside-project writes but allowed token-file reads, SSH-directory listing and inherited token variables. Codex network-off blocked both tested hosts; runtime allowed only the configured GitHub host (same table). Quote: "Write outside the project" (row). Same date/provenance. ^f2
- Windows Server 2025/Codex 0.159.2 elevated mode used "A separate sandbox user" (Windows table), blocking SSH/Credential Manager and network-off Node access. Unelevated restricted-token mode allowed those reads and Node network access. Both blocked outside-project writes; both exposed planted gh token/environment values. Same date; original table and raw outputs. ^f3

## Views

- Kracser argues readable credentials remain consequential even when writes are confined; his company advocates connection-level credential injection (implications). ^v1

## Summary

These are capability probes, not prompt-injection success rates. Separate-user Windows isolation protected more resources than the tested restricted token. A VM hosted the Linux tests; VM isolation itself was not tested against another boundary.

## Key numbers

- Versions/hosts are in f1/f3. No multi-run success denominator.

## Methods and limits

- Runtime socket filter was disabled; Copilot Linux networking was off after namespace startup failure. Windows CI ran as administrator. Raw proxy-variable output has a duplicate-key error; connection-owner sampling was unreliable. Dummy-secret reachability establishes access, not real credential theft. Current vendor defaults may differ.
