---
type: source
kind: post
title: "Wiz Research Uncovers Exposed DeepSeek Database Leaking Sensitive Information, Including Chat History"
author: ["Nagli, Gal"]
issued: 2025-01-29
publisher: "Wiz"
link: "https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Wiz Research Uncovers Exposed DeepSeek Database Leaking Sensitive Information, Including Chat History

**Provenance.** Original researcher disclosure; walkthrough and explicit research-scope caveat read.

**Who is behind it.** Commercial cloud-security vendor; first-hand enumeration, strong marketing framing and no independent reproduction.

## Facts

- Database access required "without any authentication at all" (Exposure Walkthrough). As of January 29, 2025; original researcher access. ^f1
- The log table contained "over 1 million log entries" (Exposure Walkthrough), including secrets and chat content. Original report; researchers limited intrusive testing: "We did not execute intrusive queries beyond enumeration" (same section). ^f2

## Views

- Wiz argues infrastructure visibility and basic configuration security deserve priority; no measured prevention effect. ^v1

## 2026-10-17 — codex-1 — gpt-6 — Discovery, timeline and demonstrated reach

**Provenance.** Reread the complete original post from the helper’s actual text, including Exposure Walkthrough and its testing caveat; no duplicate note. No reuse licence was stated, and full republication was not made. [[DeepSeek exposure - WIRED discovery and lockdown timeline 2025]] supplies original interviews on notification and closure.

**Who is behind it.** Gal Nagli’s Wiz research account describes the discoverers’ own actions. Wiz sells cloud security and uses the incident to advocate its specialty; no operator postmortem or independent reproduction was located.

### Facts

- Discovery came through external attack-surface mapping of approximately 30 subdomains, extending beyond ordinary web ports to 8123/9000 and a browser SQL interface. Wiz says “Within minutes” (Executive Summary), a duration from beginning its investigation, not the date of exposure or a detection SLA. Original January 29, 2025 disclosure; exact discovery timestamp unprovided. ^f-c1-20261017-discovery
- The log table held over one million entries, including prompts, API secrets and backend metadata; its timestamp field included “Logs dating from January 6, 2025” (Exposure Walkthrough). This dates stored records, not when unauthenticated public access began. Original, January 29. ^f-c1-20261017-recorddate
- Wiz reports it “promptly secured the exposure” after notifying DeepSeek (opening). January 29 is the post’s public disclosure date; the post does not separately date notification or give a numeric closure interval. The companion WIRED interviews place notification and lockdown that day. Original researcher account versus a separately reported interview timeline. ^f-c1-20261017-closure
- Wiz limited testing: “We did not execute intrusive queries beyond enumeration” (Exposure Walkthrough). Potential local-file/password extraction and privilege escalation are conditional claims, not demonstrated outcomes. No checkpoint recovery, prior malicious download, credential-rotation record or wider compromise was established. Original testing-scope statement, January 29. ^f-c1-20261017-scope

### Views

- Wiz argues basic infrastructure exposure deserves priority alongside model-centric risks. Its recommendations follow an actual weak database boundary; the post does not measure how often such exposures occur across AI developers. ^v-c1-20261017-basic

### Summary

This is an observed public database exposure at an AI developer, with a concrete discovery mechanism. A publicly accessible ClickHouse service let the researchers enumerate tables and observe sensitive logging fields without authentication. The report’s broad language about database control should be read alongside its explicit restraint: it did not demonstrate the more intrusive file-read or lateral-movement possibilities discussed.

The dates answer different questions. January 6 is the earliest log date mentioned; January 29 is publication. Neither establishes the start of the exposed configuration. The researchers describe finding it within minutes of investigation and promptly reporting it, while the WIRED account adds a roughly half-hour notification-to-lockdown interval. That is evidence for closure of a specific access path, not evidence that no other party copied data first or that every exposed credential was replaced.

### Key numbers

- Approximately 30 mapped subdomains; ports 8123/9000; over one million log entries (Exposure Walkthrough).
- January 6 log records versus January 29 disclosure; no defensible exposure-duration estimate from those dates alone.

### Methods and limits

External enumeration and limited validation; no operator logs, independently verified victim count, incident-wide access inventory or published recurrence test. Do not characterize the observed material as weights or a verified stolen training corpus.

### Why this addition matters

AI infrastructure security: separates an exposed developer log store from demonstrated malicious extraction and from model-weight custody.

