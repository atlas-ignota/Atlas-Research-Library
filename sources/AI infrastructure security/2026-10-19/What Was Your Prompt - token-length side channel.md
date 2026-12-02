---
type: source
kind: paper
title: "What Was Your Prompt? A Remote Keylogging Attack on AI Assistants"
author: ["Weiss, Roy", "Ayzenshteyn, Daniel", "Amit, Guy", "Mirsky, Yisroel"]
issued: 2024-03-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.09751"
arxiv: "2403.09751"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Encrypted LLM traffic analysis and padding"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What Was Your Prompt? A Remote Keylogging Attack on AI Assistants

**Provenance.** Original research by Ben-Gurion University researchers, found from Microsoft's Whisper Leak references. Read the [August 2024 USENIX proceedings PDF](https://www.usenix.org/system/files/usenixsecurity24-weiss.pdf), pp. 3367–3384, rather than treating the March preprint abstract as the final result. [Preprint/version history](https://arxiv.org/abs/2403.09751) is another edition of this work; metadata above follows its successful bibliography-helper lookup. The USENIX publisher's BibTeX drops Guy Amit, but the PDF, page byline and arXiv helper include him. Full text: What Was Your Prompt - token-length side channel - Full text.

**Who is behind it.** Academic security researchers at Ben-Gurion University. The authors built and evaluated the attack and report receiving bounties from OpenAI, Cloudflare and Quora and recognition from Microsoft and Notion (§7). This is an original controlled research demonstration, with vendor remediation partly reported by the same researchers, rather than an observed malicious interception campaign.

## Facts

- The channel reveals token lengths from encrypted streaming responses: "the size of the packets can reveal the character length of each token" (p. 3368, §1). As of the pre-disclosure 2024 systems tested; original observation. The attacker needs a view of the victim's traffic, without TLS decryption or shared GPU access. ^f1
- The main idealized result concerns **first response segments**, not verbatim recovery of entire conversations: "we achieved an attack success rate of over 52.7% on the ﬁrst segment" and "reconstruct 27% of the ﬁrst segments with very high accuracy" (p. 3375, §5.2). The denominator is 10,000 held-out GPT-4 responses, with success defined as embedding cosine similarity greater than 0.5 and high accuracy greater than 0.9. Original experiment; 2024 conference edition. ^f2
- Production-service traffic was separately tested: "On the browser and marketplace assistants, we achieve an ASR of 30%-53%" and "On the API, where every two tokens are paired, we obtain an ASR of 17.7%" (p. 3378, §5.3). Original controlled captures from OpenAI GPT-4 browser, marketplace and API and Microsoft Copilot browser; day/night buffering conditions differed. These remain first-segment semantic-exposure rates, not exact plaintext recovery rates. The source does not give exact capture dates here. ^f3
- Disclosure began "(Feb. 1st 2024)"; public disclosure was "(March 14th)" (p. 3379, §7). Original author chronology. They say contacted vendors acknowledged and patched within the first month, but footnote 7 excludes Perplexity, WriteSonic, CKSource and Anthropic, which did not respond after six weeks. This is a qualified 2024 remediation account; it does not establish protection against the later Whisper Leak classifier. ^f4

## Views

- Weiss and colleagues recommend random message padding, grouping tokens, or batching complete responses (§7, pp. 3379–3380). Their reasoning is to remove token-level length information; their stated costs are bandwidth and loss of immediate streaming feedback. These are mechanisms and guidance, not a universal quantitative defense guarantee. ^v1
- The authors explain that learned response templates and style make reconstruction easier, and that training on the target assistant's historical outputs improves the attack (§§5–6). Topic similarity can remain high when the inferred words differ; semantic similarity and exact reconstruction should therefore remain separate. ^v2

## Summary

The paper identifies a transport side channel created by streaming individual LLM tokens over encrypted connections. Encryption conceals their contents but can preserve lengths. The authors train separate T5-based inference models for the first and later segments, using GPT-4-generated UltraChat responses, then combine token lengths with reconstructed prior context and the target model's writing style. The relevant adversary passively captures network traffic and knows the service's protocol patterns.

The strongest widely repeated numbers describe ideal token-length sequences from a held-out dataset. In the proceedings edition, more than 52.7% of first segments exceed the authors' semantic-exposure threshold and 27% exceed the higher similarity threshold (§5.2, p. 3375). These are neither a character-perfect recovery rate nor a rate over all complete responses. A survey of 100 participants on 50 sentence pairs informed the semantic threshold (§5.1, p. 3375). Captured service traffic introduces missing, grouped and paired tokens. The paper still reports 30–53% browser/marketplace first-segment exposure and 17.7% API exposure (§5.3, p. 3378).

This is evidence against named production services in controlled researcher sessions, alongside a larger dataset evaluation. It is not evidence of attacks on unrelated customers. English-language assumptions, template-rich training data, distribution shift and network buffering constrain generalization. The March preprint abstract's 29%/55% figures differ from the conference abstract's 27%/53%; this note uses the conference edition. The 2024 remediation account must not be read as a durable guarantee against different metadata classifiers in 2025.

## Key numbers

- 10,000 held-out responses; first-segment semantic exposure >52.7%, high similarity 27% (§5.2, p. 3375).
- Captured browser/marketplace ASR 30–53%; API ASR 17.7% (§5.3, p. 3378).
- Disclosure February 1, 2024; public disclosure March 14, 2024 (§7, p. 3379).

## Methods and limits

- Primary dataset and controlled production-service captures answer different questions. ASR uses a semantic similarity threshold, rather than exact-match text recovery.
- Table 3 is flattened in extraction; provider-specific cells are not transcribed here. The quoted result ranges come from the paper's prose.
- The PDF carries no redistribution restriction found in the text inspected; the publisher labels the proceedings open access. No reuse licence is asserted here.
