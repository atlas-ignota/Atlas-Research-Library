---
type: source
kind: paper
title: "The Emerging Market for Intelligence: Pricing, Supply, and Demand for LLMs"
author: ["Demirer, Mert", "Fradkin, Andrey", "Tadelis, Nadav", "Peng, Sida"]
issued: 2025-12
publisher: "National Bureau of Economic Research"
link: "http://dx.doi.org/10.3386/w34608"
doi: "10.3386/w34608"
report-number: "NBER Working Paper 34608"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Emerging Market for Intelligence: Pricing, Supply, and Demand for LLMs

**Provenance.**
- An economics working paper, issued as NBER Working Paper 34608 (December 2025). The version read is the authors' PDF dated 12 December 2025, at https://andreyfradkin.com/assets/LLM_Demand_12_12_2025.pdf. The NBER copy was not compared. The paper says it "supercedes a preliminary analysis in Fradkin (2025)" (§1.1). [[The plunging price of thought]] cites a three-author "Demirer, Fradkin, and Tadelis (2026)" price analysis, which may be a later version; it was not located or checked.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read, with `fetch-source`, the abstract, the introduction, the market and data sections (§§2–3), the demand section (§7, including Table 2 and footnote 19), the multi-homing passage and the conclusion. The middle results sections (§§4–6, 8) were skimmed only where cited, and the online appendix was not read. All quotes kept were checked and held.
- One draft claim, about a later three-author journal article, could not be checked and was removed. Lowered from tier 1 to 2.

**Who is behind it.**
- Mert Demirer is at MIT Sloan. Andrey Fradkin is listed at "Boston University & Amazon Inc.". Nadav Tadelis and Sida Peng are listed at Microsoft (title-page footnotes). The authors state: "The views of this paper do not necessarily reflect the views of Microsoft or Amazon."
- **Interests.** Microsoft and Amazon are both major sellers of AI inference. Microsoft Azure AI Foundry supplied one of the two datasets.
- No funding statement was seen. The acknowledgements thank seminar participants, including MIT FutureTech and the Stanford Digital Economy Lab.

## Facts

- **Data.** "We obtained OpenRouter data through the Internet Archive and web scraping" (§3.1). Token analyses start in January 2025, and "pricing and token-usage information disaggregated at the provider level becomes available only after April 2025" (§3.1). Provider-level token counts are seen only "for the top ten providers" of each model (§3.1). The Azure data run July 2023 to June 2025 and reflect "only a restricted set of models used by a selected group of Azure customers" (§3.2). ^f1
- **Sample skew.** Programming is "nearly 50% of recent usage" on OpenRouter. The authors say this mix "likely does not reflect the overall distribution of AI use in the broader economy; our sample is disproportionately weighted toward technology firms and programming applications" (§3.1). ^f2
- **Supply growth.** Models available grew "from just over 253 to over 651 between January 2025 and December 2025". Inference providers grew "from 27 in early 2025 to 90 by late 2025" (§1). ^f3
- **Prices.** "Models that were state-of-the-art in 2023 have experienced a price decline of approximately 1000 times". "open-source models are approximately 90% cheaper than closed-source models, conditional on the same level of intelligence". Yet the open-source share of tokens "remains consistently below 30%" (§1). ^f4
- **Demand elasticity.** In the preferred specification, with date-by-model and model-by-provider fixed effects, the price elasticity is -1.11 (standard error 0.22) on 32,539 provider-model-day observations. "Standard errors clustered at the provider level are reported in parentheses" (Table 2, §7.3). It is estimated only on open-source models, using variation in prompt prices across providers of the same model (§7.2). ^f5
- **Routing confound.** "some of the observed price sensitivity may reflect routing decisions made by OpenRouter rather than direct user choices" (§7.3, footnote 19). In the same specification, higher throughput goes with lower demand, which "raises endogeneity concerns, since demand affects throughput" (§7.3). ^f6
- **Multi-homing.** The share of firms using several models rose "from about 25% to 50% between mid-2023 and mid-2025". However, "most firms allocate more than 90% of their total usage to a single model" (§1). ^f7

## Views

- **Demirer et al.: no short-run Jevons effect.** Provider-level elasticities are "very close to one in magnitude. Since aggregate demand elasticities are substantially smaller, we interpret our findings as going against the Jevons paradox in the short-run" (§7.3). The conclusion says the estimates "are inconsistent with model- or market-level Jevons paradox effects in the short run" (§9). ^v1
- **The authors: long-run Jevons is not ruled out.** "This, however, does not preclude from Jevons effects operating on longer-run horizons", because firms take time to adopt. Year-on-year price falls go with "substantially more LLM usage", consistent with "the huge growth in tokens served" (§7.3). ^v2
- **The authors: frontier intelligence is often not worth its price.** Most usage is below the frontier, and "for many use cases, the incremental gains in intelligence offered by frontier models do not appear to justify their higher prices" (§1). ^v3

## Summary

The paper documents the API market for language models using scraped OpenRouter marketplace data and Microsoft Azure AI Foundry usage data. It reports six facts. Many new models and inference providers have entered, mostly for open-source models. Prices have fallen steeply, but prices for models of similar benchmark quality vary widely, and open-source models are about 90% cheaper yet hold under 30% of tokens. Market leadership changes every few months. Different uses demand different models, and most tokens go to models well below the frontier. Demand elasticities are just above one. Most firms that try several models still concentrate on one.

The headline is the elasticity estimate, which speaks to the "Jevons paradox" argument that cheaper AI raises total compute use. The authors find that when one provider of an open-source model is cheaper than another on the same day, its token volume rises roughly in proportion (elasticity about -1.1). Because substitution between providers should be stronger than the market-wide response, they read this as evidence against a short-run Jevons effect. They are explicit that long-run adoption could still produce one.

The limits matter. The estimate is about switching between providers of the same open-source model on one platform whose router itself responds to price. It is not a market-wide elasticity. Tokens are not compute or energy. The OpenRouter user base is skewed to startups and coding. For how falling prices relate to capability, see [[The plunging price of thought]] and [[The Price of Progress - Price Performance and the Future of AI]].

## Key numbers

- Models available: 253 to 651 during 2025; providers 27 to 90 (§1).
- Price of 2023 state-of-the-art capability down about 1000x; open-source about 90% cheaper at equal intelligence; open-source token share under 30% (§1).
- Elasticity: -0.55 (date fixed effects only), -1.08 (adding model fixed effects), -1.11 (preferred; SE 0.22); n = 32,539 (Table 2).
- Programming: nearly 50% of OpenRouter tokens (§3.1).
- Multi-homing firms: about 25% to 50% (mid-2023 to mid-2025); most put over 90% of usage on one model (§1).

## Methods and limits

- **Scraped, aggregate data.** OpenRouter usage is mostly aggregate, from public pages and the Internet Archive; provider detail is limited to the top ten providers and starts April 2025.
- **Unrepresentative users.** Startups and app developers, heavy on programming and role-play; Azure data cover selected customers only.
- **Identification.** Within-model, within-day price variation across providers, for open-source models only. OpenRouter's own routing and capacity-driven throughput are acknowledged confounds.
- **Estimand.** A provider-level, short-run elasticity, used to argue an upper bound on the aggregate elasticity; not a direct estimate of market or economy-wide demand.
- **Benchmarks.** "Intelligence" is the Artificial Analysis index, which the authors caution may not be "cardinally scaled in an economically meaningful way" (§3.5).

## 2026-10-15 — codex-1 — gpt-6: model concentration is not tested failover

**Provenance.** Re-read the December 12, 2025 author edition's introduction p.3, Azure data/limitations §§3.2/3.5 and multihoming §6.4, printed pp.33–34, using the prescribed fetch helper and a layout-preserving PDF extraction. This is a targeted addition, not a claim to have audited the entire paper. A delegated reader also checked the superseded preliminary work, *Demand for LLMs: Descriptive Evidence on Substitution, Market Expansion, and Multihoming*, https://arxiv.org/abs/2504.15440; it concerns four selected app aggregates and supplies no real outage/fallback study. Keep this precursor with the present work rather than creating a duplicate note.

### Facts

- The firm-level multihoming result comes from Azure, not the aggregate OpenRouter marketplace: "granular model-level usage data from Microsoft Azure" (§6.4, p.33). In monthly observations, the single-model share declined from over 75% in mid-2023 to slightly above 50% by June 2025. As of June 2025; original authors' selected-customer analysis. This adds the population and platform qualifier to existing f7. ^c1api-f1
- The more-than-90% concentration statement in the introduction is conditional on firms that use multiple models: "intensive margin among multi-homers" and "more than 90%" (p.3). Figure 20(b) is explicitly conditional on at least two models in June 2025; §6.4 also says a substantial, unquantified share uses a second model for at least 15% of usage (p.34). As of June 2025; original descriptive data, not an estimate of tested emergency fallback. ^c1api-f2

### Views and limits

- Demirer, Fradkin, Tadelis and Peng interpret concentrated use of a primary model with small secondary use as experimentation rather than sustained division of tasks (§6.4). No numerical confidence or outage-event causal test accompanies this interpretation. ^c1api-v1
- **Library inference:** using two models through Azure is not evidence of two independent providers or survival of an Azure outage; small secondary use is not a demonstrated ability to absorb the primary model's entire load. Monthly multihoming cannot identify whether a production request has a usable fallback. All original topics and metadata are preserved. ^c1api-v2

