---
type: "source"
kind: "report"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Civil litigation and AI incident evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
author: ["De Freitas Adiwarsana, Daniel"]
publisher: "United States District Court, Middle District of Florida"
title: "Deposition of Daniel De Freitas Adiwarsana, August 29, 2025 — public redacted filing in Garcia v. Character Technologies"
issued: "2025-08-29"
link: "https://storage.courtlistener.com/recap/gov.uscourts.flmd.433581/gov.uscourts.flmd.433581.226.3.pdf"
report-number: "6:24-cv-01903, Doc. 226-3, filed 2025-11-17"
---

# De Freitas — historical Character.AI safety controls

**Provenance.** Read targeted transcript pp.57–61, 65–73 and 75–91 in the public redacted 258-page filing. Testimony August 29; filed November 17. Header retains "Conf."; Doc.221 p.6 confirms a Highly Confidential designation. No library full text under the instruction against reproducing documents marked confidential, despite public availability.

**Who is behind it.** Character cofounder and former technical leader testifying under oath in a suit against him and the companies. His expertise concerns systems during his tenure; recollection, defense incentives, attorney objections and expressly limited current knowledge constrain inference.

## Facts

- He describes common age treatment: "We treated the 25-year-olds like we treat the 13-year-olds, basically." (87: 14–16). Original sworn testimony, August 29, 2025, about his prior tenure. On p.88 counsel expressly excludes current practice, and he disclaims current knowledge. ^f1
- Asked about Character's own parental controls, apart from operating-system controls, he answers "As far as I know, no." (91: 7; question pp.89–91). Original limited-knowledge testimony about historical systems, not a claim about later Parental Insights. ^f2
- He acknowledges classifier fallibility: "the systems are not perfect." (81: 19). Context describes conversation-history inputs to classifiers and cases where users bypassed rules (pp.77–85). Original testimony about design and experience, not an audited error rate. ^f3

## Views

- De Freitas presents classifiers trained on human labels, contextual screening and updates informed by failure examples as a safety process (pp.65–85). His account asserts engineering effort without supplying a complete incident register, acceptance thresholds or independently verified corrective actions. ^v1

## Summary

The transcript exposes more specific design and responsibility claims than a general corporate safety announcement. De Freitas describes classifiers considering user inputs, selected previous responses and character definitions. He discusses crowdworker labels for harmful-content categories, examples of safeguards being bypassed and his claim that examples informed later improvements. He also describes swipe-prediction training and reduced swiping as a product/model-selection signal (pp.58–61). None of these statements quantifies safety effectiveness or establishes the sequence of the particular fatal incident.

The most useful historical boundary is age treatment. His answer treats the restrictions for thirteen-year-olds as a common floor for older users. Asked whether Character itself supplied parental controls, he distinguishes its system from protections supplied by the phone or operating system and ultimately gives a qualified negative answer. These answers concern his tenure; the examiner and witness make that temporal scope explicit. They should not be described as admissions about November 2025 or October 2026 product features.

The record also illustrates the importance of reading exhibits rather than repeating adversarial summaries. A plaintiff brief points to a different transcript page for the age-treatment passage. This note uses the actual public transcript's stamped p.87 and the limiting discussion on p.88. Sworn testimony is stronger evidence of what the witness said than a complaint, but is still disputed testimony, not a court finding that the system caused harm or that its safeguards uniformly failed.

## Key numbers

- Age examples 13 and 25 (p.87); parental-control question concerns under-16 users (pp.89–91). These are design categories, not measured injury risks.

## Methods and limits

Targeted reading, not a review of all 258 pages. No raw user messages copied. No independent code, classifier test set, live alert log or fix verification obtained.
