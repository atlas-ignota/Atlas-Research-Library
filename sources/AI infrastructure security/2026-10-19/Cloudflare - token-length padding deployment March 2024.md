---
type: source
kind: post
title: "Mitigating a token-length side-channel attack in our AI products"
author: ["Martinho, Celso", "Chen, Michelle"]
issued: 2024-03-14
publisher: "Cloudflare"
link: "https://blog.cloudflare.com/ai-side-channel-attack-mitigated/"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Encrypted LLM traffic analysis and padding"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mitigating a token-length side-channel attack in our AI products

**Provenance.** Original Cloudflare engineering response to Weiss and colleagues, found through the paper's disclosure section. Read the provider article itself, dated March 14, 2024.

**Who is behind it.** Cloudflare product/engineering authors describing their own Workers AI and AI Gateway. The authors can speak directly to implementation and rollout, but claims of complete protection are vendor assessments. The post includes product marketing; it supplies no independent quantitative post-fix audit.

## Facts

- Cloudflare reports deployment by March 14, 2024: "As of today, all users of Workers AI and AI Gateway are now automatically protected from this side-channel attack" (Mitigating LLM side-channel attacks). Original provider rollout claim; no earlier exact date stated. ^f1
- The streamed JSON change is "we added a new property, "p" (for padding)" with variable random string length (Workers AI, our inference product, is now protected). Original implementation account, March 2024; padding changes message lengths without changing the response text. ^f2
- Gateway coverage uses "a similar solution that pads all streaming responses proxied through AI Gateway with random noise of variable length" (One step further: AI Gateway protects users of any inference provider). Original provider report; this describes the proxied downstream stream, not a guarantee about every upstream network segment. ^f3
- The authors reproduced the research notebook but "the accuracy varied immensely with our tests using different prompt responses and different LLMs" (What we did). They also state "We have not seen any malicious attacks exploiting this vulnerability" (Workers AI section). Original observations as of March 14, 2024, without a denominator, detection-coverage description or independent validation. ^f4

## Views

- Martinho and Chen endorse random message padding as the simplest way to hide individual token lengths. Their conclusion of protection concerns the 2024 token-length attack; the article predates Whisper Leak's learned sequence classifier and does not evaluate it. ^v1

## Summary

Cloudflare describes a concrete defense shipped in response to the Ben-Gurion token-length attack. Rather than modifying generated text, it adds a random-length `p` property to each streamed JSON event. The aim is to break the relationship between the token's character length and the encrypted packet's size. Workers AI receives the change directly; AI Gateway applies a similar transformation when proxying other providers' streaming output. Customers need no SDK changes or action, according to the provider.

The post is especially useful for dating deployment: the announcement says both products' users are protected as of March 14, 2024. It does not give a precise preceding release timestamp or a numerical post-fix leakage test. Cloudflare says it reproduced supplied notebook examples and observed much lower or variable accuracy on other prompts and models, but supplies no sample counts. Its discussion repeats the earlier preprint's 29%/55% reconstruction/topic figures; these are not Cloudflare's own measured rates and differ from the final USENIX edition. Random padding is therefore a documented provider intervention with a clear mechanism and announcement date, while its effectiveness against later attacks requires separate evidence.

## Key numbers

- Deployed by March 14, 2024; no measured post-fix leak rate provided.

## Methods and limits

- Original vendor account, not independent assurance. No reported malicious exploitation is an observation limited by unspecified monitoring.
- Protection claims should retain the named attack and product/path scope.
