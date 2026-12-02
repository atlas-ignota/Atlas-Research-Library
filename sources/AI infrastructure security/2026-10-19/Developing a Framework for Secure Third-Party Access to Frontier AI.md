---
type: source
kind: report
title: "Developing a Framework for Secure Third-Party Access to Frontier AI"
author: ["Hurel, Louise Marie","Glantz, Elijah","Cuthbert, Daniel"]
issued: 2026-05-12
publisher: "Royal United Services Institute"
link: "https://www.rusi.org/explore-our-research/publications/research-papers/developing-framework-secure-third-party-access-frontier-ai"
accessed: 2026-10-19
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Developing a Framework for Secure Third-Party Access to Frontier AI

**Provenance.** RUSI SAFA Taskforce report; publication date checked on RUSI's landing page and content read in the [publisher PDF](https://static.rusi.org/secure-third-party-access-to-frontier-ai-2026-final.pdf). Read methodology, access taxonomy, threat discussion and control recommendations. Numeric risk ratings in the extracted matrix were not independently validated and are not reproduced as measurements here.

**Who is behind it.** RUSI cyber-security researchers Hurel, Glantz and Cuthbert convened developers, evaluators and security specialists. The project was supported by Google (p.iv); RUSI says the views need not represent Google. That is relevant when assessing a framework balancing developer IP concerns against access. The report discloses LLM assistance for early literature review, proofreading and presentation (p.v).

## Facts

- The report reflects "engagement with 39 experts" through three workshops, October–December 2025, followed by review in January–February 2026 (Methodology, p.v). As of May 12, 2026; original research process, not 39 tested institutions. ^f1
- Its research explicitly excludes evaluation by "government regulators or law enforcement" (Methodology, p.v). As of publication; original scope statement. This scope statement does not itself document UK AISI or US CAISI security controls. ^f2
- Its three levels distinguish "AL1 (black-box access)", "AL2 (grey-box access)" and "AL3 (white-box access)" (p.11). As of publication; the report's taxonomy draws on Charnock et al., separately read in this run. Hosted fine-tuning and selected internal signals belong to an intermediate category; full internal access is a different arrangement. ^f3

## Views

- The authors propose combining technical, procedural and contractual controls, including "no-export environments", evaluator-scoped access and secure handling of transcripts, with IP and destruction clauses (Table 4, p.31, Model Theft row). These are recommended controls, not published obligations in signed evaluator agreements. ^v1
- For credential compromise they recommend hardware-backed MFA, least privilege, breach notification and assessment of evaluator security before access; for persistence, automatic credential expiry and offboarding procedures (Table 4, p.31). No numerical reduction in theft risk is established. ^v2
- They argue that access revocation and credential management matter across every tier and that direct write access to internals creates greater tampering risk (Key Patterns, p.29). Risk rankings are workshop judgments, not empirical incident frequencies. ^v3

## Summary

This is a security framework specifically for the third-party access relationship, rather than a generic model-weight hardening guide. It connects different assets exposed during evaluation—queries, outputs, model internals, configuration, training and evaluation information, scaffolding and infrastructure—to possible theft, reconstruction, jailbreak, weaponisation, accidental disclosure, credential compromise and persistent access.

Its central useful distinction is between the level of model access and the controls surrounding that access. Even black-box queries expose outputs and credentials. Deeper access can allow stronger tests while exposing internal information or permitting modifications. The authors recommend deliberately scoping permissions to the evaluation, limiting exported information, monitoring activity and putting contractual duties alongside technical controls.

Table 4 assigns control responsibilities to the developer or jointly to developer and evaluator. It offers no-export environments and enclaves for weights, secure storage and retention rules for completions, personnel screening, data-destruction requirements, time-limited access and termination procedures. The discussion also recommends a shared vocabulary, minimum security practices and feedback from incidents. These are proposals for the ecosystem, not findings that the named controls are already standard or effective.

The evidence base is workshops and consultations with 39 experts, plus literature. Google supported the project, and government regulator access is outside its stated scope. The access-risk matrix should therefore be used as a structured set of hypotheses and control options. It is not a quantitative model of compromise likelihood, an assessment of any institute's actual security, or an inventory of executed agreements.

## Key numbers

- Three workshops; 39 experts; October–December 2025 workshops and January–February 2026 review (p.v; f1).

## Methods and limits

Qualitative synthesis and expert judgments. The PDF table was read for control categories; no numeric matrix cell is used here. The methodology says risks and mitigations are not exhaustive. No contract audit or measured control-effectiveness study.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/RUSI Evaluator Access - Proposed Weight Protection and Revocation Controls.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: RUSI Research Papers, May 2026, SAFA-TF report.

**Who is behind it.** Google-supported project, with disclaimer views do not necessarily represent Google. Hurel at RUSI cyber/tech; Glantz at RUSI organised crime/policing; Cuthbert Santander Global Head of Cyber Security Research and OWASP contributor. Workshop includes frontier labs.

### Facts

- Report draws on three workshops held October-December 2025 and overall engagement with 39 experts. Exact excerpt: "the paper reflects engagement with 39 experts" (Methodology, printed p.v). As of May 2026. Original research-process disclosure. ^c1imp-20261019-30-f1
- Its access-risk severity assignments are provisional judgments. Exact excerpt: "merely indicative rather than conclusive" (Access-Risk Matrix discussion, printed p.23). As of May 2026. Original limitation on workshop-derived framework. ^c1imp-20261019-30-f2

### Reading limits

Read frontmatter, methodology, matrix caveat, sampled mitigation table and empirical-validation recommendation/biographies. No incident-original verification, signed agreements or implementation tests. Table alignment for particular responsibility columns not independently visually checked.
