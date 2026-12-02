---
type: "source"
kind: "post"
title: "Status Update: Encryption at Yahoo"
author: ["Stamos, Alex"]
issued: "2014-04-02"
publisher: "Yahoo"
link: "https://yahoo.tumblr.com/post/81529518520/status-update-encryption-at-yahoo"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Status Update: Encryption at Yahoo

**Provenance.** Read the complete original public post through https://yahoo.tumblr.com/api/read/json?id=81529518520 after the ordinary page/helper text proved truncated. API publication time verifies April 2. The post links the November commitment.

**Who is behind it.** Yahoo's Chief Information Security Officer, recently hired, reporting his own company's rollout; no external audit.

## Facts
- Yahoo states: "Traffic moving between Yahoo data centers is fully encrypted as of March 31." (first progress bullet). Published April 2, 2014, claiming completion March 31, 2014; original operator assertion. ^f1
- It separately describes January default Mail HTTPS and March server-to-provider SMTP-TLS support (second bullet). April 2, 2014 retrospective account; original, with the latter explicitly conditional on recipient-provider support: "providers that support the SMTPTLS standard". ^f2

## Views
- Stamos treats platform-wide default encryption and partner coordination as continuing work, not a finished overall security programme (closing paragraphs); no numerical confidence. ^v1

## Summary
This supplies the completion date for the November inter-site pledge. It does not identify a link-layer protocol, publish a route inventory or show a key-custody design. Public-property HTTPS and Messenger work have different statuses; their remaining work does not negate the specific inter-data-centre completion claim.

## Key numbers
- Claimed inter-site completion March 31; announcement April 2 (f1).

## Methods and limits
Company self-report. API retrieval is essential because the current HTML's articleBody ends with an ellipsis before the progress bullets.
