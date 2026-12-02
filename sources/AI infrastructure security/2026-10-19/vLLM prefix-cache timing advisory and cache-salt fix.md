---
type: source
kind: webpage
title: "Potential Timing Side-Channel Vulnerability in vLLM’s Chunk-Based Prefix Caching"
author: ["vLLM project"]
issued: 2025-05-28
publisher: "vLLM GitHub security advisories"
link: "https://github.com/vllm-project/vllm/security/advisories/GHSA-4qjh-9fv9-r85r"
report-number: "GHSA-4qjh-9fv9-r85r; CVE-2025-46570"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Prompt-cache isolation in shared LLM serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Potential Timing Side-Channel Vulnerability in vLLM's Chunk-Based Prefix Caching

**Provenance.** Official May 28, 2025 advisory, read alongside [fix PR #17045](https://github.com/vllm-project/vllm/pull/17045) and current [vLLM security documentation](https://docs.vllm.ai/en/latest/usage/security/), read from its [official Markdown source](https://raw.githubusercontent.com/vllm-project/vllm/main/docs/usage/security.md) when the docs route returned HTTP 429.

**Who is behind it.** vLLM maintainers document a reported side channel, software patch and deployment assumptions. Advisory published by `russellb`; PR authored by `dr75` and merged by `DarkLight1337`. This is software-maintainer evidence, not a cloud provider's rollout or a complete multi-tenant security certification.

## Facts

- The advisory lists affected versions "<0.9.0" and patched "0.9.0" (Affected versions/Patched versions fields), published May 28, 2025. Original software vulnerability record; these are release boundaries, not evidence that a named provider upgraded. ^f1
- Its local experiment reports "When the prefix length increases to 8 tokens, the AUC value rises significantly to 0.99" (Results). Setting: LLaMA2-70B-GPTQ, vLLM 0.5.1, one A100 40 GB, CUDA 11.8, PyTorch 2.3.1 and chunk size 2. Original laboratory distinguishability test reported May 28, 2025, test date unstated; not text-extraction throughput or production attack success. ^f2
- The fix PR states "only requests with the same salt can share cached blocks" (Suggested change). It was merged April 30, 2025; the implementation adds a request's salt to the first cache block's hash. Original engineering record; merge, release and provider deployment are separate dates. ^f3
- Current documentation states "`cache_salt` is opt-in and not passed by default" and "vLLM does not provide isolation between tenants that share the same server process" (Security, caching and multi-tenant guidance). Original maintainer assertions as accessed October 19, 2026, undated page. Availability of the patch is not proof that every deployment enforces tenant-specific salts. ^f4

## Views

- Current maintainers advise secret, unpredictable cache salts and dedicated instances where mutually distrustful tenants require isolation. Salting limits reuse to a designated group and can reduce cache efficiency; it is one control within a wider tenant boundary (§Security). ^v1

## Summary

The advisory documents a timing channel in chunk-based prefix caching and the software version containing a mitigation. The attacker can observe a speed difference when candidate prefix content has already been processed. The local AUC result rises from near chance for one token to 0.99 for eight tokens in the reported setup. AUC measures separability of hit/miss timing distributions; it does not establish that an adversary recovers 99% of a victim's text.

The associated PR implements cache salting: incorporating a supplied salt into the first block's hash makes later block sharing depend on the same salt. April 30, 2025 is the merge date; May 28 is the advisory date; version 0.9.0 is the patched release boundary listed by the advisory. None is a named provider's deployment date. Current maintainer documentation makes the operational qualification explicit: the field is opt-in, callers must choose it correctly, and a shared vLLM server process does not provide a general isolation boundary. Thus this is a concrete implementation primitive, whose effectiveness depends on authenticated tenant-to-salt assignment and broader deployment controls.

## Key numbers

- AUC 0.99 for eight-token prefixes in the local advisory experiment (Results).
- Fix PR merged April 30, 2025; advisory May 28; patched version 0.9.0.

## Methods and limits

- Laboratory configuration and current documentation are separate evidence records.
- No tested provider rollout or provider-specific residual leak rate is given.
