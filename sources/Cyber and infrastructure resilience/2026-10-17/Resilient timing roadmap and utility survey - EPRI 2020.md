---
type: "source"
kind: "report"
title: "Roadmap for Resilient Positioning, Navigation and Timing (PNT) for the Electricity Subsector"
author: ["Electric Power Research Institute"]
issued: "2020"
publisher: "Electric Power Research Institute"
link: "https://restservice.epri.com/publicdownload/000000003002020266/0/Product"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "3002020266"
status: "unreviewed"
standing: "noncanonical"
---

# Roadmap for Resilient Positioning, Navigation and Timing (PNT) for the Electricity Subsector

**Provenance.** Read executive summary, risk/application discussion at pp.6–9, survey/research section p.13 and references. Public December 2020 roadmap; earlier current-state and restricted laboratory reports are cited but not independently read.

**Who is behind it.** EPRI, a utility-funded nonprofit research organization, promoting a coordinated timing-resilience research agenda. The self-selected interest-group survey and summaries of EPRI's own testing require caution.

## Facts

- EPRI reports that conflicting clock sources caused ComEd to lose differential protection; diagnosis took "several days" (p.6). As of the December 2020 account; direct institutional reporting without a dated event record, configuration or published raw evidence. Not a cyberattack. ^f1
- Its "informal survey" drew participants from EPRI's Resilient PNT Interest Group (p.13). Sixty percent of responding utilities used GPS timing for differential relays; 80% for operational telecom. As of 2020; original survey, sample size and representative coverage unspecified. ^f2
- The roadmap distinguishes "time-base or channel-base synchronization" and telecom-equipment dependence as determinants of relay exposure (p.8). As of 2020; engineering synthesis. Claims about EPRI laboratory effects repeat earlier test work, not test results documented in this roadmap. ^f3

## Views

- EPRI urges risk-based prioritization, better configuration/procurement, diverse timing and utility-specific testing. It acknowledges limited public information about deliberate attacks and incomplete evidence on cascading impacts (pp.1–2, 8, 13). ^v1

## Summary

The roadmap connects direct timing dependence in relays and PMUs with indirect dependence through the operational communications network. A protection scheme using channel-based synchronization can still rely on equipment whose transport clock uses GNSS; those layers should be assessed separately.

Its ComEd account is a useful field example of protection becoming unavailable from conflicting clocks. The BPA account repeats the known satellite-test event. Neither is evidence of deliberate spoofing. A South Korean example says the grid was not impacted in the cited jamming episodes.

The survey offers limited adoption evidence. It concerns respondents already engaged with EPRI's timing interest group, gives no denominator, and measures utility responses rather than the share of installed relays or lines protected. It therefore cannot establish sector-wide GPS dependence or backup coverage. EPRI describes completed earlier testing, but its underlying laboratory reports would be needed to check device configurations, attack surfaces and measured consequences.

## Key numbers

- Respondent use: GPS timing for differential relays 60%, operational telecom 80% (p.13 prose). No extrapolation to an asset-weighted national inventory.

## Methods and limits

Research roadmap, informal survey and institutional incident summaries. No public apparatus/results for its cited attack experiments; no representative holdover census. Vendor-reported malicious incidents in the survey are not identified and are not counted as verified grid attacks here.
