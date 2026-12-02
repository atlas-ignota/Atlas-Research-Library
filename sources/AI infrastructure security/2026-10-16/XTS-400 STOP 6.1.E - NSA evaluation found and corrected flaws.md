---
type: "source"
kind: "report"
title: "BAE Systems Information Technology, LLC XTS-400 / STOP 6.1.E: Validation Report"
author: ["National Information Assurance Partnership"]
issued: "2005-03-01"
publisher: "NIAP Common Criteria Evaluation and Validation Scheme"
link: "https://www.commoncriteriaportal.org/files/epfiles/st_vid3012-vr.pdf"
report-number: "CCEVS-VR-05-0094"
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

# BAE Systems Information Technology, LLC XTS-400 / STOP 6.1.E: Validation Report

**Provenance.** Original government validation report found by guard-platform vulnerability search. Parallel reader inspected relevant sections; note author rechecked summary and testing. Headers retain DigitalNet while cover names BAE Systems.

**Who is behind it.** NIAP validates CygnaCom evaluation with NSA vulnerability-analysis support; vendor-funded product evaluation. Public record gives outcome and correction chronology but not proprietary exploit details.

## Facts

- Final product met "EAL5 augmented with ALC_FLR.3 and ATE_IND.3" (§1, p.4). Original government validation 1 March 2005. TOE is operating system plus specified x86 hardware, not every guard application hosted on it. ^f1
- NSA tests of release candidate 6.1.E rc1 found "several design and code flaws that needed correction" (§7.2, p.20). Original evaluation record,2005; this identifies pre-final-evaluation defects, not a post-certification exploit of the final version. ^f2
- NSA retested the "fixed" 6.1.E, bit-identical to rc2, and recommended replacing 6.0.E, rc1 and beta products (§7.2, p.20). Original 2005 correction/replacement recommendation. ^f3

## Views

- Evaluators concluded final tested product resisted attackers with moderate attack potential and had no residual problems found by their testing (§7.2, p.20). Assessor conclusion, not proof that no possible vulnerabilities exist or a count of incidents in service. ^v1

## Summary

This evaluation records that security testing changed a trusted computing platform. NSA found design and coding defects in a candidate release; the vendor corrected them, NSA retested the final product and the published result identifies which earlier releases should be replaced. It supplies evidence of real flaws and remediation without presenting them as a defeat of the final certificate.

The assessed object combines STOP6.1.E and specified hardware. It supplies multilevel access/integrity controls and a Linux-like interface suitable as a trusted platform, but application servers such as SMTP are outside the TOE. Guard application behavior remains a separate question. Earlier6.0.E had received a lower EAL4-augmented evaluation inMarch 2004 (§1), making the recommendation to replace prior releases particularly relevant; the public report does not identify which defects existed in that earlier evaluated version.

The exact attack mechanisms are in proprietary CygnaCom/NSA reports. The public result supports detection and correction during evaluation, and a moderate-attack-potential assessment of the final configuration. It does not establish field exploitation, a leakage rate, patch adoption or elapsed certification cost.

## Key numbers

March 2004 earlier 6.0.E evaluation; 1 March 2005 final 6.1.E report; EAL5 plus named augmentations. Different evaluations, not a measured one-year certification duration.

## Methods and limits

Developer tests, independent reruns and NSA penetration testing; detailed findings not public. Selected sections read.
