---
type: source
kind: post
title: "Toward greater transparency: Unveiling Cloud Service CVEs"
author: ["Microsoft Security Response Center","Olson, Lisa"]
issued: 2024-06-27
publisher: "Microsoft"
link: "https://www.microsoft.com/en-us/msrc/blog/2024/06/toward-greater-transparency-unveiling-cloud-service-cves"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["AI security incident response playbooks and coordination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward greater transparency: Unveiling Cloud Service CVEs

**Provenance.** Original policy announcement, linked by Korman. Read the official page; the old msrc.microsoft.com link redirected to the blog index, but the migrated article remains available.

**Who is behind it.** MSRC; signed Lisa Olson, Senior Program Manager, Security Release. Vendor describing its own disclosure policy, not an independent compliance assessment.

## Facts

- As of June 27, 2024, Microsoft committed to CVEs for “critical cloud service vulnerabilities” regardless of customer patch/action requirements (paragraph beginning The common understanding). Original policy statement. ^f1
- MSRC quoted then-current CNA rule 4.2.2.2: vulnerabilities requiring “action or risk assessment” by other parties should receive public disclosure and a CVE (quoted rules). Original Microsoft account; the separately linked rule edition was not read. ^f2
- MSRC said its CVE records would use “exclusively-hosted-service” to identify fixes requiring no customer action (CVE.org bullet). Original implementation announcement. ^f3

## Views

- MSRC argues disclosure helps providers and partners learn from significant vulnerabilities, while acknowledging customers’ information-processing burden. ^v1

## Summary

Automatic cloud delivery is compatible with a CVE. The announcement’s blanket commitment is limited to critical severity. It does not promise CVEs for every important issue or resolve whether a customer must reassess incomplete historical logs.

## Methods and limits

Historical announcement, not a verified current CNA rulebook. Short summary respects reproduction limits. [Korman’s account](Copilot%20Broke%20Your%20Audit%20Log,%20but%20Microsoft%20Wont%20Tell%20You.md) reports both an initial no-action rationale and a subsequent severity rationale; footnote 5 concedes the latter fits Microsoft’s policy.
