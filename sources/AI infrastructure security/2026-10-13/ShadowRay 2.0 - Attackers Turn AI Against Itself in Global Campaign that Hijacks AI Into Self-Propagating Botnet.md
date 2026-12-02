---
type: source
kind: post
title: "ShadowRay 2.0: Attackers Turn AI Against Itself in Global Campaign that Hijacks AI Into Self-Propagating Botnet"
author: ["Lumelsky, Avi","Elbaz, Gal"]
issued: 2025-11-18
publisher: "Oligo Security"
link: "https://www.oligo.security/blog/shadowray-2-0-attackers-turn-ai-against-itself-in-global-campaign-that-hijacks-ai-into-self-propagating-botnet"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers", "Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ShadowRay 2.0: Attackers Turn AI Against Itself in Global Campaign that Hijacks AI Into Self-Propagating Botnet

**Provenance.** Primary follow-up; read exposure, orchestration, GPU claims and disruption. Payloads and secrets omitted. Full text: ShadowRay 2.0 - Attackers Turn AI Against Itself in Global Campaign that Hijacks AI Into Self-Propagating Botnet - Full text.

**Who is behind it.** Oligo researchers and runtime-security vendor. LLM-authored-malware claims rest on stylistic inference.

## Facts

- "over 200,000 Ray servers" exposed; "some are honeypots" (Growth of Exposed Ray Servers). November 2025; original exposure claim with unspecified compromised subset. ^f1
- "The reverse shell was open for 22 hours" (Lateral Movement). Same period; original selected incident. ^f2
- "NVIDIA GPUs (A100s in particular)" identified (GPU Mining). Same period; original selected-hardware claim without fleet total. ^f3

## Views

- Oligo assesses automated spread through orchestration and recovery after repository takedown (Two Waves; GitHub phase). Reasoned attribution; confidence unspecified. ^v1

## Summary

Attacker jobs were distributed through Ray, and payload delivery continued after takedowns. The introduction's 230,000-plus exposure figure differs from later 200,000-plus wording; neither measures infections.

**Library interpretation.** The novelty is reuse of victim scheduling authority, potentially reaching many nodes without buying them independently. Removing a distribution repository is therefore a different intervention from reclaiming those compute hosts. However, the report never measures the final independently useful population or its device inventory.

GPU-mining interpretation is less secure than job-control evidence. The article links GPU memory use and dashboard under-reporting to XMRig without performance evidence sufficient to quantify GPU mining. Memory occupation is not useful computation. The more valuable next test would pair actual job execution with device inventory, memory availability, bandwidth and continuous inference duration, then measure what remains after provider action. The existence of orchestration authority narrows the route uncertainty, but it does not solve hardware fit or shutdown survival.

## Key numbers

- Exposure and selected shell duration: ^f1–^f2.
- Reported 23.9 GB GPU memory use (GPU Mining) is an artifact, not aggregate utilization.

## Methods and limits

Dashboard histories, repository/payload analysis and mining observations. Decoys included; GPU interpretation uncertain; fleet denominator missing.

**Current technical cross-check (2026-10-12).** [Ray's current security documentation](https://docs.ray.io/en/latest/ray-security/index.html), read this session, documents token authentication from version 2.52.0. Historical reports of exposed unauthenticated clusters do not establish the configuration of all current deployments.
