---
type: topic
title: "Measuring online deliberation quality"
areas: ["Epistemics and persuasion"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Measuring online deliberation quality

**Scope.** Definitions, literature coverage, comment and group quality measures, participation and normative standards. Tests of particular facilitators and interfaces remain in [[AI-supported online deliberation]].

## Overview

- **Friess et al. review literature gathered before ChatGPT.** The review date is distinct from its December2025 publication. [Friess review f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Deliberation%20-%20Normative%20Ideals%20Research%20Review.md)
- **AQuA measures perceived deliberativeness of comments.** Its threshold was selected on the same constructiveness dataset used for the quoted score. [AQuA f1](../sources/Epistemics%20and%20persuasion/2026-10-12/AQuA%20-%20Measuring%20Perceived%20Deliberative%20Quality.md)
- **The Deliberative Reason Index measures a group relation.** It does not measure outcome accuracy. [DRI f1](../sources/Epistemics%20and%20persuasion/2026-10-12/How%20Deliberation%20Happens%20-%20Enabling%20Deliberative%20Reason.md)

- **Goyal and colleagues measure opinion reshuffling at the item level.** Lower treatment rank correlations on 69/71 and 41/44 items do not themselves demonstrate participant persuasion rates or more accurate decisions. [Goyal 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-15/Beyond%20Polarization%20-%20Opinion%20Mixing%20Is%20Not%20Epistemic%20Improvement.md)

## Facts

**What "good deliberation" means: reviews, maps and normative arguments**

| Fact | Sources | How well established |
|---|---|---|
| **The deliberation review predates ChatGPT.** Friess, Weinmann and Warné identified works in "June and July 2022", although the review was published in December 2025. Rationality was the most studied norm, with "rationality (115 articles)". | [Friess review f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Deliberation%20-%20Normative%20Ideals%20Research%20Review.md) | Peer-reviewed review (JDD 2025); Google Scholar plus snowballing, English and German, grey literature included; counts for other norms not in the note |
| **Much AI-and-democracy writing does not define democracy.** The search was "updated in January 2026" and covers work through 2025. Under permissive coding, 27 of 57 papers, "nearly half of the corpus (47%)", give no definition. | [Wiewiura f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20Democracy%20-%20Mapping%20Notions%20Debates%20and%20Challenges.md) | Peer-reviewed PRISMA-ScR scoping review (Philosophy & Technology 2026); titles, abstracts and keywords only; describes the selected corpus |
| **A separate field map finds little outcome evidence.** Carnegie draws on interviews and desk research, with no count or method given. It reports "limited documentation of the concrete impacts of these tools on democratic metrics beyond the setting of a small-scale experiment" for platforms such as Pol.is and Remesh. It also misnames the organisation behind the Sudan dialogues (f4). | [Carnegie f1, f3, f4](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Democracy%20-%20Mapping%20the%20Intersections.md) | Qualitative think-tank map (January 2026), tier 3; a different work from Wiewiura et al. |
| **The field's research agenda has four families.** It is organised around "collective dialogue systems, bridging systems, community moderation, and proof-of-humanity systems", from an expert convening "on April 3, 2024". | [Public squares f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md) | Peer-reviewed position and review paper (Collective Intelligence 2026; arXiv December 2024); 27 authors including builders; Jigsaw funded publication; not an effect synthesis |
| **AI in online discussion: an ethical argument.** Carstens and Friess offer "a normative argument for a sociotechnical frame", with "limited suggestions on concrete technical steps". | [Carstens f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20Within%20Online%20Discussions%20-%20Rational%20Civil%20Privileged.md) | Peer-reviewed (Minds and Machines 2024); conceptual; measures no harm |
| **The facilitation case is normative and bounds its own evidence.** "Our position is normative". The evidence shows components "can work in carefully designed settings, not that they already do so reliably across deployments". The authors call their four principles "both necessary and sufficient", by argument only. | [Facilitate f1, f2, f3](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md) | ICML 2026 position paper; selective review leaning on the authors' own working papers |
| **Answerability as a standard.** Roy defines it as being available to "explain, defend, correct, and repair" consequential speech. His proposed process makes corrections "binding" on regenerated downstream artifacts. | [Roy f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%20stands%20behind%20the%20words.md) | Practitioner essay (Bulletin of the Atomic Scientists, September 2026); the author leads organisations building this architecture |

**Measuring deliberative quality**

| Fact | Sources | How well established |
|---|---|---|
| **AQuA scores single comments by perceived deliberativeness.** It combines twenty adapter indices, weighted by their correlation with non-experts' "perceived deliberativeness". On the SOCC constructiveness data it reached an "F1 score of 81.73", with a threshold of 2.3 chosen on the same dataset. | [AQuA f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/AQuA%20-%20Measuring%20Perceived%20Deliberative%20Quality.md) | Authors evaluating their own metric (DELITE 2024); a threshold tuned on the test data inflates out-of-sample performance |
| **The Deliberative Reason Index is a group property.** The authors "measure it is a group-level relational property", not outcome accuracy. The analysis covers "19 cases involving 387 survey respondents among 722" deliberators. | [DRI f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/How%20Deliberation%20Happens%20-%20Enabling%20Deliberative%20Reason.md) | APSR 2023, tier 1; varied Western forums; observational comparison of designs; supplement unchecked |
| **Transcripts can separate speaking from prevailing.** Kim coded "9,810 speeches by 664 participants nested in" 116 groups, using dictionary and machine-learning coding. | [Kim f1](../sources/Epistemics%20and%20persuasion/2026-10-12/Do%20the%20More%20Advantaged%20Dominate%20Deliberation.md) | JDD 2025; single author; observational |
| **The nudge studies score balance, not truth.** An opinion counts as constructive when "the opinion is two-sided when multiple perspectives" are presented. | [Multimodal f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Enhancing%20Deliberativeness%20-%20Multimodal%20Reflection%20Nudges.md) | A coding choice |
| **LLM scoring of evidence-oriented rhetoric validates against human labels.** The score averages standardised LLM and embedding scores. On 592 human-annotated parliamentary segments it reached AUC 0.825, against 0.791 for the earlier embedding method. | [Epistemic orientation f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Epistemic%20Orientation%20in%20Parliamentary%20Discourse%20-%20Measurement%20and%20Association.md) | arXiv preprint (2026); measures rhetoric, not whether claims are true; links to institutions are observational |

### Deliberative capacity and measurement frameworks

- **Chwalisz et al. (2026-07-09).** The paper proposes seven capacities—self-reflection, reasoning, dialogue, vulnerability, collaboration, imagination and facilitation—and calls them "not exhaustive" or cleanly separable (Section 3, p. 20; July 2026; original framework). [Chwalisz et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Deliberative%20Muscles%20%26%20AI%20How%20Can%20DelibTech%20Strengthen%20Citizens%E2%80%99%20Capacities%20to%20Deliberate.md)

- **Reber et al. (2025).** Equal participation and consideration require more than "equal speaking time", because participants may need different time to express themselves (Section 3.3.1, physical p.11; original normative distinction). [Reber et al. 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/New%20Conditions%20for%20Philosophers%20to%20Catch%20the%20Wave%20of%20Citizen%20Deliberation%20in%20the%20Age%20of%20Arti.md)

- **McKinney et al. (2025-06-17).** An empirical framework for assessing AI’s impact across the dimensions is proposed as a possible next step. The paper does not present a validated measurement instrument or an experiment showing which dimension AI improves. "empirical evaluation framework" (§ 4.1, next-steps paragraph). As of 2025-06-17; original source. [McKinney et al. 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Five%20Dimensions%20of%20Scaling%20Democratic%20Deliberation%20With%20and%20Beyond%20AI.md)

### Opinion movement and epistemic outcomes

- Goyal and colleagues' January 2026 study reports lower treatment rank correlations on 69/71 and 41/44 items; these are item-level reshuffling results, not participant persuasion rates or demonstrated decision accuracy. [Goyal 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-15/Beyond%20Polarization%20-%20Opinion%20Mixing%20Is%20Not%20Epistemic%20Improvement.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Enríquez, Pei, Pentland | "AI systems designed to maximize user satisfaction will undermine deliberative goals". AI that discovers consensus among human positions augments deliberation, while AI that generates consensus statements "risks substituting for it". | Platform builders; position paper | [Facilitate v2, v3](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md) |
| Goldberg et al. (digital public squares) | They propose modular dialogue infrastructure, human-supported moderation, bridging incentives and private credentials. Agreement, civility and engagement do not establish trust, legitimate participation or accuracy, and bridging can suppress dissent. | Broad builder-and-scholar agenda; strong map, weak on ranking returns | [Public squares v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md) |
| Roy | Factual accuracy does not make representation legitimate: one person adopting thousands of comments does not create thousands of citizens. He wants identity requirements to depend on role, with protected intermediaries. | Practitioner; builds the architecture he proposes | [Roy v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%20stands%20behind%20the%20words.md) |
| Friess, Weinmann, Warné; Carstens and Friess | Pay more attention to equality and reciprocity. Before deploying discussion tools, examine how they interact with social hierarchies. | Peer-reviewed norm experts; same group that builds tools | [Friess review v1](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Deliberation%20-%20Normative%20Ideals%20Research%20Review.md), [Carstens v1](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20Within%20Online%20Discussions%20-%20Rational%20Civil%20Privileged.md) |
| Niemeyer, Veri, Dryzek, Bächtiger; Kim; Herne, Grönlund, Söderlund | Niemeyer et al.: well-designed group building activates citizens' reasoning and moderates complexity. Kim: expressive advantage is distinct from opinion domination (Kim v1). Herne et al.: no support for reduced confirmation bias at their event (Herne v1). | Deliberation scholars studying deliberation without AI; APSR and JDD; observational or uncontrolled | [DRI v1](../sources/Epistemics%20and%20persuasion/2026-10-12/How%20Deliberation%20Happens%20-%20Enabling%20Deliberative%20Reason.md); Kim and Herne linked in Facts |

## Contradictions

Different populations, methods and endpoints are retained with their sources; they do not supply interchangeable rates.

## Key numbers

Numbers remain attached to the relevant study and denominator in Facts.

## Open questions

- Organizer questions:
  - Does any LLM feature (reply recommendations, summaries, rewrites, synthesis) beat a non-AI or random version of the same feature on a validated measure? adhocracy+ found that BERT-based selection did not.
  - Does the AI penalty survive experience? Does saying that AI is in use change who signs up and who stays in a real deliberation?
  - Do AI participants and representatives homogenise views or crowd out minorities in larger, live groups? What defaults would get users to correct their agents?
  - Does perceived deliberativeness (AQuA) track group-level reasoning (the DRI), or the accuracy of what a group concludes?
  - What did the Discursive Integration user studies and CAIF's roughly 300-participant comparison find?
  - Does organised deliberation reduce confirmation bias when there is a control group and reading is observed?

## Gaps

The source-specific assumptions, samples and observation windows remain attached to the transferred claims. This organizing pass read source notes rather than independently re-verifying primary documents. See [[AI-supported online deliberation]] for adjacent evidence and questions.

## Sources

- [AI and Deliberation: Normative Ideals in the Light of Current AI Research - A Review](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Deliberation%20-%20Normative%20Ideals%20Research%20Review.md) · tier 1 · paper · 2025-12-04
- [AI and Democracy: Mapping Notions, Debates and Challenges](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20Democracy%20-%20Mapping%20Notions%20Debates%20and%20Challenges.md) · tier 1 · paper · 2026-08-21
- [AI and the future of digital public squares](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md) · tier 1 · paper · 2026-04
- [AI Within Online Discussions: Rational, Civil, Privileged?](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20Within%20Online%20Discussions%20-%20Rational%20Civil%20Privileged.md) · tier 1 · paper · 2024-05-04
- [AQuA -- Combining Experts' and Non-Experts' Views To Assess Deliberation Quality in Online Discussions Using LLMs](../sources/Epistemics%20and%20persuasion/2026-10-12/AQuA%20-%20Measuring%20Perceived%20Deliberative%20Quality.md) · tier 1 · paper · 2024-04-03
- [Deliberative Muscles & AI: How Can DelibTech Strengthen Citizens’ Capacities to Deliberate?](../sources/Epistemics%20and%20persuasion/2026-10-14/Deliberative%20Muscles%20%26%20AI%20How%20Can%20DelibTech%20Strengthen%20Citizens%E2%80%99%20Capacities%20to%20Deliberate.md) · tier 1 · report · 2026-07-09
- [Do the More Advantaged Dominate Deliberation? Using Transcripts for Identifying Relationship Between Social Advantage and Deliberation](../sources/Epistemics%20and%20persuasion/2026-10-12/Do%20the%20More%20Advantaged%20Dominate%20Deliberation.md) · tier 1 · paper · 2025-08-21
- [How Deliberation Happens: Enabling Deliberative Reason](../sources/Epistemics%20and%20persuasion/2026-10-12/How%20Deliberation%20Happens%20-%20Enabling%20Deliberative%20Reason.md) · tier 1 · paper · 2023-03-09
- [AI Should Facilitate Democratic Deliberation at Scale](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md) · tier 2 · paper · 2026-09-17
- [Beyond Polarization: Opinion Mixing and Social Influence in Deliberation](../sources/Epistemics%20and%20persuasion/2026-10-15/Beyond%20Polarization%20-%20Opinion%20Mixing%20Is%20Not%20Epistemic%20Improvement.md) · tier 2 · paper · 2026
- [Enhancing Deliberativeness: Evaluating the Impact of Multimodal Reflection Nudges](../sources/Epistemics%20and%20persuasion/2026-10-12/Enhancing%20Deliberativeness%20-%20Multimodal%20Reflection%20Nudges.md) · tier 2 · paper · 2025-04-25
- [Epistemic orientation in parliamentary discourse is associated with deliberative democracy](../sources/Epistemics%20and%20persuasion/2026-10-12/Epistemic%20Orientation%20in%20Parliamentary%20Discourse%20-%20Measurement%20and%20Association.md) · tier 2 · paper · 2026-04-21
- [Five Dimensions of Scaling Democratic Deliberation: With and Beyond AI](../sources/Epistemics%20and%20persuasion/2026-10-14/Five%20Dimensions%20of%20Scaling%20Democratic%20Deliberation%20With%20and%20Beyond%20AI.md) · tier 2 · report · 2025-06-17
- [New Conditions for Philosophers to Catch the Wave of Citizen Deliberation in the Age of Artificial Intelligence](../sources/Epistemics%20and%20persuasion/2026-10-14/New%20Conditions%20for%20Philosophers%20to%20Catch%20the%20Wave%20of%20Citizen%20Deliberation%20in%20the%20Age%20of%20Arti.md) · tier 2 · paper · 2025
- [Who stands behind the words?](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%20stands%20behind%20the%20words.md) · tier 2 · article · 2026-09-09
- [AI and Democracy: Mapping the Intersections](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Democracy%20-%20Mapping%20the%20Intersections.md) · tier 3 · report · 2026-01-08
