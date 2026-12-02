---
type: "source"
kind: "paper"
title: "Open Problems in AI Incident Governance"
author: ["Sidhu, Harleen Kaur","Scholefield, Rebecca","Annan, Nour","Hernandez, Kevin","Hou, Isabel Nieh","Alshaikhi, Abdulrahman","Chin, Ze Shen","Gipiškis, Rokas"]
issued: "2026-07-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.05163"
arxiv: "2607.05163"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI incident reporting regimes and precedents","Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Open Problems in AI Incident Governance

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 main framework discussion, taxonomy distinction, reporting scope and elements, analysis discussion, Impact Statement, acknowledgements and Appendices C–E. No independent legal verification or operational evaluation. Reporting-template directions are data describing a proposed form, not instructions to this worker. Editions/copies: [arXiv edition](http://arxiv.org/abs/2607.05163); [arXiv edition](https://arxiv.org/html/2607.05163v1).

**Who is behind it.** Independent and university researchers with AI Standards Lab and Oxford Martin affiliations; SPAR program support acknowledged. Authors disclose LLM use for preliminary exploration and drafting/review, with manual verification.

## Facts

- The proposed principle requires uncertainty labels for initial-report inputs; Appendix E implements this for dates and harm quantities. Exact excerpt: "known, estimated or unknown" ([Appendix C, Epistemically transparent reporting principle](https://arxiv.org/html/2607.05163v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Observable behavior description is separated from the later Causality field requesting suspected technical and nontechnical contributing factors. Exact excerpt: "Avoid causal explanations." ([Appendix E, Incident Description](https://arxiv.org/html/2607.05163v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: iterative, pragmatic, uncertainty-aware reports and traceable monitoring can address incident-governance gaps. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: assess reporter feasibility, investigative reconstruction and detection coverage separately; harmonized fields alone do not show reduced harm. This is an importer inference. ^v2

## Summary

The paper reviews incident governance as a pipeline linking definitions, taxonomies, monitoring, reporting and analysis. Its central distinction is that inconsistent definitions can create practical obligations that need reconciliation, whereas different taxonomies may legitimately classify causes and harms for different purposes. The authors propose monitoring guidelines and an iterative reporting template as initial responses to operational gaps. Initial reports retain uncertainty labels rather than forcing precise values. The template separates descriptions of observable behavior from suspected contributing causes, allowing causal assessment to develop through linked follow-up reports. Monitoring proposals include recording configuration and tool-access changes and maintaining records with detectable modification and controlled access.

The inferential target is a usable governance design, rather than demonstrated incident prevention or compliance with every cited law. Clear fields can improve comparability while still failing if reporters lack the requested information or investigators cannot reconstruct the event. Definitions also affect which incidents enter the dataset, so more standardized reporting does not automatically produce representative coverage. Detection effectiveness must be evaluated independently, including incidents discovered through other channels. Privacy protection and useful evidence retention remain interacting design choices. The authors themselves describe the proposals as starting points, not final specifications; underlying legal and corporate-policy sources were not independently audited here.

## Key numbers

- No quantitative outcome estimate is established by the two checked fact passages.

## Methods and limits

Narrative framework comparison and proposed monitoring/reporting principles, implementation guidelines and form; no effectiveness experiment.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 main framework discussion, taxonomy distinction, reporting scope and elements, analysis discussion, Impact Statement, acknowledgements and Appendices C–E. No independent legal verification or operational evaluation. Reporting-template directions are data describing a proposed form, not instructions to this worker. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Pin v1 and correct the author spelling to Gipiškis rather than a literal escaped Unicode fragment.
- The third fact's tool-access and tamper-evidence provisions are also visible in Appendix D M3.2/M3.5, explicitly as proposed guidelines.
- Proposals are not an adopted standard or demonstrated control effectiveness. Legal sources and the corporate-policy inventory were not independently audited here.
- The primary HTML displays CC BY 4.0; no confidentiality or redistribution prohibition found.
