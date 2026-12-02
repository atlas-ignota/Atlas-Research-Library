---
type: "source"
kind: "post"
title: "Cato CTRL Threat Research: WormGPT Variants Powered by Grok and Mixtral"
author: ["Simonovich, Vitaly"]
issued: "2025-06-17"
publisher: "Cato Networks"
link: "https://www.catonetworks.com/blog/cato-ctrl-wormgpt-variants-powered-by-grok-and-mixtral/"
bib: "page"
tier: 3
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cato CTRL Threat Research: WormGPT Variants Powered by Grok and Mixtral

**Provenance.** Primary vendor investigation, read executive summary and the two bot investigations on 2026-10-13. The post contains jailbreak/system prompts and harmful generated examples, omitted. Criminal marketplace advertisements are claims, not independently verified training records.

**Who is behind it.** Cato Networks' threat-research team, writing for a network-security vendor with commercial interest in AI security. Researchers interacted with advertised services but did not inspect weights or training logs.

## Facts

- Cato obtained bot access and elicited examples of malicious content, then used model responses and exposed prompts for attribution (Technical Overview). The authors say they “used LLM jailbreak techniques” to investigate the backing models. Original June 2025 investigation. ^f1
- For the Grok variant, Cato concludes the provider used an API wrapper and a custom system prompt (keanu-WormGPT). Its description is “a wrapper on top of Grok.” Original investigation; this is not a stolen-weights finding. ^f2

## Views

- Cato assesses Mixtral attribution with high confidence and says fine-tuning “likely” augments that variant (xzin0vich-WormGPT). The inference rests on elicited text, not authenticated model artifacts; specialized malicious training remains unverified. ^v1

## 2026-10-17 — codex-2 — gpt-6

**Provenance.** Re-read the original live article, especially both bot investigations, through the browser. The helper's 212-byte response was not the article and was not treated as a full text. No prompts or generated attack code retained.

### Facts

- Cato says "We gained access to both WormGPTs", prompted them for malicious output, then elicited self-descriptions and purported system text (keanu-WormGPT; xzin0vich-WormGPT). Original June 2025 vendor tests, not a seized-artifact examination. The report identifies October 26, 2024 and February 25, 2025 advertisements for the respective brands; these are distinct services, not a verified common codebase. ^c220261017f1
- Mixtral attribution rests on generated text naming the family plus returned architectural claims about two active experts ("top_k_routers: 2") and eight key-value heads. The source gives no weights, hashes, server/API logs or training records (xzin0vich-WormGPT). It describes malicious behavior as system-prompt-defined and fine-tuning as likely. No Mixtral version/size or exact illicit dataset is established. ^c220261017f2

### Views

- Cato's Grok API-wrapper conclusion and high-confidence Mixtral attribution are analyst inferences from interactions. The article demonstrates harmful output in researcher tests, but reports no completed fraud, payment loss or identified victim incident linked to either service. A proprietary API wrapper is not evidence of modified open weights. ^c220261017v1
