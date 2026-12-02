---
type: "source"
kind: "article"
title: "Internet Archive breached again through stolen access tokens"
author: ["Abrams, Lawrence"]
issued: "2024-10-20"
publisher: "BleepingComputer"
link: "https://www.bleepingcomputer.com/news/security/internet-archive-breached-again-through-stolen-access-tokens/"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Internet Archive breached again through stolen access tokens

**Provenance.** Original technical incident reporting; full article text read from helper cache after following the Archive’s own statements. The reporter examined messages/headers and communicated with the claimed breacher through an intermediary.

**Who is behind it.** Abrams owns and edits BleepingComputer and works on malware/computer forensics. This is independent reporting, but important intrusion details are attacker-supplied claims rather than a published forensic report.

## Facts

- Abrams independently confirmed that a GitLab token had been "exposed since at least December 2022" (Exposed GitLab authentication tokens). As reported 20 October 2024; original reporter verification, not proof of that whole period being exploited. ^f1
- The new support emails "pass all DKIM, DMARC, and SPF authentication checks" (opening analysis). As of 20 October 2024; original header examination supports authorized helpdesk sending, not the attacker’s entire claimed access scope. ^f2

## Views

- The claimed attacker described a chain from GitLab access to source-code credentials, database theft and helpdesk access. Abrams reports this explanation but says no sample supported the 7 TB theft claim. The 800 K+ support-ticket access figure is also an attacker claim. ^v1

## Summary

A second visible misuse of the helpdesk complicates the restoration story: taking public services down did not by itself establish that all credentials had been revoked. The article’s most solid independent observations concern email authentication and a long-exposed token. Scope and motive remain less certain.

## Key numbers

- Token exposure confirmed back to December 2022; article published 20 October 2024(f1).

## Methods and limits

- No independently verified archival-content loss, fraction of backups compromised or recurring preservation cost.
- The article’s inconsistent account-count figure is not used.
