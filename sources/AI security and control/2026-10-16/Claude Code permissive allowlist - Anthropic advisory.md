---
type: "source"
kind: "article"
title: "Permissive Default Allowlist Enables Unauthorized File Read and Network Exfiltration in Claude Code"
author: ["Anthropic"]
issued: "2025-08-15"
publisher: "GitHub Security Advisories"
link: "https://github.com/anthropics/claude-code/security/advisories/GHSA-x5gv-jw7f-j6xj"
accessed: "2026-10-16"
tier: 3
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Permissive Default Allowlist Enables Unauthorized File Read and Network Exfiltration in Claude Code

**Provenance.** Official anthropics/claude-code security advisory GHSA-x5gv-jw7f-j6xj, linked by Rehberger; page read.

**Who is behind it.** Product maintainer acknowledging its own vulnerability; credits the reporting researcher.

## Facts

- Affected package versions are “< v1.0.4”; patched version is “v1.0.4” (Affected/Patched versions). Published August 15, 2025; original vendor confirmation of CVE-2025-55284. ^f1
- An “overly broad allowlist of safe commands” enabled confirmation bypass for file reading and network transmission (Description). Same date; original vendor account. ^f2
- Standard auto-update delivered the repair; versions before 1.0.24 were deprecated and “forced to update” (Description). Same date; vendor rollout claim, without installation denominator. ^f3

## Views

- No quantitative robustness assessment is supplied. ^v1
