---
type: "source"
kind: "paper"
title: "Artificial intelligence related safety issues associated with FDA medical device reports"
author: ["Handley, Jessica L.","Krevat, Seth A.","Fong, Allan","Ratwani, Raj M."]
issued: "2024-12-03"
publisher: "npj Digital Medicine"
link: "http://dx.doi.org/10.1038/s41746-024-01357-5"
doi: "10.1038/s41746-024-01357-5"
license: "CC BY-NC-ND 4.0"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Artificial intelligence related safety issues associated with FDA medical device reports

**Provenance.** Original brief communication found by searching AI-device MAUDE narratives, then followed backward from Lee's references. Read Europe PMC JATS XML (PMC11615200), including Table 1's original structured rows, Methods and declarations. [Publisher](https://www.nature.com/articles/s41746-024-01357-5); [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11615200/). The EndoTool example was separately traced to FDA report MW5076287, read this session; see its own note.

**Who is behind it.** MedStar Health human-factors, patient-safety and data-science researchers with Georgetown affiliations. Supported by AHRQ grant R01HS026481 and MedStar Health Research Institute; authors declare no competing interests. They advocate an AI safety program with proactive monitoring and assurance. References to the Biden 2023 executive order describe their historical policy context, not its current legal status.

## Facts
- **Retrieval:** MAUDE was searched “through October, 18 2023” by exact or partial match to AI-device “brand name, generic name, or manufacturer name”, retrieving 429 reports (Methods). These are candidate report matches, not 429 verified AI malfunctions or 429 distinct devices. Original search of FDA data. ^f1
- **AI relevance:** “108 (25.2%) were potentially AI/ML related and 173 (40.3%) were unlikely AI/ML related”; 148 (34.5%) lacked enough information to determine contribution (body results and Table 1). Denominator is 429 retrieved reports through October 18, 2023. Original manual classification; Table 1 category and frequency cells were inspected together in structured XML. ^f2
- **Coding threshold:** For potential AI involvement, “the report had to explicitly describe that an AI algorithm was used” and its use had to be associated with the safety issue (Methods). A physician safety leader and human-factors expert independently reviewed reports and resolved discrepancies by consensus. This is possible contribution, not causal adjudication. Original method; 2024 publication. ^f3
- **Named function example:** Table 1 reproduces “Utilizing insulin algorithm software Monarch Endotool” and describes a recommended insulin dose followed by cardiac instability in a patient with low potassium. This is a repeated, deidentified voluntary FDA narrative, not a new clinical investigation. The original is [MW5076287](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfmaude/detail.cfm?mdrfoi__id=7395366&pc=), received April 3, 2018, and independently read here. ^f4
- **Mechanism information remained limited:** Even potentially related reports “lacked sufficient detail to identify how AI/ML contributed” at a level useful for improving technology (body discussion following Table 1). Original qualitative assessment of the reviewed reports, published December 2024. ^f5

## Views
- Handley and colleagues recommend implementation guidelines, proactive algorithm monitoring, methods to trace AI contribution, and FDA mechanisms beyond MAUDE. They reason that frontline reporters may not see algorithms operating behind the scenes; MAUDE was not designed to identify AI-specific clinical errors (body discussion). No intervention effect was estimated. ^v1

## Summary
This analysis asks whether existing patient-safety reports can identify the AI component of medical-device safety problems. It deliberately separates a report about a device that contains AI from a narrative that explicitly associates algorithm use with an incident. Matching the FDA AI-device list against MAUDE yields 429 candidate reports through October 2023. Two specialist reviewers classify 108 as potentially AI-related, 173 as unlikely to be related, and 148 as too incomplete to classify.

The distinctions matter both ways. Most candidate matches cannot be treated as observed AI failures, but an uninformative narrative also cannot establish that AI played no role. Even reports coded as potentially related generally lack the technical detail needed to reconstruct mechanisms or choose a fix. The named EndoTool example describes an insulin recommendation in a complex clinical setting; the researchers do not establish that the algorithm caused the adverse event.

The study proposes a safety program that combines self-reporting with active monitoring, implementation guidance and more traceable investigation. It does not estimate adverse-event incidence because it lacks the number of devices in use, clinical encounters, or complete capture of events. Broad manufacturer-name matching can also retrieve problems outside the AI function. Its contribution is a practical audit of narrative informativeness, rather than a comparative device safety rate.

## Key numbers
- 429 retrieved reports, through October 18, 2023 (Methods; f1).
- 108 potential AI-related / 173 unlikely / 148 insufficient information (Table 1; f2).

## Methods and limits
- One regulator's database, candidate name matching and manual consensus classification. Reporters may not know whether AI contributed. Facility-level reports may contain different details.
- Underlying report dataset is available on request; it is not publicly attached in the article and was not obtained. One published example was independently checked, not the full 108-report subset.
- No clearance cohort denominator or clinical-validation comparison; do not compare 25.2% with a percentage of cleared devices recalled.
