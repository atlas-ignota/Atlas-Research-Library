---
type: source
kind: report
title: "Threat Intelligence Report: August 2025"
author: ["Moix, Alex","Lebedev, Ken","Klein, Jacob"]
issued: 2025-08-27
publisher: "Anthropic"
link: "https://www-cdn.anthropic.com/b2a76c6f6992465c09a6f2fce282f6c0cea8c200.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI-assisted cyber misuse incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Threat Intelligence Report: August 2025

**Provenance.** Original25-page PDF, read across all ten case-enforcement sections; [August 27 announcement](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025) is a shorter version. The source includes AI-directed simulated prompts; those prompts are excluded from the note and marked as omitted in the archive. Contents-page pagination drifts after p. 21; citations below follow printed footers. Full text: Anthropic Threat Intelligence Report - August 2025 - Full text.

**Who is behind it.** Named Anthropic threat investigators with private prompt/account visibility. Some example prompts and ransom notes are simulations, not released raw logs. The provider promotes new defenses and assesses its own outcomes; threat attribution and effectiveness are not independently audited.

## Facts

- GTG-2002 extortion and the Vietnam campaign were found through “ad hoc threat hunting” (p. 18, retrospectively referring to the first case). The tailored classifier was developed after investigation began (p. 9). As of August 2025; original developer investigation, not initial classifier discovery. ^f1
- DPRK-worker accounts were found through “recent public reporting” and expanded through private intelligence partnerships (p. 11); their accounts were banned (p. 14), count unspecified. As of August 2025; original investigation following outside information. ^f2
- Contagious Interview's automated detection “immediately banned two of four accounts created on October 22, 2024” before prompts (p. 19). The remaining two were reportedly abandoned without prompts or further access. As of August 2025; original dated signup-stage interdiction, not four banned accounts or a provider-wide success rate. ^f3
- GTG-5004's RaaS offering was active on dark-web forums since at least January 2025 (p. 15); one account was banned (p. 17). As of August 2025; original investigation with a sales-history boundary, not a dated start of Claude use or measured ban delay. Source wording: “We banned the account associated with this RaaS operation.” ^f4
- The Vietnam case spans “a 9-month campaign” and reports additional monitoring/intelligence-sharing, without an explicit ban in that section (p. 18). As of August 2025; original observation, no calendar endpoints or suspension count. ^f5
- The no-code malware actor was “discovered using Clio” (p. 20); the romance bot followed “a lead from an independent researcher” (p. 24). As of August 2025; original initial-discovery categories, without explicit bans in these sections. ^f6

## Views

- Anthropic presents proactive detection and new case-specific classifiers as important defenses. Its concrete signup interdiction supports a narrow prevention example, while newly built detection systems do not establish how earlier campaigns were originally found. ^v1

## Summary

This report is unusually useful for separating discovery channels. Manual threat hunting, public reporting plus private sharing, automated signup-risk detection, Clio analysis and an independent researcher's lead all occur. It also exposes a reporting trap: not every case section explicitly claims an account ban.

GTG-2002 extortion accounts and DPRK-worker accounts were banned without exact totals or dated endpoints; GTG-5004 has one banned account. The nine-month Vietnam campaign instead ends with monitoring and sharing. The remaining cases—no-code malware, MCP-assisted stealer-log analysis, carding, romance-bot activity and synthetic identities—lack consistent explicit ban counts, dates and follow-up outcomes. The synthetic-identity section appears to repeat some carding-store wording, so its editorial detail deserves caution.

The two-of-four signup event is a specific measured cohort at a specific date. The report's later140-plus Contagious Interview victims come from external research and do not show those victims were attacked through Claude after suspension. Similarly, malware appearing on VirusTotal within two hours of generation is an attacker/output-discovery clock rather than detection-to-ban latency.

## Key numbers

- Two banned of four accounts created October 22, 2024; other two abandoned without prompts (f3).
- One GTG-5004 account; no overall suspension total (f4).
- Nine-month Vietnam duration lacks dated endpoints and an explicit ban (f5).

## Methods and limits

Selected provider cases, public research and partner tips; no common cohort denominator, recall, false positives, complete alert/ban timestamp pairs or systematic post-ban migration monitoring. The first extortion case's17 victim organizations are not17 banned accounts. Concurrent multiple-model use in the romance bot is not migration caused by enforcement.
