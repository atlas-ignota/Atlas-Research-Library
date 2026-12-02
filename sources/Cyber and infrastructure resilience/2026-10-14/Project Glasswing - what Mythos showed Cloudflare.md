---
type: "source"
kind: "post"
title: "Project Glasswing: what Mythos showed us"
author: ["Bourzikas, Grant"]
issued: "2026-05-18"
publisher: "Cloudflare"
link: "https://blog.cloudflare.com/cyber-frontier-models/"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI security remediation workflows and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Project Glasswing: what Mythos showed us

**Provenance.** Read Cloudflare's own scanning, validation and remediation account.

**Who is behind it.** Cloudflare CSO Grant Bourzikas; operator and security vendor with products to promote.

## Facts
- Scanned "more than fifty of our own repositories" (opening), covering runtime, edge, protocols and control plane. As of May 18, 2026; original operator account. ^f1
- Reported action endpoint: "remediated where action was needed" (closing process statement). Original claim; no counts or dates for individual repairs. ^f2

## Views
- Bourzikas argues harnesses need focused investigations, adversarial verification and reachability tracing; generic agent sessions lack coverage. No quantified comparative study. ^v1

## Summary
This is infrastructure-operator use against its own source in controlled environments. It supplies practical mechanisms, not an auditable findings-to-deployment ledger.

## Key numbers
- >50 repositories. No first-party numeric findings/fixes funnel here.

## Methods and limits
- Company says attempted AI patches sometimes repaired a bug while breaking dependencies (What this means). Human triage, regression testing and inconsistent legitimate-work refusals constrain automation.
- Anthropic's later [2,000-bug claim](https://www.anthropic.com/research/glasswing-initial-update) is a separate partner account, not this page's measured denominator.

## 2026-10-16 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Re-read the original May 18 operator article, particularly the harness pipeline and final remediation statement, for pre-public-access coverage evidence.

### Facts added
- Cloudflare describes work against "our own code" in a controlled environment and says every surfaced vulnerability was triaged, validated and remediated where required (final process statement). As of May 18, 2026; original operator claim. There are no individual repair timestamps, installation counts or exposed-estate denominator. ^f20261016c2a
- A two-hour CVE-to-production SLA is reported for "More than one team we have spoken with" (What this means). Same date; second-hand unnamed-team practice. This is neither Cloudflare's measured completion distribution nor a pre-release coverage fraction. ^f20261016c2b

### Limits for staged access
The original article provides concrete research/triage workflow and bounded source review, but does not demonstrate that all Cloudflare production assets were patched before a general model release. Anthropic's later counts of bugs discovered should not be substituted for missing production deployment data.
