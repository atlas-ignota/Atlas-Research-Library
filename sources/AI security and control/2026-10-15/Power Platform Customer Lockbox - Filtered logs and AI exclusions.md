---
type: source
kind: webpage
title: "Securely access customer data by using Customer Lockbox in Power Platform and Dynamics 365"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/power-platform/admin/about-lockbox"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Securely access customer data by using Customer Lockbox in Power Platform and Dynamics 365
**Provenance.** Official guide, fetched/read; revision 2026-05-05.

**Who is behind it.** Microsoft's own documented limitations, not an observed failure.

## Facts

- Approval/denial events are omitted if the acting user lacks E5: "the logs are filtered out" (Audit lockbox requests). As of 2026-10-15; original. Microsoft-initiated creation, expiry and session-end events are a separate class. ^f1
- The exclusion covers access and manual review of customer data shared for "Copilot AI features" (Exclusions). Same date; original. Azure OpenAI-powered features are also excluded unless feature documentation states otherwise; Copilot Studio's Agent 365 audit-logging route has an explicit exception. ^f2
- Approved access lasts "eight hours" and cannot be revoked during that period; default log retention is one year (Workflow; Review a lockbox request; Audit lockbox requests). Same date; original. ^f3

## Views

- No independent assessment.
