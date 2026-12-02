---
type: topic
title: "Social-media exposure interventions and political influence"
areas: ["Epistemics and persuasion"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Social-media exposure interventions and political influence

**Scope.** Field interventions on feeds, source exposure, reshares and voting messages, plus measurement of alleged influence-network disruption. LLM slant and ranking mechanisms remain in [[Feed ranking, LLM political bias and polarization]]; AI-specific persistence is in [[Durability and behavioral transfer of AI persuasion]].

## Overview

- **Bail and colleagues report a Republican attitude shift under their paid opposing-view bot intervention, with no corresponding statistically detected Democratic assignment effect.** [Bail et al. 2018 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Exposure%20to%20opposing%20views%20on%20social%20media%20can%20increase%20political%20polarization.md)
- **Levy reports a small reduction in affective polarization for counter-attitudinal versus pro-attitudinal exposure.** [Levy 2021 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20Media%2C%20News%20Consumption%2C%20and%20Polarization%20Evidence%20from%20a%20Field%20Experiment.md)
- **Nyhan and colleagues report bounded short-run attitude nulls after reducing like-minded exposure on Facebook.** [Nyhan et al. 2023 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Like-minded%20sources%20on%20Facebook%20are%20prevalent%20but%20not%20polarizing.md)
- **Bond and colleagues’ 2010 voting-message trial distinguishes validated turnout effects from the much larger message reach.** [Bond et al. 2012 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/A%2061-million-person%20experiment%20in%20social%20influence%20and%20political%20mobilization.md)
- **DiResta and Graphika distinguish HTTP traffic, topic-community activity and attributed influence networks.** [DiResta 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Russian%20Bots%20Went%20Silent.%20Or%20Did%20They.md) [Kelly 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Did%20the%20Yandex%20Data%20Center%20Strikes%20Silence%20Russian%20Bots%20What%20the%20Data%20Shows.md)

## Facts

**Attitudes and polarization in field experiments**

| Fact | Sources | How well established |
|---|---|---|
| **X: switching the algorithm on moved policy priorities, not partisanship.** 4,965 active US users were assigned to algorithmic or chronological feeds for 7 weeks in summer 2023. Switching on moved priorities toward a conservative agenda by 0.11 SD (95% CI 0.02 to 0.20); the combined attitude index rose 0.12 SD. Switching off changed no attitudes. Partisanship and affective polarization showed precise nulls in both directions. | [X feed f1, f2, f3, f6](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20political%20effects%20of%20X's%20feed%20algorithm.md) | Nature 2026; independent of X; on and off groups self-selected their prior setting; compliance mostly self-reported (85.38%) |
| **X: users switched on began following conservative activists** (+0.18 SD, n = 2,387). Effects were concentrated among Republicans and Independents in a sample that was 46% Democrat and 21% Republican. | [X feed f5, f7](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20political%20effects%20of%20X's%20feed%20algorithm.md) | Same; not formal mediation |
| **Facebook and Instagram deactivation before the 2020 election.** 19,857 Facebook and 15,585 Instagram users were randomised to deactivate for six weeks (estimate: 5 weeks of individual deactivation). Political participation fell 0.167 SD (Facebook) and 0.090 SD (Instagram), mainly online. Turnout effects above about 1.6 pp are ruled out. | [Deactivation f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20effects%20of%20Facebook%20and%20Instagram%20on%20the%202020%20election%20-%20A%20deactivation%20experiment.md) | PNAS 2024; preregistered; Meta-funded with Meta co-authors; paid volunteers only |
| **Deactivation did not detectably change polarization.** Affective polarization −0.031 SD (Facebook, Q = 0.189) and −0.030 SD (Instagram, Q = 0.190); issue-polarization effects beyond ±0.04 SD ruled out. | [Deactivation f5](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20effects%20of%20Facebook%20and%20Instagram%20on%20the%202020%20election%20-%20A%20deactivation%20experiment.md) | Same |
| **Deactivation: vote choice and knowledge.** The Trump-vote variable fell 0.026 units (P = 0.015, Q = 0.076), just short of the preregistered threshold; that is 1.16 pp of two-party share within the sample. News knowledge fell 0.098 SD, and belief in three false statements fell. | [Deactivation f3, f4, f6](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20effects%20of%20Facebook%20and%20Instagram%20on%20the%202020%20election%20-%20A%20deactivation%20experiment.md) | Same; vote self-reported; differential attrition, Lee bounds still exclude zero |
| **Bluesky feeds changed exposure and one norm measure, not behaviour.** The diversified extremity feed (fewer superposters, less toxicity, more constructive posts) raised accuracy about prescriptive norms by 3.42 scale points before the election (P = 0.028). Engagement ranking produced underperception, not the predicted overperception, of norms. Neither feed changed users' own engagement with moralized or toxic content. | [Bluesky f2, f3, f5, f6](../sources/Epistemics%20and%20persuasion/2026-10-12/Redesigning%20algorithms%20to%20intervene%20on%20social%20norm%20misperceptions%20during%20a%20national%20election.md) | Registered Report; heavy early dropout, relaxed exclusion rule and condition-mean imputation |
| **Bluesky: sectarianism effect did not survive correction.** Engagement ranking raised sectarianism after the election at P = 0.025, adjusted P = 0.147. Only 13.6% of participants ever engaged with toxic content; the top 5% of users accounted for 75% of it. | [Bluesky f7, f8](../sources/Epistemics%20and%20persuasion/2026-10-12/Redesigning%20algorithms%20to%20intervene%20on%20social%20norm%20misperceptions%20during%20a%20national%20election.md) | Exploratory |
| **Prosocial Ranking Challenge: a small pooled reduction.** 9,386 desktop users (of 17,095 installers) got one of five rankers or control across Facebook, Reddit and X for six months around the 2024 election. Pooled affective polarization fell 0.027 SD, about a 1.5-point narrowing of the thermometer gap. Significant arms: Uprank Bridging plus Downrank Toxic (−0.042 SD) and Add News (−0.044 SD). No effect on support for partisan violence or on intergroup empathy. | [PRC f1, f2, f8](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Prosocial%20Ranking%20Challenge%20-%20Reducing%20Polarization%20on%20Social%20Media%20without%20Sacrificing%20Engagement.md) | Preprint; run by the rankers' designers; sample 62% Democrat or lean-Democrat |
| **Prosocial rankers: small costs.** Active time fell on Facebook (−0.37 min/day) and Reddit (−0.2) and rose on X (+0.32). Reported experience worsened by 0.038 SD pooled, driven by the arms that inserted content. Endline responses: 3,739. Several preregistered elements changed. | [PRC f3, f4, f5, f6](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Prosocial%20Ranking%20Challenge%20-%20Reducing%20Polarization%20on%20Social%20Media%20without%20Sacrificing%20Engagement.md) | Same |

### Exposure interventions and measurement

- De Nadal and Jančárik's Slovak-election commentary argues that attributing the result to a deepfake is reductive, while low average exposure elsewhere cannot establish low Slovak exposure or zero effect. Its encrypted-network and preexisting-distrust explanations are contextual views, without an original exposure panel or causal vote estimate. [de Nadal and Jančárik 2024 f1–f3, v1–v3](../sources/Epistemics%20and%20persuasion/2026-10-18/Beyond%20the%20deepfake%20hype%20-%20The%20Slovak%20case.md)

- CETaS's 2024 review combines three US deepfake case analyses with workshops involving 47 experts. Roughly 1% of sampled Harris-parody amplifiers account for 96% of sampled interactions, while nine of ten leading Secret Service-image amplifiers identify it as fake. Engagement includes debunking; insufficient voter data, rather than identified zero effect, underlies the lack of measurable election-result impact. [Stockwell et al. 2024 f1–f4, v1–v3](../sources/Epistemics%20and%20persuasion/2026-10-18/CETaS%20AI%20influence%20operations%20-%20Safeguarding%20future%20elections%202024.md)

- Demagog's November 2024 Slovak update repeats attributed reach of at least 100,000 on Facebook and a conditional additional 30,000 Instagram views, without deduplicated voters or an inspected calculation. Its report of a third police investigation and the clip's fit with existing fraud narratives supplies dissemination/legal history, without a causal electoral-effect estimate. [Kováčik and Frankovská 2024 f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Slovak%20audio%20reach%20and%20investigations%20-%20Demagog%20CEDMO%202024.md)
- **Bagchi et al. (2024-09-27).** Their analysis reports a decline of "around 24%" in the untrustworthy-news view fraction during an overlapping period (main text/Figure1; 2024-09-27v1; original reanalysis). [Bagchi et al. 2024 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20media%20algorithms%20can%20curb%20misinformation%2C%20but%20do%20they.md)

- **Bail et al. (2018-08-28).** Figure 3 gives Republican "ITT = 0.12" on a seven-point conservatism scale, p = .008; the Democratic assignment effect is −.02, p = .45 (original result), distinct from larger compliance-scaled estimates. [Bail et al. 2018 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Exposure%20to%20opposing%20views%20on%20social%20media%20can%20increase%20political%20polarization.md)

- **Jones et al. (2017-04-26).** The corrected author PDF reports adjusted turnout gain about 0.23 percentage points, "p = 0.0404"; its post-stratified estimate is about 0.24 points, p = .0266 (p. 4; original study). [Jones et al. 2017 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20influence%20and%20political%20mobilization%20Further%20evidence%20from%20a%20randomized%20experiment%20in.md)

- **Bergeron-Boutin et al. (2026-07-31).** contemporaneous Facebook source-strike exposure measurement only 19–31October2020 due to logging issues, whereas Instagram measure covers whole study. Not a three-month contemporaneous Facebook measurement. "12-day period" (Treatment effects on content exposure and participant attitudes). As of 2026-07 article; 2020 experiment; original source. [Bergeron-Boutin et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Untrustworthy%20sources%20on%20Facebook%20and%20Instagram%20in%202020%20Concentrated%20exposure%20but%20no%20attitud.md)

- **Nyhan et al. (2023-07-27).** seven of eight primary point estimates within±.03 SD; vote-choice/candidate-evaluation result .056 SD has wider equivalence bounds. Source estimates leanings of sources, not individual posts' ideological slant. "less precise null" (Treatment effects on attitudes). As of 2023-07-27 article; 2020 experiment; original source. [Nyhan et al. 2023 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Like-minded%20sources%20on%20Facebook%20are%20prevalent%20but%20not%20polarizing.md)

- **DiResta (2026-10-14).** DiResta distinguishes Cloudflare HTTP requests from "accounts posting political content": these count different populations, so the traffic chart alone cannot identify social-account disruption. (§3, What does the Cloudflare chart actually show?; as of 2026-10-14; reported from [the cited original](https://radar.cloudflare.com/)). [DiResta 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Russian%20Bots%20Went%20Silent.%20Or%20Did%20They.md)

- **Kelly (2026-10-13).** Its October 11–12 figures were "only partly collected" when the data were pulled on October 13, so the newest totals were explicitly provisional. (What the evidence does not establish; as of 2026-10-13; original source). [Kelly 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Did%20the%20Yandex%20Data%20Center%20Strikes%20Silence%20Russian%20Bots%20What%20the%20Data%20Shows.md)

- **Bond et al. (2012-09).** Social-message recipients were "more likely to vote": +0.39 percentage points versus control (SE 0.17, p=.02); informational-message effect was 0.00 points (p=.98; pp. 295–296; original experiment). [Bond et al. 2012 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/A%2061-million-person%20experiment%20in%20social%20influence%20and%20political%20mobilization.md)

- **Guess et al. (2023-07-28).** sample effect−.069 SD with adjusted p<.01; population effect−.053 SD with adjusted p=.157. Population hypothesis is not significant after adjustment. "News knowledge" (Table1, printed p.4). As of 2023-07-28; experiment2020; original source. [Guess et al. 2023 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Reshares%20on%20social%20media%20amplify%20political%20news%20but%20do%20not%20detectably%20affect%20beliefs%20or%20opin.md)

- **Levy (2021-03-01).** The "counter-attitudinal treatment" versus the pro-attitudinal treatment reduces affective polarization by about .03 SD ITT and .06 SD among induced subscribers (pp. 833/860; original result), not versus no intervention. [Levy 2021 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20Media%2C%20News%20Consumption%2C%20and%20Polarization%20Evidence%20from%20a%20Field%20Experiment.md)

- **Guess et al. (2023-07-28).** On-platform political engagement had a "negative impact":−.117SD on Facebook and−.090SD on Instagram(p.4; same edition; original results, correction review outstanding). [Guess et al. 2023 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/How%20do%20social%20media%20feed%20algorithms%20affect%20attitudes%20and%20behavior%20in%20an%20election%20campaign.md)

## Views

- **Bail et al. (2018-08-28).** The authors warn that some attempts to diversify partisan exposure can backfire, while explicitly limiting generalization beyond the studied setting. [Bail et al. 2018 v1](../sources/Epistemics%20and%20persuasion/2026-10-14/Exposure%20to%20opposing%20views%20on%20social%20media%20can%20increase%20political%20polarization.md)
- **Nyhan et al. (2023-07-27).** Authors argue the precisely bounded short-run nulls challenge simple echo-chamber remedies. They expressly note that decreasing exposure need not mirror increasing it and that prior cumulative exposure is outside the design. [Nyhan et al. 2023 v1](../sources/Epistemics%20and%20persuasion/2026-10-14/Like-minded%20sources%20on%20Facebook%20are%20prevalent%20but%20not%20polarizing.md)

## Contradictions

- Bail et al.’s conservatism outcome and Levy’s affective-polarization outcome measure different responses under different exposure treatments; they do not establish one universal direction of influence. [Bail et al. 2018 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Exposure%20to%20opposing%20views%20on%20social%20media%20can%20increase%20political%20polarization.md)
- The source note for the 2023 chronological-feed paper explicitly leaves two errata unread, so its original-edition estimates retain that limitation. [Guess et al. 2023 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/How%20do%20social%20media%20feed%20algorithms%20affect%20attitudes%20and%20behavior%20in%20an%20election%20campaign.md)

## Key numbers

| Measure | Quantity and boundary | Source |
|---|---|---|
| Bail Republican assignment effect | 0.12 on seven-point conservatism; p=.008 | [Bail et al. 2018 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Exposure%20to%20opposing%20views%20on%20social%20media%20can%20increase%20political%20polarization.md) |
| 2010 social voting message | +0.39 percentage points validated turnout versus control | [Bond et al. 2012 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/A%2061-million-person%20experiment%20in%20social%20influence%20and%20political%20mobilization.md) |
| Levy exposure comparison | About −0.03 SD affective polarization, counter- versus pro-attitudinal treatment | [Levy 2021 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20Media%2C%20News%20Consumption%2C%20and%20Polarization%20Evidence%20from%20a%20Field%20Experiment.md) |

## Open questions

## Gaps

Platform, treatment, paid participation, exposure duration and outcome definitions differ. The original 2023 chronological-feed estimates still carry the source note’s unread-errata limitation, and provisional October activity counts cannot establish attributed network removal.

## Sources

- [A 61-million-person experiment in social influence and political mobilization](../sources/Epistemics%20and%20persuasion/2026-10-14/A%2061-million-person%20experiment%20in%20social%20influence%20and%20political%20mobilization.md) · tier 1 · paper · 2012-09
- [Exposure to opposing views on social media can increase political polarization](../sources/Epistemics%20and%20persuasion/2026-10-14/Exposure%20to%20opposing%20views%20on%20social%20media%20can%20increase%20political%20polarization.md) · tier 1 · paper · 2018-08-28
- [How do social media feed algorithms affect attitudes and behavior in an election campaign?](../sources/Epistemics%20and%20persuasion/2026-10-14/How%20do%20social%20media%20feed%20algorithms%20affect%20attitudes%20and%20behavior%20in%20an%20election%20campaign.md) · tier 1 · paper · 2023-07-28
- [Like-minded sources on Facebook are prevalent but not polarizing](../sources/Epistemics%20and%20persuasion/2026-10-14/Like-minded%20sources%20on%20Facebook%20are%20prevalent%20but%20not%20polarizing.md) · tier 1 · paper · 2023-07-27
- [Reshares on social media amplify political news but do not detectably affect beliefs or opinions](../sources/Epistemics%20and%20persuasion/2026-10-14/Reshares%20on%20social%20media%20amplify%20political%20news%20but%20do%20not%20detectably%20affect%20beliefs%20or%20opin.md) · tier 1 · paper · 2023-07-28
- [Social influence and political mobilization: Further evidence from a randomized experiment in the 2012 U.S. presidential election](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20influence%20and%20political%20mobilization%20Further%20evidence%20from%20a%20randomized%20experiment%20in.md) · tier 1 · paper · 2017-04-26
- [Social media algorithms can curb misinformation, but do they?](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20media%20algorithms%20can%20curb%20misinformation%2C%20but%20do%20they.md) · tier 1 · paper · 2024-09-27
- [Social Media, News Consumption, and Polarization: Evidence from a Field Experiment](../sources/Epistemics%20and%20persuasion/2026-10-14/Social%20Media%2C%20News%20Consumption%2C%20and%20Polarization%20Evidence%20from%20a%20Field%20Experiment.md) · tier 1 · paper · 2021-03-01
- [The Prosocial Ranking Challenge: Reducing Polarization on Social Media without Sacrificing Engagement](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Prosocial%20Ranking%20Challenge%20-%20Reducing%20Polarization%20on%20Social%20Media%20without%20Sacrificing%20Engagement.md) · tier 1 · paper · 2026-03-20
- [Untrustworthy sources on Facebook and Instagram in 2020: Concentrated exposure but no attitudinal effects](../sources/Epistemics%20and%20persuasion/2026-10-14/Untrustworthy%20sources%20on%20Facebook%20and%20Instagram%20in%202020%20Concentrated%20exposure%20but%20no%20attitud.md) · tier 1 · paper · 2026-07-31
- [Beyond the deepfake hype: AI, democracy, and “the Slovak case”](../sources/Epistemics%20and%20persuasion/2026-10-18/Beyond%20the%20deepfake%20hype%20-%20The%20Slovak%20case.md) · tier 1 · article · 2024
- [AI-Enabled Influence Operations: Safeguarding Future Elections](../sources/Epistemics%20and%20persuasion/2026-10-18/CETaS%20AI%20influence%20operations%20-%20Safeguarding%20future%20elections%202024.md) · tier 1 · report · 2024
- [Did the Yandex Data Center Strikes Silence Russian Bots? What the Data Shows](../sources/Epistemics%20and%20persuasion/2026-10-14/Did%20the%20Yandex%20Data%20Center%20Strikes%20Silence%20Russian%20Bots%20What%20the%20Data%20Shows.md) · tier 2 · article · 2026-10-13
- [Redesigning algorithms to intervene on social norm misperceptions during a national election](../sources/Epistemics%20and%20persuasion/2026-10-12/Redesigning%20algorithms%20to%20intervene%20on%20social%20norm%20misperceptions%20during%20a%20national%20election.md) · tier 2 · paper · 2026-05-27
- [The effects of Facebook and Instagram on the 2020 election: A deactivation experiment](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20effects%20of%20Facebook%20and%20Instagram%20on%20the%202020%20election%20-%20A%20deactivation%20experiment.md) · tier 2 · paper · 2024-05-13
- [The political effects of X’s feed algorithm](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20political%20effects%20of%20X's%20feed%20algorithm.md) · tier 2 · paper · 2026-02-18
- [The Russian Bots Went Silent. Or Did They?](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Russian%20Bots%20Went%20Silent.%20Or%20Did%20They.md) · tier 2 · post · 2026-10-14
- [How AI-generated content influenced parliamentary elections in Slovakia: The Slovak Police will investigate the recording for a third time](../sources/Epistemics%20and%20persuasion/2026-10-18/Slovak%20audio%20reach%20and%20investigations%20-%20Demagog%20CEDMO%202024.md) · tier 3 · article · 2024
