---
type: "source"
kind: "report"
title: "United States v. Liberty Reserve S.A. et al. — Post-Indictment Protective Order, Pursuant to 21 U.S.C. §853(e)(1)(A)"
author: ["U.S. District Court for the Southern District of New York"]
issued: "2013-05-23"
publisher: "U.S. District Court for the Southern District of New York"
link: "https://www.justice.gov/archive/usao/nys/pressreleases/May13/LibertyReservePR/Liberty%20Reserve,%20et%20al.%20Redacted%20Injunction%20Order.pdf"
report-number: "13 Cr. 368"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Legal authorities to take down a rogue AI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# United States v. Liberty Reserve S.A. et al. — Post-Indictment Protective Order, Pursuant to 21 U.S.C. §853(e)(1)(A)

**Provenance.** Original four-page redacted order linked from DOJ. Initial helper produced blank form-feed text; existing Windows OCR recovered the scan. Team reader visually checked pp. 1, 3–4; recovered text read in this run.

**Who is behind it.** Federal judicial order on a sealed government application supported by a USSS declaration. Probable-cause/property-preservation decision, not a conviction; judge's signature/name redacted.

## Facts

- The order invokes 21 USC 853(e)(1)(A) and finds an injunction necessary to preserve potentially forfeitable property and prevent unlawful use (pp. 1–3). Its handwritten signature date is "May 23" / "2013" (p. 4). Original court instrument, May 23, 2013. ^f1
- AWS controlled the public-facing IP addresses and routed traffic to LR servers (p. 2). The command is to "cease providing to Liberty Reserve any services" supporting the domain, including traffic routing (p. 3). Original legal obligation; not proof of when AWS complied. ^f2
- Execution is due "on the date and at the time specified by the USSS" or as soon as practicable thereafter (p. 3). The specified time, service time and actual execution are absent. Original order, May 23, 2013. ^f3
- The order says "remain under seal until the unsealing of the Indictment" or further order (p. 4). Announcement/unsealing on May 28 therefore cannot substitute for its earlier legal date. Original order; public announcement separately in [[Liberty Reserve shutdown - DOJ May 2013]]. ^f4

## Views

- The court finds probable cause for eventual forfeiture conditional on conviction (p. 2). This supplies authority for preserving the domain, not an independent judgment about all user balances. ^v1

## Summary

The document identifies who could cause the infrastructure stop, the legal mechanism and the delegated execution clock. Compared with the roughly May 24 outage reported contemporaneously by Krebs, the May 23 signed order implies about one calendar day to observed outage. That is a cross-source approximate interval, not a known first-request-to-compliance latency. The order itself does not block every bank account, prevent use of other currencies or track a first replacement payment.

## Key numbers

- Four-page order, signed May 23; roughly one calendar day to separately observed outage, with timing qualification above.

## Methods and limits

- OCR has section-symbol, spacing and redaction artifacts; visual checks support the key date and operative paragraph. No compliance return or service logs obtained.
