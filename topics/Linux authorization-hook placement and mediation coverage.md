---
type: topic
title: "Linux authorization-hook placement and mediation coverage"
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Linux authorization-hook placement and mediation coverage

**Scope.** Static and dynamic analysis of authorization-hook placement and information-flow mediation in Linux and server software, including expert inputs, reference placements and omitted paths. [[Formal verification of cloud isolation and control components]] covers component proofs; [[Automatic permission gates and task-scoped authorization]] covers agent-action gates; [[Incident evidence integrity and independent verification]] covers provenance capture and evidence protection.

**Read this first.** This topic organizes existing source-note readings of historical prototypes and a conference presentation. Their editions and sampled-reading limits apply; no primary documents or artifacts were independently rechecked in this organizer run.

## Overview

- **TAHOE's placement assistance depends on expert-written operation patterns.** Ganapathy, Jaeger and Jha describe an iterative manual idiom-writing procedure and recover twelve reference socket-hook placements in their historical-kernel evaluation. [TAHOE 2005 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Automatic%20Placement%20of%20Authorization%20Hooks%20in%20the%20Linux%20Security%20Modules%20Framework.md)
- **Coverage of existing hooks does not establish complete analysis of all paths.** Muthukumaran, Jaeger and Ganapathy cover all 325 PostgreSQL reference hooks with 579 generated placements, while omitting alias analysis and acknowledging possible false negatives. [Choice 2012 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Leveraging%20Choice%20to%20Automate%20Authorization%20Hook%20Placement.md)
- **The studies explicitly retain observation and analysis gaps.** Jaeger and colleagues sample dynamic calls and collect only direct authorizations in the static prototype; CQUAL retains an unimplemented false-negative fix; the FormaliSE slides leave concurrency and shared-memory channels for future work. [Consistency 2004 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Consistency%20Analysis%20of%20Authorization%20Hook%20Placement%20in%20Linux%20Security%20Modules.md), [CQUAL 2002 f1](../sources/AI%20infrastructure%20security/2026-10-20/Using%20CQUAL%20for%20Static%20Analysis%20of%20Authorization%20Hook%20Placement.md), [Georget 2017 f2](../sources/AI%20infrastructure%20security/2026-10-20/Verifying%20Operating%20System-Level%20Information%20Flow%20Control%20in%20Linux%20-%20FormaliSE%202017%20Slides.md)

## Facts

### Expert specifications and reference placements

- Ganapathy, Jaeger and Jha's TAHOE recognizes conceptual kernel operations with manually written and refined idioms. Its Linux 2.4.21 socket evaluation finds all twelve hooks at twelve reference locations, using existing SELinux placements as the reference; argument assignment and resource-instance identification remain partly manual. [TAHOE 2005 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Automatic%20Placement%20of%20Authorization%20Hooks%20in%20the%20Linux%20Security%20Modules%20Framework.md)
- Muthukumaran, Jaeger and Ganapathy's server-hook tool generates 579 PostgreSQL tcop placements covering all 325 manual reference hooks. Its complete-mediation argument assumes complete taint analysis and expert input/lookup specifications, while the implementation omits alias analysis and acknowledges possible false negatives. [Choice 2012 f1-f2; v1](../sources/AI%20infrastructure%20security/2026-10-20/Leveraging%20Choice%20to%20Automate%20Authorization%20Hook%20Placement.md)

### Sampling and incomplete static coverage

- Jaeger, Edwards and Zhang sample one in twenty system calls in runtime analysis to stay below disk throughput. Their static prototype collects direct authorizations and omits reads, so consistency checking has explicit dynamic and static coverage limits; this journal paper expands earlier work rather than independently replicating it. [Consistency 2004 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Consistency%20Analysis%20of%20Authorization%20Hook%20Placement%20in%20Linux%20Security%20Modules.md)
- Zhang, Edwards and Jaeger's CQUAL analysis reports 524 type-inference conflicts across four Linux subsystems. These are candidate conflicts requiring investigation, and a structure-member assignment case remains an acknowledged false-negative source because its interim fix is unimplemented. [CQUAL 2002 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Using%20CQUAL%20for%20Static%20Analysis%20of%20Authorization%20Hook%20Placement.md)
- Georget and colleagues' FormaliSE 2017 presentation describes GCC 4.8 analysis of optimized control-flow graphs with prior annotations of information-flow-producing nodes and inlinable functions. Concurrency, mapped files, shared memory and other channels remain future work; the slide edition does not certify subsequent provenance implementations. [Georget 2017 f1-f2; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/Verifying%20Operating%20System-Level%20Information%20Flow%20Control%20in%20Linux%20-%20FormaliSE%202017%20Slides.md)

## Views

The authors present these methods as assistance to placement and mediation review, conditional on supplied semantics and analysis coverage. Their reported hook agreement and candidate-path checks do not establish independently complete authorization requirements or durable audit recording. [TAHOE v1; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Automatic%20Placement%20of%20Authorization%20Hooks%20in%20the%20Linux%20Security%20Modules%20Framework.md), [Consistency v1; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Consistency%20Analysis%20of%20Authorization%20Hook%20Placement%20in%20Linux%20Security%20Modules.md), [Choice v1; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Leveraging%20Choice%20to%20Automate%20Authorization%20Hook%20Placement.md), [CQUAL v1; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Using%20CQUAL%20for%20Static%20Analysis%20of%20Authorization%20Hook%20Placement.md), [Georget v1; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Verifying%20Operating%20System-Level%20Information%20Flow%20Control%20in%20Linux%20-%20FormaliSE%202017%20Slides.md)

## Contradictions

The studies evaluate different kernel versions, programs, analysis methods and reference sets; their results are not directly comparable completeness rates.

## Key numbers

Counts and denominators remain beside the relevant findings above: twelve reference socket locations; 325 manual versus 579 generated PostgreSQL placements; one-in-twenty runtime sampling; 524 candidate type conflicts.

## Open questions

## Gaps

- Modern-kernel and deployment-specific validation of flow-producing paths, including concurrency, shared memory and recorder exclusions.
- Independent ground truth for the operations and permissions that should be mediated, beyond agreement with existing placements.

## Sources

- [Automatic placement of authorization hooks in the linux security modules framework](../sources/AI%20infrastructure%20security/2026-10-20/Automatic%20Placement%20of%20Authorization%20Hooks%20in%20the%20Linux%20Security%20Modules%20Framework.md) · tier 2 · paper · 2005
- [Consistency analysis of authorization hook placement in the Linux security modules framework](../sources/AI%20infrastructure%20security/2026-10-20/Consistency%20Analysis%20of%20Authorization%20Hook%20Placement%20in%20Linux%20Security%20Modules.md) · tier 2 · paper · 2004
- [Leveraging \"choice\" to automate authorization hook placement](../sources/AI%20infrastructure%20security/2026-10-20/Leveraging%20Choice%20to%20Automate%20Authorization%20Hook%20Placement.md) · tier 2 · paper · 2012
- [Using CQUAL for Static Analysis of Authorization Hook Placement](../sources/AI%20infrastructure%20security/2026-10-20/Using%20CQUAL%20for%20Static%20Analysis%20of%20Authorization%20Hook%20Placement.md) · tier 2 · paper · 2002
- [Verifying the Reliability of Operating System-Level Information Flow Control in Linux](../sources/AI%20infrastructure%20security/2026-10-20/Verifying%20Operating%20System-Level%20Information%20Flow%20Control%20in%20Linux%20-%20FormaliSE%202017%20Slides.md) · tier 2 · report · 2017