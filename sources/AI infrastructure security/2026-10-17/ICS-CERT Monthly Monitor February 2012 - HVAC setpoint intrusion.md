---
type: "source"
kind: "report"
title: "ICS-CERT Monthly Monitor — February 2012"
author: ["Industrial Control Systems Cyber Emergency Response Team"]
issued: "2012"
publisher: "United States Department of Homeland Security"
link: "https://www.cisa.gov/sites/default/files/Monitors/ICS-CERT_Monitor_Feb2012.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ICS-CERT Monthly Monitor — February 2012

**Provenance.** Original government incident account, p.1 Government Facilities Sector, read while tracing a later ICS-CERT retrospective. The February 2012 issue describes a January incident. Only the relevant p.1 incident and immediate recommendations support this note; unrelated sections are not summarized.

**Who is behind it.** DHS ICS-CERT, which contacted the facility and analyzed provided telemetry/access logs. Stronger than a media retelling, but victim and intruder are unnamed and the underlying forensic records are not public. The facility is not identified as a data centre.

## Facts

- In January 2012, ICS-CERT responded to an intrusion into a state-government building energy-management system controlling heating/cooling (p.1). Staff found unauthorized settings and “unusually warm temperatures in the facility”. As of February 2012; original government response account. ^f1
- ICS-CERT analyzed telemetry/access logs and confirmed “temperature set points had been changed by an unauthorized user” through the internet-accessible interface (p.1). As of February 2012; original forensic conclusion, not merely a vulnerability scan. Password-protected remote login had not prevented access. ^f2
- Staff restored normal settings, preserved logs and changed configuration to “remove the Internet accessibility” (p.1). As of February 2012; original response account. No outage, destroyed equipment, injuries or permanent damage are reported. ^f3

## Views

- ICS-CERT recommends auditing actual internet accessibility even when owners believe controls are isolated, because unrecognized exposed devices recur in its work (p.1). No quantified rate or intervention trial is supplied. ^v1

## Summary

This is a documented unauthorized physical-environment manipulation rather than a lab exploit or an internet-exposure count. Building personnel noticed abnormal heat, reset energy-management settings and removed public access. ICS-CERT linked open-source postings to the facility, contacted its staff, and examined the available telemetry and access logs. That examination confirmed unauthorized changes to temperature setpoints through a password-protected but internet-accessible interface.

The case supplies an observed chain from remote access to control changes to altered temperature. Its physical endpoint is unusual warmth. It does not establish equipment destruction, loss of service or a data-centre victim. The unnamed actor, access method, affected product, temperature magnitude and dwell time are not given in this original account. A later January–March 2013 Monitor identifies the state EMS as Niagara and repeats the incident, but that retrospective is not a second independent attack. The original record is the appropriate anchor for the confirmed setpoint manipulation.

## Key numbers

- January 2012 incident, February 2012 issue; no temperature, duration or damage count provided.

## Methods and limits

- Agency analysis of victim-provided telemetry/access logs, unavailable for public replication.
- Government building, not established as a datacentre; observed warmth should not become a shutdown or destruction claim.
