---
type: "source"
kind: "webpage"
title: "Security Incident Disclosure: manage.opsshield.com"
author: ["OPSSHIELD"]
issued: "2026-11-03"
publisher: "OPSSHIELD"
link: "https://opsshield.com/notice/security-incident-disclosure-servermanage.html"
accessed: "2026-11-04"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Provider credential incidents and residual access"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security Incident Disclosure: manage.opsshield.com

**Provenance.** Imported from dot escher 2026-11-04/OPSSHIELD - Update Cleanup and Downstream Credential Closure.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://opsshield.com/notice/security-incident-disclosure-servermanage.html).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Started re-issuing all cPGuard license private/public keys" (What we have done). Update/cloud keys were revoked, but license reissuance and rebuilding remained underway. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Our logs do not record the exact request that gave them access" (What we found,How they got in). Two possible entry points were patched; the reported malicious-update population was about 2,950 servers. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The account is provider-reported and supplies neither completed customer-rotation coverage nor an independent residual-access test. ^v1

## Summary

OPSSHIELD reports a compromised billing application leading to stolen update authority and a malicious cPGuard release. The public disclosure distinguishes completed revocation/cleanup from license-key reissuance and clean-image rebuilding still underway. Its logs did not capture the exact entry request, so two possible entry points were patched. About 2950 customer servers reportedly ran the malicious release, while customer credential replacement and removal of old trust keys remained necessary. These states cannot be combined into a completed downstream-eradication claim. The account is provider-reported and supplies neither completed customer-rotation coverage nor an independent residual-access test.

## Methods and limits

Only the current disclosure was checked. The earlier companion advisory's 32-file count and credential warning were not independently reread.
