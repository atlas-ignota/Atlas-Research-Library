---
type: source
kind: post
title: "Widespread Data Theft Targets Salesforce Instances via Salesloft Drift"
author: ["Larsen, Austin","Lin, Matt","McLellan, Tyler","ElAhdan, Omar"]
issued: 2025-08-26
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Widespread Data Theft Targets Salesforce Instances via Salesloft Drift

**Provenance.** Read the original advisory and August 28 update. Its lower section retains the original account of Salesloft's Salesforce-only scope.

**Who is behind it.** GTIG/Mandiant analysts; Google also operates the newly identified affected service, Workspace. Mandiant was subsequently engaged by Salesloft. This combines platform-side access and commercial investigation interests.

## Facts

- The August 28 update says scope is "not exclusive to the Salesforce integration" after confirming Drift Email OAuth-token compromise and August 9 access to some connected Workspace accounts (Update). Original GTIG findings. ^f1
- Google identified affected users, revoked the relevant OAuth tokens and disabled the integration (Update: "Google identified the impacted users"). Original platform response claim, as of August 28, 2025. ^f2
- The original investigation notes deleted query jobs but says "logs were not impacted" (Introduction). Original observation about Salesforce evidence availability; not a complete forensic-integrity certification. ^f3

## Views

- GTIG recommends treating all Drift-connected authentication tokens as potentially compromised (Update), expanding the precautionary action set beyond confirmed Workspace and Salesforce victims. Confidence not quantified. ^v1

## Summary

This is the clearest rapid external contradiction in the selected cases. Two days after the first advisory, investigators identified actual access through another integration. The new evidence concerns use of stolen OAuth authority on Google's service, rather than a conjecture from the growing Salesforce customer list. The article does not publish raw Workspace records or explain which exact log triggered the discovery; only the investigator and service operator are named.

## Key numbers

- August 26→28: two calendar days. August 9 access preceded confirmation on August 28 by 19 days (^f1).

## Methods and limits

No numerical Workspace victim total; do not turn the small affected-account subset into compromise of whole domains. No general Google Workspace platform compromise was claimed.

## Machine-identity detection evidence — 2026-10-16, codex-2, gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Reread the original and August 28 update through the helper, focusing on first detection versus reported activity and remediation dates.

### Facts

- GTIG dates Salesforce targeting "Beginning as early as Aug. 8, 2025 through at least Aug. 18, 2025" and says GTIG/Salesforce/Salesloft notified affected organizations (Introduction). Original investigator account as of August 26/28, 2025. It does not name which party first detected the campaign or the triggering alert. ^c2nhi20261016-f1
- Workspace confirmation is explicitly dated: "On August 28, 2025, our investigation confirmed" compromised Drift Email OAuth tokens; the access occurred "On August 9, 2025" (Update). Original Google investigator/provider record as of August 28, 2025. This is a 19-calendar-day access-to-confirmation gap, not necessarily time to first detection. ^c2nhi20261016-f2
- The recommendation is to "Review Salesforce Event Monitoring logs for unusual activity associated with the Drift connection user" (Investigate for Compromise and Scan for Exposed Secrets). Original GTIG advice as of August 2025; retained event logs support retrospective hunting, not evidence of a contemporaneous detection. ^c2nhi20261016-f3

**Metrics.** Detection rate and false-alarm rate are unreported. The ground truth is GTIG's retrospective incident findings; no exhaustive labelled token-use cohort, first alert timestamp or per-identity sensitivity is published. Google identified impacted Workspace users and revoked tokens, but the source does not say a deployed Google detector first discovered the abuse. August 20 Salesforce revocation is containment, and August 26 public advisory is publication; neither is automatically the detection endpoint.
