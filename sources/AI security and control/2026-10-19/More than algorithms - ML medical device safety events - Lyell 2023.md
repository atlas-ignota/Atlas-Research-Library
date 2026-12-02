---
type: "source"
kind: "paper"
title: "More than algorithms: an analysis of safety events involving ML-enabled medical devices reported to the FDA"
author: ["Lyell, David","Wang, Ying","Coiera, Enrico","Magrabi, Farah"]
issued: "2023-04-18"
publisher: "Journal of the American Medical Informatics Association"
link: "http://dx.doi.org/10.1093/jamia/ocad065"
doi: "10.1093/jamia/ocad065"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "All rights reserved; publisher standard publication reuse rights"
---

# More than algorithms: an analysis of safety events involving ML-enabled medical devices reported to the FDA

**Provenance.** Original paper cited by Handley 2024. Read only the authors' abstract reproduced in [Macquarie University's research record](https://researchers.mq.edu.au/en/publications/more-than-algorithms-an-analysis-of-safety-events-involving-ml-en/), retrieved with fetch-source; publisher and PMC routes failed or served challenges, and Europe PMC could not supply the full text. Bibliography verified with bib. Full Methods, tables and disclosures were not read.

**Who is behind it.** Macquarie University's Australian Institute of Health Innovation and Centre for Health Informatics researchers. Expertise in clinical informatics and health-IT safety. Funding and competing-interest declarations could not be checked from the abstract.

## Facts
- The analysis covered “266 safety events” reported “between 2015 and October 2021” (author abstract, Materials and Methods). Original retrospective classification of MAUDE reports, not a cohort of 266 cleared devices. ^f1
- “Problems with data input to ML devices” contributed to 82% of events (author abstract, Results). Device problems comprised 93%, use problems 7%; use problems had relative risk 4.2 for harm, 95% CI 2.5–7. Original within-sample comparison; 2015–October 2021. ^f2

## Views
- Authors favor “a whole-of-system approach” with attention to interactions between users and devices (author abstract, Conclusions). They reason that reported problems extend beyond the algorithm. ^v1

## Summary
This abstract describes a review of 266 MAUDE safety events involving ML-enabled devices. Researchers applied an existing health-IT safety framework to distinguish device and use problems. Input-data problems were prominent; rarer use problems were more associated with harm. The finding concerns contributors among submitted reports, not patient-exposure risk. It complements Handley's explicit AI-involvement coding. Full sampling rules, event deduplication, severity coding and uncertainty beyond the abstract remain unchecked.

## Key numbers
- 266 events; 82% input-related; use-problem harm relative risk 4.2 (95% CI 2.5–7) (abstract; f1–f2).

## Methods and limits
- Abstract-only reading. No installed-device or encounter denominator; algorithm causation cannot be inferred from ML-device membership. Full text wanted before relying on detailed mechanisms.
