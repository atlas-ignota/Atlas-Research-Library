---
type: source
kind: report
title: "Auditing AI Systems: A guide for public auditors"
author: ["Supreme Audit Institutions of Brazil, Finland, Germany, the Netherlands, Norway and the UK"]
issued: 2025-12-19
publisher: "auditingalgorithms.net (maintained by Riksrevisjonen, the Office of the Auditor General of Norway)"
link: "https://www.auditingalgorithms.net/"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance"]
topics: ["AI adoption in government","Government AI procurement and audit"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Auditing AI Systems: A guide for public auditors

**Provenance.** This is an online guide in book form, dated "19 December 2025", by six national audit offices (supreme audit institutions, SAIs). It comes with an Excel "audit helper tool". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read these sections and checked every quote:
- the title and abstract page;
- ch. 1 (Executive summary) and ch. 2 (Introduction);
- §4.0 (Audit depth and audit design);
- the opening of §4.1 and §4.1.1;
- §4.6 (AI systems in production);
- ch. 5 (Summary and conclusions).

Not read: ch. 3 (audit criteria, including the EU AI Act, UK and Brazil law), §§4.2–4.5, the appendices and the helper tool. The site gives no licence. Locations are chapter and section numbers; the site has no page numbers.

**Who is behind it.**
- The SAIs of Brazil, Finland, Germany, the Netherlands, Norway and the UK. They signed a memorandum of understanding (MoU) on data analytics in 2017. The site "is maintained by the NAO Norway (Riksrevisjonen)".
- Auditors writing for auditors. The guidance draws on the authors' own audits, for example [[An Audit of Algorithms - Nine Algorithms Used by the Dutch Government]].
- The guide says that "Preparation of visuals in this guide as well as consolidation of guide and helper tool was in parts supported by AI tools, with thorough verification by the authors" (ch. 2).
- Its claim that the catalogue has been "successfully applied" (v3) is the authors' assessment of their own method.

## Facts

- Status: "This is not a prescriptive set of criteria and should be used as a guide for developing or adapting auditing methodologies" (ch. 1; repeated in ch. 2). ^f1
- History: the SAIs committed in 2019 to joint guidance. "The first version of this guide was published in 2020 as a white paper, and first updated in 2023" (ch. 1). The 2025 version is a major update driven by generative AI, new regulations and wider commercial AI. ^f2
- A governance-level audit draws "primarily on document reviews and interviews, and does not involve direct testing of the AI system" (§4.1). ^f3
- Audit depth: a baseline documentation review "does not determine whether the AI system is actually breaching principles such as equal treatment". With access to run the model, auditors "can directly evaluate the system’s behaviour and outputs" (§4.0). ^f4
- Purchased systems: code and model "may not be in a format that is accessible to auditors", especially for purchased systems. In that case "close cooperation with the auditee organisation is necessary to perform tests and/or demonstrations on their premises" (§4.0). On building alternative models: "For complex AI systems and/or systems purchased from a third party, it is likely that this will not be feasible for an auditor" (§4.0). ^f5
- Vendor change: "Vendors may update or withdraw models, change APIs, or alter service terms" (§4.6). "If a vendor update or model change materially affects system behaviour, organisations should re-apply acceptance criteria and only return the system to production once it passes all relevant tests" (§4.6, introduction). "Vendor and model version changes" is listed as a risk (§4.6.1). "Track vendor/model versions in use" is an expected control (§4.6.2). ^f6
- Skills: "For technical audit tests beyond the governance audit level, auditors with AI developer skills are needed" (ch. 1). ^f7

## Views

- **The six SAIs: audit offices must build capability.** "SAIs should be equipped to audit AI systems to fulfil their statutory responsibilities". "AI audits require special auditor knowledge and skills" (ch. 1). They separate the general AI literacy needed for documentation review from the coding and model skills needed for performance tests. ^v1
- **The six SAIs: reliance on vendors raises compliance risk.** Among the key challenges: "Many organisations lack the skills to develop AI in-house and rely on external providers, increasing compliance risks" (ch. 1). ^v2
- **The authors: the method works.** "The audit catalogue and helper tool in this paper have been successfully applied in several case studies and can be adapted for future audits" (ch. 1). The sections read give no outcome evidence for this. ^v3

## Summary

This is the 2025 major update of the joint audit-office guidance on auditing AI used by government agencies. It is aimed at auditors "with some knowledge of quantitative methods" but not AI experts. Chapter 3 sets out possible audit criteria. Chapter 4 is an "audit catalogue" with six areas:
- project management and governance;
- data;
- model development;
- evaluation before deployment;
- deployment and change management;
- systems in production.

Each area lists AI-specific risks and the controls an auditor should expect to find.

A documentation-and-interview audit can show whether an organisation manages risk on paper. It cannot show whether a system actually discriminates or fails; that needs the ability to run the model on real or synthetic data, and ideally access to data and code. For bought systems, the guide expects auditors often to lack access to code and model. It falls back on supervised tests on the auditee's premises and judges building a replacement model probably infeasible.

The production chapter (§4.6) treats vendor model updates, API changes and withdrawal as risks in their own right. It says a materially changed system should go back through acceptance testing. The guide is a practitioner consensus, not a validated assurance standard. It says it reflects the authoring SAIs' practice "at the time of writing" (ch. 2).

## Key numbers

- Six authoring SAIs. MoU 2017; joint guidance commitment 2019; first version 2020, updated 2023, current version December 2025 (ch. 1; title page).
- Six audit areas in the catalogue (ch. 5).

## Methods and limits

- Built from the authors' audit experience and published research. The sections read report no systematic test of the catalogue's effectiveness.
- Legal criteria (EU AI Act, UK and Brazil) are in ch. 3, which was not read. Check them against current law before relying on them.
- The guide's own visuals and its consolidation into a book were partly AI-assisted, verified by the authors (ch. 2).
