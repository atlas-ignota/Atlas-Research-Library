---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Long-term digital preservation and integrity checking"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Environmental Stability Study and Life Expectancies of Magnetic Media for Use with IBM 3590 and Quantum Digital Linear Tape Systems"
author: ["Weiss, Ronald D."]
issued: "2002"
publisher: "Arkival Technology Corporation; commissioned by National Archives and Records Administration"
link: "https://www.archives.gov/files/research/electronic-records/magnetic-media-study.pdf"
report-number: "NAMA-01-F-0061"
tier: 1
---

# Environmental Stability Study and Life Expectancies of Magnetic Media for Use with IBM 3590 and Quantum Digital Linear Tape Systems

**Provenance.** Original NARA-commissioned final report; cover states work October 2001–June 2002. Helper PDF text inspected in overview, error/lifetime and conclusion sections, including printed pp. 38–46. Found through NARA preservation research. The work-period end is not independently established as a precise publication day.

**Who is behind it.** Ronald D. Weiss, Arkival Technology Corporation, under federal contract. Manufacturers provided technical cooperation; the report evaluates contemporary IBM 3590, DLT and SDLT, not today's LTO generations.

## Facts

- Magnetic-loss lifetime uses a "ten percent loss of magnetism" endpoint (§2.7.1, p. 38); read-error lifetime uses a separate system-specific error criterion (§2.7.2). Original2002 definitions, not interchangeable meanings of tape failure. ^f1
- At40°C/50%RH the error model estimates IBM 3590 four years, DLT52 years and SDLT98 years (§2.7.2, p. 42: "the DLT for 52 years"). These are conditional extrapolations to system error thresholds; values verified in result prose. ^f2
- The report warns "it predicts average trends only" (p. 43), describing how clustered errors can exceed correction before a long predicted life. It observed tape/drive catastrophic failures during the study (§2.6.1; p. 43). Original2002 results and limitation. ^f3
- Conclusions record "Tape failures and data losses" in all three tested products (p. 46; also Executive Summary p. 6). Original observation; no universal guaranteed no-loss period follows from the model. ^f4

## Views

- Weiss judges DLT/SDLT more stable in these tests but emphasizes planning for actual failures rather than treating a forecast as assurance for a particular cartridge. ^v1

## Summary

The study examines material change and working storage systems together. It measures magnetic properties, binder chemistry, friction, signal response and drive errors after environmental exposure. Different definitions of end of life produce different forecasts. Error correction and error clustering help explain why material-level retention and recoverable digital records need not fail at the same time.

Its strongest contribution is the explicit caveat: an average forecast can coexist with an early catastrophic failure. The 40°C/50%RH figures are examples for historical systems, not room-temperature archive ratings or modern LTO benchmarks. Main-text and appendix magnetic-corrosion forecasts are not fully consistent, so no precise corrosion headline is reproduced here. The older formats also demonstrate why future readout requires compatible drives and correction logic in addition to surviving tape.

## Key numbers

- Four/52/98 years for IBM 3590/DLT/SDLT at 40°C/50%RH in the read-error model (p. 42; f2).
- Magnetic loss and system-error endpoints differ (§2.7; f1).

## Methods and limits

- Historical formats, limited test period and manufacturer cooperation.
- Forecasts are averages; catastrophic failures observed.
- No modern LTO physical-life estimate or decades-long unattended retrieval test established.
