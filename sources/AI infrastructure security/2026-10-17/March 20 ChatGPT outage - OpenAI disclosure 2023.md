---
type: "source"
kind: "post"
title: "March 20 ChatGPT outage: Here’s what happened"
author: ["OpenAI"]
issued: "2023-03-24"
publisher: "OpenAI"
link: "https://openai.com/index/march-20-chatgpt-outage/"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# March 20 ChatGPT outage: Here’s what happened

**Provenance.** Original developer post, read completely in the browser. Canonical and legacy-blog helper downloads returned HTTP 403; no full text made. No DOI/arXiv shown. See [[ChatGPT Web Interface Incident - OpenAI March 2023]] for the earlier public outage record.

**Who is behind it.** OpenAI investigates its own failure; affected-user counts and closure claims lack an independent audit here.

## Facts

- Occurrence: March 20, 2023, 01:00 Pacific server change increased cancellations: “At 1 a.m. Pacific time” (Technical details). Original account, March 24. ^f1
- Exposure involved chat titles, possibly a first message, and payment details potentially visible for “1.2%” of Plus subscribers active 01:00–10:00 Pacific; denominator is active subscribers, not all users. “Full credit card numbers were not exposed” (opening). Names, email/billing addresses, card type, last four digits and expiry were potentially visible. Original, March 24. ^f2
- Discovery: “Upon deeper investigation” identified payment exposure; first detector/time unspecified. Detailed disclosure March 24, four calendar days later; notifications already sent (opening). ^f3
- Fix: “Added redundant checks” plus patched redis-py, log review and improved logging/cluster robustness (Actions). Original, March 24; no timed independent retest. ^f4

## Views

- OpenAI estimates actual disclosure was rare; no confirmed-recipient count. ^v1

## Summary

A cancelled asynchronous Redis request could leave another user’s cached response on a reused connection. This was cross-user data exposure; no corporate intrusion or weight access is reported.

## Key numbers

- 1.2%; nine-hour window (f2).

## Methods and limits

First-party reconstruction; exact discovery and containment times absent.
