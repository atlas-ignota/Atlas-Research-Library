---
type: "source"
kind: "report"
title: "InsurSec Report 2026"
author: ["At-Bay"]
issued: "2026-04"
publisher: "At-Bay"
link: "https://www.at-bay.com/wp-content/uploads/2026/04/At-Bay-2026-InsurSec-Report.pdf"
accessed: "2026-10-16"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# InsurSec Report 2026

**Provenance.** Read key findings, Akira/EDR/MDR discussion and methodology in the official PDF, found during the control-to-claims search. This note records the bounds of incident-conditional evidence; it does not summarize the whole annual report.

**Who is behind it.** At-Bay sells the MDR product whose performance it describes as well as cyber insurance. Its marketing examples and portfolio claims have no independent comparator supplied here.

## Facts

- The report says 60% of Akira victims had leading EDR and that the only observed Akira victims avoiding full encryption had EDR with round-the-clock MDR (pp. 5, 21–22). It further reports “not a single At-Bay MDR customer filed an Akira claim in 2025” (p. 22). Original portfolio/investigation result, 2025 events; the MDR customer count and insured time at risk are undisclosed. ^f1
- The aggregate dataset is “more than 100,000 policy years” (p. 4), with methodology covering 2021–Q1 2026 (p. 43). That aggregate is not the MDR/Akira denominator. Controls come from mixed underwriting, through-policy and claim-investigation records; no adjusted adopter comparison is disclosed. Original methods, April 2026. ^f2

## Views

- At-Bay favors continuous managed detection/response over unattended EDR installation, reasoning that stopping lateral movement before encryption reduces business interruption. The selected survivor pattern does not establish an MDR survival rate: P(MDR | not encrypted) is not P(not encrypted | MDR). ^v1
