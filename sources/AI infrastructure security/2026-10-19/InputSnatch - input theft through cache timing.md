---
type: source
kind: paper
title: "InputSnatch: Stealing Input in LLM Services via Timing Side-Channel Attacks"
author: ["Zheng, Xinyao", "Han, Husheng", "Shi, Shangyi", "Fang, Qiyan", "Du, Zidong", "Hu, Xing", "Guo, Qi"]
issued: 2024-11-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.18191"
arxiv: "2411.18191"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Prompt-cache isolation in shared LLM serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# InputSnatch: Stealing Input in LLM Services via Timing Side-Channel Attacks

**Provenance.** Requested primary paper, read completely as arXiv v2, November 29, 2024; table cells checked in arXiv HTML. A later [Springer APPT chapter](https://link.springer.com/chapter/10.1007/978-981-92-4805-6_32), DOI 10.1007/978-981-92-4805-6_32, adds “Cache-Sharing” to the title. Its page gives first online August 24, 2026 but citation/copyright year 2027; its subscription full text was not read, and this note does not assume identical experiments. The arXiv bibliography helper succeeded on retry. Full text: InputSnatch - input theft through cache timing - Full text.

**Who is behind it.** Researchers affiliated with CAS processor research, UCAS, Cambricon and related institutions. This is their attack framework and controlled evaluation; deployment realism claims should be read against the local, structured-input setup and simulated limits.

## Facts

- Prefix extraction uses an "OpenAI-compatible local API" (§4.3, PDF p. 8): vLLM 0.6.2 serving LLaMA-2 70B on eight A40 GPUs. Original experiment reported November 2024; **not** a prompt-extraction demonstration against OpenAI's production inference. ^f1
- Medical fields are constrained: "both Disease History and Symptoms are restricted to 100 characters" (§4.1, PDF p. 6). Age and gender have bounded choices, item order is fixed and unused field space is padded. Original constructed application; the structure reduces the attack's search and boundary ambiguity. ^f2
- Under all simulated constraints, GaussianNB achieves disease recovery "54.00%", symptom recovery "13.50%" and all-field recovery "12.50%" (Table 4, PDF p. 10, All/GaussianNB row, corresponding ASR columns, checked in HTML). The probability-vocabulary row instead gives disease 62%, symptoms 12.5%, all fields 9.5%. Original local evaluation reported November 2024, with 250,000-token cache capacity, 5,000 requests/minute and a five-minute limit. The strongest disease and symptom rates come from different methods. ^f3
- The semantic experiment reports "43.33%" to "100.00%" across legal categories (Table 5, PDF p. 11, category rows/ASR column, checked in HTML). This is researcher-configured GPTCache with a 0.9 similarity threshold and a legal RAG corpus, not native OpenAI semantic-cache leakage. The paper's category-level denominators are unclear; do not infer a single aggregate rate from these endpoints. Original experiment, November 2024. ^f4
- The authors state the attack "cannot link the inferred inputs to specific users or input objects" (§6.1, PDF p. 12). Original limitation: cache content leakage and attribution to a victim are distinct endpoints. ^f5

## Views

- Zheng and colleagues recommend separate user cache namespaces, rate limits and timing obfuscation (§6.2). They state OpenAI and DeepSeek "implement isolation for prefix caching" (§6.2, PDF p. 12), citing provider documentation; this is a repeated provider-policy assertion with no deployment date or bypass test. [OpenAI guide](https://developers.openai.com/api/docs/guides/prompt-caching); [cited DeepSeek announcement](https://api-docs.deepseek.com/news/news0802/). ^v1

## Summary

InputSnatch combines a domain-aware input constructor with a statistical timing analyzer. It searches likely candidate inputs and uses cache-dependent latency to decide whether they match previously processed material. Prefix reuse can give exact field recovery, whereas semantic cache hits support looser inference about a request's meaning. The evaluation separates a structured medical assistant and a legal consultation system.

The medical experiment is local vLLM inference with an OpenAI-compatible interface. Fixed prompt templates, bounded fields and 100-character padding substantially shape what can be recovered. The formatted dataset contains 16,276 cases, and the evaluation describes 200 held-out cases plus 200 GPT-4-generated cases. “All” conditions combine finite cache capacity, a rate cap and a time budget. GaussianNB's constrained all-field recovery is 12.5%; the probability-vocabulary method's disease-field result is 62% (Table 4, PDF p. 10). The headline maxima should not be combined into the performance of a single method.

The legal experiment uses GPTCache and a legal RAG corpus, reporting large variation by category (Table 5, PDF p. 11). OpenAI services participate in parts of the application, but this does not show that OpenAI itself exposes a native shared semantic cache. The introductory 79.5% semantic-reconstruction headline has no clearly traceable aggregate derivation in the evaluation read, so this note does not adopt it. Unknown user identity, search-space assumptions, cache lifetime and simulated rather than independently enforced provider limits constrain applicability. Suggested isolation and timing defenses are not documented shipped mitigations in this paper.

## Key numbers

- Local hardware: eight A40 GPUs; vLLM 0.6.2; LLaMA-2 70B (§4.3, PDF p. 8).
- Constrained GaussianNB: 54% disease, 13.5% symptoms, 12.5% all fields; probability vocabulary: 62%, 12.5%, 9.5% respectively (Table 4, PDF p. 10).
- Simulated constraints: 250K cached tokens, 5,000 RPM, five minutes (Table 4).

## Methods and limits

- Table 4/5 values were checked against HTML cell alignment; the extraction's flattened tables are not sufficient on their own.
- No production cross-account extraction or dated isolation rollout is established here.
- No restrictive redistribution notice was found in the freely published arXiv PDF; no CC licence is asserted.
