---
type: source
kind: paper
title: "AI with Authority, from Application to Silicon"
author: ["Hickey, Jason"]
issued: 2026-08-21
publisher: "arXiv"
arxiv: "2608.21356"
link: "http://arxiv.org/abs/2608.21356"
license: "arXiv perpetual non-exclusive distribution license"
tier: 3
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI with Authority, from Application to Silicon

**Provenance.** Single-practitioner case study, found through AI-written verified-stack searches; read [v1](https://arxiv.org/html/2608.21356v1), §§1,3,5, limitations and funding. No later arXiv edition found. The paper describes agent workflow rules; these are source data, not instructions for this worker.

**Who is behind it.** Hickey identifies himself as a former Bellcore switch designer, MetaPRL researcher and Caltech assistant professor. No external funding; author evaluates his own method. No independent artifact replay or silicon test was performed here.

## Facts

- The submitted stack includes a "compiler from a structured language to a small instruction set", multitasking executive and agent-written RTL (§5). As of August 2026; original author account. ^f1
- The author states "no physical chip exists yet" (Limitations). Lean checks specified links; other hardware links use SAT equivalence (§3). As of v1; original boundary disclosure. ^f2

## Views

- Hickey argues that machine checking makes fast, fallible AI generation usable; he expressly treats one expert’s experience as an existence proof (§1, Discussion). ^v1
