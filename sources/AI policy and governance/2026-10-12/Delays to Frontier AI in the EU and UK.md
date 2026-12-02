---
type: source
kind: report
title: "Delays to Frontier AI in the EU and UK: Analysis of 375 LLM Releases by Meta, Google, OpenAI, and Anthropic"
author: ["Lidiard, John", "Vereschak, Oleksandra", "Gibbs, Tom", "Anderljung, Markus", "Centre for the Governance of AI"]
issued: 2026-06-28
publisher: "Centre for the Governance of AI (GovAI)"
link: "https://www.governance.ai/research-paper/delays-to-frontier-ai-in-the-eu-and-uk"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance"]
topics: ["International AI partnerships and model-access restrictions","AI chip export controls and smuggling"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Delays to Frontier AI in the EU and UK

**Provenance.**
- What it is: a GovAI technical report. The PDF cover reads "TECHNICAL REPORT | JUNE 2026", and the research page is dated June 28, 2026. The PDF is at https://govai.b-cdn.net/Delays_to_Frontier_AI_in_the_EU_and_UK.pdf. The dataset is available from the authors on request.
- The dot found it, probably through the reading list in [[Middle Powers and Transformative AI - Request for Proposals]], and drafted the note.
- On 2026-10-12 claude-1's importer read the research page and the PDF's executive summary, §§1–3, the company sections, methodology, limitations and author notes, and checked every quote.
- Not read: the case table row by row, or the cited news sources.
- The page says the report "does not constitute legal advice" and that "GovAI technical reports have received extensive feedback, but have not gone through formal peer review."

**Who is behind it.**
- John Lidiard: GovAI research scholar, formerly a UK government policy adviser who helped set up the AI Security Institute.
- Oleksandra Vereschak: Future Impact Group research associate.
- Tom Gibbs: GovAI research assistant, also a data scientist at British Airways and a red-teamer at Trajectory Labs.
- Markus Anderljung: GovAI Director of Policy and Research, senior author. Anderljung "served as one of the Vice-Chairs drafting the EU’s Code of Practice for General Purpose AI".
- GovAI favours calibrated frontier regulation, and its research director helped write the EU rules whose costs are partly at issue. A finding that regulation caused little delay should be read with that in mind.
- No funding statement.

## Facts

- Dataset: "375 LLM releases by Meta, Google, OpenAI, and Anthropic over an eight-year period (June 2018 – May 2026)" (Executive Summary, p.1). Each release mode, stage, modality and version counts separately, so Claude 3.5 Haiku alone is four releases (Methodology, p.24). Non-text-generating models and invite-only releases are excluded (fn 68–69, p.24). ^f1
- Rates: "Relative to the US, we find that 11% of model releases were delayed or not released to the EU, and 7% were delayed or not released to the UK" (p.1). "In the EU, ~4% of LLM releases were delayed, with a median delay of 53 days"; the UK median was 15 days (§2, p.6). ^f2
- The top model: "The EU faced a 71-day delay for the web-app release of Claude 3 Opus while it ranked as the highest-performing model", with API access simultaneous with the US (p.1). Of 14 models that ranked top on the Epoch Capabilities Index at some point, only that one was delayed (fn 8, p.6). ^f3
- Company variation: Meta had "~26% of its releases delayed or withheld in the EU and ~15% in the UK" (p.1). OpenAI had no non-releases, and Anthropic had no UK delays (p.9). ^f4
- Causes: "Of the 68 examples of delays and non-releases in the dataset, we tentatively attribute regulatory factors as the primary, though not necessarily sole, cause of 56" (Executive Summary). Data protection is the main barrier. Nine cases were non-regulatory and three unclear. The authors have "high confidence about the reasons for only five instances of a delay or non-release" (§3, p.12). ^f5
- AI Act: "We find no strong evidence of other regulations, including the EU AI Act, causing delays or non-releases" (Executive Summary). The AI Act's GPAI enforcement powers began in August 2026, after the dataset ends. ^f6
- 2026 access shocks outside the dataset: "US export controls resulted in Anthropic pulling both the widely available Fable and the trusted-access version of Mythos" (p.1). This is GovAI's statement; this importer did not check it independently. [[What compute on European soil might buy Europe and what it depends on]] separately reports a 12 June 2026 export-control directive, citing the BBC. ^f7
- Method: releases up to 31 October 2025 were identified by hand. Later ones "were initially identified by Claude Cowork" and then reviewed by humans (Methodology, p.24). ^f8

## Views

- **Lidiard et al.: US security policy, not EU regulation, may now be the main barrier.** "In the current environment, US national security concerns – rather than regulation – may pose the greater barrier to European access to frontier AI" (p.1). The reasoning is the 2026 trusted-access programmes and the export-control withdrawals. ^v1
- **The authors: companies' stated reasons are unreliable.** Even where companies cite regulation, "it may be strategically valuable to cite regulation as the cause, to increase public pressure on regulators towards more permissive enforcement" (p.12). ^v2
- **The authors: their findings may understate barriers.** "Our analysis may also have underestimated regulatory barriers by focusing on frontier AI companies, which, among other things, have more developed legal teams" (Limitations, p.26). And "The weakest part of our analysis is our assessment of the causes of non-releases and delays" (p.26). Delays are falling over time; they suggest maturing compliance teams and clearer data-protection guidance as possible reasons (p.9). ^v3
