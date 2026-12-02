---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Somesite I Used To Crawl: Awareness, Agency and Efficacy in Protecting Content Creators From AI Crawlers"
author: ["Liu, Enze","Luo, Elisa","Shan, Shawn","Voelker, Geoffrey M.","Zhao, Ben Y.","Savage, Stefan"]
issued: "2024-11-22"
publisher: "arXiv"
link: "https://arxiv.org/abs/2411.15091"
doi: "10.1145/3730567.3732913"
arxiv: "2411.15091"
tier: 1
license: "CC BY 4.0"
---

# Somesite I Used To Crawl: Awareness, Agency and Efficacy in Protecting Content Creators From AI Crawlers

**Provenance.** Followed the gatekeeping paper's citation. Read the author-hosted final IMC 2025 PDF, particularly §§3–8; arXiv bib verified. Frontmatter dates initial preprint issue; read edition is the October 2025 conference text.

**Who is behind it.** UC San Diego/University of Chicago researchers; NSF SaTC-2241303, ONR N00014-24-1-2669 and institutional support. Shan/Zhao develop Glaze/Nightshade. Creator-protection framing and professional-artist recruitment affect the survey; technical tests are separate.

## Facts
- Two controlled sites support passive measurement "for six months from September 2024 to March 2025" (§5.1). Nine crawler identities visit; seven honor disallows. Bytespider fetches robots but ignores it; ChatGPT-User makes one anomalous unsolicited visit without fetching robots (§5.2.1). Original observations, not a request-weighted compliance rate. ^f1
- November 2024 active tests find built-in ChatGPT/Meta assistants respecting robots. Among 23 third-party crawlers found through top-5,000 GPTStore apps, "the remaining 20 crawlers did not fetch the robots.txt file at all" (§5.2.2); one respects it and two show flawed/inconsistent fetching. Original selected-assistant experiment. ^f2
- Header-based response tests infer "1,433 (14%) of the top 10k October 2024 sites" block the two tested Anthropic identities (§6.2). Only 35 also explicitly disallow them in robots. October 2024 dates the ranking; an exact live-experiment date was not found. ^f3
- Of 2,018 Cloudflare sites in that ranking, 1,875 are classifiable and "only 107 (5.7%) sites enable" the Block AI Bots setting (§6.3). Original configuration inference under the earlier opt-in regime, not July 2025 new-domain defaults. ^f4
- Control excludes "1,487 (15%) of them inherently block our crawler" (§6.1), out of top 10,000. These reject automation regardless of identity; authors call identified AI blocking a lower bound. ^f5

## Views
- Authors favor clearer controls and coordination between declarations and enforcement, while warning that tools alone cannot defeat a determined, well-resourced scraper (§§6–8). ^v1

## Summary
The paper combines a creator survey, broad robots measurement, controlled crawler tests and active-blocking probes. Its relevant contribution is separating intentions from enforcement. Some major crawlers honor named restrictions; selected third-party assistants often do not. Conversely, websites can reject AI-labelled requests without matching robots declarations.

Passive tests and user-triggered assistant tests have different dates and samples, so their results cannot form a pooled compliance rate. Live-blocking inference compares response status/content after changing headers. The Cloudflare result supplies an earlier opt-in baseline: 107 of 1,875 classifiable sites, rather than a census of all customers or a later default evaluation.

## Key numbers
- Two sites; nine unsolicited identities, seven honoring rules (f1).
- 23 selected third-party crawlers, 20 never fetching robots (f2).
- 1,433/10,000 inferred blocks; 107/1,875 Cloudflare setting enabled (f3–f4).

## Methods and limits
Header tests miss IP/fingerprint/custom rules and do not authenticate actual company traffic. Geography, request pattern and time matter. Controlled sites are small/artificial; assistants are selected. No internet-wide availability, paid-licence or human-paywall estimate.

## Other versions and full text
- [Final author PDF](https://cseweb.ucsd.edu/~savage/papers/IMC25Crawlers.pdf); [DOI](https://doi.org/10.1145/3730567.3732913).
- Somesite I Used To Crawl - Consent and active blocking - Full text
