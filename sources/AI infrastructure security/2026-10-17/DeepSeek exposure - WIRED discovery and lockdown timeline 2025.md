---
type: "source"
kind: "article"
title: "Exposed DeepSeek Database Revealed Chat Prompts and Internal Data"
author: ["Newman, Lily Hay","Burgess, Matt"]
issued: "2025-01-29"
publisher: "WIRED"
link: "https://www.wired.com/story/exposed-deepseek-database-revealed-chat-prompts-and-internal-data/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Exposed DeepSeek Database Revealed Chat Prompts and Internal Data

**Provenance.** Complete article body and bylines read in fetched publisher text. Original reporting based on interviews with the discoverers, complementing [[DeepSeek unauthenticated log database exposure (Wiz 2025)]]. Page timestamp January 29, 2025, 4:34 PM; timezone unlabelled. No identifier shown. No full text: publisher footer says “may not be reproduced, distributed, transmitted, cached or otherwise used” without prior written permission.

**Who is behind it.** Newman and Burgess are WIRED security/privacy reporters. Sources include Wiz’s CTO Ami Luttwak and research head Nir Ohfeld, who work for a security vendor, plus independent exposed-database researcher Jeremiah Fowler. DeepSeek had not answered the outlet.

## Facts

- Discovery notification was sent Wednesday, January 29, 2025; researchers tried multiple company contacts and had not received a reply. Lockdown followed “within a half hour” (paragraph beginning DeepSeek is a relatively new company). Original interviews reported January 29; this is notification-to-inaccessibility, not exposure duration or a documented DeepSeek response time. ^f1
- Researchers could see prompt logs and authentication tokens but did minimal validation. The outlet says “It is unclear” whether others accessed/downloaded data (same paragraph); no demonstrated malicious theft or weight recovery. Original interviews, January 29. ^f2

## Views

- Ohfeld characterizes finding the database as trivial; Fowler infers others could have found it quickly. Those opinions do not establish prior attackers. ^v1

## Summary

This adds a relative closure interval to Wiz’s technical account. It does not date the exposed configuration’s beginning. Wiz’s January 6 log timestamp cannot establish that beginning. Inaccessibility also does not establish credential rotation or absence of prior copying.

## Key numbers

- Approximately 30 minutes from attempted notification to inaccessible database (f1).

## Methods and limits

Interviews with discoverers; no independent database test by this lane.
