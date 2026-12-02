---
type: "source"
kind: "paper"
title: "Structural Causal World Models for Safety Assurance of AI-based Autonomy"
author: ["Zou, Jie","Stefanakos, Ioannis","Shahbeigi Roudposhti, Sepeedeh","Burton, Simon","Calinescu, Radu","Clegg, Kester","Rivett, Roger"]
issued: "2026-03-23"
publisher: "Proceedings of the 41st ACM/SIGAPP Symposium on Applied Computing"
link: "http://dx.doi.org/10.1145/3748522.3779957"
doi: "10.1145/3748522.3779957"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Safeguarded AI programme outputs and evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Structural Causal World Models for Safety Assurance of AI-based Autonomy

**Provenance.** Read the published PDF from White Rose/York: abstract, methodology, automatic-emergency-braking example, runtime implementation and conclusion. DOI bib verified the fields. York's catalogue gives a June online date; the verified proceedings date is retained. The paper cites an earlier ICSE-NIER preliminary paper (10.1145/3786582.3786820), which was not read and is a lead, not a verified alternative edition.

**Who is behind it.** York Centre for Assuring Autonomy researchers. Acknowledgement explicitly credits ARIA Safeguarded AI. This is participant-produced evidence and a prototype study.

## Facts

- The authors implemented a "lightweight SCWM runtime checker in Python" (§4.1.4). As of March 2026; original implementation report. ^f1
- Their "25-node, 29-edge AEB model" supports graph extraction and path enumeration in approximately 10⁻⁴ seconds on an M1 Macbook (§4.1.4). As of March 2026; original prose-reported timing, not full safety-verification latency. ^f2

## Views

- The authors propose causal structure and executable safety contracts to connect hazard analysis, operational context, requirements and runtime monitoring (§§4–7). ^v1

## Summary

The world model represents causal dependencies, symbolic constraints and probability bounds. The AEB example links road conditions, sensing, friction and stopping margins. This is a concrete framework and reported checker, but the timing covers two graph operations on one small model. It does not measure deployed collision risk, full certification cost, adversarial robustness, or soundness of every physical assumption. Future work includes automating model construction/upkeep and testing other domains (§7).

## Key numbers

25 nodes, 29 edges; approximately 10⁻⁴ s for graph operations (§4.1.4 prose). These are not end-to-end controller assurance metrics.

## Methods and limits

One illustrative automotive case; no repository execution or independent validation in this review.
