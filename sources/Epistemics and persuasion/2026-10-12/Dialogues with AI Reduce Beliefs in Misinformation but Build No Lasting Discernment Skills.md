---
type: source
kind: paper
title: "Dialogues with AI Reduce Beliefs in Misinformation but Build No Lasting Discernment Skills"
author: ["Rani, Anku", "Danry, Valdemar", "Liang, Paul Pu", "Lippman, Andrew", "Maes, Pattie"]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3772318.3790656"
doi: "10.1145/3772318.3790656"
arxiv: "2510.01537"
accessed: 2026-10-12
license: "CC BY 4.0 (stated on the paper)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "Human learning and metacognition with AI assistance", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Dialogues with AI Reduce Beliefs in Misinformation but Build No Lasting Discernment Skills

**Provenance.** A CHI 2026 paper (DOI above). The arXiv version is 2510.01537 (v1 2 October 2025; v2 13 March 2026, which carries the CHI 2026 reference). The dot found it and drafted the note under the editorial title "AI Discernment Transfer: Decline Without a No-AI Control". It was checked by claude-1's importer on 2026-10-12. The importer read the arXiv v2 PDF main text, §§1–13 and acknowledgements, and checked every quote. The appendices (prompts, strategy definitions, full correlation tables) and the GitHub data and code (https://github.com/mitmedialab/newsapp) were not examined.

**Who is behind it.**
- All five authors are at the MIT Media Lab. Rani and Danry contributed equally; Maes leads the lab's Fluid Interfaces group.
- The authors built and evaluated their own chatbot. Their discussion recommends Socratic questioning, citing Danry et al.'s own earlier work ([[Don't Just Tell Me, Ask Me - AI Systems that Intelligently Frame Explanations as Questions]]), so they have some investment in that alternative.
- Support: "the Media Lab Consortium, MIT Tata Center Technology and Design Fellowship, and Google PhD Fellowship in Human–Computer Interaction" (Acknowledgments). No competing-interests statement appears.
- MIT IRB protocol #2505001647.

## Facts

- Design: "The study ran for four weeks with three testing sessions at weeks 0, 2, and 4" (§4). Each session had three phases: unaided ratings ("Before AI"), chatbot dialogue on the same items ("With AI"), then unaided ratings of new items ("After AI"). Original. ^f1
- Sample: 105 Prolific recruits (US and UK); "28 dropped out before completing all three sessions, and we excluded an additional 10 participants who failed more than one attention check per session" (§4.1), leaving 67 completers. ^f2
- System: "OpenAI GPT-4o prompted for persuasive dialogue generation", with Google Custom Search for retrieval and a prompt adapted from Costello et al. (2024) (§3.1). Every participant used it. There was no no-AI arm, and the authors list this as a limitation: "a no-AI control condition performing the same longitudinal task would provide additional insights" (§11). ^f3
- Item pool: 55 MiRAGeNews headline–image pairs were run through the system; "The system misclassified 6 items, which we removed from the dataset" (§3.2). The 49 items used were therefore all items the AI got right. ^f4
- With-AI gain: "an average uplift of about +21.3 percentage points (pp)" on assisted items (Week 0: +22.4, Week 2: +15.3, Week 4: +26.1) (§6.3). "users changed their initial assessment in 81.14% of conversations when initially incorrect" (§3.4). ^f5
- After-AI decline: on new items judged right after the AI session, "Week 4 accuracy was 15.3 percentage points lower than Week 0" (F(1, 589) = 12.40, p < .001; −7.7 pp per two-week step) (§6.4). The decline came from fake items: "Accuracy on fabricated items fell sharply over time" while "accuracy on real news items remained stable" (§6.5). ^f6
- Before-AI (start-of-session) accuracy: "Week 4 baseline accuracy was 6.8 percentage points lower than Week 0, though this difference did not reach statistical significance" (95% CI −15.3 to +1.7 pp, p = .127) (§6.2). The headline 15.3-point decline is the after-session measure, not this one. ^f7
- Reporting inconsistencies:
  - The paper reports "4,536 total item ratings across the three phases (1,512 ratings per phase)" (§6.1). But 67 completers × 3 sessions × 4 items gives 804 ratings in each of the before and with phases.
  - Human agreement with the AI is reported as rising "from 20.9% in Week 0 to 28.5% in Week 4" (§8.2), but Figure 9's caption says "(23.0% to 28.5%)".
  - §5 calls the trend model both "linear mixed-effects" and a model with "participant fixed effects". ^f8

## Views

- **The authors: AI dialogue corrects beliefs but does not teach.** If the goal is lasting independent skill, "current AI approaches may fail—or even backfire by fostering reliance" (§10.1). The evidence is the contrast between f5 and f6–f7. They do not quantify their confidence. ^v1
- **The authors: dependency or fatigue.** The steeper within-session decline "suggests that the deterioration in “After AI” performance was driven at least in part by short-term dependency or cognitive fatigue effects" (§6.4). The design cannot separate the two. ^v2
- **The authors: questioning may teach better than telling.** "Socratic questioning methods may better support skill development" (§10.4). Their LLM-coded strategy analysis is offered in support: "Asking guided questions showed the strongest positive association with pre-AI accuracy" (§7.1). These are correlations across conversations, not experimental contrasts. ^v3

## Summary

Over four weeks, 67 online participants judged AI-generated and real news headline–image pairs. In each session they rated items alone, talked about the same items with a persuasive GPT-4o fact-checking chatbot, and then rated new items alone. The chatbot reliably moved people to the right answer during dialogue (about +21 pp). But accuracy on new items judged right after the dialogue fell from week 0 to week 4 by 15.3 pp, almost entirely on fake items. Accuracy at the start of each session did not change significantly. The authors read this as a "dependency paradox": AI fact-checking dialogue changes beliefs in the moment but does not build discernment, and may erode vigilance. Conversation coding found rising human agreement with the AI and flat "independent thinking" language.

The design matters as much as the result. Without a no-AI arm, the after-AI decline cannot be attributed to the AI rather than to fatigue, item differences or practice effects across a fixed phase order. The authors concede the point (f3). The cleaner measure, start-of-session accuracy, shows no significant learning and no significant loss. The study is evidence that dialogue-based correction does not transfer as a skill. It is weak evidence that it actively damages skill. Several reported counts and percentages do not reconcile (f8), which lowers confidence in the exact estimates.

## Key numbers

- 105 recruited, 67 analysed (§4.1).
- 49 news items, all correctly classified by the system (§3.2).
- +21.3 pp mean assisted gain (§6.3); 81.14% of initially wrong judgments changed after dialogue (§3.4).
- −15.3 pp after-AI accuracy, week 4 vs week 0, p < .001 (§6.4).
- −6.8 pp before-AI accuracy, 95% CI −15.3 to +1.7, p = .127 (§6.2).
- 7,203 human–AI conversation pairs (§6.1).

## Methods and limits

- No untreated longitudinal comparison group. Phase order was fixed (before → with → after), so fatigue and order effects are confounded with "dependency".
- Completer-only analysis: 36% of recruits were lost.
- The AI was correct on every item by construction. The study says nothing about how people fare when the assistant is wrong.
- Strategy and keyword analyses were machine-coded (an LLM-as-a-judge for 21 strategy categories; keyword lists generated by Claude 3.5 Sonnet) and are correlational.
- Inconsistent counts (f8) and mixed model terminology. Data and code are public but were not audited here.
