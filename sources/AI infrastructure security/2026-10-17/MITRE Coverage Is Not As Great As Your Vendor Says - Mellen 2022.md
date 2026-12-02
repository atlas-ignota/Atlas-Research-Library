---
type: source
kind: post
title: "MITRE ATT&CK Evals: Getting 100% Coverage Is Not As Great As Your Vendor Says It Is"
author: ["Mellen, Allie"]
issued: 2022-04-25
publisher: "Forrester"
link: "https://www.forrester.com/blogs/mitre-attck-evals-getting-100-coverage-is-not-as-great-as-your-vendor-says-it-is/"
accessed: 2026-10-17
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MITRE ATT&CK Evals: Getting 100% Coverage Is Not As Great As Your Vendor Says It Is

**Provenance.** Public analyst commentary found while following MITRE methodology critiques; read the article's actual text, including How Different Security Tools Detect. The linked full commercial research was not read.

**Who is behind it.** Allie Mellen, identified on the page as a Forrester principal analyst. Commercial analyst perspective that promotes Forrester research and tools. This is an interpretation of evaluations, not a controlled experiment or a participating product vendor grading itself.

## Facts

- The article differentiates historical "telemetry" from "technique" results (How Different Security Tools Detect). It uses directory discovery as an action commonly performed for legitimate work. As of April 2022; primary commentary on evaluation interpretation, not a measurement of actual false-positive frequency. ^f1

## Views

- Mellen argues that alerting on nearly every technique may create excessive noise, while visibility without alerts "could potentially have missed detections or require manual effort to create detections" (same section). The modal claim matters: she does not demonstrate that high-coverage products actually had higher production false-positive rates. ^v1
- Mellen recommends choosing tools and compensating controls around the organization's environment and needs, rather than a vendor-declared winner (Where To Apply Compensating Controls). Reasoning is that common administrative behaviors and data visibility have different uses in different SOCs; no numerical confidence given. ^v2
