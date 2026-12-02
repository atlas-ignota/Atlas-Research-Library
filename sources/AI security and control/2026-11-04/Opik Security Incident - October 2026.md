---
type: "source"
kind: "webpage"
title: "Opik Security Incident: October 2026"
author: ["Lahav, Nimrod"]
issued: "2026-10-27"
publisher: "Comet"
link: "https://www.comet.com/site/blog/security-incident-october-2026/"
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

# Opik Security Incident: October 2026

**Provenance.** Imported from dot escher 2026-11-04/Opik Security Incident - October 2026.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://www.comet.com/site/blog/security-incident-october-2026/).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "We revoked all 29 exposed keys" (Steps taken). Provider alert Oct26; blocked functionality same morning, fix, account removal, internal credential rotation;~2h service outage. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "permission to edit AI provider settings" (What you should do now). Previous open-source releases share flaw; self-hosted exploit requires invited account with this permission; provider-address changes now require key reentry/destination restrictions. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These are concrete first-party remediation claims, without published independent retests or proof that revocation fully closed all access. ^v1

## Summary

Comet reports that an inactive account's key accessed its test workspaces, where a provider-settings flaw exposed twenty-nine internal OpenAI and Anthropic keys. Its account says an AI provider alerted it on October26, after which it blocked the functionality, deployed a fix, revoked keys and removed the inactive account. Service was unavailable for about two hours during repair. The new behavior requires key reentry when a provider address changes and restricts request destinations. The source also acknowledges the flaw in earlier open-source releases, subject to settings-edit permission. These are concrete first-party remediation claims, without published independent retests or proof that revocation fully closed all access.

## Methods and limits

Comet CTO self-report; no independent forensics/retest, fixed-version identity or attacker-autonomy evidence.
