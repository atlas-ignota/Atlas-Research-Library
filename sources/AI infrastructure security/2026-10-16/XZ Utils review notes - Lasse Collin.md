---
type: "source"
kind: "report"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "XZ Utils review notes"
author: ["Collin, Lasse"]
issued: "2024-05-29"
publisher: "The Tukaani Project"
link: "https://tukaani.org/xz-backdoor/review.html"
---

# XZ Utils review notes

**Provenance.** Version 1.0. Parallel reader examined scope, 2023/2024 commits, translations and tarball checks; writer checked raw text.

**Who is behind it.** Original upstream maintainer reviewing a project compromised under shared maintainership; firsthand access, with trust-restoration incentives.

## Facts
- January 2024 RISC-V test files are described as "the first commit preparing for the backdoor" (2024-01, e2870db). Original review; earlier than February's final payload. ^f1
- Versions 5.2.12/5.4.3–5.4.6 tarballs "don’t contain malicious content" (Release tarballs). Jia signed 5.2.11/5.4.2 tags, while Collin created/signed tarballs. Original check, May 2024. ^f2
- Review finds sabotaged Landlock detection, distinguishes benign changes, and documents removed ifunc support (2023/2024 entries). Anchor: "sabotages the Landlock detection" (2024-02). Original findings; removal alone is not a demonstrated new review policy. ^f3

## Views
- Collin classifies suspicious changes individually rather than treating every contributor change as malicious. Confidence varies by entry. ^v1

## Summary
The review corrects early chronology and checks concrete artifacts. Repository commits, tags and distributed release tarballs have different authorship and attack relevance.

## Key numbers
January preparation; May 29 review, 2024.

## Methods and limits
Mostly master-branch review; stable changes largely cherry-picks; .github excluded. No machine/victim count.
