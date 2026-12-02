---
type: source
kind: report
title: "Defending OT Operations Against Ongoing Pro-Russia Hacktivist Activity"
author: ["Cybersecurity and Infrastructure Security Agency","Federal Bureau of Investigation","National Security Agency","Environmental Protection Agency","Department of Energy","United States Department of Agriculture","Food and Drug Administration","Multi-State Information Sharing and Analysis Center","Canadian Centre for Cyber Security","National Cyber Security Centre"]
issued: 2024-05-01
publisher: "CISA"
link: "https://media.defense.gov/2024/May/01/2003454817/-1/-1/0/DEFENDING-OT-OPERATIONS-AGAINST-ONGOING-PRO-RUSSIA-HACKTIVIST-ACTIVITY.PDF"
tier: 1
license: "TLP:CLEAR; subject to standard copyright rules"
accessed: 2026-10-15
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Defending OT Operations Against Ongoing Pro-Russia Hacktivist Activity

**Provenance.** Complete five-page joint fact sheet; read all pages. Found by following responder accounts of the January Texas attacks. Full text: Defending OT Operations Against Ongoing Pro-Russia Hacktivist Activity - Full text.

**Who is behind it.** US investigative, cyber-defense and sector agencies with Canadian and UK partners. CISA and FBI report responding to affected water utilities. Victims are anonymized, and the source does not map each described technique to a named Texas town.

## Facts

- Observed access combined publicly exposed/outdated VNC, factory-default or weak HMI passwords and absent multifactor authentication (p. 1): "publicly exposed internet-facing connections". As of 1 May 2024; original joint responder observations. ^f1
- In early-2024 water cases, actors maxed setpoints, changed settings, disabled alarms and changed administrator passwords, pushing pumps and blowers outside normal parameters (p. 2): "turned off alarm mechanisms". As of 1 May 2024; original CISA/FBI response account. ^f2
- Some victims had "minor tank overflow events", but most immediately used manual controls and quickly restored operation (p. 2). As of 1 May 2024; original responder aggregate, not a duration estimate or proof of manual fallback at every victim. ^f3

## Views

- Agencies judge the activity mostly unsophisticated and nuisance-oriented, while investigating techniques with physical hazard potential (p. 1). The judgment concerns observed operations and does not measure individual training or prove inability to cause worse effects. ^v1
- Agencies recommend retaining and practicing manual control, keeping engineering/configuration backups, and implementing independent software/hardware limits on physical manipulation (p. 3). These recommendations address continuity and bounded effects, not merely intrusion prevention. ^v2

## Summary

The fact sheet provides unusually direct responder evidence that a graphical remote-control path was enough to change real industrial processes. Attackers manipulated already exposed HMIs, rather than needing a newly disclosed PLC flaw or sophisticated process-specific malware. Changes included both operational settings and recovery-obstructing credentials. Suppressed alarms also mean an overflow noticed outside the system need not have been preceded by a useful control-system alert.

Physical disruption was limited in the described cases. Some tanks overflowed, while most operators moved promptly to manual control. This is stronger evidence for fallback than an undifferentiated claim that a utility was hacked, but it gives no denominator, staffing requirement, exact restoration times or confirmation that original automation was subsequently trusted and restored.

For Texas, combine this unnamed victim series with named operator interviews and the Muleshoe testimony. Do not infer that every town mentioned in regional reporting experienced an overflow, used identical credentials, or suffered the same process changes. The fact sheet predates the more detailed December 2025 advisory.

## Key numbers

- Activity observed since 2022 and as recently as April 2024 (p. 1).
- Several affected US water victims; some overflows and most manual recoveries (p. 2; f2–f3). No numeric denominator or quantified recovery time.

## Methods and limits

Government incident response and victim reports; public technical and identity details are deliberately sparse. Distinguish observed effects from general mitigations and claims actors published online.
