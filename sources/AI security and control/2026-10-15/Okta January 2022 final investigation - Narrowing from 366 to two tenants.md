---
type: source
kind: post
title: "Okta Concludes its Investigation Into the January 2022 Compromise"
author: ["Bradbury, David"]
issued: 2022-04-20
publisher: "Okta"
link: "https://www.okta.com/en-ca/blog/company-and-culture/okta-concludes-its-investigation-into-the-january-2022-compromise/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Okta Concludes its Investigation Into the January 2022 Compromise

**Provenance.** Read the final operator account and its explanation of the earlier exposure set. Regional and old dated URLs are editions of this work.

**Who is behind it.** Okta's CSO; conclusions attributed to internal experts and an unnamed outside cybersecurity firm hired by Okta. Neither the firm nor its report is publicly identified here.

## Facts

- The final forensic report found control for "25 consecutive minutes" and access to "two active customer tenants" (opening findings). As of April 20, 2022; provider repeats its commissioned investigator, not a separately public forensic result. ^f1
- Okta says customers initially scoped as potentially impacted received their SuperUser logs and the final forensic report (Working with our customers: "We have shared logs"). Original distribution claim, same date; no record of customers independently validating the complete incident. ^f2
- Okta terminated Sykes/Sitel and announced direct management of third-party devices (Lessons learned: "terminated its relationship"). Original completed termination and prospective device-management policy, respectively, as of April 20, 2022. ^f3

## Views

- Bradbury attributes reduced uncertainty and faster future responses to direct device visibility (Lessons learned). Recommendation/forecast without measured effect. ^v1

## Summary

This is a downward revision of potential impact, 29 calendar days after March 22. The initial five-day window captured all Sitel access; the later investigation attributed a much smaller period to the attacker. Other Slack/Jira viewing remained in the final account, so two is specifically the number of active customer tenants accessed through SuperUser. It is not a count of every exposed organization or data object.

## Key numbers

- 366 potential tenants in the earlier scope; two active tenants and 25 minutes in the final attribution (^f1).

## Methods and limits

Operator-funded forensics; external to Okta's staff but not independent public replication. The public account supplies no exact date on which investigators first reached the narrower conclusion.
