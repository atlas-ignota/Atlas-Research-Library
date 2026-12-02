---
type: source
kind: report
title: "United States v. Evgeny Viktorovich Gladkikh — Indictment"
author: ["United States Department of Justice"]
issued: 2021-06-29
publisher: "United States District Court for the District of Columbia"
link: "https://www.justice.gov/usao-dc/press-release/file/1486876/dl"
report-number: "1:21-cr-00442-CJN, Document 1"
accessed: 2026-10-16
license: "US government work"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# United States v. Evgeny Viktorovich Gladkikh — Indictment

**Provenance.** Original grand-jury indictment filed June 29, 2021 and publicly unsealed March 24, 2022, found through the DOJ release. Read OCR of all 17 pages and visually checked the cover and central incident pages 6–10. [Unsealing release](https://www.justice.gov/usao-dc/pr/four-russian-government-employees-charged-two-historical-hacking-campaigns-targeting).

**Who is behind it.** US federal prosecutors present criminal allegations against an employee of TsNIIKhM's Applied Development Center. An indictment is an allegation, not an adjudicated finding; no later case disposition was established in this reading.

## Facts

- The indictment alleges DCS engineering-workstation access through a historian and stolen administrative credentials, then SIS access (pp. 7–8, paragraphs 25–26: "stolen administrator login credentials"). Original prosecution account of May 2017. ^f1
- It alleges malware installation on June 2 with the key in "program" mode, followed within minutes by a fault-triggered emergency shutdown (p. 8, paragraph 28). Original allegation about the first trip. ^f2
- It alleges another installation on August 4, again in program mode, after which a detected malware fault "triggered another emergency shutdown" (p. 9, paragraphs 31–32). Original allegation about the second trip. ^f3
- US-facility access attempts in 2018 were "unsuccessful" (p. 3, paragraph 4; pp. 11–12, paragraphs 41/43). Original allegation; no successful US SIS compromise is established here. ^f4

## Views

- Prosecutors infer an intention to gain destructive capability beyond shutdown because DCS access already permitted shutdown and the subsequent SIS malware could disable or alter safety functions (pp. 9–10, paragraphs 35–36). This is attributed intent/capability, not an observed explosion. ^v1

## Summary

The indictment adds a dated access narrative and two distinct safety-triggered shutdowns. It links the alleged operators to a Russian government research institute, identifies sulfur recovery and burner management among affected safety functions, and describes later efforts to learn about the victim's safety response. The foreign victim is anonymized; the document itself should not be cited as naming a Saudi plant.

The 2018 US campaign is a separate unsuccessful attempt described through public-information reconnaissance, injection attempts and vulnerability scanning. It must not be merged with either the 2017 installations or Mandiant's separately disclosed second-facility intrusion. Counts of charges likewise do not count facilities or accidents.

## Key numbers

- Two alleged 2017 emergency shutdowns: June 2 and August 4 (paragraphs 28/31–32).

## Methods and limits

Public charging narrative; underlying investigative exhibits and defense response are not supplied. Alleged damage/property offenses do not establish physical destruction of process equipment. OCR companion is not authoritative legal transcription.
