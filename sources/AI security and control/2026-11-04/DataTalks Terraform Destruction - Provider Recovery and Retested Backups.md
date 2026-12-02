---
type: "source"
kind: "webpage"
title: "How I Dropped Our Production Database and Now Pay 10% More for AWS"
author: ["Grigorev, Alexey"]
issued: "2026-03-06"
publisher: "AI Shipping Labs"
link: "https://aishippingblog.com/p/how-i-dropped-our-production-database"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Application recovery, backup access and failure recurrence", "Application recovery testing and backup integrity"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How I Dropped Our Production Database and Now Pay 10% More for AWS

**Provenance.** Imported from dot escher 2026-11-04/DataTalks Terraform Destruction - Provider Recovery and Retested Backups.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://aishippingblog.com/p/how-i-dropped-our-production-database).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "No automatic execution. No file writes." (Restoring the Database). Author says all permissions disabled and future Terraform plans reviewed manually. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "one recently restored replica is available" (Daily Restore Test with Lambda and Step Functions). Nightly automated backup restored at ~3AM, 20–30min creation, read query, stop replica, delete preceding day's copy. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The author explicitly notes that CLI users can remove deletion protections. ^v1

## Summary

Grigorev describes an incident in which an AI-assisted Terraform cleanup destroyed production infrastructure and a later AWS-supported recovery. In the read passages, he reports a restored courses_answer table with 1,943,200 rows and visible homework, then changes to permissions, manual plan review and independent backups. His new nightly process restores the regular backup to a replica, executes a simple database read and retains the stopped instance after success. This provides an operationally concrete reported check, but a read-query success is narrower than a complete integrity audit, and no series of daily results is published. The author explicitly notes that CLI users can remove deletion protections.

## Methods and limits

First-person operator report, no underlying AWS logs, database integrity or longitudinal restore reliability independently verified.
