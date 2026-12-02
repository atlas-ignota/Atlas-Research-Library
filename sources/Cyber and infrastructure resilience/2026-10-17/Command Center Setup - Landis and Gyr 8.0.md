---
type: "source"
kind: "webpage"
title: "Command Center Setup — Command Center 8.0 RF Help"
author: ["Landis+Gyr"]
publisher: "Landis+Gyr"
link: "https://cc.commandcentermsp.com/help/CC8.0/RF/en/98-9108/Command_Center_Setup/Command_Center_Setup.htm"
report-number: "98-9108"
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

# Command Center Setup — Command Center 8.0 RF Help

**Provenance.** Read the vendor's public setup help sections for roles, endpoint commands, velocity checks and blackout windows. No publication date is stated in the retrieved page; generator-software dates are not used as issuance. Found while searching for actual head-end controls rather than generic AMI security advice.

**Who is behind it.** Landis+Gyr's own product documentation. Primary evidence of advertised configuration behavior, with vendor accuracy/marketing interests; not independent validation or evidence that utilities enable the controls.

## Facts

- Endpoint command authority is configured by role: “Select the check-box next to the Endpoint command to allow access for the user role to execute the command.” (User Access / Roles / RF Endpoint Command Permissions). As read 17 October 2026; original documentation for CC8.0. ^f1
- Separate remote-connect and remote-disconnect velocity settings specify average commands per second/minute and an option to halt issuance when a threshold is exceeded (Command Specific Settings / Velocity Checks). As read on that date; original documented capability. The remote-disconnect text makes halting conditional on selecting “Halt Process”, while email alerts are separately configurable. ^f2
- The remote-connect threshold text says a zero value disables threshold checking. Separate blackout windows can prohibit connect/disconnect commands, while “Display Warning Only” permits manual issuance (Velocity Checks / Black Out Window). As read on that date; original documented settings. The explicit zero-disable statement is for the connect setting; no unverified equivalent default is inferred for disconnect. ^f3

## Views

- The vendor presents these controls as a way to suspend unusually large batches until their impact is understood. That is intended product behavior; no independent evidence of successful real-fleet containment or universally safe values is given. ^v1

## Summary

This manual makes the head-end authority question concrete. A security administrator can assign endpoint-command permissions to user roles, and external authentication groups can be associated with those roles. An organization's identity system and role configuration therefore matter alongside the meter communications protocol.

The documented velocity controls distinguish two functions: identifying threshold exceedance and actually halting commands. For remote disconnect, the text expressly conditions halting on the Halt Process choice. Separate connect and disconnect blackout windows offer a scheduling control, but warning-only behavior permits manual issuance. These details establish available product features and configuration dependence, without revealing any utility's enabled settings, privileges, fleet partitioning or maximum synchronized load change.

## Key numbers

- No deployed switch population, one-head-end reachable count, recommended safe numeric threshold or utility adoption rate is given in the sections read.

## Methods and limits

- Selected vendor help sections only, undated and specific to version 8.0 RF. The existence of a setting is not evidence it is activated or resistant to a compromised administrator.
- Command rate and execution time are different: this page does not validate synchronization behavior, delayed queues or meter-side independent enforcement.
