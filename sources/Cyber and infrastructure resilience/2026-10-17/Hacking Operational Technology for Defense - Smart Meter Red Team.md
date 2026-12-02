---
type: "source"
kind: "post"
title: "Hacking Operational Technology for Defense: Lessons Learned From OT Red Teaming Smart Meter Control Infrastructure"
author: ["Gupta, Shishir","Kapellmann Zafra, Daniel","Proska, Ken","Brubaker, Nathan"]
issued: "2021-04-13"
publisher: "Mandiant / Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/threat-intelligence/hacking-operational-technology-for-defense-lessons-learned"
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

# Hacking Operational Technology for Defense: Lessons Learned From OT Red Teaming Smart Meter Control Infrastructure

**Provenance.** Read the complete primary Mandiant account, now hosted on Google Cloud, found by following incident-search coverage to the original FireEye/Mandiant disclosure. The original crosspost and current hosting are versions of one work, not separate assessments. The client is anonymous; secondary coverage is not substituted for missing primary telemetry.

**Who is behind it.** Four Mandiant practitioners report their own authorized red-team engagement and use it to promote defensive consulting expertise. Original participant account, but no named utility, independent confirmation, full report, event date, meter fleet count or electrical telemetry is disclosed.

## Facts

- The exercise objective concerned a “state-wide smart grid environment” reachable from an Internet-origin exercise (opening case-study description). As of the 2021 publication; original authorized assessment scope, **not** a count or proof of fleet-wide switch reachability. ^f1
- After obtaining high-privilege OT credentials, the team reports logging into a meter-control HMI and being able to “issue a disconnect command for a target endpoint meter” (Propagating to the OT Network). As of 2021; original participant account. The primary article does not supply a measured physical switch-state trace, disconnected MW, simultaneous fleet command or hostile outage. ^f2
- The account describes an alternate management route through a “patch management server” across enterprise/DMZ/OT boundaries despite stronger controls on the normal access path (Propagating to the OT Network). As of 2021; original engagement finding at an unnamed client, not a claim about all utilities. ^f3

## Views

- Mandiant recommends detecting enterprise reconnaissance and protecting intermediary systems and credentials before adversaries reach OT. The reasoning is that information gathered outside OT enabled later access; recommendations derive from this engagement and the firm's experience, without a representative prevalence estimate. ^v1

## Summary

This is a published practical assessment connecting an external foothold to metering command authority. The red team progressed through enterprise access and management infrastructure into OT, then used privileged credentials to access the meter-control interface. Its final reported action is a disconnect command to one target meter. That is narrower and more useful than treating a statewide project description as evidence that all meters were switched or could be switched together.

The account highlights architecture and identity paths that ordinary network diagrams may obscure. It also illustrates why the party authorized to issue a meter action may be an application/HMI user operating with inherited domain privileges, rather than someone interacting directly with radio protocols. The disclosed report does not show the deployed command-rate settings or whether separate meter-side protections would limit a mass action.

## Key numbers

- One targeted endpoint command is described. No affected fleet count, command latency, load-loss measurement or restoration duration is given.

## Methods and limits

- Authorized consultant red team, not an uncontrolled incident; anonymous environment and selective disclosure. A command issued through an HMI is not by itself a measured power-system consequence.
- Do not combine the existing Hansen deployment's million-meter count with this different anonymous client's assessment.
