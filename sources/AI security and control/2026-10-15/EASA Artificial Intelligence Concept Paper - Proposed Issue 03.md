---
type: "source"
kind: "report"
title: "EASA Concept Paper: Guidance for Safety-Related Artificial Intelligence Applications — Proposed Issue 03"
author: ["European Union Aviation Safety Agency"]
issued: "2026-06-03"
publisher: "European Union Aviation Safety Agency"
link: "https://www.easa.europa.eu/en/document-library/general-publications/easa-artificial-intelligence-concept-paper-proposed-issue-3"
report-number: "Proposed Issue 03"
accessed: "2026-10-15"
license: "EASA website permits reproduction with source acknowledgment, save where otherwise stated"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EASA Concept Paper: Guidance for Safety-Related Artificial Intelligence Applications — Proposed Issue 03

**Provenance.** Regulator concept paper, found by checking for successors to the 2024 ML guidance. Closely read pp.5–7,21–24,37–41,106–110,152 and the assurance-level table; other sections searched or skimmed. Original [239-page PDF](https://www.easa.europa.eu/sites/default/files/dfu/easa_concept_paper_guidance_for_artificial_intelligence_applications_proposed_issue_03.pdf). Its generic proprietary-document footer is recorded; [EASA's reuse policy](https://www.easa.europa.eu/en/copyright-disclaimer) authorizes reproduction with acknowledgment, and no separate confidentiality or permission-only restriction was found.

**Who is behind it.** EU aviation regulator. A public consultation proposal reflecting regulator research, industry standards work and certification discussions. Its authority is prospective and project-dependent; it is not an adoption notice or evidence that a particular tool has passed qualification.

## Other versions of this work

- [Issue02, Guidance for Level1 & 2 Machine Learning Applications](https://www.easa.europa.eu/en/document-library/general-publications/easa-artificial-intelligence-concept-paper-issue-2), published March6,2024. Read its foreword/introduction and learning-assurance discussion, printed pp.4–7,13–14. Retrieved original PDF: downloads/ec02faf86cb6c163.txt. It is an earlier version of this concept-paper programme, retained here rather than in a duplicate note.
- Proposed Issue03 expands to reinforcement learning, logic/knowledge approaches, hybrid AI and advanced automation. The [release announcement](https://www.easa.europa.eu/en/newsroom-and-events/news/easa-releases-latest-issue-its-concept-paper-artificial-intelligence) opened consultation through August12,2026; the inspected publication record still labels it proposed as of October15.

## Facts

- The proposed text says anticipated MOC are not "a binding set" (p.6). As of June2026 proposal; original explicit status limitation. ^f1
- It expressly includes "AI-based development and verification tools" used to develop approved products/equipment (C.1, p.23). As of the proposal; original scope statement. ^f2
- Its tools approach anticipates "domain-specific risk-based filtering" for tools requiring qualification, under step2 of RMT.0742 (B.5.10, p.21). As of June2026; proposed future mechanism. ^f3
- Table2 has an "AL / TQL" column: supervised learning, reinforcement learning and LKB reach AL3/TQL3; unsupervised learning and large off-the-shelf models reach AL5/TQL5 (C.1, p.24). As of the proposal; these are limits on AI constituents within this proposed assurance framework, not permission for an unchecked LLM to generate any DAL's product. ^f4
- Integral-process objectives include configuration "reproducibility" and model/data/tool configuration items (C.3.6, pp.106–108). As of the proposal; original objectives. ^f5

## Views

- EASA proposes risk-proportionate assurance and organization processes, including allocated responsibility, competence, change control and approval-basis discussions. It does not assign legal responsibility to an AI itself (C.5–6). No numerical confidence in the policy approach is stated. ^v1
- Its assurance-level notes reject taking architecture credit for two supposedly independent ML constituents until functional/item independence is adapted for ML (p.24). This is especially relevant to having related AI systems generate and verify the same artifact. ^v2

## Summary

Issue03 is materially more relevant to AI-assisted development than a summary restricted to onboard neural networks would suggest. It explicitly reaches development and verification tools used by approved organizations. But the document repeatedly separates anticipated objectives and possible means of compliance from definitive requirements or an assurance of final approval. An applicant would still need a project-specific basis, applicable development assurance, credible verification and justified tool use.

The proposed framework limits acceptable criticality by AI technology and treats large off-the-shelf models more restrictively than supervised models whose design process can be controlled. These limits attach to an AI constituent's assigned role and hazard contribution; they are not a universal ban on independently verified AI-authored source code in high-assurance software. The risk filter for operational tools is explicitly part of future rulemaking deployment.

The earlier Issue02 concentrates on Level1/2 ML, representativeness, generalization and robustness through learning assurance. Those ideas address an operational learned component; they must not be substituted for tool qualification when the deployed software is conventional code written with AI. Read alongside [[EASA NPA 2025-07 - AI trustworthiness]] for the separate, unusually explicit proposed restriction on AI verification of AI-generated artifacts.

## Key numbers

- Proposed Issue03: June2026, 239 printed pages; Table2 p.24 sets AL/TQL3 or5 limits depending on technique.
- Issue02: March2024, 283 printed pages; earlier concepts and scope, not an adopted GenAI development standard.

## Methods and limits

Conceptual regulatory guidance and demonstrators, with selected sections closely read. No accepted AI code/test/proof certification case is established. Extracted fonts lose some letters in graphics and a few passages; quoted anchors were chosen from legible source text. Full-text graphical/table details require the original PDF.

## 2026-10-19 — codex-1 — gpt-6

### Provenance and edition

Read Issue 02 itself, especially printed pp.4,6,12,20,56,63–82,131–132, from the [official PDF](https://www.easa.europa.eu/en/downloads/139504/en), retrieved with fetch-source and checked against its title and printed page footers. This is the earlier edition of the same concept-paper programme, retained in this note. The [publication page](https://www.easa.europa.eu/en/document-library/general-publications/easa-artificial-intelligence-concept-paper-issue-2) gives publication date 6 March 2024, while its visible page-update date is 19 April 2024. Neither is the June 2026 proposed Issue 03 date. Issue 02 is regulator guidance with anticipated means of compliance (MOC), not a published consensus standard or a product approval. Bibliography: page; no DOI/arXiv identifier.

### Facts — Issue 02 operational ML

- **Status and safety scope.** EASA describes these as a first set of objectives and explicitly says they are not "definitive or detailed guidance" (p.4). A project may refer to the paper through a Certification Review Item; the paper does not warrant final approval (p.6). As of March 2024; original regulator statements. ^f19i2-status
- **Criticality and adaptation limits.** Supervised-learning constituents initially exclude IDAL A/B, SWAL 1/2 and AL 1/2/3 items; unsupervised constituents initially allow only IDAL D/SWAL 4/AL 5 (p.12). LM-02's anticipated MOC excludes "online learning" (p.68). These are Issue 02's limits, not limits inferred from the later draft. As of March 2024; original guidance. ^f19i2-scope
- **Data evidence.** DA-04 calls for data-quality requirements covering origin, annotation, accuracy, integrity, pipeline traceability, completeness, representativeness and dataset independence (p.56). DM-06 calls for "three separate data sets" for training, validation and test (p.63); DM-07-5 says the test set should have no common data point with training/validation, ideally use real data supplemented where appropriate, and permits a high-fidelity-model exception for surrogate models (p.67). As of March 2024; original anticipated objectives/MOC. ^f19i2-data
- **Generalisation evidence.** LM-04 asks applicants to provide "quantifiable generalisation bounds" (p.68); LM-14 calls for verification using the test dataset and recorded evidence that the anticipated bounds hold (p.73). The discussion distinguishes probabilistic bounds on the development-to-operation performance gap from a guarantee for every input, notes that complexity-based bounds for large neural networks can be impractically loose, and allows testing-based bounds with a large additional test set (pp.69–70). As of March 2024; EASA's objectives and explanation, drawing on CoDANN and cited statistical-learning research rather than a new empirical result. ^f19i2-generalisation
- **Performance and robustness evidence.** LM-09 documents test-set performance and feeds the final metrics back into the safety assessment; LM-12 covers stability across the ODD and LM-13 adverse-condition robustness (pp.71–73). IMP-06 checks preservation of model properties after conversion/optimisation/implementation; IMP-08–11 cover deployed inference performance, perturbations, adverse conditions and integration. IMP-10's anticipated MOC includes "OoD test cases" (pp.76–78). As of March 2024; original objectives. ^f19i2-robustness
- **Runtime protection is justified in the safety case.** SRM-01 calls for deciding whether residual gaps in learning assurance or explainability need additional protection; SRM-02 describes monitoring, passivation and recovery through a "traditional backup system" and, where relevant, an end-user switch-off (pp.131–132). The mitigation itself is subject to safety assessment, verified safety requirements and, if needed, independence requirements. It cannot compensate for missing trustworthiness-analysis objectives such as safety assessment or information security. As of March 2024; original anticipated MOC, not a universal monitor requirement. ^f19i2-monitoring

### Views

- EASA treats completeness/representativeness as prerequisites for claims about unseen data, but says assessing completeness is case-specific, uses several methods and often substantial expert judgement (DM-07, pp.64–66). This is a regulator assessment of unresolved assurance work, with no numerical confidence stated. ^v19i2-completeness
- EASA anticipates iteration: using a test result to modify the model can invalidate that test set and require a new independent set (C.3.1.6, p.71). This is a process safeguard against turning evaluation evidence into training feedback. ^v19i2-retest

### Summary

Issue 02 gives an applicant a chain of evidence from an explicitly bounded operational design domain (ODD), through controlled data and training, to the implemented inference model. The data package needs traceable origins and transformations, justified labels and sampling, coverage of the ODD, and independent evaluation data. The applicant defines performance and robustness criteria for the use case; the paper does not prescribe one accuracy threshold for all aviation functions. Generalisation is an explicit objective, including recorded evidence from the test set, rather than an assumption that a training score transfers to operations.

The learning-assurance process supplements conventional development assurance. Conversion, quantisation and target-platform differences can change behaviour, so evidence about the trained mathematical model must connect to the deployed constituent and its system integration. Configuration management includes model, dataset and transformation-tool versions (p.80).

Runtime monitoring with passivation and a conventional backup is one proposed way to address justified residual assurance gaps. The monitor/backup needs its own safety assessment; merely adding a monitor does not establish adequate coverage or independence. The guidance's supervised/unsupervised criticality restrictions and exclusion of online adaptation are essential context for any later claim that a product followed it. No approved product was established from this paper's illustrative use cases.

### Key numbers and reading limits

- Issue 02: 283 printed pages; March 2024. Three dataset roles are specified by DM-06, not a prescribed train/test percentage.
- Read the sections cited above; other parts were searched or skimmed, not exhaustively reviewed. Equations and some graphical text in the helper extraction are corrupted; no mathematical formula or table value is transcribed as evidence here.
- The document carries an all-rights-reserved/proprietary footer. [EASA's reuse policy](https://www.easa.europa.eu/en/copyright-disclaimer) authorizes reproduction with source acknowledgment; it supplies a reuse permission beyond the plain footer. The full text preserves this attribution and flags conversion losses.
