---
type: "source"
kind: "post"
title: "The smart security behind the GB Smart Metering System"
author: ["Levy, Ian","National Cyber Security Centre"]
issued: "2016-04-20"
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/information/the-smart-security-behind-the-gb-smart-metering-system"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The smart security behind the GB Smart Metering System

**Provenance.** Read the complete official article, published 20 April 2016 and marked reviewed 30 October 2025, found through searches for meter mass-disconnect controls. This explains the British design after Anderson and Fuloria's 2010 warning; it is not a US architecture description.

**Who is behind it.** GCHQ's Dr Ian Levy explains a system his organization helped design with DECC. Primary expert design account with institutional assurance incentives; not an independent penetration test or quantitative evaluation.

## Facts

- The design explanation assigns supplier-specific critical-command signing identities and distinct DCC transport authentication, with “unique authentication keys” per meter (Who are you?; Security in an insecure world). As of the article's 2016 design description, reviewed in 2025; original account of intended architecture, not proof of every deployed configuration. A compromised supplier is described as limited to its own meter ownership scope. ^f1
- For abnormal disconnect volume, the DCC counter “raises an alarm and stops the messages being routed on” (Looking for weirdness). As of the same described design; original qualitative control description. The article discloses no numerical threshold or measured blocking latency. ^f2

## Views

- Levy argues that mass impact would require multiple independent compromises because supplier signing, DCC authentication/anomaly checks and communications-provider controls are separate barriers (Looking for weirdness). This is a design assurance argument, with no probability estimate or adversarial exercise presented. ^v1

## Summary

The article explains a system intended to tolerate compromise of an individual component. Supply-affecting commands need strong authentication, while supplier ownership limits which meters a supplier can command. The DCC adds per-meter/per-message transport authentication; direct delivery of a supplier-signed command outside the DCC path should therefore fail the meter's transport-authenticity check. The DCC also monitors abnormal disconnect volume and can stop routing. Communications providers add further checks and capacity limits.

This is useful evidence of a deliberately designed mass-effect barrier, especially against an assumption that a single national communications hub necessarily implies unrestricted national switch authority. It does not establish exact operational thresholds, whether a queued/scheduled action can defeat a rate limit, or the outcome of a coordinated attack. The architecture is specific to Great Britain and should not be attributed to US utility-owned AMI.

## Key numbers

- No numeric disconnect threshold, reachable fleet count or empirically measured safe switching rate is supplied.

## Methods and limits

- Public explanation by a government security architect, not a source-code review, independent audit or field-event record. Reviewed date does not mean every statement has been experimentally revalidated in 2025.
