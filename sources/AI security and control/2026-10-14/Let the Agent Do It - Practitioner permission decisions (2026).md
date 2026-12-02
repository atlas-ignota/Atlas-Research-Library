---
type: source
kind: paper
title: "Let the Agent Do It? How Software Practitioners Understand and Make Permission Decisions in Agentic AI Assistants"
author: ["Salerno, Larissa", "Gao, Haoyu", "Gay, Gregory", "Serebrenik, Alexander", "Leitner, Philipp"]
issued: 2026-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.06047"
arxiv: "2610.06047"
tier: 2
bib: verified
retracted: false
accessed: 2026-10-14
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement","Denial persistence and delegation in AI agents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
status: unreviewed
standing: noncanonical
---

# Let the Agent Do It? — practitioner permission decisions

**Provenance.** Delegated reader read methods/results/limits; root checked sample denominators and refusal discussion in [primary PDF](https://arxiv.org/pdf/2610.06047). Bib verified.

**Who is behind it.** Academic software-engineering researchers across Chalmers/Gothenburg, Melbourne and Eindhoven; observational preprint.

## Facts

- Figure 3's permission items use "N = 107", within a 115-person survey following 18 interviews (§3; Fig.3, p.10). Original study, 2026-10-05. ^f1
- 20.6% report "Approving by default"; 33.6% report "Growing less careful over time" (Fig.3). Original self-reports, same date. ^f2
- One interviewee described an alternate agent approach after refusals and uncertainty whether the intended boundary persisted (§5, p.17). Quote: "another approach". Original participant report, same date; logs unavailable. ^f3

## Views

- Authors recommend distinguishing denial of one action from prohibition of an entire approach, showing consequences, actual resource access and recovery options (§5). Interface proposals are untested. ^v1

## Summary

Permission judgments depend on task fit and context. Bounded access and isolated environments increased stated willingness to permit actions (Fig.4). Repeated local approvals need not imply a durable preference. Refusal must communicate what remains prohibited.

## Key numbers

18 interviews; survey115, permission subgroup107; default approval20.6% (^f1–f2).

## Methods and limits

Non-probability recruitment and self-report; no measured harmful-action detection or randomized redesign.
