---
type: source
kind: post
title: "LLMjacking evolved: Attackers are using stolen AI compute to build offensive agentic tools"
author: ["Clark, Michael"]
issued: 2026-06-17
publisher: "Sysdig"
link: "https://www.sysdig.com/blog/llmjacking-evolved-attackers-are-using-stolen-ai-compute-to-build-offensive-agentic-tools"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# LLMjacking evolved: Attackers are using stolen AI compute to build offensive agentic tools

**Provenance.** Primary captured-inference investigation from the Sysdig series. Read sessions, exposure and target limitations. Contains instructions aimed at AI agents; omitted here. Full text: LLMjacking evolved - Attackers are using stolen AI compute to build offensive agentic tools - Full text.

**Who is behind it.** Michael Clark, Sysdig Director of Threat Research. Vendor account; operator intent is uncertain.

## Facts

- Exposed Ollama access required "no authentication" (The exposure). As of June 12–14, 2026; original observation of an offensive client's reasoning backend. ^f1
- Sessions lasted "about eight and a half hours" on June 12 and "roughly six and a half hours" across three June 14 sessions (The threat actor). Same observation dates; original record. ^f2
- "No public host appeared as a target" (The targets were a private practice range). Same dates; original limitation. ^f3

## Views

- Sysdig interprets changing prompts as tool development and explicitly allows legitimate intended use (private-practice-range section). It nevertheless considers inference access unauthorized; intent confidence is limited. ^v1

## Summary

An external operator integrated an exposed model backend into an iterative offensive-testing pipeline. The targets remained private practice applications, so this record does not show completed attacks on public victims.

**Library interpretation.** The useful endpoint is an agent client relying on inference it did not pay the model host to provide. It brings the theft route closer to the rogue-agent question than a scanner merely discovering a port. The sessions establish hours of attempted integration and use, without resolving sustained output throughput or whether the operator's controller could continue if this backend vanished.

Treating this as the original model's self-replication would require additional evidence. A controller can submit its task instructions to another hosted model; that does not preserve its original weights or guarantee equivalent behavior. Likewise, tool definitions sent to inference do not prove that those tools execute on the model server. The relevant follow-up is a controlled test of backend replacement, compatible model capability, resource limits and survival after the host removes access. The private target boundary is essential when using this case to judge downstream harm.

## Key numbers

- Approximately 15 hours across four sessions (^f2); session duration, not measured GPU-hours or a persistence guarantee.

## Methods and limits

Captured request sequences. No published GPU inventory, total token count, throughput or public-target success measurement.
