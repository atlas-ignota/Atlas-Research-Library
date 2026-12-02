---
type: source
kind: webpage
title: "CS-BSoD Cure by Mass General Brigham"
author: ["Mass General Brigham"]
issued: 2024-07-21
publisher: "Mass General Brigham / GitHub"
link: "https://github.com/massgeneralbrigham/CS-BSoD-MGB"
accessed: 2026-10-17
license: "MIT"
tier: 1
areas: ["AI security and control"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CS-BSoD Cure by Mass General Brigham

**Provenance.** Read the operator's entire README and MIT license via official raw GitHub content, plus GitHub commit metadata. README revision375babf68a75f7f3bb73d3c16910fba273fcb095 is dated July 21, 2024,18:25:27UTC. Found through customer recovery searches. [Immutable README](https://github.com/massgeneralbrigham/CS-BSoD-MGB/blob/375babf68a75f7f3bb73d3c16910fba273fcb095/README.MD); [license](https://github.com/massgeneralbrigham/CS-BSoD-MGB/blob/main/LICENSE.md). No executable, device data or recovery credentials were inspected or reproduced. Full text: CS-BSoD Cure by Mass General Brigham - Full text.

**Who is behind it.** The affected hospital operator published the recovery approach. Its README credits Shawn Louis Martineau and Michael J Ricci as primary inventors, and Herb Harrison as a major contributor. It is a self-reported engineering artifact with institutional incentives; no independent timing experiment or deployment dataset accompanies the claims in the README.

## Facts

- The operator describes initial vendor methods as needing a technical resource and "over 15 minutes per device" (introduction). July 19, 2024 event, documented July 21; original operator claim, without sample size or measured distribution. ^f1
- Its portable recovery script used an "offline copy" of MBAM recovery information (Summary,item 4). Same dates; original design description. This establishes an offline dependency option, not evidence that MGB's online recovery service was down. ^f2
- The tool is claimed to take "less than 1 minute (approx.)" to execute/remediate an affected device (Summary,item 7). Same dates; original operator estimate. Image preparation, distribution, device access and post-repair verification are not separately timed. ^f3
- The package uses Windows PE boot media with drivers and an offline script; the documented total media size is "less than 1 GB" (Summary,items1–6). Same dates; original artifact specification, not measured total recovery throughput. ^f4

## Views

- MGB argues the initial manual approach would not scale and proposes portable automation that nontechnical users could run (introduction and Summary). Reasoning is per-device effort at a large affected population; confidence and comparative trial design unstated. The worldwide device estimate in the introduction repeats an external estimate and is not an MGB device count. ^v1

## Summary

The hospital operator published a concrete alternative to one-to-one technical repairs: offline boot media bundled the drivers and recovery information required to repair an unbootable Windows installation. Its relevance is the independent availability of the recovery environment and its inputs. It reduces the need to reach normal workstation software or retrieve each device's information during the repair.

The README contrasts more than fifteen minutes for initial vendor procedures with approximately under a minute for its automated execution. These are different operational claims rather than a controlled trial. The public document does not identify how much total hospital restoration time this saved, how long gathering the offline information took, whether the normal recovery-information service failed, or whether devices needed further clinical/application verification. It is strong evidence that a named operator built portable recovery tooling, with weaker evidence for the amount of recovery acceleration.

## Key numbers

- Over15 minutes per device: manual-method estimate, introduction, f1.
- Approximately under 1 minute: tool execution/remediation, Summary 7, f3.
- Under1GB: media footprint, Summary 6, f4.

## Methods and limits

First-party README, not a formal incident investigation. No representative sample, baseline timing protocol, confidence intervals, total enterprise recovery clock or causal lockout penalty. No reason to infer an inaccessible MBAM server from use of an offline copy. Only documentation was read.
