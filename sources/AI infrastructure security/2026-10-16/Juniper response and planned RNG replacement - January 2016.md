---
type: "source"
kind: "post"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Advancing the Security of Juniper Products"
author: ["Worrall, Bob"]
issued: "2016-01-08"
publisher: "Juniper Networks"
link: "https://community.juniper.net/blogs/dscholl1/2020/12/22/advancing-the-security-of-juniper-products"
---

# Advancing the Security of Juniper Products

**Provenance.** Original vendor response read through browser; helper failed DNS. Migrated URL says 2020, but displayed byline explicitly dates Bob Worrall's post January 8, 2016.

**Who is behind it.** Juniper's CIO; vendor assessing its own compromised product with assistance from an unnamed security organization. Assurance and marketing claims are not independent validation.

## Facts
- Juniper announces "We will replace Dual_EC and ANSI X9.31 in ScreenOS 6.3" (main statement), planned for first-half 2016. Original commitment, not proof of delivery. ^f1
- It reports review of VPN/encryption/authentication hotspots and build environments (Q&A). Origin investigation "continues" (main statement). As of January 8; no perpetrator, access route or precise discovery date disclosed. ^f2

## Views
- Juniper judged its December patches sufficient despite retaining Dual EC temporarily; self-generated Q was its rationale (Q&A). Compare the independent [[Systematic analysis of the Juniper Dual EC incident]], which separates restoration of Q from removing backdoorability. ^v1
