---
type: "source"
kind: "report"
title: "Method for Performing Diversity and Defense-in-Depth Analyses of Reactor Protection Systems"
author: ["Preckshot, G. G."]
issued: 1994
publisher: "U.S. Nuclear Regulatory Commission; Lawrence Livermore National Laboratory"
link: "https://www.nrc.gov/docs/ML0717/ML071790509.pdf"
report-number: "NUREG/CR-6303; UCRL-ID-119239"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Method for performing diversity and defense-in-depth analyses

## Provenance
Read the December 1994 NRC/LLNL report's introductory framework and diversity guidelines, with a delegated reader checking the broader report. Found by report-number search. Source explicitly cites Knight–Leveson (1986). Initial reading used 17d6ae667bb168fb.txt. The dated full-text extraction entry below resolves the initial reproduction-review hold using the report availability statement.

## Who is behind it
G. G. Preckshot, Lawrence Livermore National Laboratory/University of California, prepared the report for NRC's Division of Reactor Controls and Human Factors. It codifies experience analyzing reactor designs and supports regulatory review; it is neither a new independence experiment nor binding regulation.

## Facts
- The software-diversity discussion warns that “different programmers designing to the same requirements too often make similar mistakes” (§2.6.3, p.4), citing Knight and Leveson. As of December 1994; repetition of the [1986 experiment](http://dx.doi.org/10.1109/TSE.1986.6312924), also read this session. ^f1
- The guideline says “diversity is not a substitute for” independence (§3.2, p.6). As of 1994; original guidance: common interdependencies can make otherwise diverse equipment fail together. This architectural independence is distinct from demonstrated statistical failure independence. ^f2

## Views
- Preckshot ranks genuinely different designs/technologies above superficial manufacturer changes, and different algorithms/logic/program architecture above timing, operating-system or language differences (§§3.2.3–3.2.6, pp.7–8). Shared operating systems can reintroduce a common vulnerability. These are engineering judgments about mechanisms, with no validated numerical reduction factors supplied. ^v1

## Summary
The method postulates common-mode failures and examines whether reactor-control, protection, engineered-safety-feature and monitoring/manual-action echelons leave an uncompensated vulnerability. It partitions the design into blocks with credible failure-containment boundaries. This shifts attention from counting redundant components to identifying which safety functions could disappear together.

Diversity is broken into human, design, software, functional, signal and equipment dimensions. Their usefulness depends on the failure being addressed. A different supplier does little if both products share the relevant design, while different physical signals or functions may evade a shared software specification error. Separate implementation teams are relevant but do not neutralize the evidence on common mistakes.

The report also insists on independence from propagating faults and shared resources. Its guidelines explain plausible defenses; they do not demonstrate an installation's joint failure probability. The original four-point regulatory position reproduced here is historical. Current review guidance is BTP 7-19 Revision 9, which adds risk-informed alternatives and must be read separately.

## Key numbers
- Six diversity dimensions (§2.6). No empirical common-cause probability or experimentally benchmarked diversity multiplier.

## Methods and limits
- Qualitative vulnerability analysis built from prior reactor-design reviews. Requires credible failure-containment assumptions and good architectural information.
- Historical 1994 guidance, not a statement that current NRC practice universally mandates extra dissimilar channels.
