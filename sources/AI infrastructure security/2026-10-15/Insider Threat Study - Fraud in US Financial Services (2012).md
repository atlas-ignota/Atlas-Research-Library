---
type: "source"
kind: "report"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment","Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Insider Threat Study: Illicit Cyber Activity Involving Fraud in the U.S. Financial Services Sector"
author: ["Cummings, Adam","Lewellen, Todd","McIntire, David","Moore, Andrew P","Trzeciak, Randall F."]
issued: 2012
publisher: "Carnegie Mellon University"
doi: "10.1184/R1/6574532.V1"
link: "https://kilthub.cmu.edu/articles/Insider_Threat_Study_Illicit_Cyber_Activity_Involving_Fraud_in_the_U_S_Financial_Services_Sector/6574532/1"
report-number: "CMU/SEI-2012-SR-004"
license: "Internal reproduction and derivative works permitted with copyright and No Warranty notices; see report notice."
---

# Insider Threat Study: Illicit Cyber Activity Involving Fraud in the U.S. Financial Services Sector

## Provenance
Primary CERT/US Secret Service case-file study, funded by DHS Science and Technology. Read the fetched report's research design, detection/response and chronology findings. DOI helper matched the work. PDF route: https://www.sei.cmu.edu/documents/1914/2012_003_001_28137.pdf . Full text: Insider Threat Study - Fraud in US Financial Services (2012) - Full text.

## Who is behind it
CMU SEI insider-threat researchers working with USSS investigators, using federal case files, supplementary records and investigator interviews. DHS funded the study; the notice disclaims agency endorsement. The team develops mitigations from cases it selected; no independent field trial of its recommendations.

## Facts
- The sample has 67 insider and 13 outsider fraud cases (§3.1). Selection required US victims, verified wrongdoing and sufficient detail; prosecution-based selection can bias the sample: "may have caused a selection bias toward insider events that are not typical of all insider offenses" (§2.1, pp.6–7). Original 2012 analysis of cases from 2005 onward. ^f1
- Detection-route information was missing in 45% of all 80 cases: "just under half (45 percent) lacked information on how the incident was detected and by whom" (§3.6.1, p.26). Original study, 2012. ^f2
- Audits discovered 41% where method was known; complaints/co-worker suspicions accounted for 39%; "Only 6 percent of the cases involved fraud-monitoring software and systems" (§3.6.1, p.26). Original study, 2012. The text does not consistently identify the denominator for every percentage and leaves a remainder described as unknown despite the known-method qualification. ^f3
- Forty-seven insider cases had chronology data; mean onset-to-discovery was 32 months: "More concerning are the 32 months between the beginning of the fraud and its detection by the victim organization or law enforcement" (§3.2.1, pp.12–13). Original study, 2012; not a median or data-theft latency specifically. ^f4
- A case investigation began only after the twelfth customer complaint: "it was not until the 12th customer’s complaint that the victim organization conducted an investigation" (Case Example 7, p.27). Surveillance and transaction logs then explained the scheme. Original case-file-derived account, not proof that logs initiated discovery. ^f5

## Views
- The authors say the low recorded software share could reflect effective early prevention/detection keeping cases out of law-enforcement records, missing correlation tools, or staff unable to inspect collected logs (§3.6.2, p.27). They explicitly resist attributing low recorded discovery to detector failure alone; confidence is qualified. ^v1

## Summary
The report supplies unusually explicit discovery-method data and a warning about interpreting it. Audits and people dominated recorded initial discovery, while software contributed a small share. Case Example 7 separates the customer complaint that triggered investigation from the logs used afterward.

These are selected financial-fraud cases, not a representative sample of employees, attempted thefts or monitoring installations. They establish neither software sensitivity nor the incremental effect of monitoring. Information theft involving personal data is included, but banking losses, long-running fraud and a large model-weight export have different harm clocks. The duration statistic measures fraud onset to discovery in the chronology subset and should not be transferred as a forecast of lab detection time.

## Key numbers
- 67 insider + 13 outsider cases (§3.1; f1).
- Detection/actor data missing in 45% of 80 (§3.6.1; f2).
- 41% audit; 39% other nontechnical methods; 6% monitoring software, with denominator ambiguity (§3.6.1; f3).
- 47 chronology cases, mean detection delay 32 months (§3.2.1; f4).

## Methods and limits
Comparative case studies with codebook coding and second-coder review (§2). Public/legal case selection, substantial missingness, mixed insider/outsider sample and no benign control population prevent causal or population-level estimates. Keep discovery, attribution and evidentiary reconstruction separate.
