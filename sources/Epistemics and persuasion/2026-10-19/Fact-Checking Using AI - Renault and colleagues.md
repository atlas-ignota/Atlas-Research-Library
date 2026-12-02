---
type: "source"
kind: "paper"
title: "Fact-Checking Using AI"
author: ["Renault, Thomas","Mosleh, Mohsen","Lin, Hause","Pennycook, Gordon","Rand, David Gertler"]
issued: "2026-09-30"
publisher: "Center for Open Science"
doi: "10.31234/osf.io/85quw_v5"
link: "http://dx.doi.org/10.31234/osf.io/85quw_v5"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fact-Checking Using AI

**Provenance.** Working paper found through citations to its earlier title, @Grok Is This True? LLM-Powered Fact-Checking on Social Media. Read the v5-linked PDF (68 numbered pages including supplement) from the OSF API primary_file, plus OSF metadata; bibliography verified. Earlier versions: https://doi.org/10.31234/osf.io/85quw_v1 , _v2 and _v3. PDF and API abstract disagree slightly on counts and substantially on the experiment N; this note uses PDF body values and preserves that discrepancy.

**Who is behind it.** Authors are affiliated with Paris-Saclay, Oxford, MIT and Cornell. The PDF explicitly says it has not yet been peer reviewed. This is academic research combining platform collection, hired professional checkers and a survey experiment. Funding/conflict details were not established from the passages read. Claims that design and users are the main remaining bottleneck are the authors’ interpretation, not an independent consensus.

## Facts

- Original PDF corpus totals: "1,555,275" English-language fact-checking requests in the February–September 2025 exhaustive sample and "184,123" in a 10% random sample extending September 2025–August 2026 (pp. 1, 3). The API abstract instead reports 1,555,281 and 184,124; do not mix editions. Reported as of 2026-09-30. ^f1

- Original usage measurement: "453,689 distinct tweets" used the most frequent exact message, @grok is this true?, about 2.4% of 18.6 million English bot-mention tweets receiving a bot answer; variant-inclusive checking was estimated at least 7.5% of all interactions (p. 4). These are messages/interactions, not unique people or correctness observations. Methods specify collection through September 28, 2025 (p. 23). Reported as of 2026-09-30. ^f2

- Original reference comparison: three professional checkers rated "188 tweets" answered by both Grok-3 and Perplexity; pairwise checker agreement averaged 59.3%, compared with Grok-3/checker agreement 57.9% and Perplexity/checker agreement 57.5% (p. 15). Three categories were false/unclear/true. Neither bot differed significantly from the human-pair benchmark. This is agreement with individual checkers, not accuracy against an adjudicated unanimous ground truth. Reported as of 2026-09-30. ^f3

- Original separate headline evaluation: "391 total headlines" from three datasets were rated by 19 search-enabled models using seven Likert items (pp. 16–17, 27). Fifteen models had significantly higher agreement with individual human raters than the raters had with one another; four did not significantly differ (p. 17). The outcome is ICC on a composite including objectivity, bias and trustworthiness, not binary factual accuracy. Reported as of 2026-09-30. ^f4

- Original design comparison on the 188 tweets: source-restricted Perplexity had "47.7%" agreement with checkers, significantly below unrestricted Perplexity; Grok 4.20 without search had "52.2%", significantly below its search-enabled counterpart (p. 16). The API evaluations have later information and different interfaces from the original public bot replies. Reported as of 2026-09-30. ^f5

- Original experiment: the PDF analyzes "1,605 Democrats and Republicans" from a December 2025 U.S. CloudConnect survey (pp. 27–28); metadata says N=1,592. Participants rated 10 of 100 selected tweets before and after seeing a check. Models agreed on these tweets; unsure cases, videos and visible Community Notes were excluded. The model/source disclosure treatment was randomized, but all participants saw a check, so before/after movement alone is not a randomized check-versus-no-check effect. Reported as of 2026-09-30. ^f6

- Original disclosure result: the preregistered model finds a "significant four-way interaction" among checker rating, model, disclosure and partisanship (p. 19). Responsiveness to Grok differed by partisan group and identity disclosure; Perplexity did not show the same partisan pattern. Disclosure included the company CEO’s name (p. 29), so this is a bundled source cue. Reported as of 2026-09-30. ^f7

## Views

- Renault and colleagues argue that effective AI checking depends jointly on technical ability, designer choices about access and sources, and user attitudes. They infer that technical capacity already exists for some checking tasks, while warning that breaking visuals and degraded journalism can reduce performance (Discussion, pp. 21–23). Their comparisons do not establish that professional investigation can be eliminated. ^v1

## Summary

This substantially revised working paper brings together three evidence types. Platform records describe the volume and topics of requested checks and partisan patterns in who asks which bot. A selected set of co-checked tweets supports comparison of contemporaneous public bot replies with professional judgments. Separate later API tests assess model and source-access choices. A third benchmark uses news headlines and a multidimensional rating scale, where many search-enabled models agree with individual professional raters more closely than professionals agree with one another. These results have different references and should not be pooled as one accuracy statistic.

The survey measures immediate shifts in perceived accuracy and tests disclosure of Grok or Perplexity as the source. Its randomized disclosure comparison is informative about model-specific partisan reactions. Because every condition receives a fact-check, the overall before/after shift lacks a no-check control. The selection of tweets where both bots reached the same clear judgment also narrows applicability.

The v5 PDF is not numerically identical to its OSF abstract or earlier versions. This note follows the retrieved PDF: 1,555,275 main requests, 184,123 later-sample requests and 1,605 participants. It retains the older title and DOI versions as the same evolving work, rather than treating them as independent replications.

## Key numbers

- Main PDF: 1,555,275 requests; later 10% sample: 184,123; exact-message count 453,689 (pp. 1, 3–4).

- 188 tweets: human-pair 59.3%, Grok-3/human 57.9%, Perplexity/human 57.5% agreement (p. 15).

- 391 headlines, 19 models; 1,605 analyzed survey participants (pp. 16–19, 27–28).

## Methods and limits

Not peer reviewed. Hindsight/API versus live bot comparisons; multilingual claims filtered to English; retrieval and keyword coverage; three-category versus composite-rating outcomes; imperfect professional agreement. The survey included 200 Republican pilot participants recruited before preregistration, and retained partial/no-experimental-rating participants in its reported N (p. 28). No measured platform sharing effect. PDF math glyphs are sometimes garbled in extraction; key numbers above were legible prose.
