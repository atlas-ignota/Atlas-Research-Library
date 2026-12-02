---
type: "source"
kind: "post"
title: "Someone Else Is Using Your AI"
author: ["Pradhan, Akshat"]
issued: "2026-09-03"
publisher: "Fortinet / FortiGuard Labs"
link: "https://www.fortinet.com/blog/threat-research/someone-else-is-using-your-ai"
accessed: "2026-11-04"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Someone Else Is Using Your AI

**Provenance.** Imported from dot escher 2026-11-04/Someone Else Is Using Your AI.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://www.fortinet.com/blog/threat-research/someone-else-is-using-your-ai).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "a leaked long-lived IAM access key with AdministratorAccess permissions" (TheCompromiseWeObserved). The actor created an identity, subscribed to models and incurred inference charges. Service-specific issuance is described as class-typical. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "It does not cover Bedrock's service-specific credentials" (FortinetProtections,rule13). Separate rule 2907 covers creation/reset; new-user rule 14 and posture policies require explicit enablement. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The account supplies no verified cessation or residual-access retest. ^v1

## Summary

Fortinet describes hosted-model abuse following leakage of an administrator-level AWS IAM key. The actor created another identity, subscribed to foundation models and invoked them at the victim's expense. The article distinguishes this observed chain from service-specific credential issuance described as typical of the broader attack class. Its product discussion also distinguishes ordinary access-key monitoring from the separate rule needed for Bedrock service-specific credentials, and notes that several posture/new-user rules require enablement. These are useful coverage distinctions, but vendor product claims are not measured detection efficacy. The account supplies no verified cessation or residual-access retest.

## Methods and limits

Selected primary text checked; no independent replication or operational validation.
