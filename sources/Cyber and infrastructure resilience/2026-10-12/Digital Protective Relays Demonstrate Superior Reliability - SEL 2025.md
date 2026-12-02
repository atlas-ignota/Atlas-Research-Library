---
type: source
kind: paper
title: "Digital Protective Relays Demonstrate Superior Reliability and Improve System Performance"
author: ["Middlekauff, Stephen", "Genz, Adrian"]
issued: 2025
publisher: "2025 Nuclear Plant Instrumentation and Control & Human-Machine Interface Technology"
link: "https://selinc.com/api/download/140975/"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Digital Protective Relays Demonstrate Superior Reliability and Improve System Performance

**Provenance.** June 15–18, 2025 conference paper; utility reader read comparison and parent reread §§3–4.

**Who is behind it.** SEL employees promoting digital protection in nuclear plants. Vendor data/model, not independent matched cohorts.

## Facts
- One manufacturer's MTBF: 300 years (2006), 1,140 (2025), implying 0.0877%/year (Table I, §3.2). Exact metric: "Observed MTBF". Original vendor measurement; assumed service begins six months after shipment and ends after 20 years, using trailing 12-month returns (§3.1). ^f1
- Reporting after 20 years is sparse: "most end users do not return or report relay replacements after 20 years" (§3.3). Original author statement, 2025. ^f2

## Views
- Authors infer digital superiority by comparing 0.0877% to a 0.1% EM figure from Heising/Patterson (1989) (§3.2). Historical comparator not independently read; no matched contemporary EM cohort. ^v1

## Summary
Comparing measurements across different eras cannot isolate a technology effect. The modern manufacturer metric is useful, but its historical comparator does not constitute a matched contemporary study.

**Library interpretation:** mean time between failures is a rate parameter, not a promise that an individual relay will remain in service for that many years. It should not be used as design life or replacement interval. When the rate is calculated from returned products, the denominator and completeness of returns also require scrutiny. Missing retirement information can distort apparent exposure, especially at older ages.

The value of prompt detection is separate from intrinsic hardware robustness. A failure detected quickly and repaired promptly may produce less unavailable time than a rarer failure left hidden between tests. That advantage depends on monitored alarms, actual response and remaining backup. It cannot be assumed from the presence of a diagnostic feature alone.

An ordinary-reliability comparison should use contemporary candidate models and record both failure occurrence and time unavailable. The proposed hardwired device may trade programmability for different maintenance requirements, and its acceptance should rest on a measured protective function. The vendor study offers a useful modern benchmark to investigate; it does not establish a national multiplier or quantify performance during hostile control.

## Key numbers
- 0.0877%/year is reciprocal MTBF under the paper's assumptions (^f1).

## Methods and limits
- Manufacturer returns and assumed service exposure; historical EM comparator; vendor interest and older-unit reporting gaps.
