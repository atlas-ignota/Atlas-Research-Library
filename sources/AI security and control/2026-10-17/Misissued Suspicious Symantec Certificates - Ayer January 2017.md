---
type: "source"
kind: "webpage"
title: "Misissued/Suspicious Symantec Certificates"
author: ["Ayer, Andrew"]
issued: "2017-01-19"
publisher: "Mozilla dev-security-policy / The Mail Archive"
link: "https://www.mail-archive.com/dev-security-policy@lists.mozilla.org/msg05455.html"
accessed: "2026-10-17"
tier: 3
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Misissued/Suspicious Symantec Certificates

**Provenance.** Original outside report that the 2017 Chrome distrust plan identifies as its trigger. Read the public mailing-list crosspost, including linked certificate identifiers and the distinction between confirmed and suspected cases.

**Who is behind it.** Ayer is an outside PKI researcher reporting to the public root-programme community. The message uses certificate evidence and domain-owner confirmation, while explicitly labelling further inferences as suspicion. No funding stated.

## Facts

- Four listed example.com certificates were issued 2016-07-14; Ayer reports confirming with ICANN that it "did not authorize these certificates" (§I). Original research report, published 2017-01-19; domain-owner confirmation is relayed rather than independently rechecked here. ^f1
- Ayer says, "These certificates were already revoked at the time I found them" (§I). Discovery, issuance and revocation are separate endpoints; this report does not time the revocation. ^f2

## Views

- Additional November/October 2016 certificates are described as ones Ayer "strongly suspect" were misissued (§II), citing bogus subject fields and shared infrastructure. He says he had not confirmed with those domain owners. They must not be counted as confirmed cases. ^v1
