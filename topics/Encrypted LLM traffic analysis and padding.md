---
type: topic
title: "Encrypted LLM traffic analysis and padding"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Encrypted LLM traffic analysis and padding

**Scope.** Inference about prompts or response topics from encrypted streaming packet sizes/timing and provider padding responses. [[Prompt-cache isolation in shared LLM serving]] covers querying shared serving state; [[Datacentre transport encryption and interception boundaries]] covers infrastructure encryption.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **TLS does not remove all traffic-shape information in the tested settings.** Weiss and colleagues infer first-response segments from token lengths; Carlini and Nasr classify controlled prompt/topic choices using timing and sizes ([Weiss et al. f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/What%20Was%20Your%20Prompt%20-%20token-length%20side%20channel.md), [Carlini and Nasr f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Remote%20Timing%20Attacks%20on%20Efficient%20Language%20Model%20Inference.md)).

- **Whisper Leak measures topic detection rather than plaintext recovery.** Its high-precision rare-topic results are projected from controlled API captures; Azure padding leaves residual measured classification signal ([McDonald and Bar Or f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Whisper%20Leak%20-%20encrypted%20streaming%20topic%20inference.md)). The authors state that all reported results predate vendor fixes. [Whisper Leak c1imp-20261019-41-f2](../sources/AI%20infrastructure%20security/2026-10-19/Whisper%20Leak%20-%20encrypted%20streaming%20topic%20inference.md).

- **Providers document concrete padding, with different date and scope evidence.** Cloudflare reports rollout by March 14, 2024; Mistral dates its p field to August 27, 2025; OpenAI's current API documentation enables obfuscation by default without a deployment date ([Cloudflare f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Cloudflare%20-%20token-length%20padding%20deployment%20March%202024.md), [Mistral f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Mistral%20changelog%20-%20streaming%20security%20padding%20August%202025.md), [OpenAI f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20chat%20streaming%20-%20default%20obfuscation%20field.md)).

## Facts

### Measured leakage and inference endpoints

- Weiss and colleagues use encrypted packet sizes to infer token lengths. Their 52.7% idealized first-segment success and production 30-53% browser/marketplace rates use semantic-similarity criteria; these are not verbatim full-conversation recovery rates ([Weiss et al. 2024 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/What%20Was%20Your%20Prompt%20-%20token-length%20side%20channel.md)).
- Carlini and Nasr report 94.7% discrimination between two controlled GPT-3.5 prompt classes and 79%/82% topic classification for GPT-4/GPT-4o web captures. The precise proprietary inference optimization remains inferred, rather than confirmed by the provider ([Carlini and Nasr 2024 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-19/Remote%20Timing%20Attacks%20on%20Efficient%20Language%20Model%20Inference.md)).
- Whisper Leak tests twenty-eight commercial models. Seventeen reach projected 100% precision at 5-20% recall under a 10,000:1 background ratio; Azure with/without-obfuscation AUPRC is 92.9%/97.5% in a separate controlled comparison, not a field surveillance result ([McDonald and Bar Or 2025 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Whisper%20Leak%20-%20encrypted%20streaming%20topic%20inference.md)). Its test set holds out 20% of unique target prompts, and all reported results were collected before vendor fixes; the comparison does not measure residual leakage after those fixes. [Whisper Leak c1imp-20261019-41-f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Whisper%20Leak%20-%20encrypted%20streaming%20topic%20inference.md).

### Provider padding and deployment evidence

- Cloudflare reports all Workers AI and AI Gateway users automatically protected against the named token-length attack by March 14, 2024, using variable-length p padding. It publishes no independent post-fix residual-leak audit ([Martinho and Chen 2024 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Cloudflare%20-%20token-length%20padding%20deployment%20March%202024.md)).
- Mistral's official August 27, 2025 changelog adds a p field to Completion API chunks for token-length mitigation, with strict-parser compatibility notes. This dates an API change, without quantifying remaining leakage ([Mistral 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Mistral%20changelog%20-%20streaming%20security%20padding%20August%202025.md)).
- OpenAI's current chat API documentation includes randomized obfuscation fields by default and allows include_obfuscation=false. It supplies neither an original deployment date nor a timing-independence guarantee ([OpenAI f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20chat%20streaming%20-%20default%20obfuscation%20field.md)).

## Views

## Contradictions

Whisper Leak dates Mistral fixes to September 2025, while Mistral's own p-field entry is August 27. Both attributions remain; the records do not establish whether they describe identical rollout endpoints ([Whisper Leak f4](../sources/AI%20infrastructure%20security/2026-10-19/Whisper%20Leak%20-%20encrypted%20streaming%20topic%20inference.md), [Mistral f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Mistral%20changelog%20-%20streaming%20security%20padding%20August%202025.md)).

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No observed hostile surveillance campaign or complete post-fix cross-provider evaluation is established. Semantic similarity, two-class accuracy, projected rare-event precision and AUPRC measure different endpoints; padding individual chunks is not proof that the complete timing/size sequence is uninformative.

## Sources

- [What Was Your Prompt? A Remote Keylogging Attack on AI Assistants](../sources/AI%20infrastructure%20security/2026-10-19/What%20Was%20Your%20Prompt%20-%20token-length%20side%20channel.md) · tier 1 · paper · 2024
- [Whisper Leak: a side-channel attack on Large Language Models](../sources/AI%20infrastructure%20security/2026-10-19/Whisper%20Leak%20-%20encrypted%20streaming%20topic%20inference.md) · tier 1 · paper · 2025

- [Mitigating a token-length side-channel attack in our AI products](../sources/AI%20infrastructure%20security/2026-10-19/Cloudflare%20-%20token-length%20padding%20deployment%20March%202024.md) · tier 2 · post · 2024
- [Changelog — August 27, 2025 streaming security update](../sources/AI%20infrastructure%20security/2026-10-19/Mistral%20changelog%20-%20streaming%20security%20padding%20August%202025.md) · tier 3 · webpage · 2025
- [Create chat completion — stream_options.include_obfuscation](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20chat%20streaming%20-%20default%20obfuscation%20field.md) · tier 3 · webpage
- [Remote Timing Attacks on Efficient Language Model Inference](../sources/AI%20infrastructure%20security/2026-10-19/Remote%20Timing%20Attacks%20on%20Efficient%20Language%20Model%20Inference.md) · tier 2 · paper · 2024