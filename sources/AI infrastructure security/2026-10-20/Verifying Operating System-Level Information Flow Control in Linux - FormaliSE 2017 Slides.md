---
type: "source"
kind: "report"
title: "Verifying the Reliability of Operating System-Level Information Flow Control in Linux"
author: ["Georget, Laurent","Jaume, Mathieu","Piolle, Guillaume","Tronel, Frédéric","Viet Triem Tong, Valérie"]
issued: "2017-05-27"
publisher: "FormaliSE 2017"
link: "https://www.fmeurope.org/images/formalise/formalise17_laurent_georget.pdf"
original: "https://www.fmeurope.org/images/formalise/formalise17_laurent_georget.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Linux authorization-hook placement and mediation coverage"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Verifying the Reliability of Operating System-Level Information Flow Control in Linux

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Verifying Operating System-Level Information Flow Control in Linux - FormaliSE 2017 Slides.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.fmeurope.org/images/formalise/formalise17_laurent_georget.pdf); this is a source reading, without experimental replication. bib for DOI 10.1109/FormaliSE.2017.1 returned the related paper, Verifying the Reliability of Operating System-Level Information Flow Control Systems in Linux, rather than this slide deck; retain the deck byline/title/date and bib: page.

## Who is behind it

Academic information-flow/security researchers from Rennes, CentraleSupélec/Inria and LIP6 present their own analysis; not independent validation.

## Facts

- Kayrebt::PathExaminer2 requires prior annotation of information-flow-producing nodes and inlinable functions; the analysis runs inside GCC 4.8 on its optimized CFG. Exact excerpt: "Needs a previous annotation" (displayed slide 20). As of 2017-05-27. Original presentation of tool. ^f1
- Concurrency, mapped files/shared memory and further channels remain future work rather than established coverage. Exact excerpt: "Deal with concurrency" (displayed slide 30, ongoing work). As of 2017-05-27. Original authors' stated limitations. ^f2

## Views

- The presenters use static analysis to test whether flow-producing syscall paths encounter LSM hooks, and identify coverage questions rather than certify later provenance systems. ^v1

## Summary

The presentation describes static analysis of Linux information-flow paths to test whether relevant execution paths pass through security hooks. Kayrebt::PathExaminer2 works within GCC on optimized control-flow graphs, using prior annotations to identify relevant flow-producing nodes and functions. The results distinguish infeasible candidate paths from possible gaps, so an unhooked syntactic path is not automatically a demonstrated exploit. The slides also identify important unfinished coverage: additional channels, memory mapping, shared memory and concurrency. This is a presentation edition of related research, not an independent paper replication. It supports scrutiny of mediation coverage, without demonstrating durable fail-closed audit capture or validating a later implementation patch.

## Methods and limits

Slide text for implementation 20, findings 21-27 and future work 30; title/date.

Conference slide deck with overlays; displayed slide numbers used. Main result tables/figures not visually verified; exact Linux release and full proof not established. Paper DOI names related paper, not this slide title.

## Import checks and corrections

- Set bib: page for slides and explain relationship to DOI 10.1109/FormaliSE.2017.1, rather than replacing slide metadata with differing paper title.
- Global source-kind schema lacks presentation; report used for slide deck.

**Full-text handling.** Tier 2; no restrictive notice observed in extracted slides.

## Source and versions

- Related proceedings paper; bibliographic lookup checked, substantive paper not read in this run: https://doi.org/10.1109/FormaliSE.2017.1

- https://www.fmeurope.org/images/formalise/formalise17_laurent_georget.pdf
