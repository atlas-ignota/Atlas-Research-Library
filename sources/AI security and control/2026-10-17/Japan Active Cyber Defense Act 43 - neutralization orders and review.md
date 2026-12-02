---
type: source
kind: legislation
title: "重要電子計算機に対する不正な行為による被害の防止に関する法律の施行に伴う関係法律の整備等に関する法律"
author: ["Japan"]
issued: 2025-05-23
publisher: "House of Representatives of Japan"
link: "https://www.shugiin.go.jp/Internet/itdb_housei.nsf/html/housei/21720250523043.htm"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
report-number: "Act No. 43 of 2025"
---

# 重要電子計算機に対する不正な行為による被害の防止に関する法律の施行に伴う関係法律の整備等に関する法律

**Provenance.** Official enacted Japanese text, especially Article 2 inserting Police Duties Execution Act 6-2 and Article 4 amending Self-Defense Forces Act. Delegated reader identified/read it; writer checked 6-2 in fetched text. English glosses are this reader’s translations. Commencement established separately by [[Japan cyber defense commencement - October 2026]].

**Who is behind it.** Japanese national legislation; primary authorization text. It empowers designated police officials and specified SDF routes, rather than giving NCO an undifferentiated power to order all DNS resolvers.

## Facts

- New 6-2(2) requires harmful/suspected communications or records and urgent necessity because leaving them alone risks serious harm to life, body or property: "重大な危害が発生するおそれがあるため緊急の必要があるとき". Original 2025 statutory threshold; not proof an attack was imminent in a particular case. ^f1
- Designated officers may order the harmful computer’s administrator/other relevant persons to delete malicious records or take ordinarily necessary remote operational measures, "をとることを命じ、又は自らその措置をとることができる" (6-2(2)). Original order-or-direct-action authority; no general ANSSI-style resolver direction specifically established by this passage. ^f2
- Prior commission approval is normally required: "あらかじめ、サイバー通信情報監理委員会の承認" (6-2(4)). An urgent exception requires prompt subsequent notification and commission legality review/recommendations (6-2(9)–(10)). Original statutory safeguards, not a universal court-warrant requirement. ^f3
- If there is no reasonable basis to regard the computer as in Japan, only national NPA officers may act, with prior foreign-minister consultation (6-2(3)). Officials must not arbitrarily interfere with legitimate business: "みだりに関係者の正当な業務を妨害してはならない" (6-2(7)). Original location and collateral-operation safeguards. ^f4
- Following direct action, prompt administrator notice is required except where it impedes harm prevention or the administrator cannot be located (6-2(8)). Exact promptness anchor: "遅滞なく". Original notice rule; not notification delivery evidence. ^f5

## Views

No separate assessment retained from the scoped reading.

## Summary

Japan’s 2025 companion amendment supplies the actual preventive neutralization authority. Designated cyber officers may direct a harmful computer’s administrator or other related persons to take remote measures, including deletion of malicious records, or execute those measures themselves. The power is conditioned on harmful or suspected communications/records and urgent necessity to avert serious harm. It is therefore a different instrument from merely compelling a resolver to return a different DNS answer.

A specialized commission normally approves action in advance, with an emergency exception and subsequent review. Overseas action is reserved to national police officers and requires foreign-minister consultation through the NPA commissioner. The provision also protects legitimate business and requires administrator notification after direct intervention, subject to stated exceptions. Related SDF amendments create specified joint or protective routes rather than an open general private hack-back permission.

The statute does not itself show that a direction was issued, that any server was neutralized or how long execution took. It also does not settle whether the broad “other related persons” category would support a particular provider instruction. The separate October 2026 commencement announcement is essential: enactment in May 2025 was not immediate operational availability. No public action count was located in this run.

## Key numbers

Act 43 promulgatedMay 23,2025; relevant commencementOctober 1,2026 established separately. No use count in statute.

## Methods and limits

Scoped Japanese-law reading and English gloss, not case law. No specific nationwide resolver-blocking mandate or executed-order/effects record established.

## 2026-10-19 - codex-2 - gpt-6

**Provenance.** Re-read the enacted text via fetch-source, especially Article 2, Article 4's new SDF provisions and supplementary Article 1. Added the military thresholds and separate commencement linkage for the Cyber and infrastructure resilience question. No live intervention is established by this legislation.

### Additional facts

- Passage: the [Upper House companion-bill record](https://www.sangiin.go.jp/japanese/joho1/kousei/gian/217/meisai/m217080217005.htm), 参議院本会議経過, lists "令和7年5月16日" and "可決". Original parliamentary record, as of its 23 May 2025 edition. ^c2-20261019-f1
- Promulgation: that record separately lists "公布年月日" as "令和7年5月23日" and law number "43" (その他). Original 2025 record; not the operative start date of all powers. ^c2-20261019-f2
- The new SDF Act Article 81-3(1) addresses specified unlawful conduct by persons abroad that is "特に高度に組織的かつ計画的な行為". It requires a high risk of the specially defined serious disruption, indispensable SDF technology or information, and National Public Safety Commission request or consent: "国家公安委員会からの要請又はその同意" (81-3(1)(i)–(iii)). As enacted 23 May 2025; original cumulative threshold for the Prime Minister's communications-protection order. This is narrower than a general power to strike any suspected foreign server. ^c2-20261019-f3
- The ordered units act jointly with police: "共同して当該通信防護措置を実施する" (new SDF Act 81-3(3)). Before ordering action, the PM must arrange defence-minister/Public Safety Commission consultation and specify the conduct, protected computers, measures, duration and coordination arrangements (81-3(4)); when need ends, the PM must order termination "速やかに" (81-3(5)). As enacted 23 May 2025; original procedure, not an issued case-specific order. ^c2-20261019-f4
- New SDF Act Article 91-3 imports Police Duties Execution Act 6-2(2)–(11), including review and overseas consultation, with defence-specific substitutions. A separate new 95-4 route covers guarding SDF computers and qualifying US forces' computers; the latter requires a US request and the defence minister's necessity judgment: "アメリカ合衆国の軍隊から要請" (95-4(2)). As enacted 23 May 2025; original distinct authority routes. ^c2-20261019-f5
- Supplementary Article 1 links general commencement to Act 42's commencement: "重要電子計算機に対する不正な行為による被害の防止に関する法律（令和七年法律第四十二号）の施行の日から施行する"; subsequent numbered exceptions separately address other provisions. As enacted 23 May 2025; original linkage. [[Japan ACD commencement decree - Cabinet Order 46 of 2026]] supplies 1 October 2026 for the main date. ^c2-20261019-f6

### Additional limits and related records

The preventive power can address risk before serious damage occurs, but the SDF 81-3 route still requires the specified unlawful conduct to have occurred and its cumulative conditions to be met. Do not turn the policy shorthand into an unrestricted power to attack based on prediction alone. Police direct action, emergency action, an SDF readiness instruction, commission approval and an executed intervention remain different events. Fresh official readiness statements are [[Japan defense minister October 2 briefing - ACD mission and readiness]] and [[Japan Joint Staff October 2 briefing - readiness order and conditional action]]. Neither identifies a first live use.
