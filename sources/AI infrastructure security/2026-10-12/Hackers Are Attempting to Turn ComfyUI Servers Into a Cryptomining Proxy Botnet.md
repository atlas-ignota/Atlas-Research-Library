---
type: source
kind: post
title: "Hackers Are Attempting to Turn ComfyUI Servers Into a Cryptomining Proxy Botnet"
author: ["Ellzey, Mark"]
issued: 2026-04-06
publisher: "Censys"
link: "https://censys.com/blog/comfyui-servers-cryptomining-proxy-botnet/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Hackers Are Attempting to Turn ComfyUI Servers Into a Cryptomining Proxy Botnet

**Provenance.** Original artifact-based investigation; read recovered scan output, mining and persistence analysis. Retrieved April 8 update included; secrets and payloads omitted. On 2026-10-12 the full-text pass made no full text: an automated safety safeguard stopped the conversion, and much of the post is attack code, exploit steps and indicator lists. The note is therefore tier 2 with a link.

**Who is behind it.** Mark Ellzey, Censys ARC principal researcher with 22-plus years in network security/software work. Censys sells Internet intelligence.

## Facts

- Honeypot-filtered census found "over 1,000 Internet-exposed instances" (Why ComfyUI?). As of April 2026; original Censys scan. ^f1
- Recovered attacker log reports "97 successful exploits in that single cycle" of approximately 6,400 curated targets (scan-results paragraph). March–April 2026; original recovered log, not independently revalidated infections. ^f2
- "The GPU miner is lolMiner" using Conflux; CPU mining uses XMRig/Monero (What It Actually Mines). Same period; original payload analysis. ^f3

## Views

- Censys judges unauthenticated custom-node execution a route to opportunistic host compromise (Why ComfyUI?; RCE via Custom Nodes). Mechanistic assessment; no global success probability. ^v1

## Summary

A curated 105,210-address cloud target list fed automated discovery. One logged cycle found 624 live instances, 359 with Manager, 214 marked vulnerable and 80 with exploitable nodes already present. Payloads supported mining, proxy enrollment and further execution.

**Library interpretation.** This is unusually useful because it separates a service census from a captured attacker's acquisition record. It offers more than a theoretical exposure count while leaving the validation boundary visible. The target list is selected rather than random, the logged successes may overlap other categories, and there is no basis for extrapolating its yield across the Internet.

The CPU/GPU distinction also matters: a generic cryptocurrency miner is not sufficient evidence of GPU work. Here the report identifies a GPU-specific component separately, strengthening the resource-theft mechanism. Nevertheless, a malware capability to use an accelerator does not establish suitability for a rogue model's memory, runtime or communication requirements. The campaign shows discovery without supplied victim targets and host-control attempts; it does not establish frontier-weight deployment or resistance to provider-wide removal.

## Key numbers

- Scan counts above are recovered attacker-log classifications (^f2), separate from Censys's exposure census (^f1).

## Methods and limits

Artifact/log analysis plus scanning. No measured aggregate GPU count, model-serving throughput or independently audited compromise fraction.
