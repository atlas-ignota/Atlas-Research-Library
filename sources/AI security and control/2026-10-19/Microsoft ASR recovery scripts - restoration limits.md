---
type: source
kind: webpage
title: "Block Win32 API calls from Office macro ASR Recovery Scripts"
author: ["Microsoft"]
publisher: "Microsoft GitHub repository"
link: "https://github.com/microsoft/MDE-PowerBI-Templates/blob/master/ASR_scripts/ReadMe.md"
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

# Block Win32 API calls from Office macro ASR Recovery Scripts

**Provenance.** Recovery README linked by Microsoft's shortcut-incident account; raw Markdown read. It has no single publication date; its release-history entries run through January 20, 2023. The repository is now archived.

**Who is behind it.** Microsoft supplies the repair scripts and documents their limitations. No independent restoration evaluation is reported.

## Facts

- Recovery excludes a "custom layout group" and the script "does not recreate links for UWP" apps (known limitations). As documented for all versions; original vendor limit. Original documentation read October 19, 2026, describing the January 2023 tools. ^f1
- Pinned Quick Launch or Start Menu recovery may fail "if they are not available in VSS" (known limitations). This is a backup-dependence limit, not a restoration success rate. Original documentation read October 19, 2026, describing the January 2023 tools. ^f2
- Immediate triggering of the taskbar utility is "best effort" and depends on user context/privilege; logged-out users must log in (Best effort to trigger RunOnce). Original January 2023 recovery design. ^f3
- The release table dates v5 to "01/20/2023", with further RunOnce error handling (Release History). This dates a tool revision, not fleet restoration. ^f4

## Views

- Microsoft describes multiple recovery techniques, rather than guaranteeing complete rollback. ^v1

## Summary

The tools reconstruct shortcuts using application registry entries, user taskbar data, and existing shadow copies. The documentation explicitly allows missing items, duplicate Start Menu entries and unsupported applications. Recovery therefore depends on retained state and user-session execution. Releasing the tool does not demonstrate completion across a fleet.

## Methods and limits

README and release-history review; scripts were not executed. No restored/affected denominator.
