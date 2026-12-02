---
type: "source"
kind: "report"
title: "Grok struggles with fact-checking amid Israel-Iran war"
author: ["Ponce de León, Esteban","Chenrose, Ali"]
issued: "2025-06-24"
publisher: "Digital Forensic Research Lab, Atlantic Council"
link: "https://dfrlab.org/2025/06/24/grok-struggles-with-fact-checking-amid-israel-iran-war/"
tier: 1
bib: "page"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Grok struggles with fact-checking amid Israel-Iran war

**Provenance.** Original DFRLab investigation, found by a targeted DFRLab/Grok search. Read the complete June 24 article from fetch-source, including case descriptions and collection methods. The article’s suggested citation mistakenly uses a June 23 URL; the working canonical page is June 24. Screenshot-linked underlying posts were not independently re-audited.

**Who is behind it.** DFRLab is the Atlantic Council’s digital-forensics research program. The article combines open-source case investigation, Meltwater monitoring and GPT-4.1-assisted classification. Its editor’s note identifies Ali Chenrose as a contributor pen name. The article advocates reliable information during crises; selected failure cases should not be mistaken for a representative error-rate audit.

## Facts

- Original collection, June 12–15, 2025: Meltwater counted approximately "450,000 posts" by Grok; GPT-4.1-assisted categorization identified nearly 130,000 conflict-related references in the collected English, Arabic and Spanish posts (Grok narratives). This is an activity/topic corpus, not 130,000 manually verified answers. Reported as of 2025-06-24. ^f1

- Original selected airport-video case: users tagged Grok "353 times" and received 312 responses (Incorrect fact-checking). The video was identified by the investigators as AI-generated; repeated responses gave inconsistent authenticity and location judgments. Reported as of 2025-06-24. ^f2

- Original case-level accuracy tally: before a Community Note appeared, "31 percent" of responses endorsed damage at Tel Aviv airport, rising to 34% when endorsements naming other airports were included (Incorrect fact-checking). The denominator is pre-note responses in this selected video case, not all Grok replies. Reported as of 2025-06-24. ^f3

- Original observed sequence: after the note appeared, Grok cited it "sixty-seven times" to say the video was inauthentic, while some contrary answers persisted (Incorrect fact-checking). The first screenshot records only the earliest observed display time; the study cannot establish the note’s exact activation time or a randomized correction effect. Reported as of 2025-06-24. ^f4

- Original topic-model result: misinformation/verification accounted for "nearly 50 percent" of conflict-linked Grok posts (Grok narratives). This is model-assisted thematic classification, not an estimate that half of all X users checked claims. Reported as of 2025-06-24. ^f5

## Views

- Ponce de León and Chenrose assess Grok as an unreliable crisis intermediary in these cases: real-time access to credible reporting did not ensure correct authentication of a specific video. Their recommendation rests on case inconsistencies and source misapplication, not a measured effect on audience beliefs (Incorrect fact-checking; conclusion). ^v1

## Summary

DFRLab documents people using a public chatbot as an on-demand checker during the first days of the Israel–Iran war. Its corpus analysis establishes substantial conflict-related activity and frequent verification requests. Its closer inspections show repeated answers to the same material disagreeing about authenticity, location and whether an account was official. A case in which the bot consistently withheld verification of a claim about Esmail Qaani also appears, so the report does not claim universal failure.

The airport-video case is particularly useful for studying interactions between checking systems. Grok initially gave mixed answers, then repeatedly incorporated a newly visible Community Note. Errors nevertheless continued. This is temporal observational evidence that existing corrective material can enter the chatbot’s evidence stream. It is not a causal estimate of Community Notes’ impact on Grok or users. The study’s large corpus, selected case-response counts, and topic percentages have different denominators. It does not provide a representative all-answer accuracy rate, a survey of trust, or a behavioral sharing outcome.

## Key numbers

- Approximately 450,000 Grok posts monitored and nearly 130,000 conflict-related references, June 12–15 (Grok narratives).

- Airport case: 353 tags, 312 replies; 31%/34% pre-note false endorsements, with different endorsement definitions (Incorrect fact-checking).

## Methods and limits

Three-language monitoring coverage; model-assisted topic selection; no disclosed representative manual accuracy coding of the whole corpus. Screenshot and archive references support examples but were not independently recoded here. June 2025 observations do not establish current Grok performance.
