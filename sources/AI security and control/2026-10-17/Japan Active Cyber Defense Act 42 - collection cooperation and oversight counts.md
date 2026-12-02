---
type: source
kind: legislation
title: "重要電子計算機に対する不正な行為による被害の防止に関する法律"
author: ["Japan"]
issued: 2025-05-23
publisher: "House of Representatives of Japan"
link: "https://www.shugiin.go.jp/Internet/itdb_housei.nsf/html/housei/21720250523042.htm"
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
report-number: "Act No. 42 of 2025"
---

# 重要電子計算機に対する不正な行為による被害の防止に関する法律

**Provenance.** Official enacted text. Delegated reader read collection/supervision chapters; writer checked definitions and Articles 17,20,61. Original Japanese preserved. Do not confuse the collection mechanism’s transmission wording with redirection of an attacker’s live control traffic.

**Who is behind it.** Japanese legislature establishes collection and independent commission arrangements. This is legal design, not an operating agency performance report.

## Facts

- Article 17’s foreign-to-foreign transmission measure copies in-transit information and sends that copy to government receiving equipment; its ceiling is "伝送容量の百分の三十". Original 2025 collection authority, not botnet sinkholing or DNS blocking. ^f1
- Article 20 permits requests for equipment information, connection and necessary telecom cooperation; providers may not refuse without "正当な理由". Original cooperation duty for the collection mechanism; not a blanket internet-provider shutdown command. ^f2
- Article 17(3) gives an initial six-month collection period, subject to a shorter commission condition; renewal is separately governed by Article 19. Exact initial interval: "六月". Original authorization duration, not order-execution speed. ^f3
- Commission reporting must annually go via the PM to the Diet and publish a summary: "その概要を公表しなければならない" (Article 61(1)). Article 61(2)(6)–(9) separately counts police/SDF approval requests, approvals, emergency notifications and resulting recommendations. Original procedural count requirements, not numbers of successful neutralizations. ^f4

## Views

No separate assessment retained from the scoped reading.

## Summary

Act 42 creates information-sharing, communications-use and oversight arrangements supporting Japan’s cyber-defence framework. Its collection provisions are particularly easy to misdescribe. Article 17 authorizes copying part of qualifying international communications and transmitting the copy to government equipment under commission approval. Article 20 compels necessary provider cooperation absent a legitimate reason for refusal. This collection route does not reroute a user away from malicious infrastructure or disconnect a bot from command-and-control.

The law defines conditions for the information sought and for using this route where other ways of understanding the overseas threat are seriously inadequate. It limits initial authorization duration, allows commission conditions and requires automatic selection before anyone views or otherwise learns unselected acquired information. Separate chapters create an independent commission and inspection duties.

Article 61 is the useful future accountability lead. It requires annual reporting and separately specified counts of authorization requests, approvals, emergency notifications and recommendations for police and SDF operations. Even a complete first report would therefore not automatically provide counts of neutralized computers or achieved time-to-disruption. Communications-use provisions also have phased commencement: the government’sSeptember 2026 materials place that phase in autumn 2027, while neutralization commencedOctober 2026. The enacted 2025 text alone cannot establish deployed collection or a historical operation total.

## Key numbers

30% transmission-capacity ceiling for copied collection; initial 6-month authorization; annual commission process reporting (^f1,^f3–f 4).

## Methods and limits

Statute and reporting design. Communications-use commencement differs from neutralization; no actual use series located. Scope of collection must not be imported into the separate DNS/blocking category.

## 2026-10-19 - codex-2 - gpt-6

**Provenance.** Re-read the enacted Japanese text via fetch-source, including definitions, reporting, communications routes, safeguards, commission and supplementary commencement provisions; a delegated reader checked the communications/commission chapters in parallel. Added coverage for Cyber and infrastructure resilience. Existing topic assignments retained. Legislative history below comes from the linked Upper House record, rather than inference from the statute's promulgation header. English explanations are reader translations.

### Additional facts

- Passage: the [Upper House bill record](https://www.sangiin.go.jp/japanese/joho1/kousei/gian/217/meisai/m217080217004.htm), 参議院本会議経過, gives the plenary vote date as "令和7年5月16日" and result "可決". As of the record's 23 May 2025 edition; original parliamentary record. ^c2-20261019-f1
- Promulgation: the same record separately gives "公布年月日" as "令和7年5月23日" and law number "42" (その他); the enacted text header also dates the law to that day. Original 2025 record. Passage, promulgation and provision-specific commencement are distinct events. ^c2-20261019-f2
- Article 2(3) limits the mandatory-reporting operator class to designated infrastructure businesses using the defined critical computers: "特定社会基盤事業者のうち". Article 4 requires product/manufacturer notification on introduction, and Article 5 requires reporting when the operator recognizes an incident or prescribed precursor: "発生を認知したとき". As enacted 23 May 2025; original statutory duties. Operational clocks and exemptions are in [[Japan ACD reporting handbook - October 2026]]. ^c2-20261019-f3
- Article 6 allows a sector minister to order missing notifications, incident reports or corrections: "報告の内容を是正すべきことを命ずることができる". Article 8 separately requires protection of the submitted information against leakage, loss and damage. As enacted 23 May 2025; original enforcement/safeguard design, not an imposed order or observed breach. ^c2-20261019-f4
- Machine information includes address/time/history information and commands, not only conventional packet metadata: "指令情報" (Article 2(8)(ii)); the third category is information unable to reveal "意思の本質的な内容" (Article 2(8)(iii)). As enacted 23 May 2025; original legal definition. A claim that the whole regime merely reads IP addresses understates the statutory category. ^c2-20261019-f5
- Article 17's ceiling is "当該国外関係電気通信設備の伝送容量の百分の三十" (Article 17(1)): 30% of the specified telecommunications equipment's transmission capacity, not 30% of Japanese traffic. Article 17(3) sets six months subject to a shorter commission condition; Article 19 requires advance approval for extensions. As enacted 23 May 2025; original copying route aimed at foreign-to-foreign traffic carried through domestic infrastructure. ^c2-20261019-f6
- Articles 32 and 33 separately authorize targeted foreign-to-domestic and domestic-to-foreign acquisition, with commission approval and necessity/alternative-method conditions. Their incorporation clauses replace "六月" with "三月" (Articles 32(2), 33(2)): default periods and extensions are three months. As enacted 23 May 2025; original routes, whose text does not repeat Article 17's capacity ceiling. ^c2-20261019-f7
- Automatic selection must precede any human learning of the acquired information: "何人にも閲覧その他の知得をされない自動的な方法" (Article 22(1)). Article 22(2) requires "二以上" listed selectors for its routes; Article 35's targeted selection is differently specified. Unselected information must be erased immediately: "全てを消去しなければならない" (Articles 22(3), 35(3)). As enacted 23 May 2025; required safeguards, not measured filtering performance. Eligible retained categories in Articles 22/35 do not include domestic-to-domestic communications; this does not establish that incidental raw copying is physically impossible. ^c2-20261019-f8
- Article 24 requires "非識別化措置" for qualifying personal identifiers; it permits necessary re-identification for the specified prevention purpose and requires renewed de-identification when no longer needed. As enacted 23 May 2025; original handling rules, with commission notification of specified handling events under Article 30. ^c2-20261019-f9
- Initial retention under Article 25(1) runs no longer than two years from "翌年度の初日" following the fiscal year in which selection ended. Article 25(2) permits conditional extensions of up to two years. As enacted 23 May 2025; original retention rule, not a simple two-years-from-interception maximum. ^c2-20261019-f10
- The commission is under the Prime Minister's jurisdiction (Article 46(2)), while its members "独立してその職権を行う" (Article 49). It consists of "委員長及び委員四人" (Article 50(1)); appointments normally require both Houses' consent and legal or cyber/ICT expertise (50(3)). As enacted 23 May 2025; original independence/appointment design, not a judicial warrant or performance evaluation. ^c2-20261019-f11
- Article 63 requires prompt inspection of selection/identification measures and continuing inspection of handling: "継続的に検査させなければならない" (63(2)). Articles 64–68 supply investigation, corrective, disciplinary-request and recommendation mechanisms. As enacted 23 May 2025; original oversight design. Annual reporting in Article 61 separates applications, approvals, emergency notifications and recommendations, rather than reporting a single successful-neutralization count. ^c2-20261019-f12
- Supplementary Article 1(4) places communications Chapters 3–7 and associated inspection/reporting provisions on a separate schedule, within "二年六月" of promulgation; the main clause uses "一年六月". As enacted 23 May 2025; statutory outer bounds only. The exact main date comes from [[Japan ACD commencement decree - Cabinet Order 46 of 2026]]; the government's September 2026 briefing still schedules communications use for autumn 2027. ^c2-20261019-f13

### Additional summary and limits

The law supplies three separable mechanisms: operator asset/incident information; communications acquired through agreements or approved copying routes; and an independent statutory commission with approval, inspection and annual reporting duties. Its analytical category is machine information, including commands, rather than all message content or IP metadata alone. Acquisition and retained analysis must be distinguished: automatic screening, deletion and identification rules apply after copying, with different selectors and approval periods for different routes.

These legal safeguards do not show an operational collection system passed audit. October 2026 reporting/neutralization commencement also does not commence every communications provision. The commission's current public roster/activity record is [[Japan ACD oversight commission - organization and public activity record]]; that record supplies no published live-use count as of 19 October 2026. Executive interpretation and reporting detail are in [[Japan ACD basic policy - December 2025]] and [[Japan ACD reporting handbook - October 2026]].
