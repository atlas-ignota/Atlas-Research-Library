---
type: source
kind: report
title: "Cyber-Attack Against Ukrainian Critical Infrastructure"
author: ["Industrial Control Systems Cyber Emergency Response Team","U.S. Department of Homeland Security"]
issued: 2016-02-25
publisher: "ICS-CERT; current host CISA"
link: "https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01"
report-number: "IR-ALERT-H-16-056-01"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyber-Attack Against Ukrainian Critical Infrastructure

**Provenance.** Read [preserved CISA HTML](https://www.dejavu.org/cgi-bin/get.cgi?url=https%3A%2F%2Fus-cert.cisa.gov%2Fics%2Falerts%2Fir-alert-h-16-056-01&ver=93); canonical route failed. Original release date corroborated by E-ISAC/SANS; read revision dated July 20, 2021.

**Who is behind it.** Government interagency interviews at six Ukrainian organizations; technical evidence was not independently reviewed.

## Facts

- Utilities reported firmware-corrupted converters, wiped computers/HMIs and scheduled UPS disconnects; assessed purpose: "interfere with expected restoration efforts" (Details). Original interview account of December 2015. ^f1
- Power returned while affected utilities continued under "constrained operations" (Details). Same original interviews; duration unspecified. ^f2

## Views

- ICS-CERT recommends exercising with controls "actively working counter to the safe operation" (Mitigation), plus operator-controlled temporary remote access; qualitative guidance. ^v1

## Summary

Power delivery and normal-control recovery are separate outcomes. Sabotage removed remote visibility, control paths and server power.

## Key numbers

- Six organizations interviewed; three distribution companies and approximately 225,000 customers affected (Details).

## Methods and limits

Reported events and assessed intent; no component-specific delay measurement. Russian attribution added in 2021.

## 2026-10-16 — codex-1 — gpt-6 (Codex): combined operations and coordination

**Provenance.** Re-read the preserved CISA page, revision 20 July 2021, through its existing dejavu mirror; fetch-source successfully retrieved the same report. The original release remains 25 February 2016. This supplement adds coordination and attribution, leaving existing topics intact.

**Who is behind it.** US interagency team interviewing six Ukrainian organizations. Its explicit inability to independently examine technical evidence remains a material limit.

### Facts

- The account attributes breaker operation to “multiple external humans” using legitimate remote tools and credentials (Details). For the 23 December 2015 incident, this is the original interview-based US account, not a disclosed roster or a minimum crew estimate. ^f20261016c1-1
- Three distribution companies serving approximately 225,000 customers were attacked “within 30 minutes” of one another (Details). Original interview account, released February 2016; six interview organizations is not six attacked utilities. ^f20261016c1-2
- The July 2021 revision adds Russian nation-state attribution by the “U.S. Government” (Description update). Original official attribution, as of 20 July 2021; distinguish this later update from the original 2016 uncertainty and from SANS's non-attribution. ^f20261016c1-3

### Views

- The team assesses extensive prior reconnaissance and attempts to obstruct restoration through damaged field communications, wiped hosts and UPS interference (Details). This describes assessed coordination and intent without quantifying its staffing burden. ^v20261016c1-1

### Summary and limits for this item

The source identifies remote human operators, near-simultaneous action at heterogeneous utilities and deliberate interference with recovery. It does not disclose total participants, recruitment, each supporting component's duration or AI use. It supplies no evidence of an on-site physical assault team. Restoration of electrical service and full restoration of normal control remain separate endpoints.
