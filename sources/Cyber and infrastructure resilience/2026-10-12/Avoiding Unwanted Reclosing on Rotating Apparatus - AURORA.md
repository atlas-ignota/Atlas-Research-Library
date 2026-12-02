---
type: source
kind: report
title: "Avoiding Unwanted Reclosing on Rotating Apparatus (AURORA) Report"
author: ["Working Group J7"]
issued: 2017
publisher: "IEEE"
link: "https://resourcecenter.ieee-pes.org/publications/technical-reports/pestr0061"
doi: "10.17023/SAJM-0W44"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Aurora vulnerability mitigation", "Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Avoiding Unwanted Reclosing on Rotating Apparatus (AURORA)

**Provenance.** Found by searching Aurora relay reset tests; read the [public PSRC PDF](https://www.pes-psrc.org/kb/report/116.pdf), especially II.B, Table 1 and IV. Its ten pages differ from the catalogue's eleven-page count; editions were not compared. DOI verification awaits `bib`. On 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output. The DOI edition on the IEEE PES Resource Center is sold (free to PES members, $70 to non-members), so the full text reproduces the free PSRC posting. That posting carries no copyright or redistribution notice. Full text: Avoiding Unwanted Reclosing on Rotating Apparatus - AURORA - Full text.

**Who is behind it.** Specialist IEEE working group, chaired by Mike Reichard with Steve Conrad. Member affiliations and test funding are not disclosed. Committee guidance is not independent product certification.

## Facts

- Original measurements, January 2017: Table 1, "with 52b Supervision" (p. 5), reports contact-parting times: EM#1 78.5 ms; EM#2 49.5 ms; SSR 15.7 ms; uPR 20.0 ms. ^f1
- Original solid-state measurements, January 2017: "15.7 – 33.6 msec" (II.B.5, p. 6). ^f2
- Mechanical reset can take "a few tens of seconds"; re-entering the angle window earlier shortens subsequent pickup delay (II.B.5, p. 6). Original mechanism account, January 2017. ^f3
- Tests used a "breaker simulator and relay test set" (II.B.5, p. 5), including angle-dependent measurements over 20–90 degrees. Original methods, January 2017. ^f4

## Views

- J7 judges ordinary schemes with angle settings of at least 10 degrees, several tenths of a second dwell and reset after breaker closure capable of blocking the 100 ms manual-operation window; continuously enabled schemes can remain vulnerable (II.B.6, p. 6). No statistical confidence given. ^v1

## Summary

Contact opening and full disk reset are different endpoints. Breaker-status supervision changes the initial state; relay technology alone does not establish protection. References [4–7] associate EM#1 with GE IJS-52D, EM#2 with ABB CVE-family, SSR with Basler BE1-25 Rev T, and uPR with SEL-421-4/-5 documentation (p. 10); exact tested variants remain unspecified.

## Key numbers

Table 1 values: [[#^f1]]. Solid-state range: [[#^f2]]. These are contact measurements, not complete installation assurance.

## Methods and limits

Test count, specimen ages, uncertainty and worst-case distributions are absent. Figure 4 was not visually read. No firmware-absence verification or comprehensive hostile-control test was found in the text read.
