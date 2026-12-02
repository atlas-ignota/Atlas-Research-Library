---
type: source
kind: post
title: "Recovering from Attack Surface Reduction rule shortcut deletions"
author: ["Woodgate, Scott"]
issued: 2023-01-14
publisher: "Microsoft Community Hub"
link: "https://techcommunity.microsoft.com/blog/microsoftdefenderatpblog/recovering-from-attack-surface-reduction-rule-shortcut-deletions/3716011"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Recovering from Attack Surface Reduction rule shortcut deletions

**Provenance.** Vendor recovery account, found by targeted incident search; January 23, 2023 revision read. The helper returned only a title; the cached HTML's complete embedded article body was extracted and checked. Publication metadata identifies Scott Woodgate.

**Who is behind it.** Microsoft explains a failure of its own protection product. This is operational recovery guidance, without an independent root-cause investigation.

## Facts

- On January 13, 2023 incorrect ASR detections caused "deletion of files", primarily .lnk shortcuts (opening). Microsoft's original account names security-intelligence builds 1.381.2134.0 through 1.381.2163.0. ^f1
- Exposure required the Office-macro Win32 API rule in "block mode" and one of the affected builds (opening). This is a configuration boundary, not a count of affected organizations. Account revised January 23, 2023. ^f2
- Microsoft prescribed build "1.381.2164.0 or later", but warned: "The security intelligence build does not restore deleted shortcuts." (The updated security intelligence build). As of the January 23 revision; original guidance. Account revised January 23, 2023. ^f3

## Views

- Microsoft recommends a separate restoration script or application repair after correcting detections (recovery sections). This is a remedy, not measured recovery completeness. ^v1

## Summary

The account separates halting further false detections from reconstructing lost launch links. Restoration uses registry information and available shadow copies; some taskbar repairs require user login or another run. The post does not establish how many organizations or machines were affected, an incident-wide outage duration, or a complete restoration rate. These were automated rule-based defensive actions; the source does not describe an LLM agent.

## Methods and limits

Vendor instructions and hunting queries, without a published fleet denominator. Compare the owner's dated recovery record in [[York managed Windows application incident January 2023]] and [[Microsoft ASR recovery scripts - restoration limits]].
