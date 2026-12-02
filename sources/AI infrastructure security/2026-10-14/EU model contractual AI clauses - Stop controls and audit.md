---
type: "source"
kind: "standard"
title: "Model contractual clauses for the public procurement of AI (MCC-AI): High-Risk and Light versions"
author: ["European Commission","Community of Practice on Public Procurement of AI"]
issued: "2025-03-05"
publisher: "Public Buyers Community"
link: "https://public-buyers-community.ec.europa.eu/communities/procurement-ai/resources/updated-eu-ai-model-contractual-clauses"
accessed: "2026-10-14"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model contractual clauses for the public procurement of AI (MCC-AI): High-Risk and Light versions

**Provenance.** Public procurement model terms, found by tracing AI-specific shutdown clauses to their original template. Read the complete substantive High-Risk text and annexes, and compared the Light version’s oversight, compliance and data-destruction terms. The documents say February 2025; the landing page dates the release 5 March 2025. Both versions and the earlier 2023 edition belong to this work. The separate commentary has its own note. Original DOCX files were retrieved with fetch-source and extracted from their Word XML; paragraph identifiers below are conversion anchors, not printed pages.

**Who is behind it.** European Commission-supported public-buyer community. The cover expressly disclaims an official Commission position and places responsibility for procurement use on the adopter. These are unsigned templates, not legislation, a certification or evidence of deployed stop capability. No specific procurement adoption or exercise was verified.

## Facts

- Both variants require oversight tools that can interrupt operation and reach a "safe state" (High-Risk, Human oversight, Word paragraph 170; Light paragraph 180). Original proposed contract wording, February 2025 versions, read 2026-10-14. ^f1
- The High-Risk version requires Supplier cooperation in "an audit or other type of inspection", including staff interviews and site access; it permits an independent auditor (Compliance and audit, paragraphs 264, 268). Original template, same dates. ^f2
- Its ordinary audit entitlement is "once per calendar year" or in relation to a Substantial Modification (paragraph 267). This is a frequency term, not an incident-response deadline. Original template, same dates. ^f3
- Public-organisation dataset destruction may require "feasible evidence" (High-Risk paragraph 234; Light paragraph 213); the duty is subject to Annex B. This concerns the defined datasets, not every model copy or running process. Original template, same dates. ^f4
- The template says it "does not reflect an official position" of the Commission (High-Risk cover disclaimer, paragraph 43). Original notice, same dates. ^f5

## Views

- The public-buyer community proposes contractual human oversight, correction, documentation and audit as parts of responsible AI purchasing. The forms leave technical and organisational measures to Annexes F and H. This is a design recommendation, with no stated empirical confidence or shutdown performance. ^v1

## Summary

The templates show how a public buyer can require operational control through an ordinary supply agreement. The supplier must provide oversight features before delivery, maintain compliance during the agreement and correct nonconformity. The stop provision is framed around reaching a safe state, which matters where abrupt interruption would damage dependent services. Logging, technical documentation and inspection obligations supply complementary evidence rights. They are distinct from the instruction to stop.

Lawfully hosted AI scenario, these clauses are useful building blocks even where a criminal offence cannot be attributed. Their force would arise from a signed agreement and its governing law. The Light form demonstrates that contractual controls need not wait for classification as a high-risk AI system. That does not mean the public-buyer forms can be copied wholesale into a frontier-model or multi-cloud arrangement; the commentary expressly discusses those scope limitations.

Important terms remain to be negotiated: who independently triggers a pause, which descendants and hosts are covered, the maximum time to cease useful work, continued isolation, incident-time inspection, restart approval and remedies. The ordinary High-Risk audit clause supplies an annual or substantial-modification entitlement, so a rapid incident audit needs an additional express term. Dataset destruction is narrower than stopping inference or destroying all model artifacts.

The research inference is to adapt the forms into a direct agreement among the accountable customer, infrastructure provider and named response authority, with a separate technical schedule. This source does not supply a signed coalition arrangement, legal authority over outsiders or proof that a stop button defeats replication.

## Key numbers

- Two variants: High-Risk and Light; neither is a completed shutdown agreement.
- Annual ordinary audit entitlement or an audit in relation to a Substantial Modification: High-Risk paragraph 267 (^f3).
- No seconds-to-stop or descendant-coverage requirement is specified in the clauses read.

## Methods and limits

Textual comparison of the official DOCX templates and their commentary. Automatic Word list labels were subsequently reconstructed from numbering/style XML for the full-text companion; the initial reading and quotations used the stable paragraph anchors. Read substantive High-Risk provisions and annexes, and selected parallel Light provisions. No enforceability opinion, exercise or adoption measurement.
