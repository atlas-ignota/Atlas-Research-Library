---
type: "source"
kind: "report"
title: "Security Update for Amazon Q Developer Extension for Visual Studio Code (Version #1.84)"
author: ["Amazon Web Services"]
issued: "2025-07-23"
publisher: "AWS Security Bulletins"
link: "https://aws.amazon.com/security/security-bulletins/AWS-2025-015/"
report-number: "AWS-2025-015"
tier: 2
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

# Security Update for Amazon Q Developer Extension for Visual Studio Code (Version #1.84)

**Provenance.** Vendor bulletin, published July 23 and updated July 25, 2025; read the current original through fetch-source. [GitHub advisory GHSA-7g7f-ff96-5gcw](https://github.com/aws/aws-toolkit-vscode/security/advisories/GHSA-7g7f-ff96-5gcw) is another publication of this account, not another incident.

**Who is behind it.** AWS investigated its own compromised release; no independent customer-impact audit is supplied.

## Facts

- Release 1.84.0 carried attacker code after a CodeBuild repository token with excessive scope enabled a commit: "automatically included in a release" (Description). As of July 25, 2025; original vendor account. ^f1
- AWS attributes nonexecution to "a syntax error" and says this prevented customer-environment changes (Description). This is AWS's finding, not an observed successful wipe. Same date and provenance. ^f2
- AWS revoked/replaced credentials and released 1.85.0; it removed 1.84.0 from distribution, while malicious content remained in installed copies: "still present in existing installations" (Resolution). Same date and provenance. ^f3

## Views

- AWS recommends replacing every 1.84.0 installation, including derivatives, despite its nonexecution finding (Resolution). No confidence interval. ^v1

## Summary

This confirms distribution of a compromised agent extension, not completed destructive agent action. Its publisher-side failure preceded any model permission decision. The bulletin gives no affected user's approval mode, sandbox configuration, invocation transcript, or count of attempted executions. It does not establish that users disabled approvals.

## Key numbers

- Affected 1.84.0; replacement 1.85.0 (Impacted versions/Resolution, f1–f3).

## Methods and limits

- Vendor code inspection, with no released execution test. Local isolation could limit damage from a working payload only if its files and cloud credentials were outside reach; that conditional inference was not tested here.
