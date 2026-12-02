---
type: "source"
kind: "book"
title: "Incident Response (The Site Reliability Workbook, chapter 9)"
author: ["Mace, Jennifer","Oertel, Jelena","Thorne, Stephen","Chakrabarti, Arup","Ma, Jian","Yang, Jessie"]
issued: "2018"
publisher: "Google and O’Reilly Media"
link: "https://sre.google/workbook/incident-response/"
accessed: "2026-10-17"
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident Response (The Site Reliability Workbook, chapter 9)

**Provenance.** Read the official chapter, especially Putting Best Practices into Practice / Drills, as an accessible primary account of DiRT after the 2012 Queue article and its ACM PDF returned HTTP 403. The chapter credits Jian Ma and Jessie Yang as contributors. Krishnan's separate article was bibliographically verified but its full text was not read in this run.

**Who is behind it.** Google and PagerDuty practitioners explaining their incident-management practices. Practitioner instruction and selected incidents, not an independent rehearsal evaluation.

## Facts

- Google describes DiRT as a "controlled emergency that doesn’t actually impact customers" (Drills). Teams respond as though the emergency were real and review procedures afterward. Original programme description, as of 2018. ^f1
- The same section distinguishes smaller Wheel of Misfortune exercises and suggests "breaking your test environment" for troubleshooting drills. Original, 2018; these are not all equivalent to production disruption. ^f2

## Views

- Authors recommend periodic drills followed by reports and remedial work. They argue practiced communication and roles reduce confusion, but publish no measured reduction in outage duration attributable to rehearsal (Drills; Conclusion). ^v1

## Summary

The chapter establishes a Google-owned description of DiRT and contrasts it with smaller exercises. It does not specify the production scope of every DiRT test; a customer-protection goal should not be read as evidence that no real operational controls were exercised. The broader chapter uses incident histories to teach command, communications and coordination, not to estimate training effects.

## Key numbers

- No DiRT exercise count, defect-discovery rate or quantitative subsequent-outage comparison.

## Methods and limits

- Instructional chapter with selected cases. Its reference to Weathering the Unexpected is a lead to the 2012 account, not a substitute for reading that original.
