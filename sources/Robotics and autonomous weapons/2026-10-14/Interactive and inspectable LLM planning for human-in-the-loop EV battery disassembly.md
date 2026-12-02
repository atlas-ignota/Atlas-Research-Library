---
type: "source"
kind: "paper"
title: "Interactive and inspectable LLM planning for human-in-the-loop EV battery disassembly"
author: ["Pedretti, Marta","Contreras, Cesar Alan","Stolkin, Rustam","Rastegarpanah, Alireza","Pagani, Roberto"]
issued: "2026-10-12"
publisher: "Frontiers in Robotics and AI"
link: "http://dx.doi.org/10.3389/frobt.2026.1916454"
doi: "10.3389/frobt.2026.1916454"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Interactive and inspectable LLM planning for human-in-the-loop EV battery disassembly

## Provenance

Imported from `dot 2026-10-14/Inspectable Battery Planning - Faster Acceptance Is Not Verified Safe Execution.md`. Two quoted fact blocks were checked against [Frontiers in Robotics and AI article published 12 October 2026; exact main HTML.](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1916454/full). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Model and prompt selection reused the evaluation benchmark, so offline results are described as "regression performance" (§4.2). The reported improvements therefore are not an independent holdout estimate of generalization. Original system-development account, 12 October 2026. ^f1

- The deterministic filter checks "scene membership", while explicitly not checking plan completeness, precedence or executability (§4.5). Required prerequisites can remain missing. Original specification, 12 October 2026; grounded object references do not establish safe disassembly execution. ^f2

## Views

Attributed to Pedretti, Marta; Contreras, Cesar Alan; Stolkin, Rustam; Rastegarpanah, Alireza; Pagani, Roberto. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors favor inspectable intermediate states and operator review. Moderate evidence for this planning workflow; weak evidence for unseen layouts or safety-critical operation. Live deployment here concerns sensing, planning and acceptance, not demonstrated safe physical disassembly. Library inference: measure hazard detection and verified safe completion separately from faster acceptance. Seven→two model calls do not establish cost/latency savings after changing provider/model. Remote-inference outage behavior remains untested here. ^v1

## Summary

The paper develops an interface that makes language-model disassembly plans inspectable and lets a human accept or revise them. A perception system supplies structured scene information, the generator produces a plan, a verifier checks aspects of the proposal and a deterministic filter rejects object references that do not match the perceived scene. The design emphasizes an operator’s ability to examine the intermediate information.

The offline benchmark was reused during model and prompt selection. The paper explicitly calls the resulting scores regression performance, which is a useful qualification: improvement against a familiar development benchmark does not establish performance on independently selected scenes or new battery configurations. Several system components also change together across versions.

The deterministic gate has a narrower guarantee than complete or executable planning. It checks scene membership of labels and coordinates. It does not ensure that all prerequisites remain, that ordering is valid or that the plan can be carried out safely. Perception errors can consequently survive when their false objects are represented consistently, while missing objects or prerequisites cannot be restored simply by filtering.

The human-interface comparison measures acceptance time, workload and preference, and is reported descriptively. Faster acceptance does not demonstrate fewer physical hazards or successful autonomous disassembly. The paper is an interface and evaluation-design example: reference grounding, logical review, human acceptance and safe execution need separate tests. The checked results support usability and benchmark regression claims within their scope, rather than certified safe operation.

## Key numbers

- No independent holdout effect is established by these two checked passages.

## Methods and limits

- Benchmark reused for model and prompt selection; component changes bundled.
- Scene membership excludes completeness and executability; human-interface endpoints are not physical safety.

## Source check

- The authors develop and evaluate their own battery-disassembly planning interface.
- Model selection, generator/verifier changes and filtering are bundled across the upgraded system; they do not isolate every component’s effect.
