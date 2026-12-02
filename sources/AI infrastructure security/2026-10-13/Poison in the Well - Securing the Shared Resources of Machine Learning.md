---
type: "source"
areas: ["AI infrastructure security"]
topics: ["Compromised models and systemic deployment risk", "Backdoors, data poisoning and secret loyalties", "Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6"
accessed: 2026-10-13
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Poison in the Well: Securing the Shared Resources of Machine Learning"
author: ["Center for Security and Emerging Technology", "Lohn, Andrew"]
issued: 2021-06
publisher: "Center for Security and Emerging Technology"
link: "http://dx.doi.org/10.51593/2020CA013"
doi: "10.51593/2020ca013"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
tier: 3
bib: verified
csl-type: report
oa-url: "https://cset.georgetown.edu/wp-content/uploads/CSET-Poison-in-the-Well.pdf"
oa-version: "publishedVersion"
---

# Poison in the Well: Securing the Shared Resources of Machine Learning

**Provenance.** June 2021 policy brief; read [PDF](https://cset.georgetown.edu/wp-content/uploads/CSET-Poison-in-the-Well.pdf), especially pp.1–2, 14–15 and 19–21.

**Who is behind it.** Lohn was a CSET CyberAI senior fellow. National-security policy synthesis; examples largely repeat technical studies and software incidents.

## Facts
- The brief identifies tools, pretrained models and datasets as shared dependencies: “Poison in this well can spread” (p.1). As of 2021; original synthesis, not a catastrophe measurement. ^f1

## Views
- Lohn recommends identifying critical ML resources, tracking their production/use and evaluating trusted supplies. Reasoning follows shared-dependency exposure; no quantified confidence or adoption threshold. ^v1

## Deployment conditions
Library inference: count downstream dependency reach, including separately adapted models and independently trained models using common data. Procurement from different vendors does not by itself establish distinct training provenance. This is a mechanism for investigating concentrated exposure, not evidence that every poisoned resource persists through every adaptation or produces a catastrophe.
