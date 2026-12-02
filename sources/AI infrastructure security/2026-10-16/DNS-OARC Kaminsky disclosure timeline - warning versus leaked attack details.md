---
type: "source"
kind: "webpage"
title: "Information about CERT VU #800113"
author: ["DNS-OARC"]
publisher: "DNS-OARC"
link: "https://www.dns-oarc.net/node/107"
tier: 3
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Information about CERT VU #800113

**Provenance.** Read the practitioner resource page and followed its CERT.at measurement lead. The linked Sid Faber measurement URL now resolves to an unrelated Zonemaster tool page; no Sid dataset was treated as read. Page provides historical event dates but no publication date.

**Who is behind it.** DNS-OARC is a DNS operations/research community. The page compiles a timeline and links tools and primary measurement reports; it is not itself a patch-deployment study.

## Facts
- The chronology places coordinated advisories and patches on July 8, 2008, with "Attack details are to be kept secret until August 6th" (Timeline). Historical compilation; original advisory is [CERT VU#800113](https://www.kb.cert.org/vuls/id/800113), not independently re-read here. ^f1
- It dates effective detail leakage to July 21 and working exploit release to July 23 (Timeline), calling the flaw "effectively leaked" at the earlier date. Compilation linking the relevant posts/code; those original exploit artifacts were not independently executed or audited. ^f2

## Views
- No independent net-benefit estimate. The tools section describes ways operators could test source-port and transaction-ID randomness, not observed deployment coverage. ^v1
