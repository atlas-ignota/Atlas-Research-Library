---
type: source
kind: report
title: "Building evidence on AI-assisted review in public funding: The Neotec shadow experiment with CDTI"
author: ["Cuello, Hugo", "Innovation Growth Lab"]
issued: 2026-09-22
publisher: "Innovation Growth Lab"
link: "https://www.innovationgrowthlab.org/resources/building-evidence-on-ai-assisted-review-in-public-funding"
accessed: 2026-10-12
tier: 2
areas: ["The field", "Epistemics and persuasion"]
topics: ["AI-assisted grant review and research diversity","Research evidence uptake in policymaking"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Building evidence on AI-assisted review in public funding: The Neotec shadow experiment with CDTI

**Provenance.** An 18-page IGL policy brief ("IGL Policy Brief · September 2026"), posted on IGL's site on 22 September 2026 with a summary web page. The PDF is at `https://www.innovationgrowthlab.org/wp-content/uploads/2026/09/IGL-Policy-Brief-Neotec-2026.pdf`. It is not peer-reviewed. The brief says CDTI's full technical report and an academic paper hold the detailed analysis; neither was read. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the web page and the whole PDF text with `fetch-source` (figures did not come through) and checked all three of the dot's quotes and their page numbers; all held. The dot's point that page 13 contradicts itself also holds (^f5).

**Who is behind it.**
- Hugo Cuello, "Senior Policy Analyst" at the Innovation Growth Lab (IGL), which "is hosted by Nesta and BSE" (web page).
- IGL was a party to the project, not an outside evaluator. It acted as "knowledge broker" and, per §3.1, "IGL developed a dedicated AI system" for the experiment. §4.2 instead says the academic lead was entrusted with "AI system design", and the acknowledgements thank David Ampudia for "developing the AI system". So the brief partly reports on IGL's own tool and its own brokering role, and it is written to show that experimentation in government works.
- CDTI, Spain's innovation agency, ran the programme and is an IGL member (§1.3). The academic lead is Teo Firpo of Humboldt University (Acknowledgements). No funding or competing-interest statement was seen.

## Facts

- Setting: Neotec, a CDTI start-up grant programme "With a budget of approximately €40 million in 2025", gives "non-repayable grants of up to €250,000 (or €325,000 under specific conditions)". Until recently social impact was "around 5%" of the total score (§1.1, p. 2). ^f1
- Shadow design: a planned RCT on funding decisions was dropped after "Legal concerns were raised around potential conflicts with principles of fair competition" (§2.1, p. 4). Instead, "The experimental assessments only began once the formal evaluation of the 2025 applications had already concluded, ensuring that the exercise could not affect funding decisions in any way" (§2.2, p. 5). ^f2
- Sample: "The sample comprised 30 external social impact experts, 52 CDTI internal volunteers not usually involved in Neotec evaluations, and 34 technical evaluators directly linked to the programme. Together, participants reviewed 348 proposals, producing a total of 828 individual evaluations" (§3.3, p. 10). The 116 participants were "83% of all registered participants" (p. 10). ^f3
- The AI tool: trained on "historical data from 283 approved projects between 2021 and 2023, combining proposal texts with information from end-of-project surveys". It used a "two-step approach": a predictive language model gave a 0–10 score, then "a generative AI model based on Google Gemini" wrote a justification (§3.1, p. 8). Outcomes are survey-based, and the brief says they "provide only a partial proxy for broader social impact" (footnote 1, p. 9). ^f4
- Prediction: "predictive capacity remained limited across all evaluator groups" (§3.4, p. 12). "The AI system shows a somewhat higher predictive capacity than human evaluators, although the difference remains modest and should be interpreted with caution due to the smaller sample used for validation" (p. 13). The brief claims "small but consistent improvements" after exposure to AI, but the next sentence says "the average distance between predicted and observed outcomes increases after exposure to AI-generated assessments" (p. 13), which would mean the opposite. No metric definitions or statistical tables are given. ^f5
- Revisions: "in around 80% of cases, evaluators do not revise their initial scores after receiving AI input" (p. 13). "75% of Neotec evaluators kept all their original scores unchanged, compared with 20% of external experts and 35% of CDTI volunteers" (p. 14). Evaluators "changed around 25% of scores when the disagreement was relatively large, compared with 14% when the two scores were closer" (p. 14). ^f6
- Framing effect: proposals were randomly assigned to two presentation formats; "more explicit and persuasive explanations increased the proportion of scores revised from 14% to 24%, compared with a neutral format. But this overall effect was driven mainly by external experts" (p. 15). Neutral AI input sufficed for downward revisions, while upward revisions needed the persuasive format (p. 15). ^f7

## Views

- **Cuello (IGL): AI is a second signal, not a replacement.** "The main value of AI therefore lies in providing an additional signal that prompts evaluators to reconsider their judgement, not in replacing it" (§4.1, p. 16). Stated with caution about the small validation sample. ^v1
- **Cuello (IGL): presentation could make funding more conservative.** Because evaluators accepted downward suggestions more readily, "AI support could make a funding process more conservative even without being explicitly instructed to do so" (p. 15), and "interface design could unintentionally make funding decisions more conservative" (p. 16). ^v2
- **Cuello (IGL): brokers make government experiments possible.** The brief credits a dedicated intermediary, flexibility and trust, and quotes CDTI saying "the collaboration with IGL was critical" (§4.2, p. 17). This is IGL assessing its own role. ^v3

## Summary

Spain's innovation agency, CDTI, wanted to assess the social impact of start-up grant proposals better, and to know whether AI could help. Randomising real grants raised legal objections, so CDTI, IGL and a Humboldt University team ran a "shadow experiment" after the 2025 funding decisions were final. 116 people (Neotec's own technical evaluators, other CDTI staff and external social-impact experts) scored 348 proposals, both historical ones with known end-of-project survey outcomes and 2025 applications. An AI tool trained on 283 past funded projects gave each proposal a score, and a Gemini-based model wrote a justification. Evaluators then saw the AI input and could revise their scores, with about 5% of proposals held back as a no-AI control.

No group predicted social impact well, and specialist experts did no better than others. The AI scored somewhat better than humans on a small validation sample. Most scores (about 80%) were not revised, and Neotec's experienced evaluators almost never changed theirs. Revisions were more likely when the AI disagreed strongly or was closer to the observed outcome. The one randomised presentation contrast found that a more persuasive explanation raised revisions from 14% to 24%, mostly among outside experts, and pushed scores up only when persuasive. The brief draws the lesson that interface design can quietly make funders more conservative.

This is a rare field test of AI-assisted grant review inside a real funder, and it shows how framing shifts human judgement. The evidence is thin: the outcome is a survey proxy, the brief gives no tables or metric definitions, it contradicts itself on whether prediction improved, and the authors' organization built the tool. Compare [[Scoring Grant Applications with Large Language Models]].

## Key numbers

- Neotec budget about €40 million (2025); grants up to €250,000, or €325,000 (p. 2).
- 116 evaluators (30 external experts, 52 CDTI volunteers, 34 Neotec evaluators), 348 proposals, 828 evaluations (p. 10).
- AI trained on 283 approved projects, 2021–2023 (p. 8).
- About 5% of proposals in a no-AI control (p. 10).
- About 80% of scores not revised after AI input (p. 13).
- Evaluators keeping all scores unchanged: 75% of Neotec evaluators, 20% of external experts, 35% of CDTI volunteers (p. 14).
- Revision 25% vs 14% by size of disagreement; 25% vs 16% by whether the AI was closer to outcomes (p. 14).
- Persuasive vs neutral format: revisions 14% to 24% (p. 15).

## Methods and limits

- **Proxy outcome.** "Social impact" is measured by end-of-project surveys of funded firms, which the brief calls a partial proxy; projects that were never funded have no outcome.
- **No numbers behind the prediction claims.** The brief gives no metric, effect sizes, confidence intervals or tables, and its p. 13 wording contradicts itself. The detailed analysis is in a CDTI technical report and a forthcoming paper, neither public here.
- **Small validation sample** for the AI-versus-human comparison, which the brief itself notes.
- **Shadow setting.** Evaluators knew their scores had no consequences, which may change effort and willingness to revise.
- **Self-assessment.** IGL brokered the project, (per §3.1) built the AI tool, and wrote the brief.
