---
type: "source"
kind: "paper"
title: "OSS-CRS: Liberating AIxCC Cyber Reasoning Systems for Real-World Open-Source Security"
author: ["Chin, Andrew","Kim, Dongkwan","Fu, Yu-Fu","Fleischer, Fabian","Kim, Youngjoon","Han, HyungSeok","Zhang, Cen","Lee, Brian Junekyu","Zhao, Hanqing","Kim, Taesoo"]
issued: "2026-03-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.08566"
arxiv: "2603.08566"
accessed: "2026-10-14"
license: "CC BY 4.0 (arXiv edition)"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OSS-CRS: Liberating AIxCC Cyber Reasoning Systems for Real-World Open-Source Security

**Provenance.** Read the [WOOT final paper](https://www.usenix.org/system/files/woot26-chin.pdf), especially §§1–2, 5–6 and Table 5; checked the March preprint. Bibliography verified against arXiv.

**Who is behind it.** Georgia Tech/Microsoft researchers, including Atlantis developers, assessing their own transfer framework; OpenSSF support acknowledged.

## Facts
- Final edition reports seven bugs across six projects; six fixed, one pending: "six have been fixed by upstream maintainers" (§5.1, printed p.313). As of writing before August 2026; original experiment. ^f1
- Deployment required disentangling competition infrastructure: "Cloud lock-in" (§1, p.305). All seven finalists inspected; original analysis, not an adopter survey. ^f2

## Views
- Authors argue reusable orchestration and budget controls can enable adoption; feasibility evidence, no quantified uptake forecast. ^v1

## Summary
A researcher-operated Atlantis port produced accepted fixes. It does not demonstrate utility or maintainer operation.

## Key numbers
- Final Table 5: libyang, FRRouting, memcached, jq twice, libxml2 fixed; arp-scan pending.

## Methods and limits
- Eight targets; $50/24-hour campaign limits (§5). Severity self-assigned. Table 5 counts libxml2's maintainer fork as fixed.
- **Versions differ:** March v2 reports ten bugs; use final seven for outcomes. OSS-CRS - Liberating AIxCC Systems for Real-World Open-Source Security - Full text reproduces the licensed **March v2**, not the final edition.
