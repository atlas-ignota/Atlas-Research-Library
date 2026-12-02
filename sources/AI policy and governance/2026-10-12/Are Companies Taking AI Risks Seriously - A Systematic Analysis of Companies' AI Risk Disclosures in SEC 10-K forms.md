---
type: source
kind: paper
title: "Are Companies Taking AI Risks Seriously? A Systematic Analysis of Companies' AI Risk Disclosures in SEC 10-K forms"
author: ["Uberti-Bona Marin, Lucas G.", "Rijsbosch, Bram", "Spanakis, Gerasimos", "Kollnig, Konrad"]
issued: 2025-08-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.19313"
arxiv: "2508.19313"
doi: "10.1007/978-3-032-19096-3_6"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license (arXiv listing)"
tier: 2
areas: ["AI policy and governance"]
topics: ["Corporate AI risk disclosure"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Are Companies Taking AI Risks Seriously? A Systematic Analysis of Companies' AI Risk Disclosures in SEC 10-K forms

**Provenance.**
- Versions: an arXiv preprint (v1, 26 August 2025), marked "To be published in the ECML PKDD SoGood (Data Science for Social Good) workshop proceedings". The published version is a chapter in Springer's *Communications in Computer and Information Science* (2026), DOI 10.1007/978-3-032-19096-3_6, with an accepted manuscript on SSRN (https://doi.org/10.2139/ssrn.5368860). `bib` on the arXiv ID returned the family name as "Marin, Lucas G. Uberti-Bona"; the Springer record gives "Uberti-Bona Marin", used here.
- Checking: the dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv v1 PDF in full (main text, acknowledgements and appendices A–G as extracted) and checked every quote.
- Not read: the Springer chapter, the released dataset and the web tool.

**Who is behind it.**
- Authors: four researchers at the Law and Tech Lab, Maastricht University.
- Funding: "The authors are supported by the RegTech4AI AiNed Fellowship Grant, which is funded by the Dutch National Growth Fund (NGF)".
- AI use: they report using ChatGPT, Gemini and VS Code extensions for code and text editing.
- Stance: regulatory-accountability. The paper ends with a call for tighter SEC guidance.

## Facts

- Scale: "We analyse over 30,000 filings from more than 7,000 companies over the past five years" (Abstract). These are reporting years 2020–2024, and "The data was extracted on 1 April 2025" (§3.1). Original. ^f1
- Headline: "In 2024, 43% of companies mentioned AI in their Risk Factors section – a sevenfold increase since 2022", up from about 4% in 2020 (§3.2; Abstract). Any AI mention rose from 12.97% of companies (2020) to 50.60% (2024) (Table 1). "26% of all companies mention AI in their Risk Factors section but not in their Business section" (§3.2). ^f2
- Keyword precision only: "we manually reviewed a random sample of 385 keyword matches. Only two were found not to refer to artificial intelligence". The authors add that "this evaluation method does not estimate recall" (§3.1). ^f3
- Qualitative sample: 50 companies, made up of 20 random firms, the 10 largest US tech firms, and 20 firms that first mentioned AI risk in 2024 without a Business-section mention. "Our sample included 495 AI-related sentences ... 444 sentences remained for the qualitative analysis" (§4.1). All are 2024 filings. ^f4
- Coding reliability: two authors coded independently. Cohen's κ was "0.80 for the legal risks, 0.60 for competitive risks, 0.75 for reputational risks and 0.82 for societal risks" (§4.1). ^f5
- Absent topics in the 50-firm sample: "We found no disclosures related to the environmental harms of AI, socioeconomic displacement due to AI, dangerous AI capabilities, multi-agent risks, or the pollution of the information ecosystem" (§4.2). ^f6
- Framing: top tech firms "often seem to externalise societal AI risks, attributing them to third-party misuse", and seldom acknowledge their own systems' limits (§4.2). ^f7
- Boilerplate is not measured: "we do not use a systematic method for quantifying the prevalence of boilerplate language in AI risk disclosures" (§5, Limitations). The dot's draft truncated this quote; corrected. ^f8

## Views

- **Uberti-Bona Marin et al.: the SEC should tighten AI-risk guidance.** "the SEC should consider introducing more targeted disclosure rules and guidance, similar to those in cybersecurity, particularly for firms more directly involved in AI development" (§6). The reasoning is by analogy to cybersecurity disclosure rules after 2023. ^v1
- **The authors: 10-Ks under-report societal harms by design.** "As firms are only required to disclose material risks to their business or investors, broader (societal relevant) AI harms may remain undiscussed. Legal liability concerns may further discourage firms from acknowledging technical limitations" (§5). ^v2
- **The authors: risk talk outruns business talk, possibly because of SEC scrutiny.** More firms describe AI as a material risk (43%) than as core business (23% in §5; "nearly 25%" in §3.2). "This disparity may reflect the growing regulatory scrutiny by the SEC on misleading “AI washing” statements" (§5). The authors offer this as a possibility, not a tested cause. ^v3

## Summary

The paper is the first large, transparent count of AI mentions in US 10-K annual filings. The authors extended the open Edgar-Crawler tool and ran regex keywords over all 10-Ks for reporting years 2020–2024, about 7,000 filings a year. AI mentions in the Risk Factors section rose from about 4% of companies in 2020 to 43% in 2024, mostly after 2022. Many firms that do not describe AI as part of their business still list it as a risk.

A hand-coded deep dive on 444 sentences from 50 companies found that legal and competitive AI risks dominate. Societal risks such as cyberattacks, fraud, privacy and technical limits are common. Environmental, labour-market, dangerous-capability and information-ecosystem risks were absent. Top tech firms tended to blame third-party misuse.

This is the US counterpart to the UK [[The AI Risk Observatory - What Can We Learn from AI Disclosures in Annual Reports About Societal Resilience]], which calls it consistent in direction. Both show disclosure volume rising much faster than specificity. Both are weak instruments for frontier-AI risk, because materiality to investors filters out catastrophic and societal harms. Neither shows whether firms actually manage the risks they name.

## Key numbers

- Over 30,000 filings; more than 7,000 companies; reporting years 2020–2024; extracted 1 April 2025 (Abstract; §3.1).
- AI in Risk Factors: about 4% (2020) and 43% (2024); sevenfold since 2022 (Abstract; §3.2).
- Over 110,000 keyword matches; 50,700 unique AI sentences; 385-match precision check with 2 errors (§3.1).
- Qualitative: 50 companies; 495 sentences, 444 retained; κ 0.60–0.82 (§4.1).

## Methods and limits

- Keyword extraction with measured precision but unmeasured recall. Oblique AI language is missed.
- The trend counts are mentions, not exposure, mitigation or substance. Boilerplate was not quantified (f8).
- The qualitative findings, including the absent risk types, come from a 50-firm, 2024-only sample and do not generalise to all filers. Appendix C names only 19 firms in the "random 20" group (49 in total), and §4.1 refers to "Appendix B" for the list, which is actually Appendix C.
- Small internal inconsistencies: Business-section AI mentions are "nearly 25%" in §3.2 but "only 23%" in §5. The group shares (42%, 37%, 22%) sum to 101%.
- US-only, and limited by investor materiality.
