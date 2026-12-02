---
type: source
kind: report
title: "North Carolina State Emergency Response Team: Hurricane Helene After Action Review — Final Report"
author: ["Sutton, Erin","Arzamarski, Ryan","McChrystal Group"]
publisher: "McChrystal Group / North Carolina Emergency Management"
link: "https://www.ncdps.gov/division/emergency-management/ts-helene-after-action-review/open"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# North Carolina State Emergency Response Team: Hurricane Helene After Action Review — Final Report

**Provenance.** Read cover, methodology and communications findings/recommendations in NC's official PDF. No publication date shown; February 3, 2025 workshop precedes finalization. Relevant communications findings are printed p.16 (PDF p.17), not p.15.

**Who is behind it.** NCEM commissioned McChrystal Group's third-party review; lead authors are a partner and applied social scientist. Qualitative responder evidence includes unnamed participants; commissioned review may reflect the commissioning agency's framing.

## Facts
- Some LEO terminals arrived "several days into the communication blackout"; existing legacy satphones provided "intermittent communication" (p.16, Technical Infrastructure Limitations). As of Helene 2024; original interview/survey synthesis, no handset brands identified. ^f1
- Some county managers reported "delays of over an hour" using VIPER, amid user errors and traffic overload (p.16). As of Helene; original qualitative reports, not timed system logs. ^f2
- The assessment used "65 interviews" (executive summary/methodology). As of November–December 2024 assessment; original description. Survey wording differs: executive summary says over 100 surveyed, methodology says distributed to 100 (pp.1,6). ^f3

## Views
- An unnamed participant praised Starlink's reliable communication when other systems failed (p.16); subjective endorsement, no success-rate measurement. McChrystal Group recommends pre-positioned LEO alternatives and communications modernization (pp.21–22), without quantified forecast. ^v1

## Summary
The review offers recent evidence that satellite alternatives restored useful connectivity during a severe regional outage, but their value depended on getting terminals to responders. It also identifies operational problems in the existing radio network.

Library inference: the distinction between a functioning technology and a functioning response capability matters most at the beginning of the outage. A terminal delivered several days later cannot support the first resource request that was needed to move it there. Pre-positioning therefore belongs in the communications architecture, not only in procurement logistics.

Intermittent legacy satphone performance cannot be used to rank Iridium against Globalstar because the report does not name services or models. It could involve power, sky visibility, subscription status, operation or capacity; the reviewed evidence does not allocate causes among them. Likewise, positive Starlink testimony is evidence of utility, not a denominator-based uptime comparison.

For cold-start testing, supply paired duty positions beforehand and require them to exchange a small authenticated request with an acknowledgment. Then increase traffic to the plausible response workload and record the point at which messages wait or operators cannot access the channel. Separately remove normal internet at the destination, since a successful local connection might still depend on an unaffected outside agency.

These are proposed tests derived from the gaps. The report documents a multi-day regional response, while leaving prolonged autonomy and simultaneous national failure unresolved.

## Key numbers
- 65 interviews, with inconsistent survey-denominator wording (pp.1,6, ^f3).
- Several-day equipment delay; some reported radio waits exceeding one hour (p.16, ^f1–f2).

## Methods and limits
Interviews, online survey and agency-leadership calibration; no instrumented service comparison or power/fuel endurance. Selected relevant sections read; full text wanted.
