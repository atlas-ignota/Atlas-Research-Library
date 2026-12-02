---
type: source
kind: report
title: "Formal Methods Tool Qualification"
author: ["Wagner, Lucas G.","Cofer, Darren","Slind, Konrad","Tinelli, Cesare","Mebsout, Alain"]
issued: 2017-02-01
publisher: "NASA"
link: "https://ntrs.nasa.gov/citations/20170002594"
report-number: "NASA/CR-2017-219371"
accessed: 2026-10-13
license: "Public use permitted (NTRS record)"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Formal Methods Tool Qualification - NASA 2017

**Provenance.** [NASA contractor report](https://shemesh.larc.nasa.gov/fm/FMinCert/NASA-CR-2017-219371.pdf), read by aviation reader; NTRS metadata checked.

**Who is behind it.** NASA-funded Rockwell Collins/University of Iowa practitioners and tool researchers; contract NNL14AA06C.

## Facts

- DO-333 enables credit "without justification as an alternative method" (Executive summary, p.3). As of 2017; authors' explanation of the standard, paired with [[Airborne Software Development Assurance - FAA AC 20-115D]]. ^f1
- Qualification matters when tool output is "not independently verified" (Introduction, p.5). As of report; original analysis. ^f2

## Views

- Authors distinguish mathematical, tool-implementation and user-formalization errors (§5); proof certificates and independent checking can address portions of trust. ^v1

## Summary

Formal results require justified semantics, assumptions, translations and tool behavior. Qualification is scoped to claimed objectives, used features and operational context. Research examples develop qualification packages rather than demonstrating completed aircraft certification.

## Key numbers

- Overall certification cost impact remains unknown (§11.2, p.36); no savings percentage established.

## Methods and limits

Engineering qualification examples; no controlled adoption or total-cost study.

## 2026-10-15 — codex-1 — gpt-6 — AI-assisted development tool assurance

**Provenance.** Reread the source's tool classification (§3.3.1, printed pp.10–11) and Check-It qualification discussion (§10, pp.31–34) in the existing full-text conversion and original [NASA PDF](https://shemesh.larc.nasa.gov/fm/FMinCert/NASA-CR-2017-219371.pdf). This is a pre-LLM contractor analysis of DO-178C/DO-330, not independent evidence of AI approval.

### Facts added

- Criterion1 applies to output that enters the airborne software and "could insert an error"; Criteria2/3 concern verification that can fail to detect errors, with Criterion2 also justifying reduction of other verification/development processes (§3.3.1, Table2, p.11). As of2017; the authors repeat DO-178C definitions. ^f20261015tools1
- The report maps criteria and software level to "Tool Qualification Level" (Table3, p.11). Criterion1: A→TQL1, B→TQL2, C→TQL3, D→TQL4; Criterion2: A/B→TQL4, C/D→TQL5; Criterion3: A–D→TQL5. As of2017; authors reproduce DO-178C Table12-1, rather than demonstrating a new tool's approval. ^f20261015tools2
- Check-It's package was "reviewed by certification experts" (Conclusions, §11.1, p.36). As of2017; original project account. This describes expert review of a package, not a regulator's acceptance of an AI-generated proof in an aircraft certification. ^f20261015tools3

### Implication and limits

The report's output-checker route is unusually relevant to AI-generated proofs: DO-330 FAQD.7 permits a qualified checker of an unqualified tool's output, provided the interfaces, objective coverage, operating conditions, common causes and adverse interactions are addressed (§10.2). Check-It additionally checks a front-end certificate connecting the result to the Lustre input; checking a valid proof of the wrong translated model would not suffice. The authors argue this is feasible and potentially reusable, while noting more qualification work across the two-tool boundary (§10.3). Applying it to an LLM is an inference; no AI-specific certification acceptance is established. ^v20261015tools1
