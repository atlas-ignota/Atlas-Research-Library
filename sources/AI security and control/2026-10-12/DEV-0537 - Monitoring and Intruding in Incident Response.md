---
type: "source"
kind: "post"
title: "DEV-0537 criminal actor targeting organizations for data exfiltration and destruction"
author: ["Microsoft Threat Intelligence","Microsoft Defender Experts Cybersecurity Incident Response"]
issued: "2022-03-22"
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2022/03/22/dev-0537-criminal-actor-targeting-organizations-for-data-exfiltration-and-destruction/"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DEV-0537 criminal actor targeting organizations for data exfiltration and destruction

**Provenance.** Microsoft threat/response investigation account, found through response-call searches. Main lane read reconnaissance, destructive actions, Microsoft impact and operational-security recommendations. April 2023 update renames DEV-0537 Strawberry Tempest; LAPSUS$ is the earlier alias.

**Who is behind it.** Microsoft investigators have direct customer-response experience; Microsoft also reports its own breach and markets defensive products. Anonymous victims and no observation denominator.

## Facts

- Microsoft observed attackers "joining incident response bridges" after destructive actions (Exfiltration, destruction, and extortion; March 2022). Original operational observation, not merely a hypothetical technique. ^f1
- Privileged tenant compromise included a "mail transport rule to send all mail" to an attacker account and removal of other administrators (same section; March 2022). Original observation; not established for every victim. ^f2

## Views

- Microsoft recommends monitoring attendance, visual/audio verification and an out-of-band plan "usable for multiple days" with restricted documentation (Establish operational security processes; March 2022). Recommendations; adoption/effectiveness unmeasured. ^v1

## Summary

The report links destructive action to intrusion into the resulting response bridges. It also describes tenant-wide mail copying and administrator lockout. Microsoft's own disclosed incident involved one compromised account and remediation; the report does not assign every group tactic to that specific incident.

**Library inference.** The response channel should be treated as part of the incident's attack surface. An intruder can learn what responders know, what they intend to disable and when they intend to act. A response plan that assumes its discussion is confidential can therefore disclose the plan before execution. Bridge access also creates an opportunity to inject instructions, but observation of attendance alone does not prove that responders followed deceptive instructions.

A useful evaluation would distinguish access to a meeting invitation, successful admission to the bridge, comprehension of the response plan and a resulting change in attacker behavior. Each is a different outcome. The same distinction applies to mail forwarding: broad access creates an opportunity, while actually reading a particular message requires further evidence.

This source supports an existence claim about human intruders. Its qualitative observations cannot establish a population frequency or an AI capability forecast. The recommendations offer design candidates for a response exercise; they do not demonstrate that visual or audible recognition withstands synthetic impersonation.

## Key numbers

- One Microsoft account disclosed in Actor actions targeting Microsoft; not a count of infiltrated response calls.
- Multiple-day alternate communication is a design requirement in ^v1, not measured endurance.

## Methods and limits

Operational observations without published case sampling, call transcripts or before/after outcome comparisons. Do not add its group-level claims to government aliases as independent incident counts.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [https://www.microsoft.com/en-us/security/blog/2022/03/22/dev-0537-criminal-actor-targeting-organizations-for-data-exfiltration-and-destruction/](https://www.microsoft.com/en-us/security/blog/2022/03/22/dev-0537-criminal-actor-targeting-organizations-for-data-exfiltration-and-destruction/). The library does not contain a new complete reproduction from this pass.
