---
type: topic
title: "Privacy risks and self-censorship in online communication"
areas: ["Epistemics and persuasion","AI policy and governance"]
updated: 2026-10-16
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Privacy risks and self-censorship in online communication

**Scope.** How a sense of being watched (dataveillance) and of social exposure changes what people search for, disclose and say online; how large and how lasting those effects are; and whether AI tools that estimate re-identification risk help people protect themselves without falling silent. Neighbouring topics: [AI surveillance cost and authoritarian control](AI%20surveillance%20cost%20and%20authoritarian%20control.md) (state capacity to watch and punish), [Automated content moderation and harm labelling](Automated%20content%20moderation%20and%20harm%20labelling.md) (post-removal withdrawal), [Personhood credentials and remote identity verification](Personhood%20credentials%20and%20remote%20identity%20verification.md) (anonymity and identity), and [Feed ranking, LLM political bias and polarization](Feed%20ranking%2C%20LLM%20political%20bias%20and%20polarization.md).

**Read this first.** The library holds three studies, all from 2026: one preregistered Swiss field experiment, one US cross-sectional survey with interviews, and one US design-fiction study. None tests AI-enabled surveillance, and none observes public posting over time. Claims about how AI surveillance will chill speech rest on argument (Forethought, AI Resilience), not on measurement in this library.

## Overview

- **Reminders of dataveillance cause small, immediate drops in people's comfort with searching, giving opinions and disclosing online.** In a preregistered within-person randomized experiment on 827 participants representative of German-speaking Swiss internet users, treated prompts lowered opinion-sharing comfort by 0.17 on a five-point scale (95% CI −0.21 to −0.13) and cut the odds of comfortable searching (OR 0.87) and disclosure (OR 0.77) (Festic et al. 2026, full text p. 8–9; [source note f1](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md)). The authors call the effects "small" (p. 11).
- **Evidence that chilling accumulates into lasting silence is weak.** Across people, more cumulative exposure was associated only with lower search comfort; opinion sharing and disclosure showed no significant association, and the authors conclude chilling effects "operate mainly as immediate, situational responses" (Festic et al. 2026, full text p. 9–10; [source note v1](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md)). No study in the library measures actual public speech over months.
- **Audience and community, not only surveillance, go with silence.** In 390 US survey respondents, larger perceived audiences (OR 1.21), lower perceived support (OR 0.68) and less frequent posting (OR 0.58) were associated with staying silent on a topic; the design is cross-sectional and self-reported, so these are associations ([Silence and Noise f1](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md), [f3](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md); editor-checked in the v2 PDF, Table 5).
- **AI privacy-risk estimates can protect or silence, depending on whether they come with guidance.** In a design-fiction study (44 Reddit users, 132 imagined scenarios), risk estimates raised awareness in 98 of 132 reflections, but 63 of those 98 came with anxiety and 25 of 132 described extreme self-censorship such as not posting or leaving the platform; 41 of 132 said the tool flagged risks without helping fix them ([Krsek et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md), [f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md); editor-checked in the arXiv PDF §4). These are imagined outcomes for fictional characters, not a trial of a deployed tool ([f3](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md)).
- **The AI-specific risk is argued, not measured.** Forethought's map of AI epistemic harms lists AI surveillance that could monitor communications "in much more fine-grained ways" and says "the chilling effect on people's thinking and behaviour could be significant" (The good, the bad and the ugly - AI impacts on epistemics); no study here tests that mechanism, and none separates protective privacy restraint from harmful silence, which Festic et al. themselves flag as needed (full text p. 11).

## Facts

### Dataveillance reminders cause proximal chilling (Festic, Büchi, Latzer and Odermatt, *Journal of Communication* 2026)

**How well established.** A preregistered (OSF JR2Y7), within-person randomized framed field experiment, run once, in one democratic country, with outcomes that are mostly self-reported comfort or stated willingness. Internally strong for immediate effects; weak for durability and for observed public speech. Not an AI experiment.

- **Design.** YouGov internet-user panel; six weeks in September and October 2023; 19 prompts, one every three days. The gross sample of 1,026 was representative of German-speaking Swiss internet users aged 16 and over by gender, age and education; analysis keeps those completing "at least 12 of the 19 prompts", a net 827, above the preregistered target of 660 ([source note f1](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md); full text p. 5).
- **Treatment.** At each prompt, participants were randomized with probability 70% to a notification plus a news article on a sensitive topic with the dataveillance theme added, or to the same topic without it; there was no participant-level control group ("a separate control group at the participant level was not feasible") ([source note f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md), unsampled in the note but confirmed in full text p. 6). A pretest with 2,974 Swiss internet users found the news articles drove the sense of dataveillance and the notification alone added nothing significant (p. 5). Example: a control article on US abortion bans versus a treatment article on women deleting period-tracking apps (p. 7).
- **Manipulation was weak in size.** Treated prompts raised sense of dataveillance from M = 3.69 to 3.77 on a five-point scale (b = 0.04, p < .001); baseline sense of dataveillance was already high and mostly a between-person trait (ICC = .82). Two of 19 topics, cyber grooming and household electricity consumption, failed the manipulation check and "were excluded from the analysis" ([source note f3](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md); full text p. 8).
- **Outcomes.** Opinion sharing was a hypothetical rating of how comfortable participants "would feel" sharing an opinion; search comfort was coded 1 only if the participant said they were comfortable and pasted a link; disclosure was answering a personal question (e.g. COVID vaccination) versus choosing "I don't feel comfortable answering this question online" (full text p. 7). Only the search outcome involves an action.
- **Within-person effects (H1a–c supported).** Opinion comfort b = −0.17 (95% CI −0.21 to −0.13); search OR = 0.87 (b = −0.14, p = .003); disclosure OR = 0.77 (b = −0.26, p = .007) (full text p. 8–9). Individual opinion effects plausibly ranged "from approximately −0.50 to +0.17" around the average, and the authors report rare "warming" effects where exposure raised comfort (p. 8, 11).
- **Between-person associations (noncausal by the authors' own design).** Cumulative exposure was associated with lower search comfort (b = −0.19, p = .031) but not opinion sharing (b = −0.42, p = .11) or disclosure (b = −0.03, p = .39) (full text p. 9).
- **Who is affected.** Women, older and less-educated participants reported lower baseline comfort, but there was no evidence that they were chilled more; for the binary outcomes the moderation models "did not converge", so within-person moderation there is unresolved (full text p. 9–11).
- **Focus groups.** 33 participants, individually selected by their experimental results, in five in-person groups in April and May 2024; the authors read them as validating the experiment and suggesting real-world chilling is larger (full text p. 7–8, 10). This is participant self-assessment, not an external-validity test.

### Audience, support and topic go with silence on social media (Wang, Carpenetti, Desmarais and Rajtmajer 2026)

**How well established.** A cross-sectional US survey ("390 responses through Prolific") plus "20 semi-structured interviews" with survey volunteers ([Silence and Noise f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md)). The authors state that relationships "are interpreted as associational patterns rather than as causal effects" and that measures "capture participants' reported perceptions and intentions rather than directly observed behavior" (v2 PDF footnote 2 and §7; [f3](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md)). Figures below were checked by the editor in the v2 PDF on 2026-10-15 and are not yet block-referenced facts in the source note.

- **Silence model.** Logistic regression on 2,170 of 2,340 topic responses: perceived support OR 0.68 (p < .001), posting frequency OR 0.58 (p = .02), community size OR 1.21 (p = .04); perceived polarization not significant overall (Table 5, §4.2.3). Mediation suggests frequent posting partly offsets the silencing association of larger audiences.
- **Adjustment among those who post.** In 1,627 responses from people willing to share, lower perceived support went with a larger gap between private and public opinion (OR 0.88, Table 6, §4.2.4).
- **Not all distortion is muting.** 29.23% of respondents report amplifying their true opinions on social media (§4.1).
- **Topic pattern is non-monotonic.** Within less sensitive topics, perceived polarization correlated positively with expression; across topics, the most polarizing (politics, social justice) showed lower expression (§4.2.1).
- **Reported consequences** (open-ended, multiple coding): no negative consequences 28.5%, personal discomfort 25.1%, suppression of rational discourse 22.6%, encouragement of extremism 7.4% (Table 8).
- **Platform and anonymity** (qualitative): respondents described LinkedIn as risky for personal beliefs and Reddit's anonymity as freeing (§4.2.5).

### AI re-identification risk estimates raise awareness but can tip users into silence (Krsek, Ye, Xu, Ritter, Dabbish and Das, CHI 2026)

**How well established.** Formative HCI using design fiction: "44 participants", US adult Reddit users via Prolific, each wrote three story continuations for fictional characters, giving "132 PRE reflections" ([Krsek et al. f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md)). Outcomes are imagined, about fictional characters ([f3](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md)); no estimator was validated or deployed. Counts below were checked by the editor in the arXiv v1 PDF §4 on 2026-10-15 and are not yet block-referenced facts in the source note.

- **What was tested.** Five storyboarded ways to show k-anonymity-based "population risk estimates" (PREs): raw score, re-identifiability meter, low/moderate/high level, threat-specific risk, and risk by disclosure.
- **Awareness and anxiety.** 98/132 reflections described a shift in risk perception; 63 of those 98 came with negative emotion (§4.1.1–4.1.2); 32/132 showed skepticism about the tool's output (§4.1.3).
- **Adaptive versus extreme self-censorship.** 87/132 described moderate edits that kept the post's purpose; 25/132 described not posting, deleting or leaving Reddit, most often tied to "privacy fatigue" (§4.2).
- **Imagined outcomes.** 79/132 ended with the character evading re-identification, of which 61 posted (55 de-risking with PRE help) and the rest avoided or gave up posting; 11/132 ended in re-identification, 6 of them despite using the PRE; 41/132 said the PRE flagged risks without helping address them (§4.3).
- **Numbers were misread.** Some participants read k = 20 as a 1-in-20 chance of re-identification rather than one of 20 matching people; misreadings occurred only with numeric designs (§4.4). No design was significantly preferred (Plackett–Luce).
- **Sample limits.** 68.2% white, 88.6% under 50, US-only, crowd-workers likely more tech-savvy, Reddit-specific norms (§5.2).

### AI surveillance as a chilling mechanism: argued, not measured

- Forethought (Cotton-Barratt and Hadshar, 2026-04-13) lists surveillance among deliberate "ugly" AI attacks on epistemics: AI "could monitor people's communications in much more fine-grained ways, and punish them when they appear to be thinking along undesirable lines" (The good, the bad and the ugly - AI impacts on epistemics). Argument, no data.
- The library has no study measuring chilling from AI monitoring, automated inference about users, or AI-mediated enforcement. The nearest measured case is non-AI dataveillance news and notifications (Festic et al.).

### Empathetic assistants and disclosure

- Wang’s highly empathetic legal-assistant response also increases companionship, anthropomorphism and encouragement to disclose, so empathy alone is not independently randomized. [Empathetic responses by AI legal assistants and user over-disclosure: evidence from an online survey experiment f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Empathetic%20responses%20by%20AI%20legal%20assistants%20and%20user%20over-disclosure%20evidence%20from%20an.md)

## Views

| Who | View | Weight | Sources |
|---|---|---|---|
| Festic, Büchi, Latzer and Odermatt (Univ. of Zurich, ZHAW) | Dataveillance produces causal, if small, self-censorship of everyday legitimate communication; real-world chilling is probably larger because participants trusted the university and already lived under baseline dataveillance; a "subtle relinquishing of autonomy" matters for democratic participation. Suggest raising dataveillance knowledge without inducing chilling as a policy route. | Strong on proximal comfort effects; the "underestimate" claim rests on focus-group self-assessment; the democratic-harm claim is extrapolation. Authors also say protective restraint must be distinguished from chilling. | [source note v1](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md); full text p. 1, 10–11 |
| Library reader (dot draft, retained in the source note) | Stronger evidence for proximal responses than for persistent censorship or democratic effects. | Reviewer judgement; consistent with the between-person results. | [source note v1](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md) |
| Wang, Carpenetti, Desmarais and Rajtmajer (NSF-funded, award #2247723) | Public posting underrepresents private views; larger audiences and low perceived support push users to silence or to conform; platforms could use fact-checking and design to support evidence-based expression. | Hypothesis-generating; associational and self-reported; aims at healthier participation, not maximal posting. | [Silence and Noise v1](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md) |
| Krsek and colleagues | PREs should explain how disclosures can be exploited, explain how estimates are calculated, suggest edits that keep communicative intent, and use intuitive natural language, so they mitigate risk "without unnecessary self-censorship". | Plausible design requirements from imagined scenarios; effect on real re-identification or real silence untested. | [Krsek et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md) |
| Forethought (Cotton-Barratt and Hadshar) | AI surveillance is a deliberate route to degraded epistemics whose chilling effect "could be significant", whether used by states or private actors. | Organization; weight on direction and importance, not on effect size. | The good, the bad and the ugly - AI impacts on epistemics |
| AI Resilience project | Mechanisms built to improve epistemics risk sliding toward "surveillance, censorship/chilling effects, authoritarian assertions over truth or acceptable discourse"; representative governance of systems that steer thought at scale is one safeguard; the trade-off needs research. | Named residual risk in an aspirational endgame sketch; no evidence offered. | AI Resilience - Accelerating Civilisational Resilience in the Era of AI; An Endgame Sketch for Resilient Epistemic Ecosystems |

## Contradictions

- **Title versus measures.** Festic et al. claim dataveillance "inhibits legitimate communication" and give "causal evidence for dataveillance-induced self-censorship", but two of three outcomes are stated comfort or willingness; only search required an action. The effect on communication actually sent is not measured.
- **Within- versus between-person.** Clear within-person chilling coexists with mostly null between-person associations in the same study. The authors read this as situational, not stable, chilling; it also means the study cannot show durable population-level silence.
- **Harmful silence versus protective restraint.** Festic et al. and Wang et al. frame reduced expression mainly as a cost; Krsek et al. count moderate self-censorship (editing identifying details) as the adaptive outcome and only non-posting as harmful. Festic et al. concede reduced disclosure "may reflect a considered response to perceived risks" (full text p. 11). No study measures which kind of restraint occurred.
- **Polarization and expression.** Wang et al. find perceived polarization goes with more expression within less sensitive topics but less expression across the most polarizing topics; the sign depends on the level of comparison.

## Key numbers

| Number | What it is | Source |
|---|---|---|
| 827 of 1,026 | Analysed participants (completed ≥12 of 19 prompts), Swiss panel, Sept–Oct 2023 | [Festic f1](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md) |
| 70% | Per-prompt probability of the dataveillance treatment | [Festic f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md); full text p. 6 |
| 3.69 → 3.77 | Sense of dataveillance, control vs treated prompts (five-point scale) | Festic full text p. 8 |
| −0.17 (CI −0.21 to −0.13) | Within-person change in opinion-sharing comfort, five-point scale | Festic full text p. 8 |
| OR 0.87 / OR 0.77 | Within-person odds of comfortable searching / disclosure under treatment | Festic full text p. 8–9 |
| 17 of 19 | Topics retained after manipulation checks | [Festic f3](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md) |
| 390 + 20 | US survey respondents + interviewees | [Silence and Noise f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md) |
| OR 1.21 / 0.68 / 0.58 | Silence vs community size / perceived support / posting frequency (n = 2,170 responses) | Silence and Noise v2 Table 5 (editor-checked) |
| 29.23% | Respondents who report amplifying their true opinions | Silence and Noise v2 §4.1 (editor-checked) |
| 44 / 132 | Design-fiction participants / reflections | [Krsek f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md) |
| 98, 87, 25, 41 of 132 | Reflections with awareness shift, moderate edits, extreme self-censorship, unmet need for guidance | Krsek arXiv v1 §4 (editor-checked) |

These populations, endpoints and designs differ; none gives a population rate of self-censorship.

## Open questions

No `Q-` note in `20 knowledge/` addresses surveillance, privacy or self-censorship (searched 2026-10-15). Questions the evidence leaves open:

- Does AI-enabled monitoring or inference (as opposed to news about dataveillance) chill expression more, and does it persist?
- How much of measured "chilling" is protective restraint that users would endorse on reflection?
- Do privacy-risk tools with concrete rewrite suggestions reduce re-identification without reducing posting, in a real deployment?

## Gaps

- **No AI surveillance experiment.** Nothing in the library measures chilling from AI monitoring, profiling or automated enforcement.
- **No observed public speech over time.** All three studies use stated comfort, intentions or imagined outcomes; durable effects on what people post are unmeasured.
- **Non-democratic and high-stakes settings.** Festic et al. note their results "cannot be generalized to other political contexts" (full text p. 11). Their literature table (p. 4–5) points to studies not yet in the library: Penney 2016 (Wikipedia traffic after the NSA revelations), Marthews and Tucker 2017 (Google searches), Mak et al. 2024 (Hong Kong national security law), Oz and Yanik 2024 (Turkish X users), Stoycheff 2023, Strycharz and Segijn 2024, Stubenvoll and Binder 2024.
- **Validated privacy-risk estimators.** No source tests a deployed PRE's accuracy or its effect on real re-identification.
- **For the organizer.** The source note [Who, Why, and How: moderation source and post-removal behavior](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%2C%20Why%2C%20and%20How%20Disentangling%20the%20Effects%20of%20Moderation%20Source%2C%20Context%2C%20and%20Language%20on.md) (tagged only with Automated content moderation) builds a constructed "self-censorship" score from posting decline after removals; consider tagging it here too. The Silence and Noise note lists only the arXiv preprint; the v2 PDF states publication in Proc. ACM Hum.-Comput. Interact. 10(6), CSCW152, October 2026, doi 10.1145/3817000, which the note should record as another version.

## Sources

- [Dataveillance inhibits legitimate communication: causal evidence for chilling effects](../sources/Epistemics%20and%20persuasion/2026-10-13/Dataveillance%20inhibits%20legitimate%20communication%20causal%20evidence%20for%20chilling%20effects.md) · tier 1 · paper · 2026
- [Empathetic responses by AI legal assistants and user over-disclosure: evidence from an online survey experiment](../sources/Epistemics%20and%20persuasion/2026-10-14/Empathetic%20responses%20by%20AI%20legal%20assistants%20and%20user%20over-disclosure%20evidence%20from%20an.md) · tier 2 · paper · 2026
- [Silence and Noise: Self-censorship and Opinion Expression on Social Media](../sources/Epistemics%20and%20persuasion/2026-10-13/Silence%20and%20Noise%20Self-censorship%20and%20Opinion%20Expression%20on%20Social%20Media.md) · tier 3 · paper · 2026
- [Supporting Informed Self-Disclosure: Design Recommendations for Presenting AI-Estimates of Privacy Risks to Users](../sources/Epistemics%20and%20persuasion/2026-10-13/Supporting%20Informed%20Self-Disclosure%20Design%20Recommendations%20for%20Presenting%20AI-Estimates%20of.md) · tier 3 · paper · 2026
- [Who, Why, and How: Disentangling the Effects of Moderation Source, Context, and Language on Post-Removal Behavior](../sources/Epistemics%20and%20persuasion/2026-10-13/Who%2C%20Why%2C%20and%20How%20Disentangling%20the%20Effects%20of%20Moderation%20Source%2C%20Context%2C%20and%20Language%20on.md) · tier 3 · paper · 2026
