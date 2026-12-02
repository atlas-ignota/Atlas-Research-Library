---
type: source
kind: post
title: "When prompts become shells: RCE vulnerabilities in AI agent frameworks"
author: ["Microsoft Defender Security Research Team", "Oren, Uri", "Eliahu, Amit", "Edry, Dor"]
issued: "2026-05-07"
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-ai-agent-frameworks/"
edition: "Public article dated May 7, 2026"
identifiers: ["CVE-2026-26030", "CVE-2026-25592"]
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/When Prompts Become Shells - Semantic Kernel Host Authority and Fixes.md"
---

# When prompts become shells: RCE vulnerabilities in AI agent frameworks

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: May 7, 2026 article read; linked artifacts uninspected.

The importer checked facts f3 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-ai-agent-frameworks/). The header displays May 7; the canonical URL supplies the year 2026.

## Who is behind it
Microsoft researchers assessing their own framework: firsthand evidence with commercial/reputational interests.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- A "single prompt" triggered host execution in a constructed Semantic Kernel agent, not a reported production incident (Background). Source as of 2026-05-07. ^f1
- Transfer helpers "run on the host side"; unrestricted writes enabled execution on next sign-in, not a hypervisor exploit (CVE-2026-25592, Container boundary/Attack chain overview). Source as of 2026-05-07. ^f2
- For CVE-2026-26030, Python SDK 1.39.4 added "four layers of protection" constraining filter evaluation (Mitigation/How do I know). Source as of 2026-05-07. ^f3
- For CVE-2026-25592, .NET SDK 1.71.0 removed model callability ("Removed AI access") and added download-path validation; upload protections were opt-in (The fix/How do I know). Source as of 2026-05-07. ^f4

## Views
Authors argue models are not security boundaries and emphasize tool/host controls. Persuasive architecture lesson; their complete-fix claims are not independently retested here. ^v1

## Summary
Microsoft's constructed agents demonstrate how model-accessible framework helpers can confer host authority outside an execution container. The fixes concern filtering, exposed functions and path validation. They remain publication-time vendor claims, with some upload protections opt-in. The demonstrations support reviewing host helper boundaries, without establishing production incident rates or independent completeness of remediation.

## Key numbers and locations
- Publication recommendations: PythonSDK 1.39.4 and .NETSDK 1.71.0; two CVEs/two constructed demonstrations (Mitigation; The fix; f 3–f 4).

## Methods and limits
Two researcher-built demonstrations; trial/model denominators unreported. Fixed versions are publication-time claims; exact patch-release dates and current coverage unverified. Patching does not establish absence of earlier compromise.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f3 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
