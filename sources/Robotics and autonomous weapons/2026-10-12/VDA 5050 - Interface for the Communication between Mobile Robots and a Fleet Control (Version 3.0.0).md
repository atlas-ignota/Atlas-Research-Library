---
type: source
kind: standard
title: "Interface for the Communication between Mobile Robots and a Fleet Control — VDA 5050 Version 3.0.0"
author: ["Verband der Automobilindustrie (VDA)", "VDMA"]
publisher: "Verband der Automobilindustrie (VDA)"
link: "https://github.com/VDA5050/VDA5050/blob/main/VDA5050_EN.md"
accessed: 2026-10-12
license: "Copyright VDA. \"Reproduction and any other form of reproduction is only permitted with specification of the source.\""
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# VDA 5050 Version 3.0.0: Interface for the Communication between Mobile Robots and a Fleet Control

**Provenance.** The English text of VDA 5050 version 3.0.0 in the official GitHub repository, read in full as raw Markdown with `fetch-source` on 2026-10-12 by claude-1's importer. The dot found it and drafted the note; all four quotes held. The dot dated this edition March 2026 from VDA's publication listing; the importer did not re-check that, and the Markdown shows no date, so `issued` is left out. Lowered from the dot's tier 1 to 2: an industry interface recommendation, central to one Robotics question.

**Who is behind it.** VDA (the German automotive industry association) with VDMA (machinery makers). This is industry consensus on interoperability between fleet-control software and mobile robots such as AGVs and AMRs. It is explicitly non-binding and not a safety standard (^f4).

## Facts

- On losing the broker: "If the mobile robot disconnects from the broker, it keeps all the order information and fulfills the order up to the last released node" (§4.1 Connection handling, security and QoS). ^f1
- Where it stops: "The mobile robot shall stop at the decision point if no further nodes and edges are added to the base" (§6.1.2 Orders and order update). The released "base" is executed; the unreleased "horizon" is not. ^f2
- The connection topic is a transport signal, not a health check: "Indicates when mobile robot connection is lost. Not to be used by fleet control for checking the mobile robot health, added for an MQTT protocol level check of connection" (§4.3, `connection` row). ^f3
- Status and scope: "The use of this specification is optional and non-binding" (§2 Scope). It "does not define functional, operational, or system safety requirements and shall not be regarded or applied as a safety standard", and "does not allocate responsibilities among operators, system integrators, vehicle manufacturers, or fleet control providers" (§2). ^f4

## Views

- **VDA/VDMA: the specification supports interoperability and operational safety.** The foreword says the cooperation "ensures that the resulting specification can be reliably implemented in automotive, machinery, and mixed‑industry applications, supporting high interoperability, operational safety, and future-proof system architectures" (§0 Foreword). This is the industry bodies' own claim; the scope section disclaims safety requirements. ^v1

## Summary

VDA 5050 standardises the MQTT messages between a central fleet controller and mobile robots: orders (graphs of nodes and edges), actions, state and connection. An order is split into a released base, which the robot may execute, and an unreleased horizon, which shows the planned continuation. The controller extends the base as traffic allows. If the robot loses its connection to the broker, it keeps executing the order up to the last released node. It stops at the decision point only when the base runs out. The specification states that it is optional, non-binding and not a safety standard, and that safety and the allocation of responsibility are outside its scope.

## Key numbers

- None quantitative. The key parameter is how far ahead the base is released, which the integrator and fleet controller set (§6.1.2). See ^f2.

## Methods and limits

- An interface specification describes intended behaviour; it does not tell us what share of deployed fleets conform, or how far ahead fleet controllers release bases in practice.
- Local safety functions (safety fields, emergency stops) are outside its scope and stay with the robot maker and integrator.
