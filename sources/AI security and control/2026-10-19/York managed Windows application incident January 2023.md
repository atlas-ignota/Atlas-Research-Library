---
type: source
kind: webpage
title: "Issue with managed Windows applications"
author: ["University of York IT Services"]
issued: 2023-01-13
publisher: "University of York Service Status"
link: "https://status.york.ac.uk/itservices/announcements/77-issue-with-managed-windows-applications"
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

# Issue with managed Windows applications

**Provenance.** Affected organization's incident updates, found by searching the date and shortcut symptoms. Read all updates through closure on January 23, 2023.

**Who is behind it.** York IT Services reports its own managed Windows service. It attributes the cause to Microsoft; it does not independently analyze the detector.

## Facts

- January 13, 2023 at 11:42:22: York reported "issues opening applications", including Office, Chrome and Edge (first update). Original local impact report. ^f1
- January 13, 2023 at 13:06:13: "applications themselves are still installed" despite missing shortcuts (second update). This distinguishes launch-path disruption from uninstalling applications. ^f2
- January 16, 2023 at 09:15:29: an update would "restore missing shortcuts to most applications"; remaining shortcuts were still under investigation (fourth update). Original partial-recovery milestone. ^f3
- January 23, 2023 at 12:03:38: "Most missing shortcuts have now been restored" (closure). Original closure milestone, not an assertion of universal restoration. The page does not label the timestamps' timezone. ^f4

## Views

- None beyond the operator's stated status assessments.

## Summary

York recorded impaired application access on January 13, continued workarounds that afternoon, a partial Software Center restoration on January 16, and closure on January 23. These are distinct operational milestones. The log supports a multiday recovery process but not ten days of continuous inability to use every application.

## Methods and limits

No machine count, productivity-loss estimate, or per-device recovery distribution. Cause repeats Microsoft's announcement; original vendor record: [[Defender ASR shortcut deletions - Microsoft recovery account 2023]].
