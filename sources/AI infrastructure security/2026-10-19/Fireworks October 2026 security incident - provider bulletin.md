---
type: source
kind: webpage
title: "Fireworks October 2026 security incident"
author: ["Fireworks AI"]
issued: 2026-10-09
publisher: "Fireworks AI"
link: "https://fireworks.ai/security/bulletins/october-2026-security-incident"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Fireworks October 2026 security incident

**Provenance.** Read the complete provider bulletin as updated October 10, 2026, 11:16 PDT. Its timeline dates initial publication October 9 at 22:00 PDT. Search results retained older, stronger wording; this note uses the fetched current version.

**Who is behind it.** Affected provider Fireworks AI is reporting an ongoing investigation with an unnamed external cybersecurity firm. Its statements are primary incident evidence but remain limited by provider visibility and the bulletin's explicit security-perimeter qualification.

## Facts

- An unauthorized third party used internal Fireworks credentials and accessed "environment variables used in evaluation jobs" in a limited, unquantified number of customer accounts (opening). Original provider incident account, updated October 10, 2026. This is actual unauthorized access, rather than a researcher PoC; it does not establish a tenant-A-to-tenant-B escape. ^f1
- Current wording is "We believe that environment variables, including API keys and tokens stored as secrets, were captured in certain affected accounts." (What was affected?). Original preliminary provider assessment as of October 10, 2026, 11:16 PDT; retain the qualification rather than older cached assertions of confirmation. ^f2
- Detection/containment: "Fireworks identified the activity and began containment." at October 6, 2026, 09:00 PDT (What we know, timeline row). Original provider milestone, not the undisclosed intrusion start or a final eradication time. ^f3
- Initial notifications: "Started notifying affected customers" at October 7, 2026, 07:00 PDT (same table). Original provider milestone. ^f4
- Employee-key rotation: "Rotated Fireworks employee API keys" at October 9, 2026, 16:00 PDT (same table). Original provider milestone; not all third-party credential revocation. ^f5
- Identified-customer notice: "Notified identified affected customers" at October 9, 2026, 18:00 PDT (same table). Original milestone, separate from the earlier start of notification. ^f6
- Public notice: "Published bulletin" at October 9, 2026, 22:00 PDT (same table). Additional user-key revocation and service-token rotation are separately dated October 10, with further review continuing. Original provider timeline; no single final-fix date is asserted. ^f7
- The provider reports no detected evidence of access to models, datasets, training data, inference traffic or personal information "within the Fireworks security perimeter or control" (What was affected?). Original limited negative-evidence statement as of October 10, 2026; third-party credential misuse and other potential access remained under review. ^f8

## Views

- Fireworks recommends rotating exposed third-party credentials with their issuing providers and reviewing associated activity, because removing a stored secret does not invalidate the underlying credential (What affected customers should do). This is response guidance, not proof revocation was complete. ^v1

## Summary

The bulletin describes an actual intrusion involving internal provider credentials and evaluation-job secrets. It is relevant to customers entrusting AI workloads and connected credentials to an inference/fine-tuning provider, but the disclosed entry mechanism is not a malicious customer escaping their own container. Fireworks had identified a limited set of customer accounts and believed secrets were captured.

The response is staged: detection and containment began October 6; customer notices began October 7; employee keys rotated October 9; all then-identified affected customers were notified later that day; a bulletin followed that evening. Additional keys/tokens were revoked or rotated October 10. The current bulletin still labels the incident active monitoring and promises further remediation, so no completed-final-fix date can be inferred.

Its statement that no unauthorized access to models or inference content was detected is expressly bounded to Fireworks' perimeter/control. It does not establish that exposed external credentials were unused, or that all third-party data was safe. The investigation remained ongoing at the version read, and there is no disclosed affected-account count or evidence of model-weight theft.

## Key numbers

- All times PDT: October 6 09:00 detection/containment; October 7 07:00 notices begin; October 9 16:00 employee keys, 18:00 identified-customer notices, 22:00 bulletin; October 10 additional rotations.
- Source version: October 10, 2026, 11:16 PDT. No quantified customer denominator.

## Methods and limits

Preliminary provider investigation, with unnamed external assistance and no published raw forensics. Current fetched wording supersedes cached stronger impact wording. No causal tenant-isolation mechanism or complete third-party credential-use result disclosed.

## Full-text availability

Unavailable: plain "All rights reserved" and no reuse licence. Footer: "© 2026 Fireworks AI, Inc. All rights reserved."
