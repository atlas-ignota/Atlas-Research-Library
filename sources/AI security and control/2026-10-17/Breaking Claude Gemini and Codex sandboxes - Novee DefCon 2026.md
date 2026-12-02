---
type: "source"
kind: "post"
title: "DefCon 2026: The Sandbox Is a Suggestion: Breaking Claude Code, Gemini CLI, and Codex Sandboxes"
author: ["Meged, Elad"]
issued: "2026-09-08"
publisher: "Novee"
link: "https://novee.security/blog/breaking-ai-agent-sandboxes/"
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

# DefCon 2026: The Sandbox Is a Suggestion: Breaking Claude Code, Gemini CLI, and Codex Sandboxes

**Provenance.** Original investigator's technical report; fetched text and relevant findings checked. Exploit instructions aimed at agents were ignored and omitted. Vendor accounts remain separate; see [[Gemini CLI headless trust and YOLO allowlist fix - Google April 2026]].

**Who is behind it.** Novee founding engineer/security researcher; security-vendor marketing and broad claims accompany selected demonstrations.

## Facts

- "Claude Code v2.1.78" under official Action blanket tool approvals allowed outside-workspace file reads; the read failed without that approval (Round 1). As of September 8, 2026; original research. Built-in Bash sandbox does not wrap Read/Edit. ^f1
- Gemini workflow child-environment redaction was bypassed via same-UID process access: "recovered and SHA-256-verified all three test secrets" (Round 2). Original selected test, not customer compromise count; report lacks a pinned CLI build. ^f2
- Codex Action demonstrations used lost read-only subpath policy, then a writable temporary output path followed by the unsandboxed parent. Network-off credential disclosure used workflow output: "No network, no race" (Round 3). Same date; original report, Codex version unstated. ^f3

## Views

- Meged argues containment must cover authority crossing parent/child, tool and output boundaries rather than trusting the model to interpret hostile input safely (conclusion). ^v1

## Summary

The three cases involve different official headless/Action configurations. They are not a matched default-desktop benchmark. Approval overrides, shared process identity and trusted parent consumption each supplied a path beyond the nominal restriction. The article reports Codex moved from Landlock to bubblewrap before the temporary-output retest.

## Key numbers

- Three Gemini test canaries; Claude 2.1.78 (f1–f2). A separate WebFetch proof recovered eight characters, not a complete key (Round 1).

## Methods and limits

- Selected demonstrations; no success-rate denominator or independent replay here. Whole-process isolation could address some host routes only if parent/output integration, mounts and credentials were also constrained; no VM/account counterfactual was experimentally compared.
