---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "NVIDIA DGX Enterprise Services: Media Retention Services"
author: ["NVIDIA"]
issued: "2023-10"
publisher: "NVIDIA"
link: "https://images.nvidia.com/content/technologies/deep-learning/pdf/nvidia-dgx-a100-mr-services-datasheet.pdf"
tier: 2
---

# NVIDIA DGX Media Retention Services (2023)

**Provenance.** Read the one-page official datasheet, footer "Oct 23"; scope explicitly DGX A100 and DGX H100. Found through warranty-return searches. Related ordinary workflow: [[NVIDIA DGX H100-H200 - U.2 NVMe cache drive replacement]].

**Who is behind it.** NVIDIA markets optional support services. Primary policy description with commercial incentive to sell retention coverage; no independent recovery tests.

## Facts

- The service addresses components customers cannot relinquish at RMA because of possible sensitive data in "system memory" (opening paragraph). Original NVIDIA description, October 2023. It states a risk rationale rather than a measured retained-data incident. ^f1
- SDMR permits customers to keep defective SSDs; CMR covers sensitive data in "all components within the covered system" (Service Details). Both require an active Enterprise Support contract. Original product scope, October 2023; specific eligibility remains contractual. ^f2
- Availability is "at the discretion" of each distributor or authorized solution provider (Who Can Purchase). Original qualification, October 2023; this is not a uniform OEM-wide right. ^f3

## Views

- NVIDIA presents retention as control over sensitive data during RMA. The datasheet does not quantify recovery probability or state that powered-down GPUs necessarily retain model weights. ^v1

## Summary

NVIDIA offers a drive-specific retention service and a broader component service for named DGX generations. The active-support prerequisite and distributor discretion mean the service must actually be purchased and available; a general product brochure is not an entitlement record for a particular machine.

The source is useful precisely because it distinguishes standard replacement custody from optional retention. It contains no actual device return, outsider recovery, customer exposure or resulting harm.

## Key numbers

- Explicit named systems: DGX A100 and DGX H100; datasheet dated October 2023.
- No measured exposed-device count or recovery interval.

## Methods and limits

Vendor datasheet. Do not carry its scope into HPE contracts or later DGX generations without checking their terms.
