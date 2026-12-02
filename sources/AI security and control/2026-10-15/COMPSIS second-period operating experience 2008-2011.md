---
type: "source"
kind: "report"
title: "Computer-Based Systems Important to Safety (COMPSIS) Project: Second Period Operation (2008–2011), Final Report"
author: ["OECD Nuclear Energy Agency","Committee on the Safety of Nuclear Installations"]
issued: "2012-07-19"
publisher: "OECD Nuclear Energy Agency"
link: "https://www.oecd-nea.org/upload/docs/application/pdf/2021-03/csni-r2012-12.pdf"
report-number: "NEA/CSNI/R(2012)12"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# COMPSIS second-period operating experience

## Provenance
Read selected corpus, common-cause and qualitative-analysis sections (§8) with delegated reader checking tables and incident descriptions. Found through OECD digital operating-experience searches. Downloaded 1b3931012111046d.txt. No full text made: p.2 says “requests for public or commercial use” to OECD; its notice permits acknowledged excerpts but reserves those reuse rights.

## Who is behind it
OECD/NEA CSNI international operating-experience project, pooling participating countries' nuclear computer-system reports. Authority lies in documented incidents and analysis, limited by differing reporting requirements and participation. Corpus covers multiple hardware/software mechanisms and is not a sample of independently developed versions.

## Facts
- The project collected 99 events and published 82; Table 8.1 classifies 16 of the published events as “Common cause failure” (pp.30, 33–34). As of July 2012; original project corpus. The resulting 16/82 is an event fraction, not failure probability per demand or hour. ^f1
- In one case software inconsistent with requirements meant “all four channels of the CPC were declared as inoperable.” (§8.3.1.3, p.39). Original project incident summary as of 2012; a declaration of inoperability, not four observed protection-demand misses. ^f2
- Shared AVR hardware defeated primary and backup channels; the report also identifies “digital watchdog timer” as a potential common-failure mechanism (§8.3.1.4, pp.41–42). Original synthesis of submitted incidents; exact triggering and implementation details are limited. ^f3

## Views
- COMPSIS authors recommend complete channel redundancy and consider analog watchdog/switch components to avoid digital common dependencies, with stronger verification/configuration control (§8.3). These are mechanism-based recommendations, not experimentally measured reliability gains. ^v1

## Summary
COMPSIS documents the ways real digital systems can lose the benefit of redundant channels. Some failures originated in hardware shared by primary and backup paths; others involved requirements/configuration mismatches or the machinery intended to detect failures and switch channels. The four-channel core-protection example is a concrete shared software inconsistency, but its recorded consequence was a safety declaration rather than a failed shutdown demand.

The report's numerical corpus and its qualitative review are different samples: the qualitative study examined 40 events in May 2011, while the publication reports 82 released events from 99 collected. Country reporting practices varied, and the database lacks the relevant operational exposure denominator. More reporting can increase a mechanism's event count without increasing the underlying rate.

For AI monitoring, this supplies field evidence that the monitor, switching mechanism, configuration and shared infrastructure belong inside the failure analysis. It does not estimate how often separately trained AI models fail together, or even how often independently written nuclear software does so. The distinction matters because an observed event fraction cannot replace a joint probability needed in a control safety case.

## Key numbers
- 99 collected / 82 published events; 16 published CCF events (Table 8.1; f1).
- Separate qualitative review: 40 events, May 2011 (§8.3, p.34). One case declared four CPC channels inoperable (f2).

## Methods and limits
- Selected incident database; heterogeneous reporting and no demand/hour denominator. Common-cause, software and hardware categories should not be treated as mutually exhaustive measures of independent implementation failure.
