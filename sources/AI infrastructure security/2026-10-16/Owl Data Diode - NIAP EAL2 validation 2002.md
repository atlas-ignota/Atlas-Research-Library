---
type: "source"
kind: "report"
title: "Data Diode Version 1 and Data Diode Version 2: Validation Report"
author: ["National Information Assurance Partnership"]
issued: "2002-11-19"
publisher: "NIAP Common Criteria Evaluation and Validation Scheme"
link: "https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/st_vid4000-vr.pdf"
report-number: "CCEVS-VR-2-0026"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Data Diode Version 1 and Data Diode Version 2: Validation Report

**Provenance.** Original NIAP evaluation record followed from the Security Target's physical-vulnerability reference. Read summary, boundary and configuration passages; underlying private ETR not read. Companion [[Owl Data Diode - Security Target and Sandia physical test 2002]] records what the separate Security Target discloses.

**Who is behind it.** NIST/NSA NIAP validates SAIC's sponsored evaluation of Owl hardware. Government result, distinct from current Owl product marketing.

## Facts

- SAIC concluded "Evaluation Assurance Level (EAL2)" requirements were met, evaluation completed 31 October 2002 (§1, p.1); validation dated 19 November 2002. Original government result. ^f1
- The TOE is the NIC hardware; its "protocol is not part of the TOE" (§2.1, pp.4–5). Higher-level transfer applications also lie outside the evaluated boundary. Original 2002 scope. ^f2
- Evaluated deployment requires separate sending/receiving hosts with "did not contain any additional Network Interface Cards" (§8, p.12). Original 2002 configuration condition; not a claim about modern Owl appliances. ^f3

## Views

- Validators conclude the evidence supports the specified one-way physical-interface claim under the stated assumptions (§§9–10). Assessor judgment, not a tested claim about content filtering, all communications paths or present-day product versions. ^v1

## Summary

The early Owl record supplies a public baseline for what a diode certificate actually covers. It evaluates two NIC throughput variants, each deployed as a send-only/receive-only hardware pair between hosts. The property is directionality at the physical interface. Higher-level applications and the proprietary protocol are excluded from the target.

Configuration and environmental assumptions carry important responsibilities. Separate hosts cannot add independent network paths, and physical modification must be prevented. The report lists threats involving reverse behavior of optical components and tampering rather than assuming all possible hardware arrangements automatically guarantee directionality. Its EAL2 result is a specific 2002 assessment, not a certification inheritance for later products.

The companion Security Target is also valuable because it acknowledges a Sandia-identified potential photodetector failure mode. That disclosure does not make the validation report evidence of a field exploit or reveal the underlying experiment. It illustrates why interface construction, environmental assumptions, tests and product claims need to be kept separate.

## Key numbers

NIC versions 1 and 2; EAL2; 31 October 2002 evaluation completion; 19 November 2002 validation. No cost or complete duration established.

## Methods and limits

Public certification summary; detailed Sandia test conditions unavailable. Only relevant passages substantively read.
