---
type: source
kind: "report"
title: "When the Lights Went Out: A Comprehensive Review of the 2015 Attacks on Ukrainian Critical Infrastructure"
author: ["Styczynski, Jake","Beach-Westmoreland, Nate"]
issued: "2016"
publisher: "Booz Allen Hamilton"
link: "https://www.boozallen.com/content/dam/boozallen/documents/2016/09/ukraine-report-when-the-lights-went-out.pdf"
tier: 2
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Recovery of damaged field devices"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# When the Lights Went Out: A Comprehensive Review of the 2015 Attacks on Ukrainian Critical Infrastructure

**Provenance.** Read the public publisher PDF's recovery discussion, methods and endnotes. Original report is cited as 2016; the currently served edition carries a 2019 copyright/footer. Exact original day is unresolved. No restricted underlying report was retrieved or reproduced.

**Who is behind it.** Booz Allen industrial-security analysts synthesize public reporting and malware work. The consultancy sells relevant services. Converter-recovery claims repeat an ICS-CERT report cited in endnote 156, not the authors' own repair experiment; that underlying edition has a limited-distribution marking, while this report is public.

## Facts

- After unsuccessful operator/manufacturer restoration attempts, utilities had to “replace all targeted devices” (printed p.36; PDF p.38, note 156). As of the original 2016 account; repeats ICS-CERT. No count of converter units or completed-replacement date is given. ^f1
- “At least 16 substations” lost control-network connections via malicious firmware (p.36, note 157). The original is [Zetter's WIRED investigation](https://www.wired.com/2016/03/inside-cunning-unprecedented-hack-ukraines-power-grid/), not read here. This counts substations, not converters. ^f2
- The malicious firmware samples “were not recovered” (printed p.33; PDF p.35). Original report's evidence limitation: affected firmware/bootloader contents were not established through a recovered sample. ^f3
- The report names “Moxa UC 7408-LX-Plus” and “IRZRUH2 3G” as the targeted converter models (p.36, note 158). As of the original 2016 account; repeats the cited ICS-CERT report. These model names are not a count of individual devices. ^f4

## Views

- Booz Allen treats firmware sabotage as deliberate obstruction of recovery, alongside disk wiping and communications disruption (pp.33–37). ^v1

## Summary

The report supplies the clearest public synthesis that the converters were replaced after attempted recovery failed. It separately describes manual breaker closure restoring customer power within hours. That electrical-restoration period must not be assigned to converter replacement or restoration of remote control.

## Key numbers

- At least 16 affected substations (f2); no converter unit total.

## Methods and limits

The recovery details rely on cited interviews/reporting. No bench-reflash record, spares/shipping constraint, crew count, replacement throughput, final automation-restoration date or payer is disclosed. The text does not establish which specific firmware recovery feature failed.
