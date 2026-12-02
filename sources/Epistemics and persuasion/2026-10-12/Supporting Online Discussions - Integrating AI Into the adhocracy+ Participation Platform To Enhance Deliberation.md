---
type: source
kind: paper
title: "Supporting Online Discussions: Integrating AI Into the adhocracy+ Participation Platform To Enhance Deliberation"
author: ["Behrendt, Maike", "Wagner, Stefan Sylvius", "Warne, Mira", "Peters, Jana Leonie", "Ziegele, Marc", "Harmeling, Stefan"]
issued: 2025
publisher: "Proceedings of the Fourth Workshop on Bridging Human-Computer Interaction and Natural Language Processing (HCI+NLP)"
link: "http://dx.doi.org/10.18653/v1/2025.hcinlp-1.2"
doi: "10.18653/v1/2025.hcinlp-1.2"
arxiv: "2409.07780"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Collective epistemics interventions", "AI-supported online deliberation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Supporting Online Discussions: Integrating AI Into the adhocracy+ Participation Platform To Enhance Deliberation

**Provenance.** A workshop paper in the ACL Anthology, pages 7–16, dated "November 9, 2025" on its first page. An arXiv version exists (2409.07780, first posted 12 September 2024; v2 of 24 October 2025 was checked for funding and sample size only). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full published PDF (https://aclanthology.org/2025.hcinlp-1.2.pdf) and checked every quote. Page numbers are the proceedings'. The platform code (github.com/mabehrendt/discuss2.0) and data were not examined.

**Who is behind it.**
- Maike Behrendt, Stefan Sylvius Wagner, Mira Warne, Jana Leonie Peters and Marc Ziegele (Heinrich Heine University Düsseldorf) and Stefan Harmeling (TU Dortmund). Computer scientists and communication researchers working on deliberation technology.
- They evaluate tools they built: the AQuA deliberative-quality score (Behrendt et al. 2024) and the stance-detection approach (Wagner et al. 2025).
- Neither the published paper nor arXiv v2 contains a funding, acknowledgement or competing-interest statement.

## Facts

- Sample and setting: a field experiment in a three-wave panel survey in July 2024 with "N = 1,356 participants" recruited through the panel provider Bilendi. They "joined a simulated citizens' assembly with a 10-day online discussion phase" on two topics, active euthanasia and alcohol sales restrictions (§5.2.1, p. 11). ^f1
- Arms: per topic, AI-selected opposing-comment recommendations, random comment recommendations, AI-ranked "top comments", randomly chosen "top comments", and a no-module control (§5.2.1, p. 12). The AI components are German BERT classifiers, not generative models (§3). ^f2
- Comment recommendation increased participation, but AI selection added nothing over random: participants wrote "approximately three to four more comments per user compared to the control group. Again, it was inconsequential whether the recommended comment was suggested randomly or AI-based" (§5.2.2, p. 13). Table 4 gives 12.71 (AI), 12.98 (random) and 9.16 (control) comments per user. ^f3
- On perceptions, "especially participants in the AI-supported Comment Recommendation Module reported a significantly higher satisfaction with the discussion and higher perception of the deliberative dimension of diversity compared to the control group" (p. 13). In Table 4's post-hoc letters, the random arm does not differ significantly from either the AI arm or control on these two measures. ^f4
- Highlighting module: "no significant differences were observed between the groups in terms of satisfaction with the discussion, civility, or rationality" (§5.2.2, p. 14). ^f5
- Objective quality unfinished: "content analyses are currently being conducted" (p. 14). ^f6
- Statistics: post-hoc tests with strict multiple-testing corrections. Planned contrasts favouring AI over random reach significance, but "planned contrasts require more specific a priori hypotheses, which could not be formulated within the scope of this exploratory paper" (§7 Limitations, p. 15). ^f7

## Views

- **Behrendt et al.: promising, but the AI is not yet better than chance.** "Certainly it remains an open task to improve the AI to a level, where people perceive its selection performance as far superior than random selection" (Conclusion, p. 14). They note "indications that both modules had a positive influence on the discussions, albeit independently of whether AI was involved or not" (p. 14). ^v1
- **The authors: field realism over control.** They acknowledge "The effects we observed were predominantly very small", which they attribute to field-study noise, while claiming "high external validity" (§7, p. 15). The assembly was simulated and participants were a paid panel, which limits that claim. ^v2

## Summary

The authors add two modules to adhocracy+, an open-source German participation platform. One recommends a comment from someone with the opposite stance and invites a reply. The other promotes the three comments with the highest automated deliberative-quality score as "top comments". Crucially, each module was tested against a version that does the same thing at random, as well as against a plain control.

Recommending comments to reply to raised participation by roughly 40% (about 13 against 9 comments per user) and improved perceived reciprocity, whether the comment was chosen by AI or at random. Highlighting top comments had no measurable effect on participation or perceived quality, again whether AI or random. Perceived autonomy was not harmed by either module. Content analysis of the actual discussions was still under way at publication.

The design lesson matters more than the specific tools: an interface nudge did the work, and the AI component added little measurable value. Studies that compare an AI-enhanced platform only with a bare one can credit the AI for effects of the interface. This bears on the broader case for AI-facilitated deliberation in [[AI Should Facilitate Democratic Deliberation at Scale]] (which cites this study) and on [[Can AI Mediation Improve Democratic Deliberation]]. It does not test modern LLM mediation.

## Key numbers

- N = 1,356; mean age 52; 47% female; July 2024; 10-day discussion; 2 topics × 5 conditions (§5.2.1, p. 11–12).
- Comments per user: AI recommendation 12.71, random 12.98, control 9.16 (Table 4, p. 13).
- Highlight module: comments per user 9.40 (AI), 9.58 (random), 9.16 (control), not significant (Table 5, p. 14).
- Stance model accuracy 73.81, F1 74.26 on X-Stance (§5.1, p. 11).

## Methods and limits

- Table 5 repeats Table 4's per-arm sample sizes (289, 276, 262, summing to 827) while its footnote gives n = 791. The footnote is consistent with the total: 827 + 791 − 262 (a shared control group) = 1,356. So the Table 5 arm headers appear to be copied in error; the two highlight arms should sum to 529. Treat the per-arm n in Table 5 as unreliable.
- The text calls the stance model "uncased" (with an uncased model link), but Table 1 labels it "Cased"; the AQuA base is called "uncased" but linked to a cased multilingual model.
- Outcomes are self-reported perceptions plus comment counts; the unit of randomisation and clustering within discussion groups are not described, so p-values may be optimistic.
- German only, two topics, a simulated (non-binding) assembly, and a paid online panel.
