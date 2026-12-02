---
type: source
kind: report
title: "ControlLogix EtherNet/IP Module"
author: ["Rockwell Automation"]
issued: 2012-04
publisher: "Rockwell Automation"
link: "https://literature.rockwellautomation.com/idc/groups/literature/documents/rn/1756-rn674_-en-p.pdf"
accessed: 2026-10-15
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "1756-RN674F-EN-P"
status: unreviewed
standing: noncanonical
---

# ControlLogix EtherNet/IP Module: signed firmware

## Provenance
April 2012 release notes, despite the unversioned URL. Read p. 3, Enhancements with Revision 5.028, for 1756-EN2T/EN2F/EN2TXT modules.

## Who is behind it
Manufacturer release documentation; strong evidence for supported product behavior, no deployment census or independent attack testing.

## Facts
- Revision 5.028 adds a "Digitally signed firmware option". After upgrade, unsigned updates are rejected (p. 3). As of April 2012; original release documentation. ^f1
- For backward compatibility, "modules ship with unsigned firmware installed" and must be upgraded to activate the protection (p. 3). As of April 2012; original. ^f2

## Views
- Library reading: support for signing and a secure shipping default are different. The feature predates the CRA/CISA pledge by twelve years and supplies no evidence of their effect. ^v1
