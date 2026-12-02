---
type: source
kind: post
title: "BMC&C: Redfish Alert 3"
author: ["Asadoorian, Paul","Babkin, Vlad"]
issued: 2025-03-18
publisher: "Eclypsium"
link: "https://eclypsium.com/blog/ami-megarac-vulnerabilities-bmc-part-3/"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# BMC&C: Redfish Alert 3

**Provenance.** Original discoverer disclosure, found through the assigned CVE. Read the technical analysis, demonstrations, remediation and exploitation sections. The page now includes a June 25, 2025 KEV update; its original publication date is March 18, distinct from AMI's March 11 advisory. Full text not reproduced: copyrighted publisher text (footer: "© Eclypsium, Inc."); no open reuse licence was found.

**Who is behind it.** Eclypsium researchers sell firmware-security monitoring. Their account-creation demonstration is direct research; fleet-wide destruction and physical-damage scenarios are impact assessments, not reported incidents. No research funding is stated.

## Facts

- On the tested Cray XD670 build 1.17, the researchers demonstrated unauthenticated administrator-account creation: "account creation through Redfish becomes possible" (Vulnerability Details). As of March 18, 2025; original experiment. ^f1

- The original exploitation section said "no known exploits are being observed in the wild" (Exploitation). As of March 18, 2025; discoverer knowledge statement, superseded by the separately dated June CISA record. ^f2

- Upstream fixes were available to OEMs: "AMI has released patches" (Remediation & Detection). As of March 18, 2025; researcher report of vendor action, not a dated OEM shipment or customer-installation record. ^f3

- Its Shodan search found "roughly 1,000 exposed instances" (BMC&C Vulnerabilities – Part 3). As of the March 18 publication; exact scan day unstated. Original exposure estimate, not confirmed vulnerable or compromised servers. ^f4

## Views

- Eclypsium assesses that Redfish compromise can enable destructive firmware changes and lateral movement on shared management segments. It recommends isolating management interfaces, updating firmware and inspecting firmware integrity; no quantitative effectiveness or fleet-compromise measurement is supplied. ^v1

## Summary

The disclosure explains how remote requests could be mistaken for trusted host-interface traffic, bypassing Redfish authentication. It confirms affected HPE and Asus firmware with different levels of testing and mentions an ASRockRack image examined only statically. Administrator-account creation establishes a management-plane takeover on the tested setup. AMI patch delivery, subsequent OEM integration, device downtime and operator installation remain separate steps. The unchanged original no-exploitation paragraph must be read with the later KEV update.

## Key numbers

- About 1,000 Shodan-visible instances, scan day unstated (BMC&C Vulnerabilities – Part 3). HPE testing included physical and emulated builds; these are not a fleet sample.

## Methods and limits

Reverse engineering and laboratory/emulation results. Does not establish the number of vulnerable deployments, a named victim, stolen model weights or an actual destructive campaign. Related primary records: [[AMI-SA-2025003 - MegaRAC fix versions and disclosure dates]] and [[CISA June 2025 KEV addition - MegaRAC CVE-2024-54085]].
