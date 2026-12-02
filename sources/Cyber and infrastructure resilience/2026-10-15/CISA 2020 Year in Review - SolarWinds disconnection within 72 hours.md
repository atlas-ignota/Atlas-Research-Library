---
type: source
kind: report
title: "2020 Year in Review"
author: ["Cybersecurity and Infrastructure Security Agency"]
publisher: "CISA"
link: "https://www.cisa.gov/sites/default/files/publications/YIR_Combined_040521_508.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Federal cyber directives and verified remediation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2020 Year in Review

**Provenance.** Official agency retrospective, found through searches for SolarWinds compliance percentages and checked in the downloaded PDF. Read the executive overview, milestones and SolarWinds timeline on printed pp. 2–4; other sections were not substantively reviewed. The PDF does not give a clear publication date; 2020 is the reporting period. Full text: CISA 2020 Year in Review - SolarWinds disconnection within 72 hours - Full text.

**Who is behind it.** CISA reports its own performance. This is the issuing agency's account, with no disclosed audit sample, agency list or independent verification protocol for the SolarWinds claim. Its purpose is an accomplishments retrospective.

## Facts
- CISA says disconnection occurred "Within 72 hours of the ED" and that "all FCEB agencies that reported using an affected version had disconnected them" (printed p. 4, SolarWinds paragraph). As of the December 2020 response; original CISA operational claim, conditional on agencies reporting affected software. Neither the agency denominator nor device count is supplied. ^f1
- The same paragraph dates the directive to December 13 and the follow-on alert to December 17, calling the latter "an activity alert" (p. 4). As of December 2020; original institutional chronology, not an additional completed-remediation count. ^f2

## Views
- CISA presents the response as a milestone within its 2020 accomplishments. It offers no confidence interval or quantified causal estimate of the directive's effect; the report's self-assessment is weaker evidence for complete eviction than for the initial shutdown action. ^v1

## Summary
CISA's retrospective provides an unusually strong early containment claim: every civilian agency that reported an affected Orion installation had disconnected it within three days of the December 13 directive. That is useful evidence that one federal overseer can obtain rapid coordinated shutdown across reporting organizations. The report does not identify how many agencies or installations the claim covers.

The endpoint is specific. Disconnecting the vulnerable monitoring product does not show that credentials, cloud access or other footholds created before the shutdown were removed. The same paragraph describes detection guidance and the Sparrow tool; it does not supply the results of follow-on hunts, counts of rebuilt hosts, or checks of post-recovery trust.

The time bound also needs care. ED 21-01 required completion reports by noon on December 14, whereas this retrospective gives a 72-hour window after December 13. It therefore cannot establish how many agencies met the earlier reporting deadline. A later DHS performance report gives a different August 2021 metric, 99% of reported affected instances confirmed disconnected. The reports use different dates and counting units; the apparent mismatch cannot be resolved without their underlying inventories and definitions. Neither supports calculating a missing agency count from a percentage alone.

## Key numbers
- All reporting affected FCEB agencies within 72 hours (p. 4; f1); no absolute denominator.
- December 13 directive and December 17 alert (p. 4; f2).

## Methods and limits
Agency retrospective; methods for verifying reports are not described. No device totals, by-deadline distribution, rebuild/replacement counts, or post-eviction compromise rate. Compare [[DHS FY2021-2023 Annual Performance Report - emergency directive outcomes]] and [[CISA ED 21-01 - deadlines extensions and closure]].
