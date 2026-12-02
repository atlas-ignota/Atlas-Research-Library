---
type: source
kind: post
title: "Customer guidance for SharePoint vulnerability CVE-2025-53770"
author: ["Microsoft Security Response Center"]
issued: 2025-07-19
publisher: "Microsoft"
link: "https://www.microsoft.com/en-us/msrc/blog/2025/07/customer-guidance-for-sharepoint-vulnerability-cve-2025-53770/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Customer guidance for SharePoint vulnerability CVE-2025-53770

**Provenance.** Original MSRC guidance, retrieved through fetch-source. Read its revision table, summary and protections; retrieved edition includes changes through July 23, 2025.

**Who is behind it.** Microsoft is both incident responder and the vendor whose patching and communications are under scrutiny. This is a company admission and remediation instruction, not outside certification.

## Facts
- Microsoft acknowledges vulnerabilities "partially addressed by the July Security Update" (§Summary). As of the July 2025 revised guidance; original vendor statement. ^f1
- The affected scope is on-premises: "SharePoint Online in Microsoft 365 is not impacted." (§Summary). Same edition/date; vendor scope assertion. ^f2
- Revision 5.0 states "Published SharePoint 2016 security updates" and is dated July 21, 2025 (revision table). Original publication milestone; revisions 2.0 and 3.0 separately describe earlier fixes, so this is not a single all-version release date. ^f3

## Views
- MSRC recommends cumulative updates, antimalware integration, key rotation, and investigation. This is an operational recommendation; claimed protection from the latest updates is not an independent completeness test. ^v1

## Summary
The guidance records an admitted gap in the first July update and subsequent staged guidance and releases. Its scope and revision history prevent treating the episode as a compromise of SharePoint Online or assuming every supported product received a fix simultaneously.

## Key numbers
- Revision 5.0, July 21: SharePoint 2016 fix publication (f3).

## Methods and limits
The live page contains subsequent edits. It does not preserve the exact text seen by customers on each earlier date. Compare the original outside patch tests and CISA's revised exploitation classification before assigning a CVE to a particular attack.
