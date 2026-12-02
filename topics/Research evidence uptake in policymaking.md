---
type: topic
title: "Research evidence uptake in policymaking"
areas: ["The field", "AI policy and governance"]
updated: 2026-10-17
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Research evidence uptake in policymaking

**Scope.** Detailed evidence is organized in [[Legislative scientific expertise and staffing]] and [[Policymaker influence and research outreach]]. How research reaches people who make policy, and whether it changes what they believe, value, recommend or do. The note covers field experiments with mayors, congressional offices, US city nudge partners and trained Pakistani officials. It also covers survey and choice experiments on how officials weigh evidence; filters of politics, hierarchy and organisation; how persuasion incentives shape the way researchers report findings; and reviews and evaluations of briefs, engagement programmes and evidence institutions. Related notes:
- [[AI adoption in government]]: government use of AI, including the Pakistan AI-training trial also used here.
- [[Metascience and research funding experiments]] and [[AI-assisted grant review and research diversity]]: funders testing their own methods, including the Neotec trial of AI advice to grant reviewers.
- [[LLM simulation of human research subjects]]: how well experts, forecasters and LLMs predict research results.
- [[Frontier AI policy priorities and strategy]] and [[AI governance institutions]]: proposals that assume governments can absorb expert advice.

**Read this first.**
- **Keep three outcomes apart.** Stated interest or valuation (surveys, vignettes, hypothetical choices); belief change and recommendations; and actual policy action. Most studies here measure the first two. The table "Interest, belief, action" below sorts every study by what it measured. No study follows research all the way to an enacted policy and its welfare effects.
- **Shared authors.** Mehmood, Naseer and Chen wrote all three training studies, all author working papers; they favour causal-inference training. Toma co-authored the impact-sensitivity study, Numbers Tell, Words Sell and the GenAI-diffusion study. Vivalt and Coville co-authored both World Bank workshop studies; the notes do not say whether the samples overlap. Oliver and Guillot-Wright co-authored both the congressional trial and the engagement mapping.
- **Self-evaluation.** The Penn State Evidence-to-Impact team evaluated its own congressional model. IGL reports on a shadow experiment it brokered and built the AI tool for. The Knight-funded AI-governance evaluation was commissioned by the funders.
- **Selected samples.** Response rates were 17% among Brazilian senior officials, 13% among US federal employees and about 10% in the Spanish follow-up survey. Other samples are evaluation-workshop attendees or a Warwick panel of research-friendly policymakers. These people are already close to evidence.
- **Settings.** Brazil, Spain, Punjab (Pakistan), the US Congress, US cities and federal agencies, World Bank and IDB workshops, one large organisation, and health-sciences brief guidance. Only the Knight evaluation concerns AI-governance research, and it has no counterfactual.
- **Funders.** Toma and Bell acknowledge Centre for Effective Altruism support. The partisan-citation paper lists Sloan, Tides Advocacy, Data for Progress and the Peterson Foundation.

## Overview

- **Contact with research can change what governments do, but the measured effects are modest and concern cheap, simple policies.**
  - Inviting Brazilian mayors to a research session raised reported adoption of taxpayer reminder letters by about 10 points among attenders ([Hjort f2](../sources/The%20field/2026-10-12/How%20Research%20Affects%20Policy%20-%20Brazilian%20Municipalities.md)).
  - A research brief from an ideologically aligned source raised Spanish municipalities' adoption of a Wikipedia tourism policy from 2.55% to about 4.3% ([García-Hombrados f3, f6](../sources/The%20field/2026-10-12/Ideological%20Alignment%20and%20Evidence-Based%20Policy%20Adoption.md)).
  - A matched-researcher partnership raised the odds that congressional offices introduced bills using research-evidence terms (odds ratio 2.86) ([Crowley f2](../sources/The%20field/2026-10-12/Lawmakers%20Use%20of%20Scientific%20Evidence%20Can%20Be%20Improved.md)).
  - US cities adopted the tested nudge after only 27% of 73 trials run with a nudge unit (DellaVigna full text, p. 1).
  - None of these studies measures welfare.
- **Who delivers the evidence, and through which channel, matters as much as the evidence itself.**
  - Spanish municipalities that received the brief from an ideologically opposed source adopted no more than those that received nothing ([García-Hombrados f4](../sources/The%20field/2026-10-12/Ideological%20Alignment%20and%20Evidence-Based%20Policy%20Adoption.md)).
  - Nudges built into a communication the city already sent were adopted 67% of the time, against 12% when the trial needed a new communication. This is observational ([DellaVigna f2](../sources/The%20field/2026-10-12/Bottlenecks%20for%20Evidence%20Adoption.md)).
  - Evidence given to senior staff spread further than evidence given to junior staff ([Shaukat f2](../sources/The%20field/2026-10-12/How%20Do%20Organizations%20Learn%20-%20Diffusion%20of%20GenAI%20Evidence.md)).
  - Congress and think tanks of the two parties cite far less of the same science than chance predicts ([Furnas f2](../sources/The%20field/2026-10-12/Partisan%20Disparities%20in%20the%20Use%20of%20Science%20in%20Policy.md)).
- **Officials process evidence imperfectly, and cheap aids and training help, in surveys and in one team's trials.**
  - US federal employees' valuations of hypothetical programmes rose far less than their impact (elasticity 0.33) ([Toma-Bell f3](../sources/The%20field/2026-10-12/Understanding%20and%20Increasing%20Policymakers%20Sensitivity%20to%20Program%20Impact.md)). A cost-per-person calculator raised it by 0.20 (Toma-Bell full text, p. 4).
  - Wider confidence intervals moved allocations away from action and towards further research ([Vivalt 2023 f2](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md)).
  - In one team's trials in Pakistan, causal-inference training raised officials' recommendations and requests to fund evidence-backed programmes ([Mehmood I f2](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics.md), [Mehmood AI f1](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md)). It also raised tax officers' use of reminders, but only for officers also given causal evidence ([Mehmood II f3](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md)).
- **Researchers who want to persuade switch from numbers to words, and policymakers are moved by it.** Paying senders to persuade raised the share preferring words over numbers by 25 to 29 points. Policymakers' predictions were 22% higher when the researcher was paid to inflate Most receivers took messages at face value ([Numbers Tell f3–f5](../sources/Epistemics%20and%20persuasion/2026-10-12/Numbers%20Tell%20Words%20Sell.md)).
- **The most common tools are the least evaluated, and AI-governance research influence is unmeasured.**
  - Policy briefs: 19 of 22 studies report that readers liked them, but few measure use in decisions ([Arnautu f2, f4](../sources/The%20field/2026-10-12/Use%20and%20Effectiveness%20of%20Policy%20Briefs%20-%20Scoping%20Review.md)). Only 4 of 67 brief-writing guides recommend evaluation ([Derstroff f2](../sources/The%20field/2026-10-12/Guidelines%20for%20Preparing%20Policy%20Briefs%20-%20Scoping%20Review.md)).
  - The one evaluation of a $23 million AI-ethics-and-governance research portfolio has no comparison group ([Knight evaluation f1](../sources/The%20field/2026-10-13/Ethics%20and%20governance%20of%20AI%20evaluation%20report.md)).
  - The best-identified effects come from direct contact (a session, a matched researcher, a course), a trusted or aligned messenger, and existing channels. They act on narrow, ready-to-use actions. A brief alone is the least-tested route.
  - Lead with numbers, and give decision aids such as cost per person, rather than verbal summaries. Expect readers to discount uncertainty and impact size.
  - Track what partners do with research, not whether they found it interesting.

## Facts

**2. Messenger, channel and hierarchy filter uptake**

| Fact | Sources | How well established |
|---|---|---|
| **Seniority.** In one organisation (6,254 employees in 511 divisions sampled), giving generative-AI evidence to senior rather than junior staff raised intended sharing by 14.2 points and the probability of multiple clicks by 15.8 points. | [Shaukat f1, f2](../sources/The%20field/2026-10-12/How%20Do%20Organizations%20Learn%20-%20Diffusion%20of%20GenAI%20Evidence.md) | World Bank working paper 11305, 2026; randomised seeding. The outcomes are clicks, recall and intentions; adoption tables unchecked. Rank bundles networks and roles; response is selective |

**3. Officials weigh evidence imperfectly**

| Fact | Sources | How well established |
|---|---|---|
| **Impact insensitivity and decision aids.** 191 invited federal employees responded (13%). Baseline elasticity of programme valuation to impact: 0.332 (SE 0.072). A calculator showing "annual cost per person impacted" added no new information but raised elasticity by 0.20 (p = 0.024). Showing two programmes side by side raised it by 0.26 (p = 0.001). A general-public sample was less sensitive (0.21). | [Toma-Bell f1–f3](../sources/The%20field/2026-10-12/Understanding%20and%20Increasing%20Policymakers%20Sensitivity%20to%20Program%20Impact.md); aid effects from full text, pp. 1–4 | Preregistered; October 2022 manuscript, later J. Public Economics 2024 (not compared). Hypothetical valuations by evidence-engaged officials; no money moved |
| **Belief updating and uncertainty.** 753 prior/posterior pairs from 378 respondents. In allocation tasks (n = 308), wider confidence intervals cut allocations to cash transfers by 8.4 points and raised allocations to further research by 5.7; larger point estimates raised cash-transfer allocations by 7.1. The authors define "asymmetric optimism" as updating more on good news than bad. | [Vivalt 2023 f1, f2](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md) | March 2023 manuscript; J. Development Economics 2023 version not compared. World Bank and IDB workshop participants; small hypothetical budgets |
| **Local evidence and local advice.** 156 of 190 workshop attendees answered (81 policymakers, 75 practitioners), choosing between hypothetical programmes. Policymakers' odds ratios: 1.28 for a local expert's recommendation, 1.33 for same-country evidence. This implies they would give up about 5 and 5.8 points of enrolment impact for them. | [Vivalt 2024 f1, f2](../sources/The%20field/2026-10-12/Local%20Knowledge%20Formal%20Evidence%20and%20Policy%20Decisions.md); trade-offs from that note's Summary | World Bank working paper, December 2024; selected population. The trade-offs are model-derived; the preference may reflect real relevance |
| **What mayors pay for.** Mayors "are willing to pay to learn the results of evaluation studies, and update their beliefs". They "value larger-sample studies more, while not distinguishing between studies in rich and poor countries". | Abstract in Hjort full text | AER 2021, demand experiment. Only the abstract was checked; the source note does not cover this experiment |
| **Research characteristics did not move expected improvement.** Of 6,296 Brazilian senior officials contacted, 1,091 completed a vignette survey (17%), November 2020 to January 2021. Research characteristics "do not have a statistically significant effect" on expected policy improvement. | [Batista f1, f2](../sources/The%20field/2026-10-12/Do%20Research%20Characteristics%20Matter%20-%20Policymaker%20Evidence%20Preferences.md) | Policy and Society 2026; five-point attitudinal outcomes, ordered logit. Results for interest in evidence are not in the note. Says nothing about adoption |

**4. Training changes how officials act on evidence (one team, three trials)**

| Fact | Sources | How well established |
|---|---|---|
| **Econometrics training, junior deputy ministers.** The training bundled a book, graded essays, prizes, a video lecture by the book's author and a discussion. Among 190 officials, deworming recommendation letters rose by .290 (SE .083) and recommended funds by PKR 401,888 (SE 109,081). Placebo means were 0.174 and PKR 171,812. Ratings of quantitative analysis rose 0.9–1.5 points on a five-point scale; qualitative ratings did not move. Stated willingness to pay rose for RCT evidence and fell for correlational data. | [Mehmood I f1–f4](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics.md) | January 2024 working paper; the companion paper calls this trial unregistered and a pilot. Assignment was conditional on prior book choice. The outcomes are recommendations and stated WTP, not enacted budgets |
| **Tax officers.** 310 Punjab tax officers were randomised to ten hours of econometrics or macroeconomics. Reminder use rose .123 (SE .0543) on a mean of 0.584. Revenue rose PKR 24.53 million (SE 13.65), "significant at the 10% level". The effect appeared only with the causal handout: the interaction was .259 for reminders, while training with the correlational handout gave −.005. | [Mehmood II f1–f4](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md) | May 2024 working paper; preregistered outcomes, though the paper gives two registry IDs. Administrative outcomes for one cohort. Both standardised effects are below the stated minimum detectable effects. The handouts also differ in country and study |
| **AI training, senior deputy ministers.** All 301 ministers in one cohort were randomised to AI-benefits, AI-costs or placebo workshops. Pooled AI training raised the probability of a digitisation funding request by .136 (SE .0589) and the amount by PKR 69,560 (SE 34,052). Reading O'Neil's critique *Weapons of Math Destruction* instead of Cantwell Smith's book lowered request probability by .380 (mean .608). Staff officers who never attended also became more supportive. The authors "cannot directly determine" whether land records were computerised; citizen-portal outcomes cover only 95 of 301 ministers. | [Mehmood AI f1–f4](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) | June 2024 working paper; single-cohort RCT. The AI arms were pooled after the fact. Sharpened q-values for the main outcomes are about .07–.08. The book contrast compares two books, not a book against none |

**5. Format and incentives shape persuasion**

| Fact | Sources | How well established |
|---|---|---|
| **Presentation of AI advice to grant reviewers (related case).** "in around 80% of cases, evaluators do not revise their initial scores after receiving AI input". A randomised, more persuasive explanation raised revisions from 14% to 24% against a neutral one, mainly among external experts. Upward revisions needed the persuasive format. | [Neotec f6, f7](../sources/The%20field/2026-10-12/Building%20evidence%20on%20AI-assisted%20review%20in%20public%20funding%20-%20The%20Neotec%20shadow%20experiment%20with%20CDTI.md) | IGL policy brief, 2026, not peer-reviewed; no tables; IGL built the tool. The inputs are AI scores, not research evidence |

**6. Tools and institutions for uptake are rarely evaluated**

| Fact | Sources | How well established |
|---|---|---|
| **US agencies' evidence capacity.** GAO content-analysed 23 agency self-assessments of capacity to build and use evidence: "We did not corroborate or verify" their findings. Both recommendations to OMB are "Closed – Implemented" (November 2024 action, February 2025 confirmation). | [GAO f1, f2](../sources/AI%20policy%20and%20governance/2026-10-12/GAO%20Evidence%20Capacity%20-%20Self-Assessment%20and%20Public%20Candor.md) | GAO-24-106982 (August 2024). Self-assessments, not measured capacity; closing a recommendation is not evidence of improvement. The draft's claim that two agencies softened public gap descriptions is unchecked |
| **AI ethics and governance research portfolio.** A 2017–2022 multi-donor initiative "supported 39 grantees" with $23,325,884. 30 of 37 invitees were interviewed (81%), and 8 of 37 returned the survey. Seven grantees (18%) reported no impact beyond outputs. | [Knight evaluation f1, f2](../sources/The%20field/2026-10-13/Ethics%20and%20governance%20of%20AI%20evaluation%20report.md); survey and no-impact counts from that note's Key numbers | Caribou Digital retrospective commissioned through the funders; no comparison group; relies on stakeholder reports. The only source here on AI-governance research reaching policy |
| **Proposed institutions.** IFP proposes metascience units "housed in an agency leadership office and entrusted with the authority to mandate pilots or experiments across agency programs". Coefficient Giving's living literature reviews assign a "single expert" accountable for accuracy and show "how conclusions were reached", with revision after publication. | [IFP f1](../sources/The%20field/2026-10-12/Science%20Agencies%20Need%20Metascience%20Units.md); [Living Reviews f1, f2](../sources/The%20field/2026-10-13/Living%20Literature%20Reviews.md) | Proposals and a programme description from organisations, with no outcome evaluation. IFP itself calls the units "an experiment" |

### Policy experiments and implementation transfer

- Brussee defines an experimental-policy dead end as a full year without documentary references and finds 3,172 initiatives still covered six years later; document silence is not measured implementation failure. [Dead Ends and Policy Change in Chinese Experimental Governance f2](../sources/The%20field/2026-10-14/Dead%20Ends%20and%20Policy%20Change%20in%20Chinese%20Experimental%20Governance.md)

- Bold and colleagues report baseline-adjusted learning effects .184 SD for NGO implementation and .021 for government implementation; the .163-SD gap reaches only 10% significance in that specification. [Experimental evidence on scaling up education reforms in Kenya f2](../sources/The%20field/2026-10-14/Experimental%20evidence%20on%20scaling%20up%20education%20reforms%20in%20Kenya.md)

- J-PAL's Teaching at the Right Level case study reports that training or materials alone did not improve learning; adapted versions bundled goals, mentorship, assessment and review. [Teaching at the Right Level to improve learning f2](../sources/The%20field/2026-10-14/Teaching%20at%20the%20Right%20Level%20to%20improve%20learning.md)

- Wang and Yang report 87.7% of selected pilot locations had favorable local economic conditions, averaging 44.2% higher fiscal revenue; policy-pilot results need a transportability check. [Policy Experimentation in China: The Political Economy of Policy Learning f2](../sources/The%20field/2026-10-14/Policy%20Experimentation%20in%20China%20The%20Political%20Economy%20of%20Policy%20Learning.md)

### Regulatory analysis and usable evidence

- Carrigan, Ellig and Xie associate one more analysis-quality point with 3.7 percentage points lower invalidation probability only where agencies explain using analysis; this is conditional regression evidence. [Regulatory Impact Analysis and Litigation Risk f3](../sources/The%20field/2026-10-14/Regulatory%20Impact%20Analysis%20and%20Litigation%20Risk.md)

- Shrader and Mechanick describe an agency unable to use a worker-protection study because occupation-specific estimates and underlying data/code were unavailable. [Engaging economics researchers to improve regulatory analysis f2](../sources/The%20field/2026-10-14/Engaging%20economics%20researchers%20to%20improve%20regulatory%20analysis.md)

### Research organizations and AI adoption

- Pautz and colleagues received 74 completed surveys from 554 invited analysts across 94 UK think tanks, a 13.4% individual response rate. Around 75% of respondents reported professional GenAI experience, but only 8% daily use; the sample does not establish organization-wide adoption. [Pautz f1, f2](../sources/The%20field/2026-10-14/Generative%20artificial%20intelligence%20in%20policy%20analysis%20a%20study%20of%20UK%20think%20tanks.md)

## Interest, belief, action

Each study sorted by the outcome it measured.

| Outcome measured | Studies | What it can show |
|---|---|---|
| Stated interest, perceived usefulness, self-assessment | Batista (expected improvement); Arnautu (appreciation of briefs); GAO (agency self-assessments); Knight evaluation (reported influence) | What officials or grantees say. Not use |
| Valuations or choices among hypothetical programmes | Toma-Bell; Vivalt 2024; Mehmood I (stated WTP) | How evidence is weighed. No money moves |
| Belief change and small-budget allocations | Vivalt 2023; Hjort (demand experiment); García-Hombrados (survey arm); Numbers Tell (predictions) | Updating inside an experiment |
| Diffusion inside an organisation | Shaukat (sharing intentions, clicks); Mehmood AI (staff officers' attitudes) | Spread, not use |
| Recommendations and requests | Mehmood I (letters, funds recommended); Mehmood AI (funding requests) | Officials' proposals, not enacted budgets or working systems |
| Evidence in legislative or policy texts | Crowley (bills with evidence terms); Furnas (citations) | Evidence in the text, not policy quality |
| Adoption or administrative action | Hjort (reported adoption); García-Hombrados (Wikipedia edits); DellaVigna (use at some point after the trial); Mehmood II (reminders, revenue) | Closest to policy. Still not welfare, and not sustained use |
| Theory, inventories, proposals | Christensen; Derstroff; Oliver; IFP; Living Reviews | Frameworks and counts; no effects |

Organizer inference: further down the table, samples get more specific and policies simpler. The adoption effects are real but small in absolute terms (García-Hombrados: 4.3% adoption even in the best arm).

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Mehmood, Naseer, Chen | Causal-inference training raises demand for causal evidence and improves fiscal capacity. AI training shifts elite bureaucrats' views, ideas travel down hierarchies, and fairness critiques of AI may slow digitisation in developing countries. They call it a first-wave finding needing replication. | One team, three working papers, randomised designs | [Mehmood I v1](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics.md), [Mehmood II v1](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md), [Mehmood AI v1](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) |
| Vivalt and Coville | Policymakers update optimistically and under-respond to uncertainty. | Experiment on selected workshop participants | [Vivalt 2023 v1](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md) |
| Vivalt, Coville, KC | Policymakers want contextually relevant evidence and local expertise; this does not show local judgement is wrong. | Hypothetical choices; selected population | [Vivalt 2024 v1](../sources/The%20field/2026-10-12/Local%20Knowledge%20Formal%20Evidence%20and%20Policy%20Decisions.md) |
| Toma and Bell | Impact insensitivity is partly a cognitive burden; simple, portable decision aids reduce it. | Preregistered survey experiment; Centre for Effective Altruism support | [Toma-Bell v1](../sources/The%20field/2026-10-12/Understanding%20and%20Increasing%20Policymakers%20Sensitivity%20to%20Program%20Impact.md) |
| Batista | Receptivity to evidence is distinct from expecting it to improve policy. | Large survey, 17% response | [Batista v1](../sources/The%20field/2026-10-12/Do%20Research%20Characteristics%20Matter%20-%20Policymaker%20Evidence%20Preferences.md) |
| Shaukat, Stegmann, Toma | Organisational hierarchy shapes informal diffusion of evidence. | One organisation; work in progress | [Shaukat v1](../sources/The%20field/2026-10-12/How%20Do%20Organizations%20Learn%20-%20Diffusion%20of%20GenAI%20Evidence.md) |
| IFP (Esche, Gerard, Gustetic) | Put evidence units in agency leadership with authority to mandate experiments, and keep them apart from evaluation offices "overly burdened with compliance exercises". | Organisation: weight on direction. Advocacy; no evidence yet that units work | [IFP v1, v2](../sources/The%20field/2026-10-12/Science%20Agencies%20Need%20Metascience%20Units.md) |
| Coefficient Giving | A consistent, accountable expert voice helps readers learn whose judgement to trust. | Funder; a plausible theory of change, not measured | [Living Reviews v1](../sources/The%20field/2026-10-13/Living%20Literature%20Reviews.md) |
| GAO | OMB should clarify guidance and share assessment methods. | Oversight body; recommendations now closed | [GAO v1](../sources/AI%20policy%20and%20governance/2026-10-12/GAO%20Evidence%20Capacity%20-%20Self-Assessment%20and%20Public%20Candor.md) |
| Etulain, Barry, Horváth (Caribou Digital) | Field-building initiatives need broader participation, a clear mission and impact measurement from the start. | Funder-commissioned retrospective | [Knight evaluation v1](../sources/The%20field/2026-10-13/Ethics%20and%20governance%20of%20AI%20evaluation%20report.md) |
| Cuello (IGL) | Brokers make government experiments possible; AI advice works as a second signal, and its framing can make funding more conservative. | IGL assessing its own role | [Neotec v1–v3](../sources/The%20field/2026-10-12/Building%20evidence%20on%20AI-assisted%20review%20in%20public%20funding%20-%20The%20Neotec%20shadow%20experiment%20with%20CDTI.md) |

**Where they agree.**
- **Contact and trusted messengers matter.** An information session (Hjort), a matched researcher (Crowley), an aligned source (García-Hombrados), credible authors (Arnautu) and a trusted broker (IGL) all point the same way (organizer synthesis).
- **Officials do not weigh evidence neutrally.** They under-respond to uncertainty and impact (Vivalt and Coville; Toma and Bell). They favour local sources (Vivalt, Coville, KC) and politically aligned science or messengers (Furnas; García-Hombrados). They take persuasive framing at face value (de Chaisemartin et al.).
- **The tools are rarely evaluated.** Oliver et al., Arnautu and Dagenais, Derstroff et al., GAO and the Knight evaluation all say so.

**Where they disagree.**
- **Where the bottleneck sits.** The candidates are information (Hjort), organisational inertia (DellaVigna), skills (Mehmood et al.), politics (Furnas; García-Hombrados), cognitive burden (Toma and Bell) and structure (Christensen). Each paper tests one; none compares them.
- **Where to place expertise.** Christensen says no structure is best. IFP picks proximity to leadership plus authority to mandate pilots.
- **How to evaluate briefs.** Arnautu and Dagenais want studies of actual use; Derstroff et al. prefer formative evaluation to attempts at measuring policy impact.

## Contradictions

- **Does evidence quality matter to officials?**
  - Batista: research characteristics do not move expected improvement ([Batista f2](../sources/The%20field/2026-10-12/Do%20Research%20Characteristics%20Matter%20-%20Policymaker%20Evidence%20Preferences.md)).
  - But Hjort's mayors paid more for larger-sample studies (full text), and interval width shifted allocations ([Vivalt 2023 f2](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md)).
  - Training made officials value RCTs over correlations ([Mehmood I f4](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics.md)).
  - Reading: officials respond to quality signals when asked about them directly, but quality is a weak predictor of what gets adopted. Unresolved; the outcomes differ.
- **Local or foreign evidence?** Vivalt, Coville and KC's policymakers preferred same-country evidence (odds ratio 1.33) ([Vivalt 2024 f2](../sources/The%20field/2026-10-12/Local%20Knowledge%20Formal%20Evidence%20and%20Policy%20Decisions.md)). Hjort's mayors did "not distinguish between studies in rich and poor countries" (Hjort full text). The designs differ: a hypothetical programme choice against willingness to pay for information, and no Brazilian study was on offer in Hjort's experiment. Unresolved.
- **Claims stronger than the checked evidence.**
  - Mehmood II says training "improves fiscal capacity" ([v1](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md)). The revenue estimate is significant only at 10%, and both effects are below the stated minimum detectable effects ([f2](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md)). Trust the reminder result more than the revenue result.
  - Mehmood AI's title claims "state capacity". The outcomes are funding requests, and implementation is unobserved ([f2](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md)). The paper gives the citizen-rating gain as about 15% in one place and 10% in another.
  - Neotec: the brief claims "small but consistent improvements" in prediction after AI exposure, then says prediction error increased ([Neotec f5](../sources/The%20field/2026-10-12/Building%20evidence%20on%20AI-assisted%20review%20in%20public%20funding%20-%20The%20Neotec%20shadow%20experiment%20with%20CDTI.md)).

## Key numbers

- **Toma-Bell.** 191 respondents (13%); elasticity 0.332 (SE 0.072); calculator +0.20 (p = 0.024); side-by-side +0.26 (p = 0.001) ([f1, f3](../sources/The%20field/2026-10-12/Understanding%20and%20Increasing%20Policymakers%20Sensitivity%20to%20Program%20Impact.md); full text).
- **Vivalt 2023.** 378 respondents, 753 pairs; wider intervals −8.4 points to cash transfers, +5.7 to research; larger estimates +7.1 ([f1, f2](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md)).
- **Vivalt 2024.** 156 of 190 respondents (81 policymakers); odds ratios 1.28 (local expert) and 1.33 (same-country evidence) ([f1, f2](../sources/The%20field/2026-10-12/Local%20Knowledge%20Formal%20Evidence%20and%20Policy%20Decisions.md)).
- **Batista.** 1,091 of 6,296 (17%) ([f1](../sources/The%20field/2026-10-12/Do%20Research%20Characteristics%20Matter%20-%20Policymaker%20Evidence%20Preferences.md)).
- **Mehmood I.** 190 officials; letters +.290 (SE .083); funds +PKR 401,888 (SE 109,081) ([f2](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics.md)).
- **Mehmood II.** 310 officers; reminders +.123 (SE .0543); revenue +PKR 24.53 million (SE 13.65); causal-handout interaction .259 (SE .107) ([f2, f3](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md)).
- **Mehmood AI.** 301 ministers; request probability +.136 (SE .0589); amount +PKR 69,560 (SE 34,052); O'Neil book −.380 ([f1, f4](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md)).
- **Shaukat.** Senior seeding: sharing +14.2 points, multiple clicks +15.8; 6,254 sampled ([f1, f2](../sources/The%20field/2026-10-12/How%20Do%20Organizations%20Learn%20-%20Diffusion%20of%20GenAI%20Evidence.md)).
- **Briefs, engagement and institutions** (sources in Facts section 6). Arnautu: 22 studies, 14% RCTs, 86% appreciation. Derstroff: 4 of 67 guides recommend evaluation. Oliver: 513 organisations, 1,923 activities. GAO: 23 unverified agency self-assessments. Knight: 39 grantees, $23,325,884, 7 reporting no impact beyond outputs.
- **Neotec.** About 80% of scores unrevised; persuasive format 24% against neutral 14% ([f6, f7](../sources/The%20field/2026-10-12/Building%20evidence%20on%20AI-assisted%20review%20in%20public%20funding%20-%20The%20Neotec%20shadow%20experiment%20with%20CDTI.md)).

## Open questions

- **Q- notes.** None of the `20 knowledge/` questions bears directly on research uptake (checked 2026-10-15).
- **Follow-ups:**
  - Does any intervention move enacted policy or its effects, rather than requests, bill language or reported adoption?
  - How does AI-safety and AI-policy research reach decision-makers in governments and frontier AI companies, and has anyone measured it?
  - Do the Mehmood–Naseer–Chen training effects replicate with another team or in another country?
  - Would a matched-researcher partnership like Crowley's raise evidence use among AI policy staff?
  - Does messenger alignment matter more for ideologically loaded evidence, as García-Hombrados et al. suggest? AI-risk evidence is increasingly partisan.
  - Wider intervals moved allocations towards "further research" and away from action ([Vivalt 2023 f2](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md)).
  - Does senior seeding turn into adoption ([Shaukat f2](../sources/The%20field/2026-10-12/How%20Do%20Organizations%20Learn%20-%20Diffusion%20of%20GenAI%20Evidence.md))?

## Gaps

- **Not yet imported.** "A Research Agenda for Making Evidence Useful, Usable and Used" (Harvard working paper RWP26-003, July 2026). Its journal version is in Nature Human Behaviour, 2026-09-17, DOI 10.1038/s41562-026-02593-3.
- **Results read only in full texts, not in source notes.** The DellaVigna overall adoption rate, forecasts and staff-turnover figures; the Toma-Bell decision-aid effects; and Hjort's demand experiment (abstract only). Their source notes should add them.
- **Results not read anywhere in the library.** Batista's results on interest in evidence (no full text; every route blocked). Shaukat's adoption tables. Hjort's tables and supplementary appendix. The García-Hombrados and Numbers Tell online appendices. The online appendix of econometrics training I. The P = .55 quality comparison in Furnas et al.
- **Final versions not compared.** Vivalt and Coville (J. Development Economics 2023), Toma and Bell (J. Public Economics 2024) and DellaVigna et al. (JPE 2024) are read in manuscript editions. Numbers Tell is read in the July 2026 accepted manuscript; UCL lists the AER article as 2027, in press, and its DOI does not yet resolve.
- **Coverage.**
  - No study of how AI-policy or AI-safety research reaches decision-makers, in governments or at frontier AI companies. The Knight evaluation is the closest, and it has no counterfactual.
  - No study measures welfare or the quality of enacted law.
  - No head-to-head comparison of briefs, meetings, partnerships and training.
  - Legislative staff and training evidence is now organized in [[Legislative scientific expertise and staffing]], and the added outreach trials in [[Policymaker influence and research outreach]]. Causal think-tank and media influence on policy quality remains unresolved.
- **Fit of tagged sources (for the organizer).** Living Literature Reviews is a funder's programme description with no evidence on uptake. It stays as a format proposal, but its tie to this topic is thin. Neotec concerns AI advice to grant reviewers, not research evidence, and is kept only as a related presentation case. Neither tag needs removing.

## Sources

- [AI Education as State Capacity: Experimental Evidence from Pakistan](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) · tier 1 · paper · 2024
- [Bottlenecks for Evidence Adoption](../sources/The%20field/2026-10-12/Bottlenecks%20for%20Evidence%20Adoption.md) · tier 1 · paper · 2024
- [Guidelines and recommendations for preparing policy briefs from research into policy-making in health sciences: a scoping review](../sources/The%20field/2026-10-12/Guidelines%20for%20Preparing%20Policy%20Briefs%20-%20Scoping%20Review.md) · tier 1 · paper · 2026
- [How Do Organizations Learn? The Diffusion of Scientific Evidence on Generative AI](../sources/The%20field/2026-10-12/How%20Do%20Organizations%20Learn%20-%20Diffusion%20of%20GenAI%20Evidence.md) · tier 1 · report · 2026
- [How do policymakers update their beliefs?](../sources/The%20field/2026-10-12/How%20Do%20Policymakers%20Update%20Their%20Beliefs.md) · tier 1 · paper · 2023
- [How Research Affects Policy: Experimental Evidence from 2,150 Brazilian Municipalities](../sources/The%20field/2026-10-12/How%20Research%20Affects%20Policy%20-%20Brazilian%20Municipalities.md) · tier 1 · paper · 2021
- [Ideological Alignment and Evidence-Based Policy Adoption](../sources/The%20field/2026-10-12/Ideological%20Alignment%20and%20Evidence-Based%20Policy%20Adoption.md) · tier 1 · paper · 2026
- [Lawmakers' use of scientific evidence can be improved](../sources/The%20field/2026-10-12/Lawmakers%20Use%20of%20Scientific%20Evidence%20Can%20Be%20Improved.md) · tier 1 · paper · 2021
- [Local Knowledge, Formal Evidence, and Policy Decisions](../sources/The%20field/2026-10-12/Local%20Knowledge%20Formal%20Evidence%20and%20Policy%20Decisions.md) · tier 1 · report · 2024
- [Numbers Tell, Words Sell](../sources/Epistemics%20and%20persuasion/2026-10-12/Numbers%20Tell%20Words%20Sell.md) · tier 1 · paper · 2027
- [Partisan disparities in the use of science in policy](../sources/The%20field/2026-10-12/Partisan%20Disparities%20in%20the%20Use%20of%20Science%20in%20Policy.md) · tier 1 · paper · 2025
- [Training Policymakers in Econometrics](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics.md) · tier 1 · paper · 2024
- [Training Policymakers in Econometrics II: Tax Officers and Fiscal State Capacity](../sources/The%20field/2026-10-12/Training%20Policymakers%20in%20Econometrics%20II%20-%20Tax%20Officers.md) · tier 1 · paper · 2024
- [Understanding and increasing policymakers’ sensitivity to program impact](../sources/The%20field/2026-10-12/Understanding%20and%20Increasing%20Policymakers%20Sensitivity%20to%20Program%20Impact.md) · tier 1 · paper · 2024
- [Use and effectiveness of policy briefs as a knowledge transfer tool: a scoping review](../sources/The%20field/2026-10-12/Use%20and%20Effectiveness%20of%20Policy%20Briefs%20-%20Scoping%20Review.md) · tier 1 · paper · 2021
- [Building evidence on AI-assisted review in public funding: The Neotec shadow experiment with CDTI](../sources/The%20field/2026-10-12/Building%20evidence%20on%20AI-assisted%20review%20in%20public%20funding%20-%20The%20Neotec%20shadow%20experiment%20with%20CDTI.md) · tier 2 · report · 2026
- [Dead Ends and Policy Change in Chinese Experimental Governance](../sources/The%20field/2026-10-14/Dead%20Ends%20and%20Policy%20Change%20in%20Chinese%20Experimental%20Governance.md) · tier 2 · paper · 2026
- [Do research characteristics matter? Policymakers’ interest in evidence and expectations about policy improvement](../sources/The%20field/2026-10-12/Do%20Research%20Characteristics%20Matter%20-%20Policymaker%20Evidence%20Preferences.md) · tier 2 · paper · 2026
- [Engaging economics researchers to improve regulatory analysis](../sources/The%20field/2026-10-14/Engaging%20economics%20researchers%20to%20improve%20regulatory%20analysis.md) · tier 2 · report · 2026
- [Ethics and governance of AI: evaluation report](../sources/The%20field/2026-10-13/Ethics%20and%20governance%20of%20AI%20evaluation%20report.md) · tier 2 · report · undated
- [Evidence-Based Policymaking: Agencies Need Additional Guidance to Assess Their Capacity](../sources/AI%20policy%20and%20governance/2026-10-12/GAO%20Evidence%20Capacity%20-%20Self-Assessment%20and%20Public%20Candor.md) · tier 2 · report · 2024
- [Experimental evidence on scaling up education reforms in Kenya](../sources/The%20field/2026-10-14/Experimental%20evidence%20on%20scaling%20up%20education%20reforms%20in%20Kenya.md) · tier 2 · paper · 2018
- [Generative artificial intelligence in policy analysis: a study of UK think tanks](../sources/The%20field/2026-10-14/Generative%20artificial%20intelligence%20in%20policy%20analysis%20a%20study%20of%20UK%20think%20tanks.md) · tier 2 · paper · 2026
- [Policy Experimentation in China: The Political Economy of Policy Learning](../sources/The%20field/2026-10-14/Policy%20Experimentation%20in%20China%20The%20Political%20Economy%20of%20Policy%20Learning.md) · tier 2 · paper · 2025
- [Regulatory Impact Analysis and Litigation Risk](../sources/The%20field/2026-10-14/Regulatory%20Impact%20Analysis%20and%20Litigation%20Risk.md) · tier 2 · paper · 2024
- [Teaching at the Right Level to improve learning](../sources/The%20field/2026-10-14/Teaching%20at%20the%20Right%20Level%20to%20improve%20learning.md) · tier 2 · post · 2022
- [Living Literature Reviews](../sources/The%20field/2026-10-13/Living%20Literature%20Reviews.md) · tier 3 · webpage · undated
- [Science Agencies Need Metascience Units](../sources/The%20field/2026-10-12/Science%20Agencies%20Need%20Metascience%20Units.md) · tier 3 · article · 2026
