---
type: source
kind: post
title: "Security: line goes up"
author: ["van Kemenade, Hugo"]
issued: 2026-07-13
publisher: "hugovk.dev"
link: "https://hugovk.dev/blog/2026/security-line-goes-up/"
accessed: 2026-10-19
license: "CC BY-SA 4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security: line goes up

**Provenance.** Read helper text, HTML figure alt text and rendered GHSA-year chart, which agree. Counts are omitted by the helper's plain text. Security line goes up - CPython incoming reports - Full text.

**Who is behind it.** CPython contributor Hugo van Kemenade describes Python Security Response Team work and thanks Alpha-Omega-funded Security Developer-in-Residence Seth Larson. Insider operational account, not an independent audit.

## Facts
- CPython incoming GHSA reports: "18 in 2024, 41 in 2025, 175 so far in 2026" (GHSAs by year, image alt text, visually checked). As of July 13, 2026; original chart. Coverage begins July 2024, so first period is July–December; 2026 is partial. These count reports, not confirmed vulnerabilities or AI-attributed reports. ^f1
- Some submissions are handled as ordinary bugs; others are "neither security nor bug reports" (CVEs per year). Same date; original operational description without outcome fractions. ^f2
- GHSA intake is a recent preference: "Before this, they were usually made by email" (Email reports by month). Same date; original. The separate email chart counts discussions/participants, not a directly additive report population. ^f3

## Views
- van Kemenade argues CVE output conceals substantial intake work. He credits Larson's policies, coordination and team-building with making it manageable. ^v1

## Summary
The article makes incoming workload visible by distinguishing published vulnerabilities from the submissions the security team must examine. Its GHSA chart shows 18 reports in the second half of 2024, 41 during 2025, and 175 during the partial 2026 period available at publication. The chart footer totals 234 advisories. The source describes heterogeneous outcomes: some reveal vulnerabilities, some are ordinary bug reports, and some are neither.

It also supplies an important comparison limit. CPython recently encouraged GitHub security reporting in place of email. Growth in the GHSA channel can therefore reflect channel substitution as well as growth in total security-report traffic. A separate email chart counts threads and participants; without deduplication, those series cannot establish unique total reports. The article does not classify reports by AI discovery or AI authorship, and does not quantify false positives, hours spent or repair duration. It is direct evidence of intake growth, not proof of AI causation.

## Key numbers
- Incoming GHSA reports: 18, 41, 175 over unequal periods; total 234 (f1).

## Methods and limits
Descriptive administrative charts; no published row-level dataset in the article. Severity labels on incoming advisories should not be treated as final vulnerability adjudications.
