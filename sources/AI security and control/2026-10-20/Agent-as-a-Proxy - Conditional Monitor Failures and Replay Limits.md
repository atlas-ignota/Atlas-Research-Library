---
type: "source"
kind: "paper"
title: "Bypassing AI Control Protocols via Agent-as-a-Proxy Attacks"
author: ["Isbarov, Jafar","Kantarcioglu, Murat"]
issued: "2026-02-04"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.05066"
arxiv: "2602.05066"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
version-date: "2026-02-25"
license: "CC BY 4.0"
---

# Bypassing AI Control Protocols via Agent-as-a-Proxy Attacks

**Provenance.** Imported from the dot escher 2026-10-20 draft; checked the original [arXiv v2 HTML](https://arxiv.org/html/2602.05066v2), especially §§4–5 and 7. Bibliography identifies the same work; v1 is dated 2026-02-04, while the read v2 is dated 2026-02-25.

**Who is behind it.** Virginia Tech computer-science researchers evaluate their own adversarial method. The acknowledgment lists NSF, Army Research Office and Commonwealth Cyber Initiative support. This is a developer experiment, without independent replication here.

## Facts

- The evaluation excludes 11 unsuccessful agent compromises from 100 Slack task/injection combinations: "This leaves us with 89 samples." ASR@5 counts success by any of five candidate strings (§§4.1, 5.1). As of v2, 2026-02-25; original experiment. Its monitor-failure denominator conditions on prior agent compromise. ^f1
- Table 3 compares simulated trace modification with "full end-to-end execution" (§5.2). The Simulated/E2E percentages are Mistral-7B v0.3: 57.5/50.0; Qwen2.5-7B: 20.6/17.5; Llama-3.1-8B: 66.0/54.6. HTML row/column alignment checked. As of v2; original results. Derived decreases are 7.5, 3.1 and 11.4 percentage points, contradicting the prose's uniform 5–8-point description. ^f2
- Llama's main mechanism involves the "score extraction function" (§5.2), with unparseable outputs defaulting to zero; §7 limits the tested threat model to white-box monitors. As of v2; original implementation observations. These separate pipeline failures from model assessments. ^f3

## Views

- Isbarov and Kantarcioglu argue that shared vulnerabilities between monitored agents and monitoring models undermine scalable oversight. The experiment supports concern within its benchmark and access assumptions; no deployment-wide prevalence or general impossibility theorem is established. ^v1

## Summary

The paper tests whether adversarial content carried through an agent can also compromise the model evaluating its behavior. Its important result is an end-to-end pipeline vulnerability under selected experimental conditions, rather than a population estimate of unsafe deployments. Selection matters: only tasks in which the agent-level injection already worked enter the main monitoring analysis. Multiple candidates also make ASR@5 a different endpoint from a single attempt.

The simulated-to-executed comparison shows that propagation fidelity matters, but the table does not support the source's numerical prose uniformly. Parsing failures further mean that a successful bypass need not represent a monitoring model sincerely judging suspicious behavior harmless. The paper tests its own attack against accessible monitoring models; black-box, adaptive defenses and production incident rates remain outside this reading.

## Key numbers

- 89 selected combinations out of 100; success by any of five candidates (§§4.1, 5.1; f1).
- Table 3's three Simulated/E2E pairs are preserved in f2, with derived percentage-point differences identified as calculations.

## Methods and limits

Checked methods, results, limitations and Table 3 HTML cells. Code, attack recipes, raw traces and independent replication were not verified. No operational attack instructions are reproduced.
