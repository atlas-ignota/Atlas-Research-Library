---
type: "source"
kind: "report"
title: "Deepwater Kicks and BOP Performance: Unrestricted version"
author: ["Holand, Per","Skalle, Pål"]
issued: "2001-07-24"
publisher: "SINTEF Industrial Management, Safety and Reliability"
link: "https://www.bsee.gov/sites/bsee.gov/files/tap-technical-assessment-program/383aa.pdf"
report-number: "STF38 A01419"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Blowout preventer reliability and well-control regulation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deepwater Kicks and BOP Performance: Unrestricted version

**Provenance.** Original unrestricted follow-up to SINTEF 1999, found via BSEE. Read kick-related failures, model scope and Table 8.3 with a delegated reader; the model table was visually checked. Reuses the same 83-well, 26-rig 1997–1998 cohort: do not add its 117 failures to the earlier total.

**Who is behind it.** MMS commissioned/financed the report; Holand (SINTEF/Exprosoft) and NTNU's Pål Skalle authored it, with Marvin Rausand reviewing. The report combines observational drilling-record analysis with recommendations based on a fault tree. Public edition removes identifying operator/rig details.

## Facts

- The underlying cohort contains "117 BOP failures and 48 well kicks" (cover abstract). Data period 1997–1998; reported July 24, 2001. Original reanalysis of the same cohort as the 1999 report, not 117 failed kick-control demands. ^f1

- Pipe was stripped during six of 48 kicks; "Two of the stripping operations caused the annular to fail" (p.14). Data period 1997–1998; original study assessment of recorded operations. The numerator concerns annular wear/failure during stripping, not all-system failure to shut in. ^f2

- Four failures were considered likely related to kick control: two annular preventers, one choke-valve failure and one blind-shear-ram failure (pp.13–14). For some kicks, subsequent failure history was "unknown" (p.14). As reported July 2001; original attribution with incomplete histories, not a clean four-failed-stops/48-demands estimate. ^f3

- Table 8.3 labels the "Base test case" average probability of failing to close in a kick of 0.125% (p.90). This is the original fault-tree output, visually checked, using collected reliability/kick parameters and assumed configuration/tests; it is not an observed demand-frequency ratio. As calculated in the 2001 study. ^f4

## Views

- The authors explicitly say blowout-probability estimates "should be used with care" and emphasize relative comparisons of test strategies/configurations (p.89). The model covers successful control of the initial kick, excluding subsequent component failures during circulation; constant/independent component assumptions and simplified tubular scenarios limit absolute confidence (pp.83–89). ^v1

## Summary

This follow-up supplies the actual kick context missing from a bare component-failure rate. It studies 48 kicks in the same wells used in SINTEF's 1999 reliability report and assesses whether subsequent BOP faults were associated with well-control operations. Four faults were judged likely related, including two annular failures following stripping. Some histories were unavailable, and the physical mechanisms for the choke-valve and blind-shear problems were uncertain. Those associations are not equivalent to four unsuccessful emergency shut-ins.

The report also builds a fault-tree model to compare BOP configurations and testing strategies. Its base-case 0.125% probability of failure to close in a kick is a calculated initial-control result. It combines component failure information with assumptions about testing, repair, independence and the pipe/hole configuration at the time of a kick. The authors explicitly urge caution in treating the absolute blowout probabilities as estimates.

The model does not simulate every subsequent challenge during kick circulation. Nor does successful initial closure establish permanent control, effective pipe shearing under all flowing conditions or absence of wear during prolonged operations. Its practical value is the explicit separation between observations, engineering attribution and hypothetical configuration/test comparisons. It should be read beside the 1999 source without double-counting the shared cohort.

## Key numbers

- 48 kicks in the shared 83-well cohort; six stripping operations, two associated annular failures (cover, p.14; f1–f2).
- Four likely kick-related component failures (pp.13–14; f3).
- 0.125% base-case modelled initial-closure failure probability (Table 8.3 p.90; f4).

## Methods and limits

Incomplete after-kick histories; same cohort as 1999; model estimates initial closure rather than every loss-of-control pathway. Observed component faults, kick-operation wear and fault-tree probabilities have different denominators and cannot be pooled.
