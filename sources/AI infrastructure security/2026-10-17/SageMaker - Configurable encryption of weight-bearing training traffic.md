---
type: "source"
kind: "webpage"
title: "Protect Communications Between ML Compute Instances in a Distributed Training Job"
author: ["Amazon Web Services"]
publisher: "Amazon SageMaker AI Documentation"
link: "https://docs.aws.amazon.com/sagemaker/latest/dg/train-encrypt.html"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Protect Communications Between ML Compute Instances in a Distributed Training Job

**Provenance.** Read the official guide and its API configuration instructions; no issue date displayed.

**Who is behind it.** AWS describes a customer-configurable training-service control, not how any named frontier developer operates its clusters.

## Facts
- Distributed frameworks commonly transmit "information that is directly related to the model, such as weights" (introduction). Read October 17, 2026; original service explanation. ^f1
- The guide configures an added inter-container encryption layer with "EnableInterContainerTrafficEncryption" set true and security-group allowance for UDP 500 and ESP 50 (API steps). Same date/status; original operational instructions. ^f2

## Views
- AWS warns of algorithm/communication-dependent training-time and cost overhead, while single-instance jobs are unaffected (Note). Same date; qualitative provider assessment. ^v1

## Summary
This is a rare weight-bearing-traffic-specific encryption disclosure. It concerns distributed-training communication between compute instances, not an identified training-to-inference-region checkpoint transfer. The documented layer is configurable; the inspected guide does not establish a default. Disabling this added layer would not, by itself, prove underlying cloud link traffic was unencrypted.

## Key numbers
- UDP port500 and ESP protocol50 are configuration requirements (API steps, f2), not throughput measurements.

## Methods and limits
Documentation only; no experiment, operational deployment or frontier-lab use verified.
