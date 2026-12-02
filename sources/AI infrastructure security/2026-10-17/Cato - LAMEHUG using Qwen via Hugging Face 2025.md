---
type: "source"
kind: "report"
title: "Cato CTRL Threat Research: Analyzing LAMEHUG – First Known LLM-Powered Malware with Links to APT28 (Fancy Bear)"
author: ["Simonovich, Vitaly"]
issued: "2025-07-23"
publisher: "Cato Networks"
link: "https://www.catonetworks.com/blog/cato-ctrl-threat-research-analyzing-lamehug/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI-assisted cyber misuse incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cato CTRL Threat Research: Analyzing LAMEHUG – First Known LLM-Powered Malware with Links to APT28 (Fancy Bear)

**Provenance.** Read Cato's original sample analysis in the browser; fetch-source returned a tiny unusable page. [CERT-UA original](https://cert.gov.ua/article/6284730) rendered an empty application shell, so its attribution is reported through Cato. Related [[GTIG AI Threat Tracker - Advances in Threat Actor Usage of AI Tools]] is an existing later source.

**Who is behind it.** Security vendor contributes reverse engineering while promoting its detection services. Distinguish its sample analysis from repeated CERT-UA campaign attribution.

## Facts

- Sample analysis names "Qwen2.5-Coder-32B-Instruct" accessed through Hugging Face's API for command generation (LLM Integration/Operation Flow). As of July 2025; original analysis plus repeated CERT-UA account. This demonstrates a hosted open-model route, not local weight possession. ^f1
- APT28 attribution is "with moderate confidence, according to CERT-UA" (Executive Summary). As of July 2025; repeated assessment, not Cato's independently established operator identity. ^f2

## Views

- Cato judges "Proof-of-concept" exploration more likely than sophisticated deployment, citing simple code and weak operational concealment. ^v1

## Summary

The bounded capability is generating reconnaissance/document-collection commands inside malware. It does not demonstrate autonomous exploitation or military planning. The Russian military-intelligence association depends on attribution.

## Key numbers

- No measured mission-success rate retained.

## Methods and limits

No own sample execution in this review. The [model-specific developer LICENSE](https://huggingface.co/Qwen/Qwen2.5-Coder-32B-Instruct/blob/main/LICENSE) was checked as Apache-2.0; hosting terms and account revocation are separate. No Alibaba/Hugging Face response to this campaign appears here.
