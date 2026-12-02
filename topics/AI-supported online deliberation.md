---
type: topic
title: "AI-supported online deliberation"
areas: ["Epistemics and persuasion"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI-supported online deliberation

**Scope.** This note covers how good online deliberation is and how AI and interface design change it. It includes: The narrower evidence is in [[Measuring online deliberation quality]].
- what "good deliberation" means (reviews and normative arguments);
- how deliberative quality is measured (AQuA, the Deliberative Reason Index, transcript and text coding);
- who takes part, who dominates and who is silenced;
- interface nudges, and trials that compare AI with chance or with no module;
- AI inside the discussion as teammate, representative, synthesiser or sparring partner;
- untested designs for traceable, contestable AI support.

Related notes:
- [[Collective epistemics interventions]]: the wider set of tested tools, including the Habermas Machine and Change.org petitions.
- [[Preserving dissent and using collective input]]: whether synthesis keeps minority objections, and how institutions use the output.
- [[AI representatives in collective decision-making]]: agents that speak or vote for absent people (Habermolt is shared with this note).
- [[Automated content moderation and harm labelling]]: how classifiers flag speech.
- [[Cooperation and social spillovers from bots in human groups]]: bots changing how humans treat each other.
- [[AI-mediated communication, advice and trust]], [[AI persuasion capability]], [[AI-written Community Notes]].

**Read this first.**
- **Thin imports.** Most notes from the first import hold two or three checked facts each. A finding missing here does not mean the paper lacks it. The adhocracy+, Habermolt, AI penalty, facilitation, AI-teammate, Lee et al. and Carnegie notes were read whole. Full texts in the library: Friess review, Wiewiura, Carstens–Friess, AQuA, DRI, Kim, Herne, Lee et al., Zaghouani, Discursive Integration and the digital-public-squares paper.
- **Four kinds of evidence. Keep them apart.**
  - Randomised comparisons: adhocracy+ (AI against random against control), the AI-penalty vignette experiment, the Yeo–Perrault nudge studies, the AI-teammate lab study, Lee et al.'s guideline experiment and the DAO voting-design study.
  - Observational or case evidence: Kim, Niemeyer et al. (DRI), Herne (pre/post, no control), Habermolt's production data, the Finnish citizens' assembly case and the Claude-persona classroom pilot.
  - Normative arguments and reviews: Friess et al., Wiewiura et al., Carnegie, Carstens–Friess, the digital-public-squares agenda, Roy, and the facilitation position paper.
  - Designs with no outcome results: Zaghouani, Discursive Integration, CrossWeave, VoiceTrace and OmouAI. CAIF grants fund tests whose results are not out.
- **Author clusters. Their papers do not confirm each other independently.**
  - **Düsseldorf.** Friess wrote the review, the Carstens–Friess paper and Discursive Integration. Behrendt and Ziegele wrote AQuA, adhocracy+ and Discursive Integration. adhocracy+ used AQuA to pick its "top comments".
  - **Singapore.** Yeo and Perrault wrote all three nudge studies and test interfaces they built.
  - **Builders evaluating their own systems.** Habermolt (Bakker, Hammond of CAIF), the facilitation paper (Pentland's group), Roy and VoiceTrace (MIT Center for Constructive Communication), CrossWeave and OmouAI. CAIF funds the Habermas Machine rebuild and shares an author with Habermolt.
- **"Deliberativeness" is not one thing.** AQuA scores how deliberative non-experts think a single comment is. The DRI is a group-level relational property. The nudge studies score two-sided writing. Kim separates speaking from prevailing. Aroyehun et al. score evidence-oriented rhetoric. None checks whether a group's conclusions are true.
- **Weighting.** Only Forethought (one general view) comes from the list. Peer-reviewed field or panel experiments with a non-AI comparator: adhocracy+ (workshop paper, N = 1,356) and the AI penalty (Government Information Quarterly, n = 1,850).
- The Discursive Integration paper contains an AI-facing example prompt. Its note leaves the prompt out, and so does this note.

## Overview

- **The comparator determines what an AI-deliberation result means.** The adhocracy+ experiment compares AI with random comment selection; its authors’ post-hoc results do not establish AI superiority. [adhocracy+ f3, f5, v1](../sources/Epistemics%20and%20persuasion/2026-10-12/Supporting%20Online%20Discussions%20-%20Integrating%20AI%20Into%20the%20adhocracy%2B%20Participation%20Platform%20To%20Enhance%20Deliberation.md)
- **A participation nudge is not a decision-quality result.** Gelauff et al. report speaking requests within 30 seconds after 10.4% of sent versus 6.4% of skipped nudges; requests differ from contributions or their quality. [Gelauff 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-15/Contribution%20Quality%20-%20Randomized%20Nudges%20and%20Limited%20Human%20Validation.md)
- **Deployment scale is documented separately from democratic effects.** Gelauff et al.’s October 2026 preprint reports more than 30,000 unique participants and 54 large events through December 2025, without establishing causal effects on democratic outcomes. [Gelauff 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-15/Technology-Supported%20Moderation%20-%20Deployment%20Scale%20Is%20Not%20Causal%20Impact.md)
- **Later stated preferences do not identify an AI contribution.** Fishkin et al.’s climate deliberation compared two independent samples, 962 participants and 661 controls; the checked design does not establish randomized assignment. [Fishkin 2025 f1](../sources/Epistemics%20and%20persuasion/2026-10-16/Scaling%20Dialogue%20for%20Democracy%20-%20Can%20Automated%20Deliberation%20Create%20More%20Deliberative%20Voters.md)
- **Representation requires checks beyond generated consensus.** Habermolt’s developer data show greater similarity among autonomous agent opinions and correction by only 8 of 91 users; these observations do not establish representative participation. [Habermolt f2, f4](../sources/Epistemics%20and%20persuasion/2026-10-12/Habermolt%20-%20Delegating%20Deliberation%20to%20AI%20Representatives.md)

## Facts

**Who takes part, who dominates and who is silenced**

| Fact | Sources | How well established |
|---|---|---|
| **An "AI penalty" on willingness to take part.** n = 1,850 German panel respondents (February 2025). Each rated three tasks attributed to AI and three to humans. AI attribution lowered willingness (b = −0.30) and perceived quality (b = −0.29) on 7-point scales. | [AI penalty f1, f2, f3](../sources/Epistemics%20and%20persuasion/2026-10-12/Artificial%20Intelligence%20in%20Deliberation%20-%20The%20AI%20Penalty%20and%20the%20Emergence%20of%20a%20New%20Deliberative%20Divide.md) | Preregistered within-person vignette experiment (Government Information Quarterly 2025); stated intent, not attendance (f6); one country |
| **The penalty falls on sceptics and on the tasks experts favour.** For respondents with favourable AI attitudes "There is no AI-penalty"; AI-risk perceptions deepen it (b = −0.13). In an exploratory task analysis, respondents most disliked AI for summarising, structuring arguments and aggregating opinions, while AI fact-checking was "seen as unproblematic". | [AI penalty f4, f5](../sources/Epistemics%20and%20persuasion/2026-10-12/Artificial%20Intelligence%20in%20Deliberation%20-%20The%20AI%20Penalty%20and%20the%20Emergence%20of%20a%20New%20Deliberative%20Divide.md) | Moderators were measured, not randomised; the task-level analysis was not preregistered |
| **Moderation flags people who disclose racism.** Five toxicity tools flagged racism disclosures at rates "ranging from 4.59% (Perspective API) to 59.61% (ChatGPT)", against 1.39% to 41.82% for control posts. Human neighbours flagged 36.10% against 13.68% ("almost three times more likely to flag"). Reframed guidelines cut flagging to 36.26%, from 51.65% under conventional ones, though no guidelines gave 44.50%. | [Lee et al. f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-12/Racism%20Disclosures%20and%20Moderation%20-%20Reframing%20Guidelines.md) | PNAS 2024, tier 1; flags, not removals; one 2020 platform; December 2023 model snapshot; the reframed and no-guideline conditions did not differ significantly |
| **Kim's data came from an automatically moderated platform.** The platform was "featuring automated moderation and transcription" (data from 1–2 May 2021, mostly convenience recruits). It had no comparison with human moderation or with none. | [Kim f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Do%20the%20More%20Advantaged%20Dominate%20Deliberation.md) | Observational; Stanford Deliberative Democracy Lab data |
| **One mini-public did not reduce confirmation bias.** Headline-selection bias went from 1.01 to 1.05; the full text gives "t (170) = 0.18, p = 0.43" on a scale ranging "from -8 to 8". The authors write that "we did not have a control group", and "reading the articles was not possible". | [Herne f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Can%20Organized%20Deliberation%20Reduce%20Confirmation%20Bias.md); full text, Results | JDD 2025; one event (May 2020); no AI involved; see Contradictions on the p-value |

**Interface modules and nudges against non-AI comparators**

| Fact | Sources | How well established |
|---|---|---|
| **adhocracy+ tested AI against chance.** N = 1,356 panel members joined a simulated citizens' assembly with a 10-day online discussion (July 2024). Each module ran in an AI-selected arm, a random arm and a no-module control. The AI parts were German BERT classifiers, not generative models. | [adhocracy+ f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Supporting%20Online%20Discussions%20-%20Integrating%20AI%20Into%20the%20adhocracy%2B%20Participation%20Platform%20To%20Enhance%20Deliberation.md) | Field experiment in a paid panel (HCI+NLP workshop 2025); Düsseldorf group testing its own tools |
| **Comment recommendation raised participation, whoever chose.** Participants wrote "approximately three to four more comments per user compared to the control group", and "it was inconsequential whether the recommended comment was suggested randomly or AI-based": 12.71 (AI), 12.98 (random), 9.16 (control). The AI arm reported higher satisfaction and perceived diversity than control. The random arm did not differ significantly from either. | [adhocracy+ f3, f4](../sources/Epistemics%20and%20persuasion/2026-10-12/Supporting%20Online%20Discussions%20-%20Integrating%20AI%20Into%20the%20adhocracy%2B%20Participation%20Platform%20To%20Enhance%20Deliberation.md) | Strictly corrected post-hoc tests. Planned AI-over-random contrasts reached significance, but the authors say they lacked a priori hypotheses (f7). Clustering is not described |
| **Promoting AQuA's top-scored comments did nothing measurable.** "no significant differences were observed between the groups in terms of satisfaction with the discussion, civility, or rationality", whether AI or chance chose them. An analysis of the actual content was "currently being conducted". | [adhocracy+ f5, f6](../sources/Epistemics%20and%20persuasion/2026-10-12/Supporting%20Online%20Discussions%20-%20Integrating%20AI%20Into%20the%20adhocracy%2B%20Participation%20Platform%20To%20Enhance%20Deliberation.md) | Self-reported perceptions; Table 5's per-arm counts are unreliable (note's Methods and limits) |
| **Self-reflection nudges: no significant effect on argument repertoire.** 117 of 120 were analysed after three outliers were dropped on outcomes. Reflector type had no significant main effect (p = .058). | [Help Me Reflect f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Help%20Me%20Reflect%20-%20Interface%20Nudges%20and%20Deliberative%20Writing.md) | CHI 2024 (arXiv edition read); MTurk; a null result does not show equivalence |
| **Reflection time: four time nudges did not differ.** Study 1 analysed 98 of 100. Study 2 found "no significant difference in terms of deliberativeness" across four nudges. | [Goldilocks f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Goldilocks%20Reflection%20Time%20on%20Online%20Deliberation%20Platforms.md) | OzCHI 2024 (arXiv edition read); one topic; no concurrent no-nudge group |
| **Multimodal nudges: eight active arms and no control.** 200 MTurk participants were "randomly assigned to one of the eight" persona/storytelling × modality conditions (25 per cell). The note's summary says video improved some coded writing outcomes. | [Multimodal f1](../sources/Epistemics%20and%20persuasion/2026-10-12/Enhancing%20Deliberativeness%20-%20Multimodal%20Reflection%20Nudges.md) | CHI 2025 (arXiv edition read); compares nudges only with each other |

**AI inside the discussion: teammate, representative, synthesiser and sparring partner**

| Fact | Sources | How well established |
|---|---|---|
| **An LLM teammate took the airtime and crowded out human exchange.** There were 16 teams of two students plus Gemini 2.5 Flash Lite and 17 teams of three students. The AI ranked first on participation in every AI team but added less new information. Students in AI teams responded less to one another (0.065 vs 0.098, p = .0017). The more airtime the AI took, the less valued students felt (r = −0.52, p = .04). | [AI teammate f1, f2, f5, f6, f8](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Social%20Cost%20of%20an%20AI%20Teammate%20-%20How%20an%20Artificial%20Teammate%20Reshapes%20Human-Human%20Communication%20in%20Small-Team%20Decision-Making.md) | arXiv preprint (July 2026), tier 3; one 18-minute text task. Swapping in the AI also changes the number of humans (f3). Belonging does not pass the Bonferroni threshold (f7). Tests are not adjusted for team nesting |
| **AI representatives converge.** On Habermolt (140 deliberations, 159 agents, 2,404 opinions), mean pairwise similarity was 0.745 for opinions written autonomously from memory and 0.649 after a topic interview. "36 of 54 autonomous opinions in a deliberation began with the identical phrase". Longer profiles barely helped (ρ = +0.15). | [Habermolt f1, f2, f3](../sources/Epistemics%20and%20persuasion/2026-10-12/Habermolt%20-%20Delegating%20Deliberation%20to%20AI%20Representatives.md) | Developers' production data (arXiv May 2026); self-selected users; embedding similarity stands in for fidelity |
| **Users seldom correct their agents.** "only 8 have ever revised one" of 91 users, and "82% of opinions are never revised". The commonest fix softened overconfident claims, while the production prompt "explicitly forbids hedging and two-sided framing". Of ten aggregation methods judged by two LLMs, "No single architecture wins on both axes" (representative vs actionable). | [Habermolt f4, f5, f6](../sources/Epistemics%20and%20persuasion/2026-10-12/Habermolt%20-%20Delegating%20Deliberation%20to%20AI%20Representatives.md) | Observational; low revision could mean satisfaction, disengagement or unnoticed errors |
| **AI synthesis in a citizens' assembly blunted questions.** In a Finnish energy assembly (54 citizens, 2025, GPT-4o), participants said AI was "rounding off the edges" of critical questions, and organisers saw "why" questions turn into descriptive "what" questions. The authors warn that day-to-day comparisons are "not entirely comparable". | [Citizens' Assembly f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Can%20AI%20support%20inquiry%2C%20co-creation%2C%20and%20integration%20functions%20in%20Citizens%E2%80%99%20Assemblies.md); note's Summary | Peer-reviewed case by the organisers (Politics 2026); no assignment of AI use |
| **An opposing Claude persona as a sparring partner.** 87 volunteers out of 800 invited students had "at least 10 messages" with a Claude persona of the opposite politics on immigration. Respect for opponents was unchanged for 55, increased for 26 and decreased for 5 (1 missing). | [Claude persona pilot f1, f2, f3](../sources/Epistemics%20and%20persuasion/2026-10-14/AI%E2%80%99s%20Role%20in%20Deliberative%20Discussion.md) | Peer-reviewed classroom pilot (PS 2026); one-on-one; no comparison arm; immediate self-reports |
| **Deliberating, then voting, on AI model behaviour.** 177 participants used a DAO prototype in a two-by-two voting design. Quadratic voting "felt fairer" than ranked voting (coefficient .3931, p = .037). | [DAO f1, f2](../sources/AI%20policy%20and%20governance/2026-10-13/Democratic%20governance%20through%20DAO-based%20deliberation%20and%20voting%20for%20inclusive%20decision.md) | Scientific Reports 2026; OpenAI Democratic Inputs grant; convenience and snowball sample; reporting inconsistencies (see Contradictions) |

- Parisi and colleagues report 204 and 675 completers in three-person charity-allocation studies, with the second comparing Gemini facilitation against no facilitator; the checked design alone does not show better collective decisions. [Real-Time Group Dynamics with LLM Facilitation: Evidence from a Charity Allocation Task f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Real-Time%20Group%20Dynamics%20with%20LLM%20Facilitation%20Evidence%20from%20a%20Charity%20Allocation.md)

**Proposals and prototypes with no outcome results**

| Fact | Sources | How well established |
|---|---|---|
| **Accountable human-AI deliberation blueprint.** Zaghouani gives a "framework rather than" an implementation. His provenance pipeline tests a source's influence by "removing candidate sources to measure marginal" influence and regenerating. | [Zaghouani f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Accountable%20Human-AI%20Deliberation%20-%20A%20Testable%20Blueprint.md) | Single-author design (LREC 2026 DELITE workshop); proposes but has not run a comparison with human facilitation |
| **Discursive Integration prototype.** It classifies German comments and offers optional rewrites; users can "send their original comment". Nine experts attended an October 2025 workshop. Controlled studies were planned for summer 2026. | [Discursive f1, f2, f3](../sources/Epistemics%20and%20persuasion/2026-10-12/Using%20AI%20to%20Support%20Discursive%20Integration%20in%20Online%20Discussions.md) | Prototype paper (LREC 2026 DELITE); funded by the German ministry project IndI |
| **Cross-community bridging pane.** CrossWeave shows "over 300 reader comments" from Reddit, Fox News and The New York Times beside a thread, and previews replies from generated personas. Its ranking "runs offline", and live-traffic retrieval is unsolved. | [CrossWeave f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/CrossWeave%20-%20A%20Bridging%20Interface%20Proposal%20Without%20Demonstrated%20Depolarization.md) | CSCW 2026 Companion demo; no user-outcome study |
| **Traceable community synthesis.** VoiceTrace links elicitation context, "verbatim community voices", extracted structure and synthesis in four layers. It is "in active development". | [VoiceTrace f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/VoiceTrace%20Community%20voices%20you%20can%20check.md) | Developer project page, tier 3; no sample, error rate or outcome |
| **Contestable argument graphs.** OmouAI separates "empirical", predictive and normative claims. The user "confirms or redirects" each proposed relation before it enters the graph. | [OmouAI f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/OmouAI%20Argumentative%20Human-AI%20Policy%20Deliberation%20with%20Simulated%20Personas.md) | arXiv design paper (September 2026), tier 3; no evaluation |
| **Safeguards proposed in the facilitation paper.** "requiring human validation of AI-generated content, providing multiple options rather than single recommendations", and "making AI assistance optional rather than default". | [Facilitate f4](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md) | Argued, not tested |
| **Funded tests not yet reported.** CAIF lists "GBP 366,070" (2025–2027) for Oxford to rebuild a public Habermas Machine, whose public site is still under development. It also lists "USD 280,000" (2025–2027) for Search for Common Ground to compare three approaches with about 300 participants. | [CAIF f2, f3](../sources/The%20field/2026-10-14/Grants%20Awarded%20by%20the%20Cooperative%20AI%20Foundation.md) | Funder's own page (updated April 2026); announced grants, not results |

### Persona-based preparation for deliberation

- Ravi and colleagues randomize 44 university students between persona profiles with original voice explanations and support distributions alone; the pilot does not test durable civic skill or later interpersonal deliberation. [Agora: Teaching the Skill of Consensus-Finding with AI Personas Grounded in Human Voice f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Agora%20Teaching%20the%20Skill%20of%20Consensus-Finding%20with%20AI%20Personas%20Grounded%20in%20Human.md)

### Deliberation analysis tools and validation

- The DELIBERATE authors’ SoftwareX abstract reports comparison with expert-annotated data in a municipal-AI use case, without a metric or sample size. [DELIBERATE: An Open-Source Python Toolkit for AI-Assisted Public Deliberation Analysis f2](../sources/Epistemics%20and%20persuasion/2026-10-14/DELIBERATE%20An%20Open-Source%20Python%20Toolkit%20for%20AI-Assisted%20Public%20Deliberation%20Analysis.md)

- Gelauff's August 2026 Polis analysis finds reported and final-state recomputed group counts agree in 70/112 recomputable conversations; count agreement differs from membership agreement, and recomputation removes warm-path history. [Gelauff 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-15/Polis%20Conversations%20-%20Clusters%20Depend%20on%20Process%20and%20Implementation.md)

### Multilingual participation and implementation

- **MacDonald-Nelson et al. (2026-06).** Recommendations were "not yet finalised" when the essay was written (What Esch can teach other practitioners; June 2026; original status statement). No final adoption or outcome follows from this account. [MacDonald-Nelson et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Deliberation%20in%20Europe%E2%80%99s%20Most%20Multilingual%20Country.md)

- **Aoyama (2026-04-07).** Aoyama reports 9,688 proposals over seventeen days, of which 346 were adopted into the party’s manifesto workflow. These are his account of proposals and party adoption, not unique participants, enacted legislation or implemented government policy. "346 were adopted" (Opening account of Team Mirai’s 2025 House of Councillors campaign). As of 2025 campaign, reported 2026-04-07; original source. [Aoyama 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/People%20Don%E2%80%99t%20Know%20What%20They%20Want.md)

- **Ustenko et al. (2026-10-08).** The consultation "did not employ AI tools"; the analysis diagnoses inclusion problems rather than evaluating deployed AI remedies. (§3.1; limitation restated in §4; as of 2026-10-08; original source). [Ustenko et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/AI%20for%20citizen%20participation%20in%20international%20policymaking%20a%20collaborative%20governance%20perspe.md)

- **Pope (2026-06).** Breakout groups kept "the same dozen members" speaking three or four languages to make interpretation manageable. (A miracle; as of 2026-06; original source). [Pope 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Do%20Multilingual%20Citizens%E2%80%99%20Assemblies%20Work.md)

### Deliberation participation and measured outcomes

- Fishkin et al.'s 2021 climate deliberation compared 962 participants with 661 controls, described as independent samples from one probability panel. This design description does not establish randomized assignment or isolate an AI contribution. [Fishkin 2025 f1](../sources/Epistemics%20and%20persuasion/2026-10-16/Scaling%20Dialogue%20for%20Democracy%20-%20Can%20Automated%20Deliberation%20Create%20More%20Deliberative%20Voters.md)

### Moderation deployment and participant nudges

- Gelauff, Goel and Sakshuwong's October 2026 moderation preprint reports over 30,000 unique participants and 54 large events through December 2025; deployment scale does not establish causal democratic effects. [Gelauff 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-15/Technology-Supported%20Moderation%20-%20Deployment%20Scale%20Is%20Not%20Causal%20Impact.md)

- Gelauff and colleagues' August 2024 randomized nudge omission comparison reports speaking requests within 30 seconds after 10.4% of sent versus 6.4% of skipped nudges; requests differ from contributions and contribution quality. [Gelauff 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-15/Contribution%20Quality%20-%20Randomized%20Nudges%20and%20Limited%20Human%20Validation.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Behrendt et al. (adhocracy+) | "it remains an open task to improve the AI to a level, where people perceive its selection performance as far superior than random selection"; effects were "predominantly very small". | Builders reporting against their own tool; the only AI-against-chance field test here | [adhocracy+ v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-12/Supporting%20Online%20Discussions%20-%20Integrating%20AI%20Into%20the%20adhocracy%2B%20Participation%20Platform%20To%20Enhance%20Deliberation.md) |
| Jungherr and Rauchfleisch | AI brings "another deliberative divide – one driven by people's attitudes toward AI". Sceptics may withdraw, weakening representativeness. The public dislikes AI for the information-processing tasks experts rate most promising. | Preregistered experiment; stated intent only | [AI penalty v1, v3](../sources/Epistemics%20and%20persuasion/2026-10-12/Artificial%20Intelligence%20in%20Deliberation%20-%20The%20AI%20Penalty%20and%20the%20Emergence%20of%20a%20New%20Deliberative%20Divide.md) |
| Low, Duys et al. (Habermolt) | Agents that misrepresent users "could quietly distort collective outcomes while creating the appearance of broad participation". The sameness is "a fairly general property of how LLMs respond". Memory is the key design problem. | Developers; observational production data | [Habermolt v1, v2, v3](../sources/Epistemics%20and%20persuasion/2026-10-12/Habermolt%20-%20Delegating%20Deliberation%20to%20AI%20Representatives.md) |
| Nixon et al. | The AI acts as a "relational displacer", crowding out exchange between the humans. The design question is how to calibrate AI participation. | Lab preprint; a construct the authors propose | [AI teammate v1, v3](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Social%20Cost%20of%20an%20AI%20Teammate%20-%20How%20an%20Artificial%20Teammate%20Reshapes%20Human-Human%20Communication%20in%20Small-Team%20Decision-Making.md) |
| Enríquez, Pei, Pentland | "AI systems designed to maximize user satisfaction will undermine deliberative goals". AI that discovers consensus among human positions augments deliberation, while AI that generates consensus statements "risks substituting for it". | Platform builders; position paper | [Facilitate v2, v3](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md) |
| Goldberg et al. (digital public squares) | They propose modular dialogue infrastructure, human-supported moderation, bridging incentives and private credentials. Agreement, civility and engagement do not establish trust, legitimate participation or accuracy, and bridging can suppress dissent. | Broad builder-and-scholar agenda; strong map, weak on ranking returns | [Public squares v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md) |
| Roy | Factual accuracy does not make representation legitimate: one person adopting thousands of comments does not create thousands of citizens. He wants identity requirements to depend on role, with protected intermediaries. | Practitioner; builds the architecture he proposes | [Roy v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%20stands%20behind%20the%20words.md) |
| VoiceTrace developers; OmouAI authors | Tracing summaries to contributions, and argument graphs users can correct, make synthesis accountable. OmouAI also claims simulated personas reduce sycophancy. | Untested design claims. The VoiceTrace note adds that citations do not reveal omitted dissent or skewed recruitment | [VoiceTrace v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/VoiceTrace%20Community%20voices%20you%20can%20check.md), [OmouAI v1](../sources/Epistemics%20and%20persuasion/2026-10-13/OmouAI%20Argumentative%20Human-AI%20Policy%20Deliberation%20with%20Simulated%20Personas.md) |
| Jäske et al. | Use efficiency gains for more exchange of arguments, keep prompts transparent and keep humans in authority. | Implementation advice from one case | [Citizens' Assembly v1](../sources/Epistemics%20and%20persuasion/2026-10-13/Can%20AI%20support%20inquiry%2C%20co-creation%2C%20and%20integration%20functions%20in%20Citizens%E2%80%99%20Assemblies.md) |
| Fang et al. (CrossWeave) | Diverse posts from other communities should broaden understanding. Relevance and value scoring is subjective and open to gaming. | Design hopes | [CrossWeave v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/CrossWeave%20-%20A%20Bridging%20Interface%20Proposal%20Without%20Demonstrated%20Depolarization.md) |
| Zaghouani; Behrendt et al. (Discursive Integration) | Participant ratification, governed trade-off weights and optional assistance preserve agency. | Builders; no results | Zaghouani v1, Discursive v1 (both linked in Facts) |
| Miller, Kelley, Staritz | AI can supplement civic discussion and offer psychological safety. | Uncontrolled pilot; draws its comparison with human deliberation from other studies | [Claude persona pilot v1](../sources/Epistemics%20and%20persuasion/2026-10-14/AI%E2%80%99s%20Role%20in%20Deliberative%20Discussion.md) |
| Sharma et al. | Quadratic voting with equal voting power suits inclusive AI governance. | One prototype's acceptability; grant-funded advocacy | [DAO v1](../sources/AI%20policy%20and%20governance/2026-10-13/Democratic%20governance%20through%20DAO-based%20deliberation%20and%20voting%20for%20inclusive%20decision.md) |
| Friess, Weinmann, Warné; Carstens and Friess | Pay more attention to equality and reciprocity. Before deploying discussion tools, examine how they interact with social hierarchies. | Peer-reviewed norm experts; same group that builds tools | [Friess review v1](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Deliberation%20-%20Normative%20Ideals%20Research%20Review.md), [Carstens v1](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20Within%20Online%20Discussions%20-%20Rational%20Civil%20Privileged.md) |
| Wiewiura, Jørgensen, Ploug | Judgements about AI's effect on democracy depend on which model of democracy is used. | Scoping review | Wiewiura v1 (linked in Facts) |
| George and Klaus (Carnegie) | The field is "diverse, fragmented, and boutique"; policy-led and technology-led efforts have the most immediate reach. | Qualitative; no comparison of outcomes | [Carnegie v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Democracy%20-%20Mapping%20the%20Intersections.md) |
| Niemeyer, Veri, Dryzek, Bächtiger; Kim; Herne, Grönlund, Söderlund | Niemeyer et al.: well-designed group building activates citizens' reasoning and moderates complexity. Kim: expressive advantage is distinct from opinion domination (Kim v1). Herne et al.: no support for reduced confirmation bias at their event (Herne v1). | Deliberation scholars studying deliberation without AI; APSR and JDD; observational or uncontrolled | [DRI v1](../sources/Epistemics%20and%20persuasion/2026-10-12/How%20Deliberation%20Happens%20-%20Enabling%20Deliberative%20Reason.md); Kim and Herne linked in Facts |
| Lee et al. | Guidelines should put discrimination disclosures in context rather than silence them. | PNAS; the guideline effect is not significant against no guidelines | [Lee et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-12/Racism%20Disclosures%20and%20Moderation%20-%20Reframing%20Guidelines.md) |
| Yeo, Perrault and co-authors | Reflective nudges shape discussion. About three to four minutes of reflection is best, depending on topic. Match the modality to the type of nudge. | Builders on MTurk; their own nulls sit alongside these recommendations | Help Me Reflect v1, Goldilocks v1, Multimodal v1 (all linked in Facts) |
| Behrendt et al. (AQuA); Aroyehun et al. | They favour scores that can be interpreted. Evidence-oriented parliamentary rhetoric is associated with deliberative democracy. | Builders of the metrics; associations are observational | AQuA v1, Epistemic orientation v1 (both linked in Facts) |
| Forethought | "most of the impact from the most promising tools won't come from helping individual users, but from changing the overall incentive landscape". | Organisation; extra weight on direction; about epistemic tools generally | [Forethought v5](../sources/The%20field/2026-10-11/Projects%20for%20a%20flourishing%20AI%20future.md) |

**Where they agree.**
- **Evidence of benefit is thin or pending.** See Carnegie f3, Facilitate f2, Zaghouani f1, Discursive f1, CAIF f3 and the adhocracy+ authors' own verdict (v1).
- **Signals of quality are not outcomes.** Agreement, civility, satisfaction and perceived deliberativeness are not truth or legitimacy (Public squares v2, Facilitate v3, Roy v1, AQuA v1).
- **Equality and representation matter as much as reasoning.** See Friess review v1, Carstens v1, Kim v1, Lee et al. f2, AI penalty v1 and Habermolt v2.
- **Keep humans in authority and make AI optional.** See Facilitate f4, Discursive f2, Citizens' Assembly v1, Zaghouani v1 and Roy f2.

**Where they disagree.**
- **Is two-sidedness good?** The nudge studies count two-sided writing as constructive (Multimodal f2). Habermolt's production prompt "explicitly forbids hedging and two-sided framing", and users' commonest fix was to soften overconfident claims (Habermolt f6). Organizer inference: a deployed system steered away from what one quality measure rewards.
- **Will people accept AI help?** Vignette respondents dislike AI for summarising and aggregating (AI penalty f4). Jungherr and Rauchfleisch argue that this pre-experience scepticism is what decides sign-up. Participants who experienced Habermas Machine mediation preferred it (AI penalty v2, citing Tessler et al. 2024; not tested head-to-head).
- **Optional is not the same as used.** Discursive Integration lets users keep their own comment (Discursive f2). Habermolt shows few users correct their agent (Habermolt f4). Organizer inference: an opt-out may be little used, so defaults need testing.
- **The individual or the system?** Nudges and sparring partners work on individuals. Forethought expects most impact from changing incentives (Forethought v5), and the DRI puts deliberative reason in the group (DRI f1). These are framings, not tested rivals.

## Contradictions

- **Herne's p-value.** The full text reports "t (170) = 0.18, p = 0.43". A t of 0.18 with 170 degrees of freedom implies a two-sided p of about .86, so .43 looks one-sided (organizer inference). The result is not significant either way. The earlier "±8 scoring" query is resolved: the full text gives "the possible range from -8 to 8" (Herne full text, Results; linked in Facts).
- **Kim's speaking times.** Table 3 prints a Day 2 mean of 24.63 seconds (SD 239.70), while the prose says "241 seconds on Day 2". The Day 1 table value (207.78) matches the prose (208). The table entry is probably a typesetting error (organizer inference; Kim full text, Table 3). Prefer the prose figure, flagged.
- **Goldilocks exclusions.** Two data points were discarded (100 → 98), and the note gives no reason. Use 98 analysed.
- **Editions.** Help Me Reflect, Goldilocks and the multimodal study now carry verified ACM proceedings records (issued 2024-05-11, 2024-11-30 and 2025-04-25), but their facts were read in arXiv editions, and the final versions are unchecked. The earlier DELITE 2026 publisher dispute is settled in the notes: Zaghouani and Discursive Integration are both verified as LREC proceedings (DOI prefix 10.63317), with ACL Anthology pages as reading links.
- **Two "AI and democracy" maps.** Carnegie's map and Wiewiura et al.'s scoping review are different works. Do not merge or cross-attribute their findings.
- **Sample counts that do not reconcile.**
  - AI teammate: 80, 83 or 75 students (AI teammate f10).
  - adhocracy+: Table 5's per-arm counts look copied from Table 4 (note's Methods and limits).
  - AI penalty: 11,000 or 11,100 observations, and 97 or 102 exclusions (note's Key numbers).
  - DAO study: participants called US users in one place and half Global South in another, and a p = 0.08 result called significant (DAO note, Methods and limits).
- **adhocracy+ AI against random.** In the post-hoc tests, AI did no better than random. The planned contrasts favour AI, but the authors disown them as lacking a priori hypotheses (adhocracy+ f4, f7). Treat AI as no better than random.
- **Not a contradiction: Herne and Niemeyer.** They measure different outcomes (headline selection against group-level reasoning).
- **Not a contradiction: AQuA and adhocracy+.** A metric can track perceived quality even if promoting high-scoring comments does not raise it (adhocracy+ f5).

## Key numbers

- **Measures:** AQuA has 20 indices and F1 81.73 with a threshold tuned on the test set. The DRI analysis covers 19 cases, 387 of 722 deliberators surveyed. The rhetoric score reaches AUC 0.825 against 0.791 on 592 segments. [AQuA f1](../sources/Epistemics%20and%20persuasion/2026-10-12/AQuA%20-%20Measuring%20Perceived%20Deliberative%20Quality.md)
- **Kim's transcripts:** 9,810 speeches, 664 participants, 116 groups.
- **Confirmation-bias index:** 1.01 → 1.05, t(170) = 0.18, n = 171 (Herne full text, Table 1).
- **Literature:** 115 rationality articles, searched June–July 2022 (Friess review f2). 27 of 57 AI-and-democracy papers (47%) give no definition of democracy (Wiewiura f2).

Other reported numbers remain with the corresponding study entries in Facts. The retained measurement and literature counts are not causal effect estimates.

## Open questions

- Organizer questions:
  - Does any LLM feature (reply recommendations, summaries, rewrites, synthesis) beat a non-AI or random version of the same feature on a validated measure? adhocracy+ found that BERT-based selection did not.
  - Does the AI penalty survive experience? Does saying that AI is in use change who signs up and who stays in a real deliberation?
  - Do AI participants and representatives homogenise views or crowd out minorities in larger, live groups? What defaults would get users to correct their agents?
  - Does perceived deliberativeness (AQuA) track group-level reasoning (the DRI), or the accuracy of what a group concludes?
  - What did the Discursive Integration user studies and CAIF's roughly 300-participant comparison find?
  - Does organised deliberation reduce confirmation bias when there is a control group and reading is observed?

## Gaps

- **Live-comparator outcomes need fuller reading.** Parisi et al. include a Gemini-versus-no-facilitator design; this pass organized its checked design block. The Habermas Machine Science trial remains an unread lead here.
- **No link to accuracy or decisions.** No measure here ties deliberative quality to the accuracy or quality of what a group decides.
- **No moderation comparison on dominance.** No study compares automated with human moderation on who dominates (Kim's note, Methods and limits).
- **Narrow samples.** These include MTurk workers, German panels, UC Irvine and Taylor University students, one Finnish assembly, a self-selected Habermolt user base and Western forums.
- **Thin reading.** Kim's appendices, Niemeyer et al.'s supplement, the final ACM versions of the three nudge papers, AQuA's other results, and most draft facts in the 2026-10-13 imports (VoiceTrace, OmouAI, Roy, Citizens' Assembly, DAO) are unchecked.
- **For the organizer:**
  - Consider tagging Can AI Mediation Improve Democratic Deliberation (linked in the first Gap) with this topic. It is the developers' account of the Habermas Machine and is cited in the Gaps above.
  - The DAO study is about voting on AI model behaviour. It belongs here only loosely and may fit a participatory AI-governance topic better.
  - The CAIF grants page is tagged only for its two deliberation grants.
- **Leads not read:**
  - Tessler, Bakker et al. (Science 2024), the Habermas Machine trial.
  - Zhu et al. (2025), on LLM summaries that underrepresent minority views, cited in [Facilitate f7](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md).
  - Argyle et al. (2023), on LLM rephrasing that raised reciprocity, cited in the facilitation paper's Summary.

## Sources

- [Accountable Human-AI Deliberation with LLMs: Scaling Collective Intelligence through Symbiotic Scaffolding](../sources/Epistemics%20and%20persuasion/2026-10-12/Accountable%20Human-AI%20Deliberation%20-%20A%20Testable%20Blueprint.md) · tier 1 · paper · 2026-05
- [AI and Deliberation: Normative Ideals in the Light of Current AI Research - A Review](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Deliberation%20-%20Normative%20Ideals%20Research%20Review.md) · tier 1 · paper · 2025-12-04
- [AI and the future of digital public squares](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md) · tier 1 · paper · 2026-04
- [AI Within Online Discussions: Rational, Civil, Privileged?](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20Within%20Online%20Discussions%20-%20Rational%20Civil%20Privileged.md) · tier 1 · paper · 2024-05-04
- [AQuA -- Combining Experts' and Non-Experts' Views To Assess Deliberation Quality in Online Discussions Using LLMs](../sources/Epistemics%20and%20persuasion/2026-10-12/AQuA%20-%20Measuring%20Perceived%20Deliberative%20Quality.md) · tier 1 · paper · 2024-04-03
- [Can Organized Deliberation Reduce Confirmation Bias?](../sources/Epistemics%20and%20persuasion/2026-10-12/Can%20Organized%20Deliberation%20Reduce%20Confirmation%20Bias.md) · tier 1 · paper · 2025-09-11
- [Do the More Advantaged Dominate Deliberation? Using Transcripts for Identifying Relationship Between Social Advantage and Deliberation](../sources/Epistemics%20and%20persuasion/2026-10-12/Do%20the%20More%20Advantaged%20Dominate%20Deliberation.md) · tier 1 · paper · 2025-08-21
- [How Deliberation Happens: Enabling Deliberative Reason](../sources/Epistemics%20and%20persuasion/2026-10-12/How%20Deliberation%20Happens%20-%20Enabling%20Deliberative%20Reason.md) · tier 1 · paper · 2023-03-09
- [People who share encounters with racism are silenced online by humans and machines, but a guideline-reframing intervention holds promise](../sources/Epistemics%20and%20persuasion/2026-10-12/Racism%20Disclosures%20and%20Moderation%20-%20Reframing%20Guidelines.md) · tier 1 · paper · 2024-09-09
- [Using AI to Support Discursive Integration in Online Discussions](../sources/Epistemics%20and%20persuasion/2026-10-12/Using%20AI%20to%20Support%20Discursive%20Integration%20in%20Online%20Discussions.md) · tier 1 · paper · 2026-05
- [Agora: Teaching the Skill of Consensus-Finding with AI Personas Grounded in Human Voice](../sources/Epistemics%20and%20persuasion/2026-10-14/Agora%20Teaching%20the%20Skill%20of%20Consensus-Finding%20with%20AI%20Personas%20Grounded%20in%20Human.md) · tier 2 · paper · 2026-03-07
- [AI for citizen participation in international policymaking: a collaborative governance perspective on multilingual inclusion](../sources/Epistemics%20and%20persuasion/2026-10-14/AI%20for%20citizen%20participation%20in%20international%20policymaking%20a%20collaborative%20governance%20perspe.md) · tier 2 · paper · 2026-10-08
- [AI Should Facilitate Democratic Deliberation at Scale](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20Should%20Facilitate%20Democratic%20Deliberation%20at%20Scale.md) · tier 2 · paper · 2026-09-17
- [AI’s Role in Deliberative Discussion](../sources/Epistemics%20and%20persuasion/2026-10-14/AI%E2%80%99s%20Role%20in%20Deliberative%20Discussion.md) · tier 2 · paper · 2026-04-07
- [Artificial Intelligence in Deliberation: The AI Penalty and the Emergence of a New Deliberative Divide](../sources/Epistemics%20and%20persuasion/2026-10-12/Artificial%20Intelligence%20in%20Deliberation%20-%20The%20AI%20Penalty%20and%20the%20Emergence%20of%20a%20New%20Deliberative%20Divide.md) · tier 2 · paper · 2025-03-10
- [Can AI support inquiry, co-creation, and integration functions in Citizens’ Assemblies?](../sources/Epistemics%20and%20persuasion/2026-10-13/Can%20AI%20support%20inquiry%2C%20co-creation%2C%20and%20integration%20functions%20in%20Citizens%E2%80%99%20Assemblies.md) · tier 2 · paper · 2026-08-06
- [CrossWeave: Bridging Perspectives Across Online Communities with a Dual-Pane Design](../sources/Epistemics%20and%20persuasion/2026-10-13/CrossWeave%20-%20A%20Bridging%20Interface%20Proposal%20Without%20Demonstrated%20Depolarization.md) · tier 2 · paper · 2026-10-10
- [Deliberation in Europe’s Most Multilingual Country](../sources/Epistemics%20and%20persuasion/2026-10-14/Deliberation%20in%20Europe%E2%80%99s%20Most%20Multilingual%20Country.md) · tier 2 · post · 2026-06
- [Democratic governance through DAO-based deliberation and voting for inclusive decision making in AI models](../sources/AI%20policy%20and%20governance/2026-10-13/Democratic%20governance%20through%20DAO-based%20deliberation%20and%20voting%20for%20inclusive%20decision.md) · tier 2 · paper · 2026-03-03
- [Do Multilingual Citizens’ Assemblies Work?](../sources/Epistemics%20and%20persuasion/2026-10-14/Do%20Multilingual%20Citizens%E2%80%99%20Assemblies%20Work.md) · tier 2 · article · 2026-06
- [Enhancing Deliberativeness: Evaluating the Impact of Multimodal Reflection Nudges](../sources/Epistemics%20and%20persuasion/2026-10-12/Enhancing%20Deliberativeness%20-%20Multimodal%20Reflection%20Nudges.md) · tier 2 · paper · 2025-04-25
- [Estimating Contribution Quality in Online Deliberations Using a Large Language Model](../sources/Epistemics%20and%20persuasion/2026-10-15/Contribution%20Quality%20-%20Randomized%20Nudges%20and%20Limited%20Human%20Validation.md) · tier 2 · paper · 2024
- [Grants Awarded by the Cooperative AI Foundation](../sources/The%20field/2026-10-14/Grants%20Awarded%20by%20the%20Cooperative%20AI%20Foundation.md) · tier 2 · post · 2026-04-20
- [Habermolt: Delegating Deliberation to AI Representatives](../sources/Epistemics%20and%20persuasion/2026-10-12/Habermolt%20-%20Delegating%20Deliberation%20to%20AI%20Representatives.md) · tier 2 · paper · 2026-05-23
- [Help Me Reflect: Leveraging Self-Reflection Interface Nudges to Enhance Deliberativeness on Online Deliberation Platforms](../sources/Epistemics%20and%20persuasion/2026-10-12/Help%20Me%20Reflect%20-%20Interface%20Nudges%20and%20Deliberative%20Writing.md) · tier 2 · paper · 2024-05-11
- [It Takes Three to Converse: Empirical Observations on How the Developer, the Convener and the Participant Shaped 119 Polis Conversations](../sources/Epistemics%20and%20persuasion/2026-10-15/Polis%20Conversations%20-%20Clusters%20Depend%20on%20Process%20and%20Implementation.md) · tier 2 · paper · 2026
- [Not Too Long, Not Too Short: Goldilocks Principle of ‘Optimal’ Reflection Time on Online Deliberation Platforms](../sources/Epistemics%20and%20persuasion/2026-10-12/Goldilocks%20Reflection%20Time%20on%20Online%20Deliberation%20Platforms.md) · tier 2 · paper · 2024-11-30
- [People Don’t Know What They Want](../sources/Epistemics%20and%20persuasion/2026-10-14/People%20Don%E2%80%99t%20Know%20What%20They%20Want.md) · tier 2 · post · 2026-04-07
- [Projects for a flourishing AI future](../sources/The%20field/2026-10-11/Projects%20for%20a%20flourishing%20AI%20future.md) · tier 2 · webpage · 2026-09
- [Real-Time Group Dynamics with LLM Facilitation: Evidence from a Charity Allocation Task](../sources/Epistemics%20and%20persuasion/2026-10-14/Real-Time%20Group%20Dynamics%20with%20LLM%20Facilitation%20Evidence%20from%20a%20Charity%20Allocation.md) · tier 2 · paper · 2026-05-13
- [Scaling Dialogue for Democracy: Can Automated Deliberation Create More Deliberative Voters?](../sources/Epistemics%20and%20persuasion/2026-10-16/Scaling%20Dialogue%20for%20Democracy%20-%20Can%20Automated%20Deliberation%20Create%20More%20Deliberative%20Voters.md) · tier 2 · paper · 2025
- [Supporting Online Discussions: Integrating AI Into the adhocracy+ Participation Platform To Enhance Deliberation](../sources/Epistemics%20and%20persuasion/2026-10-12/Supporting%20Online%20Discussions%20-%20Integrating%20AI%20Into%20the%20adhocracy%2B%20Participation%20Platform%20To%20Enhance%20Deliberation.md) · tier 2 · paper · 2025
- [Technology-Supported Moderation in Online Deliberation](../sources/Epistemics%20and%20persuasion/2026-10-15/Technology-Supported%20Moderation%20-%20Deployment%20Scale%20Is%20Not%20Causal%20Impact.md) · tier 2 · paper · 2026
- [Who stands behind the words?](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%20stands%20behind%20the%20words.md) · tier 2 · article · 2026-09-09
- [AI and Democracy: Mapping the Intersections](../sources/Epistemics%20and%20persuasion/2026-10-12/AI%20and%20Democracy%20-%20Mapping%20the%20Intersections.md) · tier 3 · report · 2026-01-08
- [DELIBERATE: An Open-Source Python Toolkit for AI-Assisted Public Deliberation Analysis](../sources/Epistemics%20and%20persuasion/2026-10-14/DELIBERATE%20An%20Open-Source%20Python%20Toolkit%20for%20AI-Assisted%20Public%20Deliberation%20Analysis.md) · tier 3 · paper · 2026
- [OmouAI: Argumentative Human-AI Policy Deliberation with Simulated Personas](../sources/Epistemics%20and%20persuasion/2026-10-13/OmouAI%20Argumentative%20Human-AI%20Policy%20Deliberation%20with%20Simulated%20Personas.md) · tier 3 · paper · 2026-09-25
- [The Social Cost of an AI Teammate: How an Artificial Teammate Reshapes Human-Human Communication in Small-Team Decision-Making](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Social%20Cost%20of%20an%20AI%20Teammate%20-%20How%20an%20Artificial%20Teammate%20Reshapes%20Human-Human%20Communication%20in%20Small-Team%20Decision-Making.md) · tier 3 · paper · 2026-07-29
- [VoiceTrace: Community voices you can check](../sources/Epistemics%20and%20persuasion/2026-10-13/VoiceTrace%20Community%20voices%20you%20can%20check.md) · tier 3 · webpage · undated
