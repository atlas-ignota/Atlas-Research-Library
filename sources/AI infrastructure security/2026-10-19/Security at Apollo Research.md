---
type: source
kind: post
title: "Security at Apollo Research"
author: ["Braun, Dan","Hobbhahn, Marius"]
issued: 2023-07-26
publisher: "Apollo Research"
link: "https://www.apolloresearch.ai/blog/security-at-apollo-research"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security at Apollo Research

**Provenance.** Apollo's original security and publication policy, found through a targeted evaluator-security search. Read the full article and credit assignment. This is the July 2023 policy as retrieved in October 2026, not evidence that every proposed workflow was implemented.

**Who is behind it.** Braun and Hobbhahn drafted the policy for a specialist deception-evaluation organisation; Sharkey and Scheurer contributed feedback. Apollo has an interest in gaining trusted access and reassuring laboratories. It explicitly withholds details of operational information-security practice.

## Facts

- Apollo says collaborators "should be covered by an NDA" (Collaborations and Auditing). As of July 26, 2023; original policy statement. It does not publish signed terms or identify a particular developer's agreement. ^f1
- The policy describes internal APIs hiding developer and model identity so a researcher sees "model 1" (Collaborations and Auditing). Same date; stated least-privilege approach. It does not specify whether those APIs expose fine-tuning or internals. ^f2
- New projects default to "Secret" (Privacy Levels), with access limited to selected people and decisions made by the director with consultation. Same date; original information-handling policy. ^f3

## Views

- For partial model-internal access Apollo is willing to explore "air-gapped on-site" data rooms under permanent watch, secure multi-party communication, developer-run evaluations and developer-run parts of its tooling (Collaborations and Auditing). These are options under consideration, not a claim that Apollo received weights in such a room. ^v1
- Apollo recommends differential publication and case-specific risk-benefit review, and says it will avoid experiments that could let a sufficiently capable model exfiltrate itself (Gain-of-Function Research; Publishing). It gives no calibrated numerical confidence. ^v2

## Summary

Apollo's policy makes protecting developer intellectual property an explicit condition of successful auditing. It combines confidentiality agreements with least-privilege internal access, including hiding model and developer identities behind internal APIs. Access to internals is treated as a separate problem: one possible arrangement is an on-site, air-gapped room under observation; others let the lab execute evaluation code while withholding weights, or use secure computation to protect both the model and the evaluator's methods.

The text is careful about maturity. Apollo describes these deeper-access mechanisms as solutions it is willing to explore and says it is flexible while the field develops. It does not document delivery of a weight copy, an implemented cryptographic protocol or the terms of an executed agreement.

The remainder concerns research and publication risk. Projects receive public, private or secret status, start secret and can become more open after review. Sensitive findings may go only to a small group rather than being published. Proposed research that increases dangerous capability is subject to case-specific consideration and, in high-stakes settings, outside consultation. Apollo explicitly does not disclose operational infosecurity details. This establishes an early public security stance but cannot establish its present infrastructure or the completeness of its protections.

## Key numbers

- Three publication/privacy levels: public, private and secret (Privacy Levels; f3).

## Methods and limits

Public policy with prospective language. No audit evidence, named customer, contractual security schedule or reported incident. Do not convert the proposed data-room option into an actual weight-transfer event.
