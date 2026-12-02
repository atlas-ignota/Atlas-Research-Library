---
type: "source"
kind: "paper"
title: "The AI Assessment Sandbox Configurator: A Framework to Support Technical Assessment in AI Regulatory Sandboxes"
author: ["Buscemi, Alessio","Castignani, German","Pagani, Daniele","Cordy, Maxime","Cabot, Jordi"]
issued: "2026-10-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.01539"
arxiv: "2610.01539"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI regulatory sandboxes", "AI assurance professions and certification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The AI Assessment Sandbox Configurator: A Framework to Support Technical Assessment in AI Regulatory Sandboxes

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read sections 4.2, 4.3, 4.9, 4.10, 5, 6 and conclusion; not code. Editions/copies: [arXiv edition](http://arxiv.org/abs/2610.01539); [arXiv edition](https://arxiv.org/html/2610.01539).

**Who is behind it.** A developer preprint; LIST serves as external technical tester in the pilot, and EUSAIR consortium has the competent-authority-equivalent role. Acknowledgments name Luxembourg AI Factory support. Project team itself verifies the current Core plugins.

## Facts

- Integrated across LLM safety/robustness and classical ML; validation limited to current plugins. Exact excerpt: "10 plugins" ([4.2 Catalogue of AI Tests and Controls](https://arxiv.org/html/2610.01539)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Section 5 describes Italian startup DPIA assistant, two plugins executed externally; execution engine, qualification and end-to-end trail untested. Exact excerpt: "no audit logs were generated in the pilot" ([6.3 Limitations and Roadmap](https://arxiv.org/html/2610.01539)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Buscemi and coauthors argue that stable interfaces and harmonized reporting could make assessment findings reusable across jurisdictions, conditional on wider adoption. No quantitative confidence level was stated in the passages examined. ^v1
- Buscemi and coauthors emphasize that sandbox effectiveness depends on what is tested and how results are interpreted; the Configurator supports structure but cannot make those judgments. No quantitative confidence level was stated in the passages examined. ^v2

## Summary

The Configurator is infrastructure for producing comparable technical assessment evidence in AI regulatory sandboxes. Its catalogue connects heterogeneous tools through a plugin interface and shared data model, then exposes harmonized results in dashboards and reports tailored to different audiences. The paper describes ten integrated plugins across LLM trustworthiness and classical machine-learning performance domains. A pilot assessed an Italian startup's multilingual DPIA assistant using two externally executed plugins. It exercised data harmonization and reporting while leaving qualification, the execution engine and the end-to-end immutable audit trail untested. No pilot audit logs were generated. Authors explicitly limit the pilot to feasibility of the layers covered and treat broader regulatory usefulness as prospective. The architecture may reduce formatting and integration costs; it does not by itself decide whether the chosen tests are sufficient, independent or substantively valid. The same shared schema allowed external test outputs to enter the dashboard without bespoke changes to its core logic. That is evidence about modular integration, not the reliability of every assessment tool. Test selection remains manual, with the tester consulting the provider and the authority able to require a minimum set. Only the project-maintained Core tier operates; external verification tiers remain planned. The paper accordingly leaves open catalogue governance, legal recognition of test mappings and generalization beyond the currently integrated domains.

## Key numbers

- Section 5 describes Italian startup DPIA assistant, two plugins executed externally; execution engine, qualification and end-to-end trail untested. (6.3 Limitations and Roadmap; see Facts.)

## Methods and limits

Architecture derived from regulatory obligations and consultations, checked against ten current plugins; one early-stage pilot using imported external results. Current team-reviewed Core tier only. Novel domains, generator reliability and full execution/custody remain open.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read sections 4.2, 4.3, 4.9, 4.10, 5, 6 and conclusion; not code. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
