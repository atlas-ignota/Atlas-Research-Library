---
type: "source"
kind: "article"
title: "Preliminary Report: Oct 21st Security Incident"
author: ["Jacob Cooper","Angelo Saraceno"]
issued: "2026-10-22"
publisher: "Railway"
link: "https://blog.railway.com/p/preliminary-report-october-security-incident"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Provider credential incidents and residual access"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Preliminary Report: Oct 21st Security Incident

**Provenance.** Imported from dot escher 2026-11-04/Railway October Intrusion - Repeated Containment and Post-Ejection Rekeying.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://blog.railway.com/p/preliminary-report-october-security-incident).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Subsequent routes of access were identified. As a precaution, builds were halted again." (What happened, October21 00:22–03:08). An earlier exploit could no longer be reproduced; subsequent access routes emerged. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "rerolled them after validating that the intruder had been expropriated from the system." (Railway actions taken). Eviction and rotation are operator-reported; no independent persistence-test results were inspected. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Public details do not independently validate persistence elimination; AI attribution remains preliminary. ^v1

## Summary

Railway's preliminary incident report describes multiple containment rounds. It first confirmed an exploit no longer reproduced, then found other access paths and halted builds again. The company reports restrictions, rebuilt tooling, single-tenant builder rollout and key rotation repeated after the intruder was judged removed. Existing workloads stayed online while new builds were disrupted. By the October 26 update, services for existing users were restored but new signups remained paused. These are separate operator-reported milestones for exploit closure, eviction, rekeying and service restoration. Public details do not independently validate persistence elimination; AI attribution remains preliminary.

## Methods and limits

Timeline and FAQ disagree on vendor-notification time: 09:25 versus 09:35. No independent forensic report was read.
