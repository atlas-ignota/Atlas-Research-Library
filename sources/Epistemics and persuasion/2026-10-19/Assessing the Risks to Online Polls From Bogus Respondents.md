---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Assessing the Risks to Online Polls From Bogus Respondents"
author: ["Kennedy, Courtney","Hatley, Nick","Lau, Arnold","Mercer, Andrew","Keeter, Scott","Ferno, Joshua","Asare-Marfo, Dorene"]
issued: "2020-02-18"
publisher: "Pew Research Center"
link: "https://www.pewresearch.org/methods/2020/02/18/assessing-the-risks-to-online-polls-from-bogus-respondents/"
tier: 2
---

# Assessing the Risks to Online Polls From Bogus Respondents

## Provenance
Read the main report, methods appendix and chapter 5 through a delegated reader; root checked the reading record. Main/methods local downloads are the source of quotations except the explicitly identified chapter 5 quote. Found by tracing foundational online-panel fraud measurements.

## Who is behind it
Pew is a survey-methods organization funded primarily by The Pew Charitable Trusts. Its researchers compare their own address-recruited American Trends Panel (ATP) with other approaches, a relevant institutional stake. It describes itself as nonpartisan and nonadvocacy. Its bogus-response constructs do not establish whether respondents are automated.

## Facts
- The study has "more than 60,000 interviews with at least 10,000 interviews coming from each of the six online sources" (How we did this). Sources are three masked opt-in providers, one masked crowdsourcing platform and two address-recruited panels; the masked crowd source is not identified here as MTurk. Main study began March 13, 2019; crowd waves ran March 19–April 4, 2019 (AppendixA). Original comparison. ^f1
- The report finds "about 4% to 7%, depending on the source" bogus respondents in opt-in sources (main findings). The definition combines repeat participation, residence outside the US, repeated non-sequitur text and indiscriminate positive answers. Chapter 5 reports 7% on the crowd source, 5% average across three opt-in providers and 1% across two address-recruited panels. These are study-specific operational flags, not AI shares. Original 2019 data, reported 2020. ^f2
- "Some 84% of bogus respondents pass the trap question and 87% pass a check for responding too quickly" (main findings). Even after both filters, 3–7% of interviewing still came from bogus cases in the opt-in sources. These are missed-flag rates against Pew's construct, not bot-detection sensitivity against authenticated agents. Original 2019 data. ^f3
- The right-direction estimate "drops two percentage points in the opt-in survey panel polls when bogus respondents are removed" (main findings); the crowd sample falls four points. Chapter 5 adds "the president’s job approval rating drops two percentage points (from 42% to 40%)" in opt-in panel 3. These are directly measured within-study estimate changes, not an audit of a separately released commercial tracking poll. Original 2019 data. ^f4
- Pew avoids "Categorizing cases as definitively bot or not a bot" because uncertainty is too high (Bots or people answering carelessly). Some invalid answers could come from humans. This qualification applies to all reported bogus shares. Original methodological statement, February 2020. ^f5

## Views
- Kennedy and colleagues argue that bogus responses can create systematic positive-answer bias rather than merely random noise, especially for uncommon opinions/events. They recommend checking multiple forms of evidence rather than relying on one attention trap or completion time. ^v1

## Summary
Pew compares six large US online samples collected in 2019. The masked recruitment sources include opt-in panel/marketplace providers, a crowd labor platform and address-recruited panels. It defines bogus cases through a combination of duplication, eligibility, nonsensical text and extreme yea-saying rather than attempting to authenticate bot identity. The measured rates are about 4–7% in the opt-in sources and around 1% in address-recruited panels.

Common filters miss most flagged cases: 84% pass the instruction trap and 87% pass the speed screen. Removing flagged responses moves some opinion estimates systematically downward, including right-direction and presidential approval, while other issues change little. This is direct evidence that invalid cases alter measured opinions in the study's samples; it is not evidence that the same shares or shifts occur in every commercial poll.

The fieldwork predates contemporary generative AI, and the providers are masked. Neither the crowd source's identity nor an AI/bot explanation should be inferred. Weighting also changes some rates: the crowd share is 7% unweighted versus 4% weighted, while the opt-in-provider average is 5% versus 6%. The main headline comparison is unweighted. The report's distinction between systematic yea-saying and random error remains relevant to later AI-assisted survey risks.

## Key numbers
- Main findings:>60,000 interviews; six sources; about 4–7% operational bogus flags in opt-in sources.
- Main/chapter 5: 84% pass trap; 87% pass speed check; selected within-sample estimates change 2–4 points after exclusion.

## Methods and limits
Masked providers; operational bogus labels; no confirmed automation or AI measurement. Several original-source field dates occur only in image tables not checked here, so only the explicit crowd window and overall start are reported. Chapter 5's quoted passage is 15 web-derived words; broader facts came from local source files.

## Reproduction
