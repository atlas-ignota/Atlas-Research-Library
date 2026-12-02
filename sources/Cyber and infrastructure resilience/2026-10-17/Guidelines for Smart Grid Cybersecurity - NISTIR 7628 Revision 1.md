---
type: "source"
kind: "report"
title: "Guidelines for smart grid cybersecurity"
author: ["The Smart Grid Interoperability Panel–Smart Grid Cybersecurity Committee"]
issued: "2014-09"
publisher: "National Institute of Standards and Technology"
link: "https://doi.org/10.6028/NIST.IR.7628r1"
doi: "10.6028/nist.ir.7628r1"
report-number: "NISTIR 7628 Revision 1"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guidelines for smart grid cybersecurity

**Provenance.** Read relevant sections of the official [three-volume revision](https://nvlpubs.nist.gov/nistpubs/ir/2014/NIST.IR.7628r1.pdf): interface threats, meter-command use case and AMI authentication discussion. DOI helper confirms the work. This is a targeted reading, not a claim to have reviewed all three volumes. Found by searching the original NIST AMI architecture. Guidelines for Smart Grid Cybersecurity - NISTIR 7628 Revision 1 - Full text

**Who is behind it.** NIST publication by the Smart Grid Interoperability Panel's Smart Grid Cybersecurity Committee. Multi-stakeholder technical guidance carries standards-development authority, but is not a utility implementation audit or field demonstration. Its use cases illustrate architecture and security requirements.

## Facts

- NIST explicitly identifies the supply-control consequence: “Remote disconnect could cause unauthorized outages.” (Vol.1 §2.3.9, printed p.52; physical PDF p.64). As of September 2014; original threat identification, not a documented outage count. ^f1
- The operational-command use case routes a utility request through Meter Reading and Control to the AMI head-end, then the meter; “the meter evaluates the command as to whether it is permitted” (Vol.2, Privacy Use Case 2, printed p.79; PDF p.375). As of 2014; original illustrative workflow. HES checks current conditions first, and results return through HES/MRC. ^f2
- The AMI discussion treats mutual meter/head-end authentication as protection against impersonated “control commands” and firmware delivery (Vol.3 §7.2.2, p.35; PDF p.516). As of 2014; original guidance, not evidence that a particular deployment implements it. ^f3

## Views

- NIST recommends binding authentication to access control, enforcing controls at mesh nodes and protecting end-to-end meter/head-end communications (Vol.3 §7.2.2). The rationale is to stop unauthorized actors from gaining network and control privileges; bandwidth, connectivity and field access constrain implementation. No measured national adoption or residual-risk estimate accompanies these recommendations. ^v1

## Summary

The report provides a source-grounded way to describe who can request and execute a meter command. A utility business or operational process identifies the customer meter through Meter Reading and Control; the head-end evaluates conditions and communicates with the endpoint; the meter independently checks whether the command is permitted. The example includes refusing reconnection during a rolling blackout. This is a chain of policy and authorization decisions rather than proof that any holder of meter data can operate a service relay.

The report separately recognizes remote disconnect as an outage hazard and discusses authentication and access control for AMI networks and endpoints. These sections establish what a security architecture is intended to check. They cannot establish the permissions of a current operator account, vendor support account, compromised application or fleet-wide credential. Nor do they count installed or enabled switches or measure how quickly a head-end can deliver a large batch.

## Key numbers

- No national remote-disconnect population, per-head-end reachable fleet, maximum permitted command rate or grid-impact result is taken from this report.

## Methods and limits

- Normative technical guidance and use cases, not empirical vulnerability prevalence. NIST's published final date is 25 September 2014; the helper records issuance at month resolution.
- Current product behavior and utility configuration need separate evidence. In particular, illustrative meter-side permission checks do not establish that the meter can reject a malicious but correctly authenticated fleet command.
