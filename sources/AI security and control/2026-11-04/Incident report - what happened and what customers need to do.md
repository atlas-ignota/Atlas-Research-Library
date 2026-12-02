---
type: "source"
kind: "webpage"
title: "Incident report: what happened and what customers need to do"
author: ["Chainstack"]
issued: "2026-11-03"
publisher: "Chainstack"
link: "https://chainstack.com/security-incident-nov-2026/"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Provider credential incidents and residual access"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Incident report: what happened and what customers need to do

**Provenance.** Imported from dot escher 2026-11-04/Incident report - what happened and what customers need to do.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://chainstack.com/security-incident-nov-2026/).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "November 2, 2026: We finalized the investigation and closed the incident" (Timeline). Separate entries give development access October 26, production access October 29, and detection/access restriction October 31. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Current endpoints keep working until customers complete the rotation" (What we ask customers to do). Customers are asked to change passwords, rotate node credentials and regenerate platform API keys if used. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Its AI-campaign attribution remains an attributed assessment. ^v1

## Summary

Chainstack reports access to development on October 26, parts of production on October 29, detection and access-path restriction on October 31, and investigation closure on November 2. It treats node credentials as exposed even though it lacks evidence they were read, and requests customer rotation. Current endpoints continue working until customers rotate, deliberately allowing a transition without downtime. Thus its incident closure is a provider investigation milestone rather than evidence that all exposed customer credentials have become unusable. The account is the affected operator's own report and supplies no complete rotation coverage or residual-access retest. Its AI-campaign attribution remains an attributed assessment.

## Methods and limits

Selected passages; no reproduction or independent operational validation.
