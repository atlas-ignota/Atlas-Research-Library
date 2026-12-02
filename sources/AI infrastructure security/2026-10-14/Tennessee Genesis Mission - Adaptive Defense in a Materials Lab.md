---
type: source
kind: article
title: "Suya Protects Agentic AIs for DOE Genesis Mission"
author: ["University of Tennessee, Knoxville, Department of Electrical Engineering and Computer Science"]
issued: 2026-09-21
publisher: "University of Tennessee, Knoxville"
link: "https://eecs.utk.edu/suya-protects-agentic-ais-for-doe-genesis-mission/"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Funding for model-weight and datacentre security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Suya Protects Agentic AIs for DOE Genesis Mission

**Provenance.** September recipient-department report found by searching the named NC State collaborator and Genesis Mission. Read the complete article via fetch-source. The page gives Izzie Gall as its contact, not an explicit author byline; organizational authorship is retained.

**Who is behind it.** Tennessee EECS publicizes its own researchers' funded work. Fnu Suya researches adversarial model attacks and defenses; Xiaorui Liu leads the project at NC State; materials scientist Mahshid Ahmadi supplies the autonomous lab. These are participants' forward-looking claims, not an outside security audit.

## Facts

- Tennessee reports the Liu-led proposal was among Phase I projects "awarded funding" during summer 2026 (paragraph describing the proposal). As of September 21, 2026; original recipient account, consistent with [[NC State Genesis Mission Phase I Awards]]. ^f1
- Ahmadi's "autonomous material lab" is identified as the planned testbed (following paragraph). September 21, 2026; original implementation plan, not a completed demonstration. ^f2

## Views

- Suya proposes an adaptive "attack-and-repair loop" with AI red and blue teams; Ahmadi plans to integrate the framework across hypothesis generation, computational screening, synthesis and characterization (quoted project-plan passages and final paragraphs). Their reasoning is that fixed surface filters lag adaptive attacks. No numerical confidence or completed robustness comparison is supplied. ^v1

## Summary

The article moves the NC State-led award beyond a general defense title by identifying how the collaborators expect to test it. Suya's group will devise attacks on scientific agents, develop defenses and design evaluations. Ahmadi will place the full framework in an autonomous materials laboratory, connecting computational work to physical synthesis and measurement. The proposed defense combines changes to neural-network operations with an automated adversarial attack-and-repair process.

This is a credible candidate for a realistic scientific-workflow mitigation demonstration because it identifies an actual adopter environment and named people responsible for integration. The recipient reports funding already awarded; this adds to DOE's July selection and NC State's August award announcement. It supplies no exact allocation, agreement identifier, experiment date or quantitative acceptance criterion.

The described motivating attacks include hostile instructions embedded in papers, databases and agent messages. These examples concern inference-time manipulation. The article also discusses Suya's experience with poisoning and model hijacking, but that biographical statement does not establish a funded deliverable for detecting weight-resident hidden loyalties, poisoned preference training or malicious reinforcement learning. Its phrasing about manipulation inside a model does not resolve the training-versus-context distinction.

Library assessment: a public integrated demonstration would be useful if it measured attack success, benign scientific productivity, false alarms and intervention timing against attacks withheld from the defending team. A separate post-training poisoning test would be needed to answer the lane's narrow question. These are proposed evidence requirements, not contractual milestones disclosed by Tennessee. The article announces planned work and a testbed; it reports no completed detector evaluation.

## Key numbers

- The article reports 277 Phase I projects in the summer round (proposal paragraph); this is portfolio context, not the security project's budget or detector sample size.
- No sensitivity, false-positive rate, attack-success reduction, compute cost or completed physical experiment count reported.

## Methods and limits

Interview-based institutional report. No linked protocol or data accompanies the claimed architectural advantage. Distinguish participant expertise, planned integration and actual tested protection. The red/blue loop is proposed by the same project team, not identified as an independent blind evaluation.
