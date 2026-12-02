---
type: source
kind: report
title: "Safety Evaluation by the U.S. Nuclear Regulatory Commission for Analysis and Measurement Services Corporation Topical Report AMS-TR-0720R1, Online Monitoring Technology to Extend Calibration Intervals of Nuclear Plant Pressure Transmitters"
author: ["U.S. Nuclear Regulatory Commission"]
issued: 2021
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML2117/ML21179A062.pdf"
report-number: "ML21179A062; EPID L-2020-TOP-0037"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Nuclear AI regulatory readiness and sandbox reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety Evaluation by the U.S. Nuclear Regulatory Commission for Analysis and Measurement Services Corporation Topical Report AMS-TR-0720R1, Online Monitoring Technology to Extend Calibration Intervals of Nuclear Plant Pressure Transmitters

**Provenance.** August 2021 NRC safety evaluation (date stated on printed p. 15), found through the online-monitoring citations and checked against the NRC PDF. Read introduction, applicability, method, regulatory-compliance section, application-specific items and conclusion. The AMS topical report ML20317A102 was inspected for its method description, not fully read.

**Who is behind it.** NRC Office of Nuclear Reactor Regulation evaluates an AMS commercial topical report, after audits and requests for additional information. The evaluator is the licensing authority; AMS has a vendor interest. This is an accepted monitoring-method application, not a self-declared AI certification.

## Facts

- The reviewed method flags sensor deviations relative to redundant measurements; the inspected method is conventional averaging/drift monitoring, not described here as a learned AI model. "an average of output signals from a group of transmitters measuring the same parameter" (§3.1, printed p. 4). As of August 2021; original NRC account of the reviewed methodology. ^f1
- The conclusion finds a conditional alternative acceptable for safety-related pressure, level and flow transmitter calibration surveillance. "safety related pressure, level, and flow transmitters" (§5, printed p. 14). As of August 2021; original safety-related scope. ^f2
- Other sensor types are outside the approval. "The use of OLM technologies for other types of sensors is not approved by the NRC in this SE" (§3.2, printed p. 5). As of August 2021; original approval limit. ^f3
- The approval does not replace instrument-channel functional-test surveillance. "not applicable for meeting the instrument channel functional test surveillance requirements" (§5, printed p. 14). As of August 2021; original exclusion. ^f4
- Plant adoption remains tied to application-specific action items and technical-specification changes. "upon implementation of the application-specific action items in Section 4.0 of this SE" (§5, printed p. 14). As of August 2021; original conditional acceptance. ^f5

## Views

- NRC finds a carefully developed online-monitoring programme can provide reasonable assurance of calibration performance and identify when manual calibration is needed (§§3.14 and 5). This is a regulatory acceptance of the specified method and limits; the source does not label it approval of an AI model. ^v1

## Summary

The safety evaluation reviews a specific AMS method for replacing a fixed calibration-surveillance schedule with condition-based decisions for pressure and differential-pressure transmitters used to measure pressure, level and flow. It describes redundant-sensor averaging, deviation thresholds, drift monitoring and noise analysis. A suspect sensor is flagged for an analyst, with conventional calibration checks performed when needed.

The accepted role touches safety-related instrumentation. NRC reasons that the method can preserve assurance that protection and safety systems function as required, provided plant-specific implementation addresses the stated action items. These cover technical-specification changes, calibration-error attribution, retained justification for response-time test elimination, common-mode-drift backstops and any alternative drift flagging criteria. The conclusion excludes channel functional-test surveillance and the applicability section excludes other sensor types.

This is an actual NRC technical acceptance, with a documented audit and additional-information process. It is useful evidence for how constrained analytical monitoring is reviewed. However, the inspected method is not presented as machine learning, and this note does not relabel it as AI. Neither the evaluation nor a subsequent NRC presentation’s mention of plant amendment requests establishes an AI safety-function approval. The historical case [[NRC online monitoring topical report safety evaluation 2000]] likewise requires care about what was accepted.

## Key numbers

- Five application-specific action items (§4, printed pp. 13–14).
- August 2021 date on printed p. 15; no date of a plant-specific adoption decision is inferred.

## Methods and limits

No plant amendment or deployment record was read. This is a boundary case for the search, not evidence that NRC accepted a learned model. Only the relevant method and decision sections were closely read.
