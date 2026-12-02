---
type: "source"
kind: "paper"
title: "A systematic analysis of the event-stream incident"
author: ["Arvanitis, Iosif","Ntousakis, Grigoris","Ioannidis, Sotiris","Vasilakis, Nikos"]
issued: "2022-04-05"
publisher: "Proceedings of the 15th European Workshop on Systems Security"
link: "http://dx.doi.org/10.1145/3517208.3523753"
doi: "10.1145/3517208.3523753"
accessed: "2026-10-17"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI security and control"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# A systematic analysis of the event-stream incident

**Provenance.** Peer-reviewed retrospective read from author-hosted PDF. DOI metadata verified. Its abstract incorrectly dates the public announcement to October 5, while §2.2 dates malicious publication then and November discovery. PDF carries a reuse notice despite the helper’sCClicense field: "For all other uses, contact the owner/author(s)." No full text reproduced.

**Who is behind it.** Researchers affiliated withPatras, TU Crete andMIT in this edition. Independent reconstruction and code analysis rather than registry-internal logs.

## Facts

- Body chronology dates malicious flatmap-stream 0.1.1 to October 5: "On October 5, 2018 flatmap-stream version 0.1.1 included the malicious attack" (§2.2, PDF p. 3; as of 2018-10-05; retrospective reconstruction from cited primary records). ^f1

- The abstract instead calls October 5 an announcement: "On October 5, 2018, a GitHub user announced" (Abstract, PDF p. 1; as of 2022-04-05; source-internal conflicting statement; do not use as detection date). ^f2

- The body places removal November 26: "on November 26, the flatmap-stream package got removed from npm." (§2.2, PDF p. 3; as of 2018-11-26; repeats historical registry response; original [npm report](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident) read this session). ^f3

## Views

- The authors argue that dependency complexity, carefully chosen triggers and encrypted payloads undermine conventional analysis and manual review. This is a mechanistic assessment from a case study. ^v1

## Summary

The paper reconstructs social engineering, dependency-version selection and a three-stage payload that modified Copaybuilds and later stole selected wallet data. It is useful for explaining why a clean parent major release did not end exposure on older dependency ranges. The October 5 malicious release to November 26 removal interval is 52 days at date precision. Its abstract’s different description of October 5 and its omission of the November 19 explicit suspicion report make it weaker than the original issues for detection chronology. Bibliography-derived licensing and the downloadedPDF’s own notice differ; the stricter reproduction instruction is honored here.

## Key numbers

52 days from October 5 malicious dependency publication to November 26 removal, not notification-to-action.

## Methods and limits

Single-case retrospective and code analysis; no registry serving or token logs. AuthorPDF: https://atlas.cs.brown.edu/pdf/ev:eurosec:2022.pdf .
