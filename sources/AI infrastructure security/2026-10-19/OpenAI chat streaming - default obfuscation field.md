---
type: source
kind: webpage
title: "Create chat completion — stream_options.include_obfuscation"
author: ["OpenAI"]
publisher: "OpenAI API reference"
link: "https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Encrypted LLM traffic analysis and padding"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OpenAI chat streaming — default obfuscation field

**Provenance.** Official live Chat Completions API reference, read following Microsoft's description of the `obfuscation` mitigation. No publication or rollout date is shown for the parameter.

**Who is behind it.** The provider's own API contract. It documents mechanism and default, but is neither a post-fix attack evaluation nor independent confirmation of the August 2025 rollout month reported by Whisper Leak.

## Facts

- The `stream_options.include_obfuscation` entry says "These obfuscation fields are included by default" (stream_options → include_obfuscation). Original provider documentation as accessed October 19, 2026. ^f1
- The same entry describes random characters that normalize payload sizes and permit disabling the feature: "You can set `include_obfuscation` to false" (same parameter; code formatting denotes the parameter name). Original current configuration information; no quantified residual leak rate or deployment date supplied. ^f2

## Views

- OpenAI describes the mechanism as reducing side-channel risk through payload-size normalization. Its existence does not establish timing independence or complete resistance to learned traffic classifiers. ^v1
