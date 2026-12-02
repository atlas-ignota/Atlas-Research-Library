---
type: source
kind: webpage
title: "Webroot - False Positive Fix"
author: ["FabSuite"]
issued: 2018-03-03
publisher: "FabSuite Support Knowledge Base"
link: "https://fabsuite.atlassian.net/wiki/spaces/SKB/pages/347341332/Webroot%2B-%2BFalse%2BPositive%2BFix"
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

# Webroot - False Positive Fix

**Provenance.** Affected application vendor's support article, found through Webroot false-positive searches. Page owned by FabSuite Admin and dated March 3, 2018; it links Webroot's April 24 recovery announcement. Page date is not the incident date.

**Who is behind it.** FabSuite describes loss of its own application's availability and denies malware in its files. An interested application supplier, not an identified customer's incident postmortem.

## Facts

- The Problem section states "FabSuite won't open" and describes a missing shortcut target. Original supplier account; page dated March 3, 2018. ^f1
- Its Solution attributes the failure to program files "quarantined as malware". This is defensive removal of application components, rather than only deleted launch links. Original supplier account dated March 3, 2018. ^f2
- Recovery may require the user to "re-run the program files update installer" after unquarantining the application's files (Solution). Original supplier recovery guidance. Original supplier account dated March 3, 2018. ^f3

## Views

- FabSuite warns that other software may need separate repair (Solution); this is a possibility, not an enumerated impact finding. ^v1

## Summary

The supplier links a concrete launch failure to Webroot quarantining numerous application files. Restoring the shortcut alone is insufficient: the remedy returns program files, with reinstallation if availability is still impaired. The linked Webroot incident provides historical context, but the article does not timestamp particular customers' failures or recovery.

## Methods and limits

A troubleshooting record, without organization identities, host counts, duration, or recovery success rate.
