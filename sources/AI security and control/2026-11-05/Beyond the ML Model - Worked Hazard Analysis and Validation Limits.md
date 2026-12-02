---
type: "source"
kind: "paper"
title: "Beyond the ML Model: Applying Safety Engineering Frameworks to Text-to-Image Development"
author:
  - "Rismani, Shalaleh"
  - "Shelby, Renee"
  - "Smart, Andrew"
  - "Delos Santos, Renelito"
  - "Moon, AJung"
  - "Rostamzadeh, Negar"
issued: "2023-08-08"
publisher: "Proceedings of the 2023 AAAI/ACM Conference on AI, Ethics, and Society"
arxiv: "2307.10312"
doi: "10.1145/3600211.3604685"
link: "https://doi.org/10.1145/3600211.3604685"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["System hazard analysis and coverage for AI"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2307.10312v1"
---

# Beyond the ML Model: Applying Safety Engineering Frameworks to Text-to-Image Development

## Provenance
Exact arXiv 2307.10312v1 HTML read, alongside DOI-verified AIES publication metadata. First preprint date is 19 July 2023; the helper gives 8 August 2023 for the proceedings edition. The HTML explicitly licenses this edition CC BY 4.0. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
McGill and Google Research researchers apply safety-engineering methods to text-to-image development. Funding includes NSERC and the lead author’s part-time Google Research internship. Four authors had FMEA/STPA training or practice, but none had more than ten years of safety-engineering experience (§3.4).

## Facts
- Authors apply FMEA and STPA to data processing, model integration and artistic use, informed by 15 artists and eight industry experts (§3.1). They call the analysis "solely illustrative", not complete (§1). As of 2023-07-19. Original author-reported study. ^f1
- A worked unsafe control action is "New filters are not designed in time for product deployment" (§4.2/Table 4). Missing feedback between output filtering and the product team can produce inappropriate constraints (§4.2). These are identified potential hazards, not observed incident frequencies. As of 2023-07-19. Original author-reported study. ^f2
- Validation compares findings with the "current conversation in the literature" (§5.3). No comprehensive hazard ground truth, independent replication or measured post-mitigation improvement is established. As of 2023-07-19. Original author-reported study. ^f3

## Views
- Rismani and colleagues argue that safety analysis should cover organizational interactions and control feedback, beyond model behavior alone (§§4–5). Their comparative-literature validation is explicitly limited; they do not claim calibrated hazard recall or controlled superiority of STPA over FMEA. ^v1

## Summary
The paper demonstrates how failure-mode and effects analysis and systems-theoretic process analysis can frame risks in text-to-image development. It examines data processing, model integration and artistic use, informed by three workshops with fifteen artists and interviews with eight industry experts (§3.1). Recruitment was purposive and used snowball methods. The authors describe the analysis as illustrative, so its hazard lists should be read as worked examples rather than a complete catalogue or an estimate of incident prevalence.

The examples connect organizational controls with technical outcomes. One unsafe control action is delayed development of new filters before product deployment, associated with missing or inadequate feedback between the filtering process and responsible product actors (§4.2, Table 4). These are modeled potential failures, not observed frequencies of deployment incidents. Applying both frameworks shows that sociotechnical relationships can be made explicit, but the paper is not a controlled comparison establishing which hazards only one framework detects. Validation compares the analysis with existing literature (§5.3). There is no comprehensive external hazard ground truth or measured improvement after implementing the proposed controls. Results depend on scope, assumptions, analyst expertise and incentives. The study therefore supplies concrete analysis prompts and a method demonstration while leaving coverage, reproducibility and post-mitigation effectiveness uncertain.

## Key numbers
- 15 artists in three workshops; 8 industry expert interviews (§3.1).

## Methods and limits
One text-to-image case study; qualitative workshop/interview input and analyst-applied frameworks. Literature comparison cannot establish complete detection or a safety guarantee.
