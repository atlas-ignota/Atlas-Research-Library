---
type: "source"
kind: "post"
title: "Qakbot-affiliated actors distribute Ransom Knight malware despite infrastructure takedown"
author: ["Venere, Guilherme"]
issued: "2023-10-05"
publisher: "Cisco Talos"
link: "https://blog.talosintelligence.com/qakbot-affiliated-actors-distribute-ransom/"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Qakbot-affiliated actors distribute Ransom Knight malware despite infrastructure takedown

**Provenance.** Original Talos investigation, found by searching post-takedown activity. Read article text and attribution method.

**Who is behind it.** Cisco's threat-research team; vendor research with explicit product marketing. The attribution is an analyst inference from artifacts.

## Facts

- Talos observed a campaign starting before the takedown and continuing afterward; LNK "metadata" matched machines used in earlier Qakbot campaigns (opening bullets and analysis). Original observation as of October 5, 2023. ^f1

## Views

- Talos assesses "with moderate confidence" that Qakbot-associated actors remained active, distributing Ransom Knight and Remcos. It reasons that surviving delivery activity means the operation likely left spam infrastructure intact; it explicitly had not observed post-takedown distribution of Qakbot itself by this date (analysis and conclusion). ^v1
