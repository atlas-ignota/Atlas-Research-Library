---
type: "source"
kind: "report"
title: "Preliminary Report on Pan India Lights Switch Off Event on 5th April 2020"
author: ["Power System Operation Corporation Limited; National Load Despatch Center"]
publisher: "POSOCO"
link: "https://www.eqmagpro.com/wp-content/uploads/2020/04/Preliminary-Report-on-Pan-India-Light-Switch-Off-Event-on-5th-April-2020_compressed-1-10.pdf"
tier: 1
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Preliminary Report on Pan India Lights Switch Off Event on 5th April 2020

**Provenance.** Traced the DSR review's Indian lighting example to POSOCO's original preliminary report, hosted by EQ magazine. Read original report pp.1-2 and visually checked p.1 table row/column labels against the PDF. Official later report URL returned ECONNRESET. The ten-page mirror has eight image-only annex pages; their conversion and the mirror's incomplete annex coverage are documented in the linked full text. The document supplies the event date, not an explicit publication date, so issued is omitted. The later May final report was not read and is not treated as identical text.

**Who is behind it.** India's national system operator's first-party operational account; preliminary and self-reported. The mirror host is not the author. It reports a prepared public event, not malicious consumer-device control.

## Facts

- The report gives a total reduction of "31089 MW" over 20:45-21:10 on 5 April 2020 (p.1, Event Summary). Table All India demand is 116,887 MW at 20:45 and 85,799 MW at 21:10; source-reported reduction is approximately 26.60% of starting load (analyst calculation). Original operator record; the two displayed endpoints subtract to 31,088 MW, one MW below the reported reduction. The discrepancy is preserved rather than silently corrected. ^f1
- Demand later "settled around 114400 MW at 22:10 Hrs" (p.1). This is a separate recovery endpoint, not the end of the requested nine-minute lighting interval. Original operator record, 5 April 2020. ^f2
- POSOCO reports "Elaborate mock exercise on hydro ramping" before the event (p.1), plus generation ramping and advance voltage/network actions (p.2). Original preparation/action account, 4-5 April 2020. ^f3

## Views

- POSOCO assesses the event as successfully managed with parameters within limits (p.2). Its account cannot establish a safe unanticipated instantaneous step or a malicious oscillation tolerance. ^v1

## Summary

This is a useful large-scale consumer-demand comparison because it couples recorded MW with starting system load and an explicit timeline. The decline unfolded over roughly twenty-five minutes after advance advisory, rehearsal and resource preparation. It is not evidence that the same grid can harmlessly lose that load in a fraction of a second without warning.

The recorded starting/minimum demand and reported reduction have a one-MW arithmetic discrepancy, immaterial to the broad scale but relevant to accurate attribution. Preparation, ramp duration and recovery should remain visible whenever the event is used to contextualize modeled load attacks.

## Key numbers

Reported reduction 31,089 MW / initial 116,887 MW, approximately 26.60%; 20:45-21:10 decline and 22:10 recovery endpoint: f1-f2. Endpoints' direct difference is 31,088 MW.

## Methods and limits

Preliminary operator record; table cells checked visually. No device fleet exploit, instantaneous-switch test or adversarial repeat experiment. Annex pages in the ten-page mirror were converted in the full-text pass below; the mirror lacks the announced demand/generation trend annexes. Later final report was not used.
