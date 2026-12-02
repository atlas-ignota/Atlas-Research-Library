---
type: "source"
kind: "paper"
title: "Peacock: UEFI Firmware Runtime Observability Layer for Detection and Response"
author: ["Gorelik, Hadar Cochavi","Fadlon, Orel","Klimov, Denis","Brodt, Oleg","Shabtai, Asaf","Elovici, Yuval"]
issued: "2026-01-12"
publisher: "arXiv"
doi: "10.48550/arXiv.2601.07402"
link: "http://arxiv.org/abs/2601.07402"
arxiv: "2601.07402"
edition: "arXiv v1, January 12, 2026"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/html/2601.07402v1"
---

# Peacock: UEFI Firmware Runtime Observability Layer for Detection and Response

## Provenance

Dot Escher draft sampled against arXiv v1, §§V-B and V-C, with implementation-environment passages. The software and malware samples were not run.

## Who is behind it

The authors evaluate their own firmware-observability prototype. Virtual-machine tests and a physical logging check provide different kinds of evidence.

## Facts

- QEMU/Windows 11 evaluation "detected all four families" of selected bootkits; sample/run counts unspecified (§§V-A1, V-B). Original source; as of 2026-01-12. ^f1

- OS-agent/attestation workflow was tested "within the virtualized environment"; one physical System76/Ubuntu machine validated logging (§§V-A2, V-C). Original source; as of 2026-01-12. ^f2

## Views

- Library assessment: attestation of an observed log and assurance that all relevant behavior was observed are separate requirements. ^v1

## Summary

Peacock combines early firmware logging with later verification and analysis. The selected bootkit-family result concerns a controlled evaluation; it is not a fleet-wide detection rate. The paper distinguishes physical logging validation from the virtualized environment in which the OS agent and attestation workflow were evaluated. That distinction prevents treating every part of the pipeline as hardware-validated. The work offers a concrete design for collecting evidence below the ordinary operating-system layer. Separate questions remain about omitted behavior, suppression of collection or transmission, adaptive attackers and field false alarms. A verifiable delivered log does not by itself prove complete or continuously available telemetry.

## Key numbers

Four selected bootkit families detected; the OS-agent/attestation workflow was evaluated in the virtualized environment (§§V-B,V-C; f1–f2).

## Methods and limits

Inspected family-detection and platform-scope passages. No quantified run denominator, independent replication or live fleet outcome was established by this sample.
