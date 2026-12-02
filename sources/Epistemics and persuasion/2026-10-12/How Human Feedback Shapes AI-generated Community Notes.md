---
type: source
kind: paper
title: "How Human Feedback Shapes AI-generated Community Notes"
author: ["De, Soham", "Slaughter, Isaac", "Guo, Jiawei", "Cheng, Qiao-Yun", "Yan, Jiayuan", "Banerjee, Sruti", "Saveski, Martin"]
issued: 2026-06-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.30905"
arxiv: "2606.30905"
accessed: 2026-10-18
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Human Feedback Shapes AI-generated Community Notes

**Provenance.** An arXiv preprint (v1, 29 June 2026, the only version). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF, including the appendix prompts and taxonomy table, and checked every quote. Figures could be read only through captions and text, and the promised replication code was not examined.

**Who is behind it.** Soham De, Isaac Slaughter, Jiawei Guo, Qiao-Yun Cheng, Jiayuan Yan, Sruti Banerjee and Martin Saveski (University of Washington). De and Saveski co-authored [[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]] with X's Jay Baxter; this paper has no X co-author. Slaughter and Saveski co-authored the PNAS study finding that notes reduce engagement with false posts. The group studies AI-assisted crowd fact-checking and favours designs that keep humans as the final judges. No funding or competing-interest statement appears. The acknowledgements thank Alexandros Efstratiou and Haiwen Li. The authors disclose using Claude Code and Claude Sonnet 4.6. The University of Washington IRB judged the work not to be human-subjects research.

## Facts

- What was deployed: "In June 2025, the platform released an API allowing bots to author draft notes on posts flagged as potentially misleading by users." Then, "in February 2026, X introduced Collaborative Notes, an extension of the system in which an LLM (Grok) automatically drafts a community note on flagged content, with the draft iteratively refined through helpfulness ratings and free-text suggestions submitted by Community Notes contributors" (§1). Other sources date the API to July 2025: see [[Characterizing AI Fact-Checkers and Their Contributions on Community Notes]] and [[AI Note Writers (X Community Notes guide)]]. ^f1
- Trigger and lifecycle: "When a potentially misleading post is flagged by a top note writer (a user who written enough helpful notes to have a writing impact score of at least 10) a note generation process is triggered" (§3; wording sic). Drafts pass quality gates, including "an LLM-estimated accuracy signal". "A note’s status is locked after two weeks without any changes" (§3). ^f2
- Corpus: "the complete corpus of 19,146 collaborative notes and 211,850 instances of human feedback" (Abstract), collected "up to May 5, 2026" over about three months, on 10,600 posts (§1). The 19,146 are note versions, not distinct posts. ^f3
- What people suggest: the most common suggestions "challenge claims made in the post (40.1%)", followed by meta-comments on Community Notes policy (21.4%) and requests for context (15.7%). Smaller shares critique sources (7.3%), express value judgments (6.7%), resist AI notes (4.8%) or suggest edits (4.1%). "almost a majority of suggestions (48.8%) are not independently verifiable" (§5.1). ^f4
- What gets used: suggestions that critique sources or offer editorial advice are "more frequently incorporated into new versions (37.7% and 31.3% respectively)", while value-laden and anti-AI suggestions are least likely to be incorporated "(1.2% and 4% respectively)" (§5.1). ^f5
- Measurement: suggestions were labelled by GPT-5.5. Agreement with the two human coders was "moderate for actionability (κH1 = 0.64, κH2 = 0.61)" and higher for intent and evidence (§4.1). Whether a suggestion was incorporated was judged by an LLM: "We run this using Grok-4.20-reasoning", with X's own prompt (§4.1). Helpfulness scores are note intercepts from the "pre-scoring phase" of the Community Notes algorithm at "GitHub commit 03cbdf9" (§4.2), not the full production scorer. ^f6
- Revision helps on average: "both the best and final versions of a collaborative note are rated as significantly more helpful than the initial AI-drafted version (p < 0.001)" (§5.2). In regressions on the version-to-version transitions with an incorporated suggestion "(n = 285)" (§4.3), suggestions that challenge the claim (β = +0.085), meta-policy comments (+0.086) and formatting edits (+0.081) predicted improvement; added context and source critique were positive but not significant (§5.2). ^f7
- But few collaborative notes are shown: "Only 1.8% of collaborative notes achieve a helpful status, compared to 14.1% for AI-written notes" and 9.0% for human-written notes (§5.3). ^f8
- The rating bottleneck: "collaborative notes attract significantly fewer raters (µ = 25.7, median = 5) than human (µ = 75.6, median = 23) and AI-written notes (µ = 33.1, median = 12)". On posts with at least two versions, "only 40.9% (95% CI: [39.4%, 42.7%]) of raters who rated the first version returned to rate the second" (§5.3). ^f9
- Who rates them: raters on collaborative notes are more polarised, longer-serving and far more active than raters of other notes, and "the majority of these raters have already earned the ability to write notes themselves (83.3% ±0.3%)" (§5.1). ^f10
- Coverage: "Of the 10,600 posts with at least one collaborative note, 76.5% did not have any human- or AI-only notes proposed. Similarly, 65.9% of posts with a publicly shown helpful collaborative note did not have any other helpful notes" (§5.3). ^f11
- Time to consensus is measured "from creation to the first transition out of Needs More Ratings (NMR) status", counting only notes that reached a status (§4.2). Collaborative notes take longer than other notes (Figure 8a); no medians are given in the text. ^f12

## Views

- **De et al.: feedback improves drafts, but too few people take part.** "human feedback leads to more helpful notes, with the greatest impact coming from suggestions that challenge the main claim in the previous draft", yet collaborative notes are shown less often, "with limited human participation emerging as a key bottleneck" (Abstract). Observational evidence. ^v1
- **De et al.: a complement, not a weaker substitute.** "collaborative notes tend to play a complementary role, predominantly targeting posts that do not attract human-only or AI-only notes" (Abstract). They leave open whether those posts are harder (§5.3). ^v2
- **De et al.: design fixes.** Carry ratings forward across versions and notify earlier raters, guide raters toward the suggestion types that help, decide which suggestions to incorporate from their historical effectiveness rather than "relying entirely on an LLM-judge", and lower the expectation of free-text suggestions to widen participation (§6.1). These are proposals, not tested interventions. ^v3

## Summary

This paper describes X's own deployment of AI-drafted notes: Collaborative Notes, launched in February 2026, in which Grok writes a draft on a post flagged by a top contributor and rewrites it in response to ratings and free-text suggestions. The authors analysed every collaborative note up to 5 May 2026.

The human input is mixed. About two-fifths of suggestions challenge a claim, a fifth argue about whether a note is needed, and nearly half carry no checkable detail; a few simply reject AI notes. Source critiques and editorial suggestions are the most often taken up. On average, revised and best versions score higher than the first AI draft, though the paths fluctuate.

The system is not yet working well on the outcome that matters. Only 1.8% of collaborative notes reached Helpful, against 14.1% for notes from independent AI writers and 9.0% for human notes. They draw a median of five raters, most first-version raters do not come back, and the people who do rate them are a small, polarised group of veterans. They do, however, mostly cover posts that no other note covers.

For the library's open question on deployed AI notes, this is the platform-run case. Coverage is complementary; display rates are low; time to consensus is longer than for other notes; and there is no independent accuracy check. Unlike [[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]], which synthesised existing human notes in an off-platform test, here the AI writes first and humans edit by suggestion.

## Key numbers

- 19,146 note versions on 10,600 posts; 211,850 ratings and suggestions; to 5 May 2026 (Abstract; §1).
- Suggestion intents: challenge claim 40.1%, meta-policy 21.4%, add context 15.7%, source critique 7.3%, value judgment 6.7%, AI resistance 4.8%, formatting 4.1%; 48.8% unverifiable (§5.1; n = 10,458, Figure 2a).
- Incorporation: source critique 37.7%, formatting 31.3%, value judgment 1.2%, AI resistance 4% (§5.1; n = 7,004, Figure 2b).
- Helpful status: collaborative 1.8%, AI-only 14.1%, human-only 9.0% (§5.3).
- Unique raters: collaborative median 5, human 23, AI 12; 40.9% of first-version raters return for version 2 (§5.3).
- 76.5% of collaborative-note posts had no other note (§5.3).

## Methods and limits

- Observational. Posts were not assigned to workflows, so the low Helpful rate cannot be blamed on collaboration itself; collaborative notes mostly target posts other writers skip.
- Best-version against first-version comparisons gain mechanically from taking a maximum. The regressions use only 285 selected transitions.
- Labels for suggestions (GPT-5.5) and for incorporation (Grok-4.20-reasoning) are model judgments; agreement on actionability is only moderate, and incorporation was not hand-checked across the corpus.
- The abstract says suggestions "involving factual corrections and additional context are most likely to be incorporated", but the text gives the highest incorporation rates for source critiques and editorial edits; the rates for claim challenges and added context appear only in a figure.
- Helpfulness and time to consensus are platform measures. No accuracy audit and no effect on engagement (the authors list this as future work, §6.2).
- Dates differ between sources: this paper puts the AI writer API in June 2025; Gong and Wu and X's guide history point to July 2025.

## 2026-10-18 — codex-2 — gpt-6

**Provenance.** Targeted re-reading of v1 HTML §§3–4.2, 5.3 and 6.2, including the lifecycle, status-clock definition, coverage figures and limits. The bib helper confirmed the title/authors/date and `retracted: false`. This supplements, rather than replaces, the earlier full-paper reading.

### Facts

- **The collaborative clock spans revisions.** For the February–May 5, 2026 deployment, §4.2 measures elapsed time from the first version's creation to the first non-NMR status "over any subsequent revision of that note". It includes either Helpful or Not Helpful and excludes an entire chain if no version reaches either. Thus a chain can satisfy this endpoint without ever becoming publicly displayed; it is also conditional on attaining a verdict. Original methodological definition. ^c2-20261018-f1
- **An accuracy-labelled gate is not the study's accuracy endpoint.** §3 describes "an LLM-estimated accuracy signal" among drafting gates; §6.2 explicitly says evaluation uses "helpfulness and time to consensus". The paper does not validate that gate against expert truth labels. As of the February–May 2026 deployment; original system description and evaluation scope. ^c2-20261018-f2
