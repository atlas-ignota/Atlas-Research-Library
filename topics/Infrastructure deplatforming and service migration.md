---
type: topic
title: "Infrastructure deplatforming and service migration"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Infrastructure deplatforming and service migration

**Scope.** Registrar, app-store, protection and hosting cutoffs; substitute services, restored access, audience displacement and moderation after return. [[Private authority and advance agreements for AI shutdown]] covers contractual authority; [[Bulletproof hosting and enforcement durability]] covers enforcement-resistant hosts.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Measured DNS failure.** Salter's August 5, 2019 probes found 8chan's authoritative nameservers unanswered. This independently measured DNS failure establishes a public-access boundary, while stored content, direct-IP access and alternative paths remain separate endpoints. [8chan DNS failure - August 2019 measurements f1](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20DNS%20failure%20-%20August%202019%20measurements.md).
- **Observed return.** Salter observed 8chan reachable on August 7, 2019 through N.T. Technology addresses and Epik DNS dependencies. This verifies functioning fallback approximately two days after disconnection, without identifying earliest recovery or durable availability. [8chan resurfaces - Independent reachability checks f1](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20resurfaces%20-%20Independent%20reachability%20checks.md).
- **Installed-app access.** Apple told Congress that existing Parler installations could still access the app after store removal. This provider account separates control of distribution from termination of the backend service. [Apple response to Congress on Parler removal f4](../sources/AI%20infrastructure%20security/2026-10-17/Apple%20response%20to%20Congress%20on%20Parler%20removal.md).
- **Audience displacement.** Horta Ribeiro and colleagues' matched panel estimates lower Parler activity and higher activity on other fringe services after deplatforming. Insignificant net fringe change in this US sample measures audience displacement, rather than survival of original infrastructure. [Deplatforming did not decrease Parler users activity f2](../sources/AI%20infrastructure%20security/2026-10-17/Deplatforming%20did%20not%20decrease%20Parler%20users%20activity.md).

## Facts

### Service-specific withdrawal and observed return

- Brodkin reports 8chan regaining access through BitMitigate on August 5, 2019, before Voxility disconnected the reseller that day. The sequence demonstrates substitution followed by another dependency failure, without exact recovery timestamps. [8chan brief BitMitigate return and Voxility cutoff f1](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20brief%20BitMitigate%20return%20and%20Voxility%20cutoff.md).
- Salter's August 5, 2019 probes found 8chan's authoritative nameservers unanswered. This independently measured DNS failure establishes a public-access boundary, while stored content, direct-IP access and alternative paths remain separate endpoints. [8chan DNS failure - August 2019 measurements f1](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20DNS%20failure%20-%20August%202019%20measurements.md).
- Salter observed 8chan reachable on August 7, 2019 through N.T. Technology addresses and Epik DNS dependencies. This verifies functioning fallback approximately two days after disconnection, without identifying earliest recovery or durable availability. [8chan resurfaces - Independent reachability checks f1](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20resurfaces%20-%20Independent%20reachability%20checks.md).
- Cloudflare announced its September 2022 Kiwi Farms block while saying it had never hosted the forum. Withdrawal of protection is a specific service action; publication time does not identify its precise implementation minute. [Blocking Kiwifarms f1](../sources/AI%20infrastructure%20security/2026-10-17/Blocking%20Kiwifarms.md).
- Ars reports GoDaddy's 24-hour move notice followed by Google's cancellation within hours of transfer. Registrar choices and notice intervals do not establish an observed Daily Stormer outage duration. [Daily Stormer registrar cancellations - August 2017 f1](../sources/AI%20infrastructure%20security/2026-10-17/Daily%20Stormer%20registrar%20cancellations%20-%20August%202017.md).
- ProPublica observed Daily Stormer back through BitMitigate on August 18, 2017, about two calendar days after Cloudflare withdrawal. This verifies a replacement and return, without earliest-request or durability evidence. [Daily Stormer returns through BitMitigate - August 2017 f1](../sources/AI%20infrastructure%20security/2026-10-17/Daily%20Stormer%20returns%20through%20BitMitigate%20-%20August%202017.md).
- Ars separately reports August 15 unreachability, August 16 Russian-domain return and later Cloudflare-related outage. These registrar/protection episodes are distinct, rather than one continuously measured interruption. [Daily Stormer Russian-domain return and Cloudflare outage f1](../sources/AI%20infrastructure%20security/2026-10-17/Daily%20Stormer%20Russian-domain%20return%20and%20Cloudflare%20outage.md).
- DDoS-Guard says complaints and its own analysis prompted withdrawal without official notification. This provider account lacks an operational hour or independent reachability endpoint. [DDoS-Guard terminating services for Kiwi Farms f2](../sources/AI%20infrastructure%20security/2026-10-17/DDoS-Guard%20terminating%20services%20for%20Kiwi%20Farms.md).
- DiamWall's CEO announced protection suspension on September 15, 2022, describing a filtering proxy rather than origin hosting. The statement supplies no independent access-loss measurement or governing contract clause. [DiamWall service continuation of Kiwi Farms f2](../sources/AI%20infrastructure%20security/2026-10-17/DiamWall%20service%20continuation%20of%20Kiwi%20Farms.md).
- Epik's August 2019 statement withheld content delivery but continued registrar service for 8chan. The surviving contemporary reprint illustrates separate service boundaries and reserved denial rights, without independent reachability measurement. [Epik draws line on Acceptable Use - 8chan f2](../sources/AI%20infrastructure%20security/2026-10-17/Epik%20draws%20line%20on%20Acceptable%20Use%20-%208chan.md).

- Murphy's September 2022 Kiwi Farms observations separately bound the move to Epik registration and the later nameserver change; those infrastructure timestamps do not establish the first successful forum access or restoration of every application service. [Murphy 2022 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Kiwi%20Farms%20domain%20lands%20at%20Epik.md).
- Goforth reports Kiwi Farms live by late morning on September 6, 2022 and directly confirms VanwaTech's CDN role; this bounds observed return without identifying first restoration, uninterrupted service or VanwaTech as the origin host. [Goforth 2022 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Kiwi%20Farms%20returns%20through%20VanwaTech%20-%20September%202022.md).
- The January 2021 Parler report observes a reachable holding page about a week after AWS withdrawal while explicitly distinguishing it from a functioning social service; registrar and network-protection leads are secondary or attributed observations rather than conclusive identification of origin hosting. [Bonifacic 2021 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Parler%20holding%20page%20returns%20-%20January%202021.md).
- The February 2021 Parler return report observes existing-account service and traceroutes through CloudRoute, SkySilk and NTT, with Epik registration; these concrete replacement dependencies qualify Parler's claimed independence from Big Tech without establishing the first successful recovery time. [Brodkin 2021 f1, v1](../sources/AI%20infrastructure%20security/2026-10-17/Parler%20returns%20through%20SkySilk%20-%20February%202021.md).
- Cloudflare scheduled withdrawal of 8chan protection for midnight Pacific after notifying the customer; Prince expected replacement providers, and the announcement establishes a planned service cutoff rather than its exact execution time or durable removal. [Prince 2019 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Terminating%20Service%20for%208Chan.md).

- Cloudflare said on August 16, 2017 it had stopped proxying Daily Stormer traffic and answering DNS requests; the completed provider cutoff is not a measurement that the origin was unreachable everywhere. [Why We Terminated Daily Stormer f1](../sources/AI%20infrastructure%20security/2026-10-17/Why%20We%20Terminated%20Daily%20Stormer.md)

### Distribution removal and reinstatement

- Apple told Congress that existing Parler installations could still access the app after store removal. This provider account separates control of distribution from termination of the backend service. [Apple response to Congress on Parler removal f4](../sources/AI%20infrastructure%20security/2026-10-17/Apple%20response%20to%20Congress%20on%20Parler%20removal.md).
- Chen reports Google's January 8, 2021 Parler removal. The contemporary report establishes a distribution-gate action, without demonstrating termination of installed apps, hosted resources or every access route. [Apple threatens Parler and Google removes it - January 2021 f1](../sources/AI%20infrastructure%20security/2026-10-17/Apple%20threatens%20Parler%20and%20Google%20removes%20it%20-%20January%202021.md).
- Axios reports Google Play reinstating Parler downloads on September 2, 2022, 602 calendar days after removal. This dates one channel's restoration rather than continuous service or every provider's reinstatement. [Google brings Parler back to Google Play Store f1](../sources/AI%20infrastructure%20security/2026-10-17/Google%20brings%20Parler%20back%20to%20Google%20Play%20Store.md).

- Google's April 2021 Parler response describes reversible Play distribution suspension conditional on moderation compliance; withdrawing downloads did not establish backend cessation or prevent other installation routes, and Google supplied no precise Parler notice interval. [Isakowitz 2021 f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Google%20response%20to%20Congress%20on%20Parler%20suspension.md).
- The May 2021 Parler report records actual Apple App Store return, distinct from an earlier approval announcement, after a roughly four-month removal interval; the observed distribution endpoint does not itself establish simultaneous recovery of hosting, signup or all platform functionality. [Gold 2021 f1](../sources/AI%20infrastructure%20security/2026-10-17/Parler%20returns%20to%20the%20Apple%20App%20Store.md).

### Policy, adaptation and continuing dependencies

- Cloudflare's August 2022 policy distinguishes discretionary hosted-content removal from generally legal-process-based conduit/security action. The policy predates its Kiwi Farms exception and does not measure enforcement consistency. [Cloudflare abuse policies and approach - August 2022 f1](../sources/AI%20infrastructure%20security/2026-10-17/Cloudflare%20abuse%20policies%20and%20approach%20-%20August%202022.md).
- Spur finds identical interfaces and API paths supporting suspected CloudRouter continuity with 911 Proxy. The comparison provides attribution evidence, without independently establishing common ownership or fully reconstructing the revived network. [CloudRouter - 911 Proxy Resurrected f2](../sources/AI%20infrastructure%20security/2026-10-17/CloudRouter%20-%20911%20Proxy%20Resurrected.md).
- Yen traces Kiwi Farms adaptation to a March 2023 Kiwiflare mention and operator claims of owned bare metal. The account documents asserted learning, without independent architecture or remaining-dependency audit. [Cutting a Hydras Head - Kiwi Farms infrastructure adaptation f1](../sources/AI%20infrastructure%20security/2026-10-17/Cutting%20a%20Hydras%20Head%20-%20Kiwi%20Farms%20infrastructure%20adaptation.md).

- Kuerbis, Mehta and Mueller reproduce broad GoDaddy and more ambiguous Google contractual clauses from the Daily Stormer registrar episode; their 2017 policy analysis supplies historical authority claims and neutrality recommendations, without establishing an exact downtime interval or judicial endorsement. [Kuerbis 2017 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/In%20Search%20of%20Amoral%20Registrars.md).
- Han, Kumar and Durumeric map live misinformation sites to substitute infrastructure providers in 2021; because unreachable and parked sites were excluded, the surviving-site sample and provider anecdotes do not identify a causal or universal short-term-only deplatforming effect. [Han 2022 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Infrastructure%20Providers%20That%20Support%20Misinformation%20Websites.md).

- Voxility said it withdrew reseller-wide connectivity on August 5, 2019 after 8chan's migration, citing prior history; the account describes upstream enforcement, not deletion of every underlying copy. [8chan’s new internet host was kicked off its own host just hours later f1](../sources/AI%20infrastructure%20security/2026-10-17/Voxility%20drops%20Epik%20after%208chan%20migration.md)

### Audience and moderation after return

- Squire studies four deplatforming cases using incomplete Alexa and Cisco Umbrella traffic substitutes. The audience-persistence evidence and disputed Epik chronology should not be used to timestamp exact provider actions. [Bad Gateway - How Deplatforming Affects Extremist Websites f1](../sources/AI%20infrastructure%20security/2026-10-17/Bad%20Gateway%20-%20How%20Deplatforming%20Affects%20Extremist%20Websites.md).
- Kumarswamy and colleagues report lower classifier-measured Parler toxicity after its return, using Twitter in difference-in-differences. The discourse endpoint is distinct from human audit or proof that deplatforming ended participation. [Causal Insights into Parler Content Moderation Shift f2](../sources/AI%20infrastructure%20security/2026-10-17/Causal%20Insights%20into%20Parler%20Content%20Moderation%20Shift.md).
- Horta Ribeiro and colleagues' matched panel estimates lower Parler activity and higher activity on other fringe services after deplatforming. Insignificant net fringe change in this US sample measures audience displacement, rather than survival of original infrastructure. [Deplatforming did not decrease Parler users activity f2](../sources/AI%20infrastructure%20security/2026-10-17/Deplatforming%20did%20not%20decrease%20Parler%20users%20activity.md).

- The Kiwi Farms deplatforming study records repeated provider substitution and bounded outages alongside reduced aggregate activity and greater survival among core than casual participants; its public-history cohorts and partly conflicting outage dates do not establish a permanent global cutoff or provider-telemetry recovery clock. [Vu 2024 f1, f2, f3, f4, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/No%20Easy%20Way%20Out%20-%20Kiwi%20Farms%20deplatforming.md).

## Views

- Cloudflare's Alissa Starzak argues that infrastructure cutoffs affecting basic access require externally established due process because infrastructure providers lack content expertise and alternatives may be scarce; this institutional position does not document an accepted adjudication mechanism. [Starzak 2019 v1](../sources/AI%20infrastructure%20security/2026-10-17/Unpacking%20the%20Stack%20and%20Addressing%20Complaints%20about%20Content.md).

## Contradictions

## Key numbers

- Parler returned to Google Play after 602 calendar days; the clock measures distribution-channel reinstatement. [Google brings Parler back to Google Play Store f1](../sources/AI%20infrastructure%20security/2026-10-17/Google%20brings%20Parler%20back%20to%20Google%20Play%20Store.md).
- 8chan was observed functioning approximately two days after disconnection, without an earliest-return or durability measurement. [8chan resurfaces - Independent reachability checks f1](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20resurfaces%20-%20Independent%20reachability%20checks.md).

## Open questions

None linked.

## Gaps

No shared measurement joins precise cutoff, residual channels, first successful return, durable availability and all-user activity. Distribution, DNS, protection and origin hosting remain different endpoints.

## Sources

- [Apple Response to Senator Lee and Congressman Buck Regarding Parler](../sources/AI%20infrastructure%20security/2026-10-17/Apple%20response%20to%20Congress%20on%20Parler%20removal.md) · tier 1 · "report" · 2021
- [Blocking Kiwifarms](../sources/AI%20infrastructure%20security/2026-10-17/Blocking%20Kiwifarms.md) · tier 1 · "post" · 2022
- [Causal Insights into Parler's Content Moderation Shift: Effects on Toxicity and Factuality](../sources/AI%20infrastructure%20security/2026-10-17/Causal%20Insights%20into%20Parler%20Content%20Moderation%20Shift.md) · tier 1 · "paper" · 2025
- [Cloudflare's abuse policies & approach](../sources/AI%20infrastructure%20security/2026-10-17/Cloudflare%20abuse%20policies%20and%20approach%20-%20August%202022.md) · tier 1 · "post" · 2022
- [DDoS-Guard terminating services for Kiwi Farms](../sources/AI%20infrastructure%20security/2026-10-17/DDoS-Guard%20terminating%20services%20for%20Kiwi%20Farms.md) · tier 1 · "post" · 2022
- [Deplatforming did not decrease Parler users’ activity on fringe social media](../sources/AI%20infrastructure%20security/2026-10-17/Deplatforming%20did%20not%20decrease%20Parler%20users%20activity.md) · tier 1 · "paper" · 2023
- [Google Response to Ranking Member Buck and Ranking Member Lee on Suspension of Parler](../sources/AI%20infrastructure%20security/2026-10-17/Google%20response%20to%20Congress%20on%20Parler%20suspension.md) · tier 1 · "report" · 2021
- [In Search of Amoral Registrars: Content Regulation and Domain Name Policy](../sources/AI%20infrastructure%20security/2026-10-17/In%20Search%20of%20Amoral%20Registrars.md) · tier 1 · "report" · 2017
- [No Easy Way Out: the Effectiveness of Deplatforming an Extremist Forum to Suppress Hate and Harassment](../sources/AI%20infrastructure%20security/2026-10-17/No%20Easy%20Way%20Out%20-%20Kiwi%20Farms%20deplatforming.md) · tier 1 · "paper" · 2024
- [Terminating Service for 8Chan](../sources/AI%20infrastructure%20security/2026-10-17/Terminating%20Service%20for%208Chan.md) · tier 1 · "post" · 2019
- [Unpacking the Stack and Addressing Complaints about Content](../sources/AI%20infrastructure%20security/2026-10-17/Unpacking%20the%20Stack%20and%20Addressing%20Complaints%20about%20Content.md) · tier 1 · "post" · 2019
- [Why We Terminated Daily Stormer](../sources/AI%20infrastructure%20security/2026-10-17/Why%20We%20Terminated%20Daily%20Stormer.md) · tier 1 · "post" · 2017
- [8chan is all the way down—“It’s DNS. It’s always DNS.”](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20DNS%20failure%20-%20August%202019%20measurements.md) · tier 2 · "article" · 2019
- [8chan resurfaces, along with The Daily Stormer and another Nazi site](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20resurfaces%20-%20Independent%20reachability%20checks.md) · tier 2 · "article" · 2019
- [Bad Gateway: How Deplatforming Affects Extremist Websites](../sources/AI%20infrastructure%20security/2026-10-17/Bad%20Gateway%20-%20How%20Deplatforming%20Affects%20Extremist%20Websites.md) · tier 2 · "report" · undated
- [Dumped by Cloudflare, 8chan gets back online—then gets kicked off again](../sources/AI%20infrastructure%20security/2026-10-17/8chan%20brief%20BitMitigate%20return%20and%20Voxility%20cutoff.md) · tier 2 · "article" · 2019
- [Epik draws line on Acceptable Use](../sources/AI%20infrastructure%20security/2026-10-17/Epik%20draws%20line%20on%20Acceptable%20Use%20-%208chan.md) · tier 2 · "post" · 2019
- [Google Domains, GoDaddy blacklist white supremacist site Daily Stormer](../sources/AI%20infrastructure%20security/2026-10-17/Daily%20Stormer%20registrar%20cancellations%20-%20August%202017.md) · tier 2 · "article" · 2017
- [Kiwi Farms gets back online thanks to the same service that’s kept 8kun alive](../sources/AI%20infrastructure%20security/2026-10-17/Kiwi%20Farms%20returns%20through%20VanwaTech%20-%20September%202022.md) · tier 2 · "article" · 2022
- [On the Infrastructure Providers That Support Misinformation Websites](../sources/AI%20infrastructure%20security/2026-10-17/Infrastructure%20Providers%20That%20Support%20Misinformation%20Websites.md) · tier 2 · "paper" · 2022
- [Parler says it’s back without “Big Tech” after being kicked off Amazon](../sources/AI%20infrastructure%20security/2026-10-17/Parler%20returns%20through%20SkySilk%20-%20February%202021.md) · tier 2 · "article" · 2021
- [Service Continuation Of Kiwi Farms](../sources/AI%20infrastructure%20security/2026-10-17/DiamWall%20service%20continuation%20of%20Kiwi%20Farms.md) · tier 2 · "post" · 2022
- [8chan’s new internet host was kicked off its own host just hours later](../sources/AI%20infrastructure%20security/2026-10-17/Voxility%20drops%20Epik%20after%208chan%20migration.md) · tier 3 · "article" · 2019
- [Apple threatens to remove Parler from app store after deadly Capitol siege](../sources/AI%20infrastructure%20security/2026-10-17/Apple%20threatens%20Parler%20and%20Google%20removes%20it%20-%20January%202021.md) · tier 3 · "article" · 2021
- [CloudRouter: 911 Proxy Resurrected](../sources/AI%20infrastructure%20security/2026-10-17/CloudRouter%20-%20911%20Proxy%20Resurrected.md) · tier 3 · post · 2024
- [Cutting a Hydra’s Head: Infrastructure-Level Content Moderation and the Case of Kiwi Farms](../sources/AI%20infrastructure%20security/2026-10-17/Cutting%20a%20Hydras%20Head%20-%20Kiwi%20Farms%20infrastructure%20adaptation.md) · tier 3 · "post" · 2025
- [Google brings Parler back to Google Play Store](../sources/AI%20infrastructure%20security/2026-10-17/Google%20brings%20Parler%20back%20to%20Google%20Play%20Store.md) · tier 3 · "article" · 2022
- [Kiwi Farms domain lands at Epik](../sources/AI%20infrastructure%20security/2026-10-17/Kiwi%20Farms%20domain%20lands%20at%20Epik.md) · tier 3 · "article" · 2022
- [Parler returns to the Apple App Store](../sources/AI%20infrastructure%20security/2026-10-17/Parler%20returns%20to%20the%20Apple%20App%20Store.md) · tier 3 · "article" · 2021
- [Parler's website is back up, but the service is still unavailable](../sources/AI%20infrastructure%20security/2026-10-17/Parler%20holding%20page%20returns%20-%20January%202021.md) · tier 3 · "article" · 2021
- [Racist Daily Stormer moves to Russian domain after losing .com address \[Updated\]](../sources/AI%20infrastructure%20security/2026-10-17/Daily%20Stormer%20Russian-domain%20return%20and%20Cloudflare%20outage.md) · tier 3 · "article" · 2017
- [Spurned by Major Companies, The Daily Stormer Returns to the Web With Help From a Startup](../sources/AI%20infrastructure%20security/2026-10-17/Daily%20Stormer%20returns%20through%20BitMitigate%20-%20August%202017.md) · tier 3 · "article" · 2017
