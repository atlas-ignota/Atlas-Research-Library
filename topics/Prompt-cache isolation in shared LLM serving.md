---
type: topic
title: "Prompt-cache isolation in shared LLM serving"
areas: ["AI infrastructure security"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Prompt-cache isolation in shared LLM serving

**Scope.** Prefix/KV/semantic cache leakage, scheduling amplification and isolation across provider organizations, application users and API relays. [[Covert egress and cross-run channels from agent sandboxes]] covers broader shared-state channels; [[Encrypted LLM traffic analysis and padding]] covers an observer of encrypted network traffic.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **Production cache sharing has been measured, with endpoint and date limits.** Gu and colleagues found caching at eight of seventeen providers and global sharing at seven in September/early October 2024, but could not execute practical prompt extraction ([Gu et al. f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/Auditing%20Prompt%20Caching%20in%20Language%20Model%20APIs.md)).

- **Local prompt extraction uses favorable known conditions and nonidentical success metrics.** PROMPTPEEK includes partial recovery in its success rate; InputSnatch uses structured bounded fields; Early Bird reports per-token results ([PROMPTPEEK f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/I%20Know%20What%20You%20Asked%20-%20PROMPTPEEK%20cache%20scheduling%20attack.md), [InputSnatch f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/InputSnatch%20-%20input%20theft%20through%20cache%20timing.md), [Early Bird f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/The%20Early%20Bird%20Catches%20the%20Leak.md)).

- **Organization isolation can be lost when gateways pool customer credentials.** CacheProbe compares direct/default/BYOK paths; KeyPooling tests local gateways and selected production routes, including a controlled sixteen-bit target ([CacheProbe f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/CacheProbe%20-%20prompt%20cache%20isolation%20in%20gateway%20APIs.md), [KeyPooling f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/KeyPooling%20-%20relay%20credentials%20and%20cache%20isolation.md)).

- **Available isolation primitives still require deployment choices.** vLLM's cache salt is opt-in, while current OpenAI/Anthropic documents describe organization and platform-specific workspace boundaries ([vLLM f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/vLLM%20prefix-cache%20timing%20advisory%20and%20cache-salt%20fix.md), [OpenAI f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20prompt%20caching%20-%20current%20organization%20and%20regional%20boundaries.md), [Anthropic f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Anthropic%20prompt%20caching%20-%20current%20organization%20and%20workspace%20isolation.md)).

## Facts

### Documented boundaries and implementation controls

- Anthropic's current guide says organizations never share caches and workspaces are separated on its direct API, Claude Platform on AWS and Microsoft Foundry; Bedrock and Google Cloud have organization-level isolation only. No rollout date or side-channel retest is supplied ([Anthropic f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Anthropic%20prompt%20caching%20-%20current%20organization%20and%20workspace%20isolation.md)).
- OpenAI's current guide says caches are isolated across organizations and regional processing boundaries. Its live historical companion does not establish when particular wording first appeared or supersede separate embedding measurements ([OpenAI f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20prompt%20caching%20-%20current%20organization%20and%20regional%20boundaries.md)).
- vLLM's May 2025 advisory lists 0.9.0 as patched and its April 30 PR salts the first-block hash. Current guidance says cache_salt is opt-in and shared server processes do not supply general tenant isolation; release availability is not provider adoption ([vLLM 2025 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/vLLM%20prefix-cache%20timing%20advisory%20and%20cache-salt%20fix.md)).

### Production APIs and relay boundaries

- Gu and colleagues tested seventeen production providers in September/early October 2024 and found eight caching and seven globally sharing. OpenAI/Azure embedding results differ from organization-isolated chat tests; practical prompt extraction failed, and embedding remediation is researcher-reported without an exact rollout date ([Gu et al. 2025 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/Auditing%20Prompt%20Caching%20in%20Language%20Model%20APIs.md)).
- Fahey's November-December 2025 tests find cross-account reuse on default OpenRouter paths without corresponding evidence on direct/BYOK paths. OpenAI cached-token metadata appears on 4.8% of tested cross-account default-gateway requests; no prompt reconstruction was attempted ([Fahey 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/CacheProbe%20-%20prompt%20cache%20isolation%20in%20gateway%20APIs.md)).
- KeyPooling tests five locally configured gateway projects and selected relay routes. One route recovers eight four-way synthetic token positions using 258 total requests; the small HMAC namespace prototype blocks three cross-user reads while retaining three owner hits, without establishing a deployed provider guarantee ([Sun et al. 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/KeyPooling%20-%20relay%20credentials%20and%20cache%20isolation.md)).

### Local prompt extraction and metric definitions

- PROMPTPEEK observes response order under SGLang longest-prefix scheduling in local Llama2-13B/A100 experiments. Its 95% whole-prompt success includes partial extraction, with 81% mean reversal; query costs exclude dummy traffic ([Wu et al. 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/I%20Know%20What%20You%20Asked%20-%20PROMPTPEEK%20cache%20scheduling%20attack.md)).
- InputSnatch's prefix experiment uses a local OpenAI-compatible vLLM/Llama2-70B API and constrained medical fields, yielding 12.5% all-field recovery for one fully constrained setting. Its semantic-cache experiment is separately researcher configured and inferred inputs cannot be linked to specific users ([Zheng et al. 2024 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/InputSnatch%20-%20input%20theft%20through%20cache%20timing.md)).
- Early Bird's local SGLang experiment reports 89% token recovery and 112.72 attack queries per recovered token. A separate DeepSeek-backed summarizer shares one developer key and tests known document membership; neither is unknown-text theft across independent production accounts ([Song et al. f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/The%20Early%20Bird%20Catches%20the%20Leak.md)).

## Views

## Contradictions

Current organization-isolation policies and historical global embedding-cache results concern different services, editions and times. Cache-hit evidence, low-entropy controlled recovery and general prompt extraction should not be combined into one success rate.

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

## Gaps

No stable production setting for general extraction is established here. Independent tenant-to-cache-namespace enforcement, total probing costs, victim attribution, residual leak rates and dated provider rollout/retest records remain incomplete.

## Sources

- [Auditing Prompt Caching in Language Model APIs](../sources/AI%20infrastructure%20security/2026-10-19/Auditing%20Prompt%20Caching%20in%20Language%20Model%20APIs.md) · tier 1 · paper · 2025
- [InputSnatch: Stealing Input in LLM Services via Timing Side-Channel Attacks](../sources/AI%20infrastructure%20security/2026-10-19/InputSnatch%20-%20input%20theft%20through%20cache%20timing.md) · tier 1 · paper · 2024
- [The Early Bird Catches the Leak: Unveiling Timing Side Channels in LLM Serving Systems](../sources/AI%20infrastructure%20security/2026-10-19/The%20Early%20Bird%20Catches%20the%20Leak.md) · tier 1 · paper · 2024

- [Prompt caching](../sources/AI%20infrastructure%20security/2026-10-19/Anthropic%20prompt%20caching%20-%20current%20organization%20and%20workspace%20isolation.md) · tier 3 · webpage
- [CacheProbe: Auditing Prompt Cache Isolation in Gateway APIs](../sources/AI%20infrastructure%20security/2026-10-19/CacheProbe%20-%20prompt%20cache%20isolation%20in%20gateway%20APIs.md) · tier 2 · paper · 2026
- [I Know What You Asked: Prompt Leakage via KV-Cache Sharing in Multi-Tenant LLM Serving](../sources/AI%20infrastructure%20security/2026-10-19/I%20Know%20What%20You%20Asked%20-%20PROMPTPEEK%20cache%20scheduling%20attack.md) · tier 2 · paper · 2025
- [KeyPooling: Measuring Where LLM API Relay Paths Collapse Prompt Cache Isolation](../sources/AI%20infrastructure%20security/2026-10-19/KeyPooling%20-%20relay%20credentials%20and%20cache%20isolation.md) · tier 2 · paper · 2026
- [Prompt caching](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20prompt%20caching%20-%20current%20organization%20and%20regional%20boundaries.md) · tier 3 · webpage
- [Potential Timing Side-Channel Vulnerability in vLLM’s Chunk-Based Prefix Caching](../sources/AI%20infrastructure%20security/2026-10-19/vLLM%20prefix-cache%20timing%20advisory%20and%20cache-salt%20fix.md) · tier 2 · webpage · 2025