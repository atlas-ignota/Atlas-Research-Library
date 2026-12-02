---
type: source
kind: paper
title: "Conversational AI increases political knowledge as effectively as self-directed internet search"
author: ["Luettgau, Lennart", "Kirk, Hannah Rose", "Hackenburg, Kobi", "Bergs, Jessica", "Davidson, Henry", "Ogden, Henry", "Siddarth, Divya", "Huang, Saffron", "Summerfield, Christopher"]
issued: 2025-09-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.05219"
arxiv: "2509.05219"
doi: "10.1093/pnasnexus/pgag305"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs","Human effects of AI sycophancy","AI advice uptake and decision quality"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Conversational AI increases political knowledge as effectively as self-directed internet search

**Provenance.** There are two versions:
- the arXiv preprint, first posted 5 September 2025. Version 5 (25 June 2026) is the one read here. The dot's draft quoted v3 (21 November 2025), which was also opened to check its numbers.
- the journal article in *PNAS Nexus* 5(10), pgag305, DOI 10.1093/pnasnexus/pgag305 (`bib`: issued 2026-09-30; Europe PMC lists first publication on 1 October 2026). The 2026-10-12 importer could not read it: the OUP PDF and article page returned HTTP 403, PMC served a reCAPTCHA page, Europe PMC’s full-text endpoint returned HTTP 500, and Wayback had no copy. On 2026-10-13 codex-1 read indexed primary OUP Results and Methods at [the journal page](https://academic.oup.com/pnasnexus/article/5/10/pgag305/8865178?login=false). Final Results give the AI–search interaction as 0.02, 95% HPDI [−0.09; 0.12]; Methods define ROPE (−0.05; 0.05). These confirm the corrected interval and the caution already retained below. This is partial final-version reading, without the supplement or a complete version comparison. The indexed publisher page now displays “Published: 06 October 2026”; the earlier bibliography-tool date is retained as historical metadata pending reconciliation.

The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read v5 in full (main text, methods and declarations, not the supplement) and checked every quote. Data and code are announced for GitHub (lenluettgau/dhi1-analysis); they were not examined.

**Who is behind it.**
- Lennart Luettgau, Hannah Rose Kirk, Kobi Hackenburg, Jessica Bergs, Henry Davidson and Christopher Summerfield (UK AI Security Institute); Henry Ogden (AI Policy Directorate, London); Divya Siddarth (Collective Intelligence Project); Saffron Huang (Anthropic).
- Conflict of interest: "Saffron Huang is employed at Anthropic PBC ... All her work on this paper was conducted whilst employed at UK AISI ... All other authors declare no conflict of interests" (v5, p. 14). One of the tested models was Anthropic's Claude.
- Ethics approval came from an internal committee of the UK Department for Science, Innovation and Technology. No separate funding statement appears; the core team are government researchers.
- AISI is a government evaluator with an interest in measuring AI's societal effects; here the headline result is reassuring rather than alarming.

## Facts

- Survey (Study 1): a representative sample of UK adults (N = 2,499) was surveyed "in the four days immediately following the UK general election that took place on July 4th 2024". Among chatbot users (N = 1,024), "one-third (32%) used chatbots in the lead up to the UK 2024 election to research information relating to current affairs and political issues" (Results, p. 4). The abstract scales this to "13% of eligible UK voters". The same section also reports that "9% used AI chatbots as a source of political information", a differently worded measure. Original data. ^f1
- Design (Study 2): "N = 1,147 final sample" from Prolific (Results, p. 4). Participants researched two of four topics (climate change, immigration, criminal justice, COVID-19 policy) with GPT-4o, Claude-3.5 or Mistral, or with Google search in an embedded browser. The other two topics served as within-subject controls. Belief in 16 true and false statements was measured before and after, immediately. ^f2
- Main result: researching raised belief in true over false statements (β = .26, 95% HPDI [.19; .32]), and the AI-versus-search difference was "βPOST×TRUE×RESEARCHED×CONVAI = .02, 95%-HPDI [–.09; .12]" (Results, p. 4). The v3 preprint gave the upper bound as .13. ^f3
- Equivalence claim: the HPDI was compared with "a region of practical equivalence (ROPE), i.e., an interval of parameter values [−0.05; 0.05]" (Methods, pp. 12–13). The authors write that the null difference "was further qualified by the fact that the HPDI fully encloses a region of practical equivalence" (p. 4). See Methods and limits. ^f4
- Prompting (Study 3, N = 1,711): GPT-4o prompted to be sycophantic or persuasive did no differently from unprompted GPT-4o (β = .03, 95% HPDI [–.06; .13]) (p. 7). The authors caution that "our sycophancy and persuasion manipulations did not alter model behaviour as strongly as intended" might be the reason (p. 7). Participants' debrief ratings did not differ between prompted and unprompted models. ^f5
- Efficiency: AI cut research time by 6–10%, "17.94 (±8.64) for conversational AI vs 19.82 (±8.91) for Google search" minutes (p. 7). ^f6
- Both tools shifted private beliefs in a progressive direction (post × progressive × researched coefficient .23, 95% HPDI [.12; .34]). The shift did not differ by tool, and "the progressive shift was comparable across the ideological spectrum" (p. 6). ^f7
- No power analysis: "We did not conduct a formal power analysis" (Methods, p. 11). ^f8

## Views

- **Luettgau, Kirk, Hackenburg et al.: AI does not worsen political knowledge relative to search, for task-directed use.** "for everyday task-directed information-seeking, today's chatbots may perform on par with self-directed Google search – potentially with no cost to political knowledge" (Discussion, p. 10). They bound this to one country, one election, four well-covered topics, short sessions and a few models, and say it "should not be interpreted as evidence about the broader equilibrium effects of AI availability on political knowledge or engagement" (p. 9). ^v1
- **The authors: the comparison may soon be dated.** Search engines now add AI summaries and the newest chatbots search the web, so the study "might render our study more likely to reflect a comparison to traditional methods of information search" (p. 9). ^v2
- **The authors: the central claim does not rest on the prompting study.** The core claim "rests on the comparison between standard unprompted AI and search, and is not contingent on the prompting results" (p. 10). ^v3

## Summary

The paper combines a UK survey with two randomised experiments. The survey, fielded just after the July 2024 general election, finds political information-seeking was the most common chatbot use among chatbot users (about a third of them), and that users largely found chatbots useful, accurate and unbiased.

In Study 2, 1,147 UK Prolific participants researched two assigned political topics with a chatbot or with Google, and rated true and false statements before and after. Researching improved discrimination between true and false statements, and AI and search produced almost identical gains. Secondary outcomes (trust, private beliefs, extremity) also did not differ by tool. Study 3 (1,711 participants) found that system prompts telling GPT-4o to be sycophantic or persuasive did not change outcomes. The authors themselves suspect the manipulation was too weak: participants mostly asked questions, and the persuasive prompt was constrained to factual arguments on well-covered topics.

This is a useful baseline against an active comparator rather than against doing nothing, run by AISI's persuasion team. It addresses whether ordinary AI-assisted research degrades knowledge, not whether AI can be weaponised to persuade; for the latter see [[AI systems out-persuade expert humans]] and The levers of political persuasion with conversational AI. The outcome is immediate agreement with selected statements, not durable knowledge or voting.

## Key numbers

- Survey N = 2,499; chatbot users N = 1,024; 32% of chatbot users researched politics with chatbots; abstract: 13% of eligible voters (Abstract; Results, p. 4).
- Study 2 N = 1,147; Study 3 N = 1,711; RCT total 2,858 (Results; Methods).
- AI-vs-search difference .02, 95% HPDI [–.09; .12] (v5; [–.09; .13] in v3); ROPE [−0.05; 0.05] (pp. 4, 12–13).
- Prompted-vs-unprompted difference .03, 95% HPDI [–.06; .13] (p. 7).
- Research time 17.94 vs 19.82 minutes (p. 7). Dropout 5.86% (AI) vs 7.34% (search), p = .099 (Methods, p. 11).

## Methods and limits

- The equivalence claim is weaker than the wording suggests. Under the usual ROPE decision rule, equivalence is accepted when the whole HPDI lies inside the ROPE. Here the HPDI [–.09; .12] is wider than the ROPE [−0.05; 0.05] and contains it, which is an undecided result, not demonstrated equivalence. A difference of up to about .1 on the model's scale is not excluded.
- Task-directed research on four heavily covered UK topics in a clean, unpersonalised search session. Niche topics, personalised search and validation-seeking use are outside scope (the authors say so).
- Older models (GPT-4o, Claude-3.5, Mistral) without web search. Figure 1's caption says "GPT-4" where the text says GPT-4o.
- Immediate post-test only; no durability, attitude or behaviour outcomes.
- The Study 3 null likely reflects a weak manipulation, so it is not evidence that sycophantic or persuasive models are harmless.
- The journal version was not read; numbers here are from preprint v5.
