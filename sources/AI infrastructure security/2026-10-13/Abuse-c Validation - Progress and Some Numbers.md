---
type: source
kind: post
title: "Abuse-c Validation: Update on Progress and Some Numbers"
author: ["Dall'Ara, Angela"]
issued: 2019-05-15
publisher: "RIPE Labs"
link: "https://labs.ripe.net/author/angela_dallara/abuse-c-validation-update-on-progress-and-some-numbers/"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies","Abuse reporting and provider response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Abuse-c Validation: Update on Progress and Some Numbers

**Provenance.** Original RIPE NCC implementation account, including the author's May 16 comment clarifying scope. Found through current validation statistics.

**Who is behind it.** Dall'Ara was RIPE NCC Policy Officer implementing accepted community policy; Antony Gollan contributed. This is a programme's own progress account.

## Facts

- The validation process checks mail reception, sends reminders for potentially invalid contacts and involves staff after three weeks (A Quick Recap): "three weeks". Original; May 2019 implementation. ^f1
- Around 9,500 contacts were updated among around 67,000 checks (Observations): "includes duplicates". Original; not a unique-address error rate. ^f2
- Dall'Ara clarified: "a working abuse contact that could receive mail" (May 16 comment). Original author clarification; identity and monitoring were outside that implementation's scope. ^f3

## Views

- Dall'Ara attributes some delays to outdated or unresponsive portal contacts and limited technical understanding; the tool also produced false positives (Observations). Qualitative firsthand assessment. ^v1

## Summary

RIPE's initial programme used an automated mail-reception test followed by reminders and, for unresolved cases, manual attempts to contact resource holders. Its progress report describes updates to registry data and difficulties reaching some members. The author explicitly confirms that the implementation did not establish that the mailbox belonged to the correct operator and was monitored for abuse.

The programme supports a maintenance mechanism for one layer of a future contact map. A registered contact can be periodically checked for deliverability, and failed checks can create a queue for manual repair. However, passing that check leaves other questions open: who receives the mail, whether someone is on call, which tenant the observed resource belongs to and what that person can do.

The reported counts should be used as programme workload and repair activity. Updates may reflect changed assignments or duplicate references, so dividing updates by checks would not produce a defensible prevalence estimate for bad contacts. Similarly, the three-week manual-escalation point describes registry maintenance, not the response window for an urgent incident. That is a proposed next measurement, not a result of this programme.

## Key numbers

f1–f2: approximately three weeks before manual follow-up; approximately 9,500 updates in 67,000 duplicate-inclusive checks.

## Methods and limits

First cycle incomplete for End Users. Self-report, nonunique counts and tool false positives; no incident-remediation measurement.
