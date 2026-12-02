---
type: "source"
kind: "post"
title: "What to know about a recent Mixpanel security incident"
author: ["OpenAI"]
issued: "2025-11-26"
publisher: "OpenAI"
link: "https://openai.com/index/mixpanel-incident/"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# What to know about a recent Mixpanel security incident

**Provenance.** Complete current developer notice/FAQ read in browser, including December 19 clarification. Helper routes returned HTTP 403; full text wanted. No identifier shown.

**Who is behind it.** OpenAI’s victim-side account; depends partly on Mixpanel’s investigation.

## Facts

- Discovery: “On November 9, 2025” Mixpanel became aware of unauthorized access/dataset export (What happened). Occurrence onset unspecified. OpenAI’s initial notification date is unstated; dataset supplied November 25. Original notice, November 26. ^f1
- Exported analytics included names/emails, coarse location, browser/OS, referrers and organization/user IDs; “not a breach of OpenAI’s systems” (opening). Chat/API content, usage, credentials, keys and payment information reportedly unaffected. Original, current notice. ^f2
- Public notice November 26: 17 calendar days after stated awareness, one after dataset receipt. December 19 clarification includes some ChatGPT help-ticket/platform users; they “were identified and notified” during original outreach (clarification). Original; notification completion timestamp unspecified. ^f3
- OpenAI “terminated its use of Mixpanel” and expanded vendor reviews/requirements (Our response); completion dates unprovided. Original, current notice. ^f4

## Views

- OpenAI warns exported identity metadata enables phishing. ^v1

## Summary

A supplier analytics export, with bounded downstream scope. [[Mixpanel smishing incident - Vendor statement 2025]] dates detection November 8; these statements use different dates and descriptions.

## Key numbers

- November 9→26: 17 calendar days, calculated (f1/f3).

## Methods and limits

No exact intrusion onset, first-notification date or customer count.
