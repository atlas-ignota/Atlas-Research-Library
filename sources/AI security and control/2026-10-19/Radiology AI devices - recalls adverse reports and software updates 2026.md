---
type: "source"
kind: "paper"
title: "The absence of full lifecycle risk management for AI-based medical devices in radiology"
author: ["Li, Jia","Guo, Zicong","Guo, Yi","Xiao, Rui","Ding, Yuxiao","Shi, Wenjie","Liu, Wei"]
issued: "2026-05-04"
publisher: "npj Digital Medicine"
link: "http://dx.doi.org/10.1038/s41746-026-02712-4"
doi: "10.1038/s41746-026-02712-4"
license: "CC BY-NC-ND 4.0"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The absence of full lifecycle risk management for AI-based medical devices in radiology

**Provenance.** Original radiology-specific public-record analysis found by a forward search for 2026 recall studies. Read publisher full text through fetch-source and Europe PMC JATS (PMC13346426), especially Results, update definitions and exclusion criteria. [Publisher](https://www.nature.com/articles/s41746-026-02712-4); [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13346426/). Bib supplies May 4 publication; publisher additionally lists July 9, 2026 as version of record.

**Who is behind it.** Zhengzhou University School of Pharmaceutical Sciences and Henan Key Laboratory of Nanomedicine researchers. They report no organizational support for this work and no competing interests. Their strong claims about most manufacturers lacking effective lifecycle management go beyond what public-record silence alone establishes.

## Facts
- **List and endpoint:** The study analyzes “956 radiology AI medical devices” authorized September 1995–September 2025; “429 (44.87%)” had software-version updates (Abstract). FDA-list retrieval and postmarket searches used September 30, 2025 (Methods, Data source). Original record analysis; authorization entries and product/version families are distinct units. ^f1
- **Adverse reports versus products:** “151 adverse events reports” corresponded to “43 different products”; 40 reports concerning 15 products were classified as possibly due to software defects (Results, Statistics on adverse events involving artificial intelligence medical devices in radiology). Thus 34.88% uses the 43 products with reports as denominator, not 956 authorizations or all clinical uses. Original classification as of September 30, 2025. ^f2
- **Recall reports:** “182 recall reports” were retrieved; “124 reports (68.13%) were linked to software defects” (Results, Recall data statistics). These are recall reports, not a reported count of 182 recalled products. The paper does not provide a harmonized overall unique-recalled-device denominator in that Results section. Original study, September 30, 2025 endpoint. ^f3
- **Linked later versions:** “38 reports (30.65%) involving to software version updates for 8 products” followed software-related recalls (Results, Recall data statistics). Denominator 124 software-defect reports. This is a documented subsequent-version link, not an independently verified successful fix in all installations. Original linkage; September 2025. ^f4
- **Version proxy:** Explicit FDA-summary statements of an update or functional enhancement are interpreted as software updates (Methods, Software update identification). Update-interval exclusions include “No version update” and events after the last known next version (Methods, Exclusion criteria and potential bias explanation). This can omit corrective updates not requiring a fresh clearance. Original method; 2026 publication. ^f5

## Views
- Li and colleagues recommend linking adverse-event monitoring, recalls and software updates, with regular surveillance reports. They interpret weak visible linkage as missing lifecycle management; their assertion that updates reduce future failures is not a measured causal intervention effect (Discussion). ^v1

## Summary
The paper connects radiology AI authorizations, adverse reports, recall reports and subsequent software versions. It extends follow-up through September 2025 and gives a useful software-versus-other-cause breakdown. Its 182 recall reports, 124 classified as software-related, and eight product families with documented subsequent versions must remain separate from the 956 authorization entries in the starting list.

The adverse-report subset likewise has its own denominator: 151 reports for 43 products, with software defects implicated in 40 reports for 15 products. These are whole-device software problems, not necessarily learned-model failures. The main Results do not establish an overall percentage of unique devices recalled using a consistent device unit.

Software updates are inferred from FDA decision-summary descriptions and the dates of later authorized versions. This creates a visibility constraint: a corrective patch may not require a new submission, and the absence of a later clearance cannot establish that the manufacturer did nothing. The stated exclusions also select which events can contribute to measured update intervals. A later product version does not independently establish remedy deployment or effectiveness.

The source is useful for locating postmarket cases and describing documentary links between notices and updates. Its broader claims about ineffective manufacturer management and the safety benefit of updates should remain attributed recommendations or interpretations. It provides no clinical-validation stratification comparable to Lee or Windecker.

## Key numbers
- 956 authorizations, 429 with identified updates (Abstract; f1).
- 151 adverse reports / 43 products; 40 software-related reports / 15 products (Results; f2).
- 182 recall reports, 124 software-related; 38 of those linked to later versions across eight products (Results; f3–f4).

## Methods and limits
- Public FDA summary and postmarket-record matching; cause classifications combine problem codes and narratives. No clinical-use denominator.
- Submission-based version tracking misses some updates; “software” does not identify AI causation. A product, authorization, report and installed unit are different objects.
- No overall unique-device recall rate is derived here, and the identical number 182 must not be equated with Lee's differently defined 182 pairings.
