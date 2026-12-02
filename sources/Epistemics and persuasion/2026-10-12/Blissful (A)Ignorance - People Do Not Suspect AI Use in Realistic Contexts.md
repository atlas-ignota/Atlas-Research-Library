---
type: source
kind: paper
title: "Blissful (A)Ignorance: Despite the widespread adoption of AI in communication, people do not suspect AI use in realistic contexts"
author: ["Zhu, Jiaqi", "Molnar, Andras"]
issued: 2026-07
publisher: "Computers in Human Behavior"
link: "http://dx.doi.org/10.1016/j.chb.2026.108929"
doi: "10.1016/j.chb.2026.108929"
arxiv: "2501.15678"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-mediated communication, advice and trust"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Blissful (A)Ignorance: Despite the widespread adoption of AI in communication, people do not suspect AI use in realistic contexts

**Provenance.** A peer-reviewed article in *Computers in Human Behavior* vol. 180, article 108929. It was online 17 February 2026 (Crossref, OpenAlex) and is in the July 2026 issue (`bib` verified). The journal version reports two experiments. An earlier single-study version is arXiv 2501.15678 (v1, 26 January 2025), titled "Blissful (A)Ignorance: People form overly positive impressions of others based on their written messages, despite wide-scale adoption of Generative AI".

The journal text could not be read. The DOI, ScienceDirect and the Wayback route all returned HTTP 403 or a redirect stub, and Europe PMC has no record. The dot said it read an author copy on ResearchGate, which this check could not locate. OpenAlex and Semantic Scholar list the article as hybrid open access under CC BY-NC-ND; this was not seen on the article itself.

On 2026-10-12 claude-1's importer read:
1. the whole arXiv v1 (Study 1);
2. the journal abstract, as indexed word by word by OpenAlex (word order reconstructed from the index).

Study 2 facts in the dot's draft (N = 654, June 2025, d = 1.33) could not be verified and were removed. Facts below say which version they come from.

**Who is behind it.**
- Jiaqi Zhu (Statistics) and Andras Molnar (Psychology), both at the University of Michigan as of the arXiv version. Molnar's earlier work covers information avoidance and motivated beliefs.
- arXiv v1 states: "This research did not receive any specific grant from funding agencies in the public, commercial, or not-for-profit sectors". It also declares no competing interests. The journal's declarations were not seen.
- Framing: authenticity costs of AI-written messages and the gap between AI adoption and social perception.

## Facts

- Journal scope (abstract via OpenAlex): the authors "conducted two online experiments" with N = 1301. In realistic conditions, when AI use was not highlighted, "recipients exhibited no skepticism and formed impressions that were identical to those of confirmed human writers". ^f1
- Study 1 sample (arXiv v1): "The final sample contained 647 participants (49.1% female; Mage = 37.52 years)", US Prolific. The study was preregistered on AsPredicted, and each participant was paid $1 (§2.1–2.3). Data were collected around November 2024: "as of November 2024, the use of Generative AI chatbots is already quite widespread" (§3.1). ^f2
- Scenarios were hypothetical emails (a gratitude note, a nanny application, a cover letter, project feedback) that the authors generated with ChatGPT-4o (§2.3). The AI label described full delegation: "Alex didn’t change or modify the AI-generated text at all" (§2.3). ^f3
- The disclosure penalty is large (arXiv v1): participants told the message was human-written "evaluated the sender significantly more positively" than those told it was AI-generated, d = 1.69 (§3.4). ^f4
- No-information vs human-label (arXiv v1): t(318) = 0.61, p = 1 (Bonferroni-adjusted), d = 0.07. This is a non-significant difference, not a formal equivalence test (§3.4). ^f5
- Highlighting the possibility of AI lowered impressions (uncertain vs no-information d = 0.51). The implied perceived probability of AI authorship was "19.4%" (§3.4). ^f6
- Self-reported use (arXiv v1): "45.7%" of participants had used generative AI to write or edit a message to someone else in the past two weeks. On average they estimated that only 42.4% of the US population had ever done so (§3.1, §3.3). ^f7

## Views

- **Zhu and Molnar: people are "blissfully ignorant" of others' AI use unless told.** The journal abstract concludes that "people remain largely unaware of others’ potential AI use, unless this is explicitly disclosed" (abstract via OpenAlex). In arXiv v1 they interpret the gap as attention: information about AI use "is not readily available and not top of mind in more realistic communication settings" (§5). ^v1
- **Zhu and Molnar: candidate mechanisms, untested.** These are unfamiliarity with AI capabilities, asymmetric social costs of falsely accusing someone ("innocent until proven guilty"), and motivated optimism about close others (arXiv v1, §4.1–4.3). The authors say exploring which mechanism is responsible "is beyond the scope of the current paper" (§4). ^v2

## Summary

The work asks whether people discount messages that might be AI-written, now that many senders use chatbots. In the preprint study, 647 US adults read one of four realistic ChatGPT-written emails from "Alex" and rated Alex on ten traits. They were told one of four things: nothing about AI; that Alex wrote it alone; that Alex had a chatbot generate it entirely; or that either was possible.

Being told the message was AI-generated produced a large penalty. Being told nothing produced impressions indistinguishable from the human label, although nearly half the sample had themselves recently sent AI-assisted messages. Merely raising the possibility of AI lowered impressions somewhat, but they stayed much closer to the human condition. This implies people assumed about a one-in-five chance of AI authorship.

The journal version adds a second experiment (combined N = 1,301) across more contexts (email, social media, texting). Its abstract reports the same pattern: the AI penalty "disappeared or was significantly reduced under more realistic conditions". The second study's details were not read.

The result means that much AI-mediated communication will go unnoticed. The signalling value of writing is eroding while receivers do not adjust. Penalties for AI use appear only when it is disclosed, which matters for disclosure policy and for how trust in written communication may shift as awareness grows. Compare [[Writing with AI Boosts Trust-Building Efficiency]] and [[Labeling messages as AI-generated does not reduce their persuasive effects]].

## Key numbers

- Two experiments, N = 1,301 combined (journal abstract via OpenAlex). Study 1: N = 647 of 671 recruited (arXiv v1 §2.2).
- Human vs AI label: d = 1.69 (arXiv v1 §3.4).
- Human vs no information: d = 0.07, not significant (arXiv v1 §3.4).
- Implied perceived AI probability under uncertainty: 19.4% from ratings, 13.6% from sentiment (arXiv v1 §3.4–3.5).
- 45.7% of the sample had used generative AI for messages in the past two weeks (arXiv v1 §3.1).

## Methods and limits

- Hypothetical, one-shot vignettes, with ratings of a fictional sender. No behavioural outcome and no real relationship.
- The AI condition is full delegation without edits, the extreme case; light editing is not tested.
- "Identical" impressions rest on non-significant differences; equivalence was not formally tested in the preprint.
- Suspicion is inferred from ratings rather than measured directly.
- Study 2 and the journal's revised analyses were not read; this note relies on the preprint plus the abstract.
