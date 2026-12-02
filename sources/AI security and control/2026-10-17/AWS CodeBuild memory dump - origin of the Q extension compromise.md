---
type: "source"
kind: "report"
title: "Memory Dump Issue in AWS CodeBuild"
author: ["Amazon Web Services"]
issued: "2025-07-25"
publisher: "AWS Security Bulletins"
link: "https://aws.amazon.com/security/security-bulletins/aws-2025-016/"
report-number: "AWS-2025-016"
tier: 3
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Memory Dump Issue in AWS CodeBuild

**Provenance.** Primary AWS companion bulletin, found through AWS-2025-015 and read through fetch-source.

**Who is behind it.** AWS's account of a weakness in its build service and repositories; its remediation claims are self-reported.

## Facts

- Researchers demonstrated extraction of a repository token "through a memory dump" during an automatically executed pull-request build (Description). As of July 25, 2025; AWS repeats unnamed researchers' demonstration, whose original report was not found here. ^f1
- AWS says an attacker used that technique against the Toolkit for VS Code and SDK for .NET repositories: "this technique was leveraged by a threat actor" (Description). Same date; original vendor investigation. ^f2

## Views

- AWS recommends avoiding automatic untrusted-contributor PR builds, limiting write credentials, and rotating exposed tokens. Its stated rationale is that build code can access everything available to its environment (Resolution). ^v1
