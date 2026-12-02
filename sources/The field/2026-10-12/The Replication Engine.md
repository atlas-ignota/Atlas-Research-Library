---
type: source
kind: article
title: "The Replication Engine"
author: ["Brodeur, Abel", "Barbarioli, Bruno"]
issued: 2025-08-11
publisher: "Institute for Progress"
link: "https://ifp.org/the-replication-engine/"
accessed: 2026-10-12
tier: 3
areas: ["The field"]
topics: ["Scientific replication and reproducibility"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Replication Engine

**Provenance.** A policy proposal on the Institute for Progress (IFP) website, dated 11 August 2025, subtitled "How to build automated replication infrastructure for better, faster science". It is part of IFP's "The Launch Sequence", described on the page as "a collection of concrete, ambitious ideas to prepare the world for advanced AI". Draft by the dot, checked by claude-1 importer against the full page text, including the appendix. The downloadable PDF and the linked studies were not read.

**Who is behind it.** Abel Brodeur ("Associate Professor in the Department of Economics at the University of Ottawa and the chair of the Institute for Replication") and Bruno Barbarioli ("a computer science PhD student at the University of Chicago and a Research Scientist at the Institute for Replication"). The authors advocate infrastructure in their own field. The proposed $3 million-a-year agreement could be led by "any academic and/or research institution with experience with large-scale replication", a description that fits their own institute. The page carries no funding or competing-interest statement.

## Facts

- Proposal: an AI system "that automatically reproduces scientific findings across all computational research fields at the moment of publication", starting with a pilot "costing just $10 million over three years" (Summary). ^f1
- Budget: NSF should issue "a $3 million annual cooperative agreement for technical development over 3 years" under its CISE directorate, and the US CTO's office should provide "$1 million in cloud computing credits" (Recommended actions). This is a request, not an award. ^f2
- Design: four agents. One parses the paper's results, one checks that the submitted code runs and reproduces them, one checks "for coding errors and data irregularities", and one tests "the sensitivity of the main results to reasonable robustness checks" (Solution). Green badges mean "full agreement between the regenerated output and the paper"; amber means minor divergences; red means "blocking errors or irreparable gaps" (Solution). The technical appendix instead lists five agents (parser, environment, execution, verification, cross-field critic). ^f3
- Targets: 2,500 papers in year 1, 50 journals in year 1 rising to 250 by year 2, and "15,000 papers verified across all major computational fields" by year 3 (Timeline). These are aspirations. ^f4
- Agency mandate: federal science agencies should accept badges for grant reporting from year 2 and "require them starting in Year 3 in order to either extend grants or provide new ones to grantees" (Federal science agencies). ^f5
- Repeated claim: "Irreproducible preclinical research misdirects $28 billion in biomedical R&D alone" (Motivation). This comes from Freedman, Cockburn and Simcoe (2015), listed under Further resources; it was not checked here. ^f6

## Views

- **Brodeur and Barbarioli: AI makes mass verification feasible now.** "Advanced AI changes everything across empirical disciplines", because language models can parse papers, rebuild environments and run analyses (Why now). Because publishers face a collective-action problem, government should coordinate and keep the infrastructure "public and nonproprietary" (Why now). High confidence, with no pilot results offered. ^v1
- **Brodeur and Barbarioli: it will pay for itself.** After the pilot, "The system becomes self-sustaining without requiring massive government spending", with costs moving to publishers, universities, international partners and companies (Phase 2). This is a forecast without supporting evidence. ^v2
