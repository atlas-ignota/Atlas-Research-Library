---
type: source
kind: paper
title: "Invisible failures in human-AI interactions"
author: ["Potts, Christopher", "Sudhof, Moritz"]
issued: 2026-03-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.15423"
arxiv: "2603.15423"
accessed: 2026-10-12
license: "CC BY-SA 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Invisible Failures in Human–AI Interactions

**Provenance.**
- A "Technical report" on arXiv: v1 dated 16 March 2026; v2, which is the version read, dated 12 May 2026. Code and data are at https://github.com/bigspinai/bigspin-invisible-failure-archetypes.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole main text (§§1–8), Appendices A–C and the caption of Appendix F, and checked every quote.
- Not inspected: the code, the annotations and the remaining appendix figures.

**Who is behind it.**
- Christopher Potts (Bigspin AI and Stanford University) and Moritz Sudhof (Bigspin AI).
- **Vendor research.** Bigspin AI's homepage is titled "AI Agent Conversation Monitoring That Detects Invisible Failures" (bigspin.ai, accessed 2026-10-12). The paper's conclusion, that the taxonomy can be "a key component in reliable failure monitoring", supports the company's product.
- The paper has no funding or competing-interests statement.
- All labels come from frontier models: Claude Opus 4.6 (Anthropic), with GPT-5.4 (OpenAI) and Claude Sonnet 4.6 in the protocol.

## Facts

- Sample: the authors started from 478,498 English-language WildChat transcripts. They dropped immediate refusals and transcripts tagged adversarial, explicit or unclassifiable, then "randomly sampled 100,000 for annotation and analysis" (§3.1). WildChat transcripts come from GPT-3.5-Turbo and GPT-4 and "were collected in the period April 9, 2023, to May 1, 2024" (§3). ^f1
- Headline: "In our dataset, 62,557 of the 100,000 transcripts (63%) are tagged as involving some kind of failure. Of these cases, 7,632 (12%) are tagged visible, 49,368 (79%) are tagged invisible, and 5,557 (9%) are tagged mixed" (§4). The 79% is a share of labelled failures, not of all conversations. ^f2
- Single-turn effect: "63% of transcripts are single-turn". Restricted to multi-turn transcripts, the invisible share "drops to 50%" (§4; Appendix F). ^f3
- Who labels: the 100K labels come from one model. The authors "adopt Opus 4.6 as our annotator" (§3.2), using a "Signals-only" protocol: the final annotator sees only a short report of turn-level signals tagged by Opus 4.6, GPT-5.4 and Sonnet 4.6, not the transcript.
  - Agreement between Opus 4.6 and GPT-5.4 on a 10K development sample was κ 0.84 with 0.94 raw agreement for failure labels (Table 1).
  - No check against human-labelled ground truth is reported.
  - Correction: the dot's draft implied that two final annotators labelled the 100K. ^f4
- Future-2K: 2,000 single-turn prompts from the 10K sample were re-answered by Claude Sonnet 4.6, Claude Opus 4.6, GPT-4.1 and GPT-5.4. They used "a minimal system prompt (“You are a helpful assistant”)" and temperature 0 (§5.1). Failure rates fell "from 41.7% to under 10% for the newer models" (§5.2).
  - The abstract says "three present-day frontier LMs", but §5.1 lists four.
  - No new user reactions were collected. ^f5
- Archetypes: there are eight. "The walkaway is the most frequent archetype" (§4). The appendix definition says of it: "the absence of a signal IS the signal" (Appendix A). ^f6

## Views

- **Potts and Sudhof: standard feedback signals miss most failures.** "AI systems fail silently far more often than they fail visibly" (Abstract). A monitor that relies on overt signals "will catch just 12% of failures" (§4). They present the taxonomy as "a key component in reliable failure monitoring for product developers, scientists, and policy makers" (Abstract). They state this strongly; it rests on model-generated labels. ^v1
- **The authors: the archetypes persist as models improve.** Failure rates have dropped, but most failures stay invisible and "the distribution of failure archetypes seems stable" (Abstract). They concede that persistence can only be tested directly with new interaction data, "which will be difficult to obtain for open research" (§7). ^v2
- **The authors: the strong annotator can be trusted on old transcripts.** "because the annotation model sits well above the capability frontier of the models used for the transcripts it analyzes, it can reliably detect failures" (§3.2). This argument does not cover Future-2K, where Opus 4.6 grades its own responses and those of models in its class. ^v3

## Summary

The paper asks how often chatbot interactions fail without the user showing any sign of it.
- The authors drew 100K English WildChat conversations (2023–24, GPT-3.5/4) and had Claude Opus 4.6 label each one as no failure, visible failure (the user reacts), invisible failure (something went wrong but the user did not react) or mixed. Invisible failures were then tagged with eight archetypes: confidence trap, silent mismatch, drift, death spiral, contradiction unravel, walkaway, partial recovery and mystery failure.
- The labelling protocol was tuned until two frontier models largely agreed. The final labels come from a model reading summaries of signals, not transcripts.
- 63% of conversations were labelled as failures, and 79% of those as invisible. The share is much lower in multi-turn conversations (50%).
- To test whether this is an artefact of old models, they replaced the 2023–24 answers to 2,000 single-turn prompts with answers from four 2026 models. Labelled failure rates fell from 41.7% to under 10%, but most remaining failures were still labelled invisible.

The useful part is the conceptual split between visible and invisible failure, and the warning that satisfaction, complaints or continued use are poor proxies for whether users came away with correct information. The prevalence figures are much weaker:
- They depend on one model's judgement.
- A silent single-turn exit (the "walkaway", the most common archetype) is treated as a failure signal by design.
- No human outcome or follow-up data are used.

Read the paper as a vendor's case for richer monitoring that comes with a usable taxonomy, not as a measured rate of epistemic harm.

## Key numbers

- 478,498 English WildChat transcripts, of which 100,000 were sampled (§3.1).
- 62,557 failures (63%); 7,632 visible (12%), 49,368 invisible (79%), 5,557 mixed (9%) (§4).
- 63% of transcripts single-turn; invisible share 50% among multi-turn (§4; Appendix F).
- Annotator agreement (Opus 4.6 vs GPT-5.4, 10K sample, Signals-only): failure κ 0.84, agreement 0.94; archetype micro-κ 0.81 (Table 1).
- Future-2K: 2,000 single-turn prompts; failure rate 41.7% for the original WildChat answers against under 10% for 2026 models (§5.2).

## Methods and limits

- The labels are a classifier's judgements. High agreement between two models that share a signal report does not rule out common blind spots. Removing the transcript raised agreement, but it may also remove information needed to catch shared summarisation errors.
- "Failure" includes conversations that simply end. A silent single-turn exit can reflect satisfaction, abandonment or a task finished elsewhere. The walkaway definition requires an "unresolved user goal", but that is inferred by the model.
- WildChat is free ChatGPT use from 2023–24 and skews toward casual and creative tasks. Future-2K is single-turn only, uses bare API calls rather than products, and has no new users.
- In Future-2K the annotator (Opus 4.6) grades itself and a sibling model, so the claim that the annotator sits "well above the capability frontier" no longer holds there.
- There are small internal inconsistencies: three vs four models (Abstract vs §5.1), and "Claude Sonnet 4.5 (claude-sonnet-4-20250514)" in §3.2.
