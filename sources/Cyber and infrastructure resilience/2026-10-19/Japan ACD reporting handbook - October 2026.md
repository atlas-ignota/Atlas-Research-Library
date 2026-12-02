---
type: source
kind: report
title: "サイバー対処能力強化法に基づく特別社会基盤事業者による特定侵害事象等の報告等に関する制度の解説（特定重要電子計算機の届出及び特定侵害事象等の報告）"
author: ["内閣府", "総務省", "法務省", "財務省", "厚生労働省", "農林水産省", "経済産業省", "国土交通省"]
issued: 2026-10-01
publisher: "Cabinet Office of Japan and seven ministries"
link: "https://www.cao.go.jp/cybersecurity/pdf/cyber_kaisetsu_202610.pdf"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Japan active cyber defense implementation and oversight"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Japan ACD reporting handbook - October 2026

**Provenance.** Official 68-page implementation handbook, dated on its cover, found on the Cabinet Office's [cybersecurity legislation page](https://www.cao.go.jp/cybersecurity/). Read the scope, notification, incident definitions, reporting procedures and FAQ; skimmed examples and appendices. Printed pp. 23 and 57 were rendered and checked, including Table 3's deadline rows. English explanations are reader translations.

**Who is behind it.** Cabinet Office and the seven sector ministries administering the reporting regime. This is the implementing authorities' interpretation, with reproduced statutory and ministerial-order provisions, rather than an independent compliance evaluation. Page 5 warns that examples are illustrative and not exhaustive. No funding or external authorship disclosure appears on the cover.

## Facts

- The handbook addresses the statutory class of specially designated operators: "本解説の対象事業者は、特別社会基盤事業者である。" (p. 5, §1-2). As of 1 October 2026; original administrative guidance. The underlying definition is Act 42, Article 2(3), linked in [[Japan Active Cyber Defense Act 42 - collection cooperation and oversight counts]]. This is not a duty imposed on every company in a broadly described critical sector. ^f1
- Asset notification is generally due within four months of introduction: "導入した日から４月以内" (p. 23, §3-1-2). Table 3 separately gives already-installed covered computers six months from commencement, ending "令和９年３月 31 日" (31 March 2027). As of 1 October 2026; repeats the original ministerial order Article 2 and Act 42 supplementary Article 4. Row alignment checked visually; further designation/new-coverage exceptions appear in the same table. ^f2
- Notification scope differs from the full class of protected computers. Appliances are notified as hardware; for other computers the relevant units are OS, middleware and applications; bespoke products and designated widespread products may be exempt (pp. 21–23, §3-1-1). Table 2 names "Windows" and "Windows Server"; its note says "製品のバージョン情報による取り扱いの差異はない。" As of 1 October 2026; original guidance repeating the order and designated-products notice, not evidence that either product is secure. ^f3
- Notification exemption does not confer an incident-reporting exemption: "届出を行っていなくても報告対象となる。" (p. 59, FAQ Q1). The answer expressly includes bespoke and widespread products. As of 1 October 2026; original official interpretation of Act 42 Article 5. ^f4
- Awareness is not necessarily the first alert: "イベントやアラートの発報のみをもって直ちに該当するものでは ない" (p. 54, §5-5; extraction's line-wrap space retained); it means a state in which the event can reasonably be judged to meet the statutory criteria. As of 1 October 2026; original official explanation of the awareness trigger. ^f5
- Initial reports differ by incident type: DDoS requires reporting as quickly as possible after awareness; ransomware and other cyber incidents require "認知した日から３～５日以内". The detailed report is due "認知した日から 30 日以内" (p. 57, §6-2, visually checked). As of 1 October 2026; original handbook interpretation of the order's prompt-reporting requirement. The order text reproduced on p. 55 itself says "速やかに" for the first report and "三十日以内" for the detailed report; the 3–5-day specification comes from this guidance. ^f6
- The government receives reports through both the sector minister and Prime Minister: "特別社会基盤事業所管大臣及び内閣総理大臣" (p. 55, reproduced Act 42 Article 5/order Article 4). Page 58 permits reporting what is known at the time: "報告時点で把握している事項を記載すればよい。" As of 1 October 2026; reproduced primary provisions plus original implementation guidance. ^f7
- The FAQ treats relevant outsourced, shared, cloud and overseas systems as potentially reportable; for the latter, "日本国外に存在する場合も" (p. 60, Q5; Q2–Q4 on pp. 59–60). As of 1 October 2026; original official interpretation, with an express caution about foreign data-transfer/localization laws. ^f8

## Views

- The ministries recommend checking cloud SLAs, SLOs and terms for the incidents notified, notification method and time to notification (p. 60, Q4), because the operator may depend on its supplier to become aware. This is an administrative recommendation, not measured notification performance. ^v1
- The ministries recommend additional updates when facts emerge between or after the two required reports (p. 57, §6-2), and voluntary reporting of certain threats outside the mandatory scope (p. 54, §5-4). Neither recommendation makes all alerts mandatory reports. ^v2

## Summary

The handbook makes the new reporting regime operationally legible. Asset notification builds a product-level inventory that authorities can match against vulnerability information. It is not simply a list of all hardware: appliances and other computers have different notification units, and bespoke or designated ubiquitous products can be excluded. The normal four-month notification period and the six-month transition for already-installed assets are separate clocks (p. 23).

Incident reporting has a broader equipment scope than the inventory. A computer can remain subject to Article 5 even when exempt from Article 4 notification (p. 59). Covered incidents include malware use, unauthorized access, interference and specified precursor events; the precise rules vary with the equipment's relationship to critical facilities. An alert alone is not necessarily awareness, and attempted acts on some peripheral equipment are excluded (pp. 51–57).

Reporting has an initial and a detailed stage. The legal order uses promptness for the initial report; the handbook specifies DDoS reporting as quickly as possible, ransomware/other reports within 3–5 days of awareness, and detailed reports within 30 days (pp. 55, 57). It allows initially incomplete information and recommends follow-up updates. Outsourcing or overseas hosting does not by itself remove the operator's obligation. Cloud examples emphasize how supplier notification and contractual visibility determine when the regulated operator can recognize an incident (pp. 59–61).

## Key numbers

- Normal asset notification: four months from introduction; existing-asset transition: six months, ending 31 March 2027 (p. 23, ^f2).
- Initial ransomware/other report: 3–5 days from awareness; detailed report: 30 days; DDoS: as quickly as possible (p. 57, ^f6).

## Methods and limits

Official legal/administrative explanation, not observed compliance or enforcement. The [original implementing order](https://laws.e-gov.go.jp/law/508M60000F5A004) was located but e-Gov returned only its application shell; its quoted provisions were read in this official handbook. The handbook does not establish reports received, failures to report, first neutralization or response latency. Tables other than the cited deadline/product tables retain extraction limitations in the full-text companion.
