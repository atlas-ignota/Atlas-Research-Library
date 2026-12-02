---
type: "source"
kind: "paper"
title: "Deplatforming did not decrease Parler users’ activity on fringe social media"
author: ["Horta Ribeiro, Manoel","Hosseinmardi, Homa","West, Robert","Watts, Duncan J"]
issued: "2023-03-01"
publisher: "PNAS Nexus"
link: "https://doi.org/10.1093/pnasnexus/pgad035"
doi: "10.1093/pnasnexus/pgad035"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Infrastructure deplatforming and service migration"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deplatforming did not decrease Parler users’ activity on fringe social media

**Provenance.** Bib DOI lookup verified the work and supplied March 1 issue metadata; article XML shows March 21 online publication. Full published text read via EuropePMC JATS because publisher fetches returned403 and a PMC helper result was a captcha. [Correction](https://doi.org/10.1093/pnasnexus/pgad159) is the same work's corrigendum, verified separately; it corrects January 11, 2020 to 2021. Deplatforming did not decrease Parler users activity - Full text.

**Who is behind it.** EPFL/Penn computational social-science researchers. Funding includes Mack, Carnegie, Swiss NSF, EU TAILOR, Microsoft Swiss Joint Research Center, Google and gifts from Facebook/Google/Microsoft. Authors declare no competing interest. Nielsen grants data access; underlying data cannot be shared under an editorial exemption.

## Facts

- Nielsen panels comprise76,677 desktop and36,028 mobile U.S.users from August 2020–June 2021, weighted for representativeness (Introduction). Matched difference-in-differences sample "N = 996" consists of400 desktop and596 mobile users (Results/Methods). Original longitudinal panel analysis,2020–2021. ^f1
- Estimated daily activity on Parler fell7.4 percentage points desktop and17.6 mobile; activity on other fringe services rose10.9 and15.9 points respectively (Results,Fig.2E). The net change across Parler plus other fringe services was "small and not statistically significant". Original estimates, not raw global-user counts. ^f2
- The abstract's "95% CI" intervals for other-fringe effects are[5.9,15.9] desktop and[10.2,21.7] mobile. Body instead prints desktop lower bound5.8; both are recorded rather than silently harmonized (Abstract/Results). ^f3
- The paper defines the shutdown window through February 25, 2021 and says relaunch occurred then (Results). That conflicts with observed February 15 functionality in [[Parler returns through SkySilk - February 2021]]; do not use this study for first reachability. Quote anchor: "February 25". ^f4

## Views

- Authors argue isolated platform deplatforming did not reduce aggregate fringe-service activity because users substituted other services. They recommend attention to the wider ecosystem and passive consumption (Discussion). Their causal interpretation depends on parallel-trend/DiD assumptions; no universal efficacy estimate is claimed. ^v1

## Summary

The paper moves beyond visible posting on one or two platforms by following individual users' desktop/mobile activity, including consumption without posting. Matched December Parler users are compared with users of other fringe services, with demographics/baseline behavior matching and clustered uncertainty. The estimated reductions on Parler were offset by increases on services such as Gab, Rumble and Telegram.

Its outcome is probability of visiting a set of platforms. It does not measure hateful messages consumed, threats prevented, revenue, infrastructure workload continuity or offline harm. The event combined hosting withdrawal, app-store changes and extraordinary political events, so the estimate is not a clean AWS-only causal effect.

## Key numbers

- 112,705 total panel users;996 in matched analysis (Abstract/Methods).
- Other-fringe daily activity+10.9 pp desktop,+15.9 pp mobile (Results/Fig.2).
- No statistically significant net decline in combined fringe activity (Results).

## Methods and limits

- Difference-in-differences requires identifying assumptions; exceptional unrest and contemporaneous moderation complicate generalization.
- Private Nielsen data restrict independent reproduction.
- Correction and chronology/interval discrepancies noted above; web activity can include visits to a defunct domain.
