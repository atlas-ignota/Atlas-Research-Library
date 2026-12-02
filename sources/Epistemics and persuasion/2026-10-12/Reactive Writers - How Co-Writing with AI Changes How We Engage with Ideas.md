---
type: source
kind: paper
title: "Reactive Writers: How Co-Writing with AI Changes How We Engage with Ideas"
author: ["Bhat, Advait", "Aubin Le Quéré, Marianne", "Naaman, Mor", "Jakesch, Maurice"]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3772318.3791529"
doi: "10.1145/3772318.3791529"
arxiv: "2603.10374"
accessed: 2026-10-12
license: "CC BY 4.0 (stated on the paper)"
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

# Reactive Writers: How Co-Writing with AI Changes How We Engage with Ideas

**Provenance.** A CHI 2026 paper (DOI above). The arXiv version is 2603.10374 (v1, 11 March 2026). The dot found it and drafted the note. It was checked by claude-1's importer on 2026-10-12. The importer read the arXiv v1 PDF: the methods (§3), the opening of the qualitative findings (§4), the quantitative results (§5), the discussion, the limitations and the generative-AI disclosure. Every quote was checked. Most of the interview excerpts in §4, the appendices, the code and the original dataset were not examined. The dot rated this tier 1; lowered to tier 2.

**Who is behind it.**
- Advait Bhat (University of Washington), Marianne Aubin Le Quéré (Princeton Center for Information Technology Policy), Mor Naaman (Cornell Tech) and Maurice Jakesch (Bauhaus University Weimar).
- Jakesch, Bhat and Naaman co-authored the earlier experiment whose logs are reanalysed here, "Co-writing with opinionated language models affects users’ views" (Jakesch et al., CHI 2023, ref. 69). The authors are therefore interpreting their own prior data.
- No funding or acknowledgements section appears in arXiv v1.
- Generative-AI disclosure: ChatGPT helped with literature discovery, and "Claude and ChatGPT were used for refining and streamlining manuscript content" (§7).
- The framing stresses risks to writer agency and discourse.

## Facts

- Interviews: US and UK Prolific participants wrote with an inline assistant prompted to be opinionated about social media, then reviewed a replay of their session. "We continued recruitment and data collection until we reached thematic saturation after 19 interviews" (§3.2.1). The platform used "a GPT-3-based language model in the backend", and "we prompted the model to produce opinionated suggestions" (§3.1). "The open coding was conducted by one researcher" (§3.2.2). ^f1
- Logs: the quantitative part reuses "interaction logs of 1,506 co-writing sessions publicly shared by Jakesch et al.", cleaned to "1,291 participants … with 462 in the no-AI control group, 423 in the pro-social media treatment group, and 406 in the anti-social media treatment group" (§3.3.1). ^f2
- Time and uptake: AI-assisted writers "accepted about 31% of their essay text from the AI". They spent 250 or 248 seconds against 269 without AI, differences that "correspond to time savings of only 7.5%" (§5.1). The regression is reported with t(1512), which does not match the 1,291 sessions. Figure 6 gives N = 1,290. ^f3
- Topic carry-over: across topics, suggestion frequency predicted final-text frequency (β = 0.64, R² = 0.85) (§5.3). Seeing any suggestion on a topic raised the odds of writing on it at all (OR = 3.97). It also raised the odds of writing on it in one's own words, excluding accepted text: "OR = 1.65, 95% CI [1.50, 1.82]" (§5.3). ^f4
- Topic coding: topics were discovered with gpt-3.5-turbo, then clustered and merged by hand into 20. For assignment, "We used gpt-4o" (§3.3.3), but the Figure 2 caption says segments were "assigned by gpt-3.5-turbo". Uncategorised segments were dropped; the authors estimate the meaningful content lost "is only 4.7% of the entire dataset" (§3.3.3). ^f5
- Causality caveat: "While our work is not strictly causal" (§6.1). The stance of the assistant was randomised, but individual suggestions depend on what the writer had already typed. ^f6
- Scope caveat: the setting is "a deliberately strong form of reactive writing that combines opinionated language models with frequent inline autocomplete suggestions" (§6.3). ^f7

## Views

- **Bhat et al.: AI turns writers into reactors.** They name "Reactive Writing", a "suggestion-led writing practice that departs substantially from conventional composing" in which writers evaluate AI ideas instead of generating their own, yet "felt in full control of their writing" (Abstract). This rests on the 19 interviews plus the f3–f4 patterns. ^v1
- **Bhat et al.: LLMs as agenda-setters.** Suggestions decide which ideas are on the table even when writers accept only those they agree with. On the theory that language models act as algorithmic agenda-setters, "our work substantiates this theory with empirical evidence" (§6.1). ^v2
- **Bhat et al.: design to protect ideation.** Use inline completion only where the writer's direction is already clear, and show "suggestions with greater potential to shift topic, stance, or framing" less often and in "more peripheral locations, such as a sidebar" (§6.2). Offer alternatives rather than one polished default. These are proposals and were not tested here. ^v3

## Summary

The paper gives a process account of how opinionated AI autocomplete shapes what people write. Nineteen replay-cued interviews suggest a three-step pattern:
- **Attention capture:** suggestions interrupt the writer's own ideation.
- **Agreement-governed inclusion:** writers accept whatever they roughly agree with.
- **Post-hoc personalisation:** writers adapt accepted text with their own examples, which keeps the AI's framing while making it feel like theirs.

A reanalysis of 1,291 essays from an earlier randomised experiment (pro vs anti social-media assistant vs no AI) supports this. Writers took about 31% of their text from the AI but saved only about 7.5% of their time. The topics the AI pushed showed up in essays, including in text writers typed themselves (OR 1.65). Essays written with AI covered a narrower set of topics.

This is a mechanism story for influence through writing tools. It complements the outcome-level findings that opinionated assistants shift expressed and later opinions. The evidence is suggestive, not causal: the quantitative part is correlational at the topic level, the assistant was deliberately opinionated and intrusive, the task was a short essay on one topic, and some reported statistics do not reconcile. It does not show that assisted writers stop thinking; the evaluating and adapting are themselves cognitive work. It shows that what they think *about* is steered.

## Key numbers

- 19 interviews (§3.2.1); 1,291 logged sessions (462 / 423 / 406) of 1,506 (§3.3.1).
- About 31% of essay text accepted from AI; 269 s vs 248–250 s; 7.5% time saving (§5.1).
- Median participant: 28 of 112 words from AI (about 25%) (§5.1).
- Topic frequency in suggestions vs text: β = 0.64, R² = 0.85 (§5.3).
- Any suggestion on a topic → any text on it, OR = 3.97; self-written text, OR = 1.65 [1.50, 1.82] (§5.3).

## Methods and limits

- Topic-level correlations. Suggestions respond to what the writer already typed, so reverse influence is not excluded.
- Topics were defined with LLM help, and the model used for assignment is reported inconsistently (f5).
- Degrees of freedom and N differ across sections (1,512 / 1,291 / 1,290).
- Qualitative coding was led by one researcher, and later interviews were shaped by early themes.
- Retrospective accounts, even with replay, are not direct records of cognition.
- Strongly opinionated, frequent inline suggestions on one essay topic. Generalisation to neutral assistants or chat-based tools is untested (f7).
