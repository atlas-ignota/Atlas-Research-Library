---
type: "source"
kind: "webpage"
title: "FactoryTalk Design Studio Help Center — Copilot, Project Access, Routines and Deployment"
author: ["Rockwell Automation"]
publisher: "Rockwell Automation"
link: "https://www.rockwellautomation.com/en-us/docs/factorytalk-design-studio/current/contents-ditamap/getting-started/factorytalk-design-studio-copilot.html"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# FactoryTalk Design Studio Copilot: project writes and online limits

**Provenance.** Read the current Help Center's Copilot, Project Access, Routines and deployment pages as sections of one manual. Undated, accessed 2026-10-17; no release date inferred.

**Who is behind it.** Vendor technical documentation. Strong evidence of the advertised interface contract, not independent testing of enforcement or output reliability.

## Facts
- [Project Access](https://www.rockwellautomation.com/en-us/docs/factorytalk-design-studio/current/contents-ditamap/getting-started/factorytalk-design-studio-copilot/ftds-copilot-project-access.html) controls project read/write access and is "enabled by default". Disabling affects only that project/user. Original documentation, as of 2026-10-17. ^f1
- [Routines](https://www.rockwellautomation.com/en-us/docs/factorytalk-design-studio/current/contents-ditamap/using-the-software/routines.html) documents creating/deleting routines, adding code and possible existing-code overwrites: "overwrites". Original interface description, same date. ^f2
- Routines says edits are unsupported "when online with a controller" (final TIP). Original documented limit, same date. This explicitly covers both Studio and Copilot. ^f3
- Main help Safety Support says Copilot "cannot modify" safety-related PLC code/device configuration. Original vendor restriction, same date; no bypass test performed. ^f4
- [Deployment overview](https://www.rockwellautomation.com/en-us/docs/factorytalk-design-studio/current/contents-ditamap/using-the-software/deploy-and-monitor/deploy-controller-applications.html) leaves controllers in "Program mode" until the user goes online and selects Run. Original IDE procedure, same date; no Copilot deployment tool established. ^f5

## Views
- Rockwell recommends verifying responses and refreshing project context after manual changes (main help). ^v1

## Summary
Copilot can mutate offline projects. Online code edits are expressly unsupported. Studio's separate VPN-backed deployment procedure is evidence of an IDE route to controllers; the pages read do not establish that Copilot can invoke it autonomously.

## Key numbers
No measured correctness or security rate.

## Methods and limits
Current documentation only; entitlement-dependent features; no independent permission audit.
