---
type: "source"
kind: "report"
title: "United States v. Sullivan — Order and Amended Opinion"
author: ["McKeown, M. Margaret"]
issued: "2025-11-12"
publisher: "U.S. Court of Appeals for the Ninth Circuit"
link: "https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf"
report-number: "23-927; 3:20-cr-00337-WHO-1"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# United States v. Sullivan — Order and Amended Opinion

**Provenance.** Official amended appellate opinion, read factual account and holdings, especially pp.8,13–19. It supersedes the March 13, 2025 opinion. Sentence checked against DOJ's May 5, 2023 announcement; final review against Supreme Court docket 25-1082. Sullivan Uber breach concealment - Amended appellate opinion and final review - Full text.

**Who is behind it.** Judge M. Margaret McKeown, joined by Judges Johnstone and de Alba, reviewing criminal convictions. Evidence-sufficiency analysis views the trial evidence in the prosecution's favor; distinguish that posture from a consent allegation and from a universal reporting rule.

## Facts

- After learning stolen backups included unencrypted data, Sullivan “did not correct old statements, and instead signed off on new statements” to FTC asserting AWS data was encrypted (p.8). Original appellate account of trial evidence, 2025-11-12. This is the most direct correction-failure example in the reviewed record. ^f1
- The court affirmed obstruction under 18 USC §1505 and misprision under §4 (pp.9–19). Its final disposition is “AFFIRMED.” (p.19). The jury had convicted in October 2022. Original judicial disposition. ^f2
- The amended opinion expressly avoided deciding whether nondisclosure without a personal duty independently suffices under §1505: “We need not resolve this issue.” (p.14). Any instructional error was harmless because evidence necessarily established causing Uber to violate its conceded duty under §2(b) (pp.14–16). Original amended holding; do not attribute the broader holding to it. ^f3
- Later NDA/bug-bounty framing did not retroactively authorize the hack: “Their illegal conduct could not be laundered through an NDA.” (p.18). Original holding on the misprision defense, 2025. ^f4
- DOJ's [sentencing announcement](https://www.justice.gov/usao-ndca/pr/former-chief-security-officer-uber-sentenced-three-years-probation-covering-data) reports “a three-year term of probation” and a $50,000 fine (opening, 2023-05-05). This fact is from the prosecutor's announcement, not the appellate penalty discussion. Its erroneous reference to a summer 2016 preliminary FTC settlement is not adopted here; the NPA dates the proposal to August 2017. ^f5
- Supreme Court [docket 25-1082](https://www.supremecourt.gov/docket/docketfiles/html/public/25-1082.html) records “Petition DENIED.” on June 29, 2026. Rehearing had been denied November 12, 2025. Original docket as checked 2026-10-15; denial is not a Supreme Court merits endorsement. ^f6

## Views

- The court rejects using a later contractual label to erase completed unauthorized access and considers the trial evidence sufficient to establish knowing concealment. Its reasoning concerns deliberate obstruction of an identified investigation and concealment of a felony, not an ordinary incomplete first report. ^v1

## Summary

Sullivan's case links a known erroneous assurance to continued investigative submissions. The issue was not simply that an uncertain initial explanation later changed. The record describes awareness of unencrypted stolen data, failure to correct encryption statements, new assurances, concealment from counsel and misrepresentations to new management.

The November amendment matters. Instead of resolving the broad question whether a person with no personal disclosure duty can be convicted based solely on nondisclosure under §1505, the panel relied on willfully causing Uber to withhold information it concededly owed the FTC. The company's continuing civil investigative demand, described in [[Uber non-prosecution agreement - Admitted concealment facts and cooperation 2022]], supplies the concrete disclosure setting.

The convictions survived rehearing and the Supreme Court denied review in June 2026. No empirical evidence located in this run isolates their effect on other firms' candor or correction practices.

## Key numbers

- Three years' probation; $50,000 fine (DOJ sentencing announcement; ^f5).
- October 2022 conviction; November 2025 amended affirmance; June 29, 2026 certiorari denial (^f2,^f6).

## Methods and limits

Appellate record plus clearly identified original sentence/docket sources. Not a general duty to disclose every breach publicly. No inference that Supreme Court denial approves reasoning; no measured deterrent effect.
