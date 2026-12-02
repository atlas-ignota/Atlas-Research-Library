---
type: source
kind: post
title: "McAfee false positive detection of w32/wecorl.a when using 5958 DAT file"
author: ["Newton, Tim","Microsoft Performance Team"]
issued: 2010-04-21
publisher: "Microsoft TechNet / Microsoft Community Hub"
link: "https://techcommunity.microsoft.com/blog/askperf/mcafee-false-positive-detection-of-w32wecorl-a-when-using-5958-dat-file/374578"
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

# McAfee false positive detection of w32/wecorl.a when using 5958 DAT file

**Provenance.** OS-vendor alert, first published on TechNet April 21, 2010 and migrated March 16, 2019. Body signed Tim Newton; migrated account byline CraigMarcho. Helper text was title-only; complete embedded article description read.

**Who is behind it.** Microsoft's performance team reports Windows symptoms while attributing the bad detection to McAfee. Linked McAfee KB68780 and Microsoft KB2025695 were not recovered.

## Facts

- DAT 5958 falsely detects the Windows component: "Svchost.exe is quarantined" (opening). As of April 21, 2010; Microsoft repeats McAfee's diagnosis. ^f1
- The embedded Microsoft alert lists: "The computer continues to run without network connectivity." (symptom list). Original OS-vendor symptom description for affected Windows XP clients. As of April 21, 2010. ^f2
- Another documented symptom is "The computer triggers a Bugcheck (Blue Screen)." (same list). Original Microsoft alert; symptoms are alternatives, not a measured frequency. As of April 21, 2010. ^f3

## Views

- Microsoft recommends the vendors' recovery articles and technical support (Resolution Steps/Recommendations), without claiming that replacement definitions alone repair quarantined installations. ^v1

## Summary

An automatically propagated antivirus definition could trigger quarantine of a core Windows service executable, causing shutdowns, network loss or crashes. Microsoft says McAfee soon replaced the definition, but supplies no timed restoration result.

## Methods and limits

Contemporaneous technical alert, not a customer-fleet postmortem. No affected-organization count, host denominator, or measurable incident/recovery duration; no claim of AI reasoning.
