---
type: "source"
kind: "report"
title: "コンテナターミナルにおける情報セキュリティ対策等検討委員会 中間取りまとめ① 名古屋港のコンテナターミナルにおけるシステム障害を踏まえ緊急に実施すべき対応策について（案）"
author:
  - "MLIT Container Terminal Information Security Committee"
issued: "2023"
publisher: "Japan Ministry of Land, Infrastructure, Transport and Tourism"
link: "https://www.mlit.go.jp/kowan/content/001633384.pdf"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "Cyber and infrastructure resilience"
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.mlit.go.jp/kowan/content/001633384.pdf"
---

# コンテナターミナルにおける情報セキュリティ対策等検討委員会 中間取りまとめ① 名古屋港のコンテナターミナルにおけるシステム障害を踏まえ緊急に実施すべき対応策について（案）

## Provenance
MLIT committee draft Document 1-3, intermediate summary 1, based on the first committee discussion and operator hearings about the July 2023 Nagoya incident. The document shows no publication day. Read incident reconstruction and committee critique/recommendations; rendered printed pp 2–3. Found through dot draft. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Japanese transport ministry's container-terminal information-security committee. Chronology repeats hearings with Nagoya Port Transport Association rather than independent forensic testing. Its stated aim is to share lessons and improve security, rather than attribute individual blame.

## Facts
- Around 02:00 on July 5, 2023, all eight physical servers were restored and restoration of 45 virtual servers began. Exact excerpt: "02:00 頃 物理サーバ基盤全 8 台が復旧" (section 2(1), printed p.2, July 5 timeline).  As of 2023-07-05 02:00 approximately. Committee repeats Nagoya Port Transport Association hearing chronology; hearing record not separately read. Times remain as stated in the source. ^f1
- Virtual-server restoration finished around noon on July 5, after which virus checking began. Exact excerpt: "12:00 頃 仮想サーバの復元完了、ウイルスチェックを開始" (section 2(1), printed p.2, July 5 timeline).  As of 2023-07-05 12:00 approximately. Committee repeats Nagoya Port Transport Association hearing chronology; hearing record not separately read. Times remain as stated in the source. ^f2
- Malware was detected in restored virtual servers around 21:00 on July 5; completed restoration had not established cleanliness. Exact excerpt: "21:00 頃 復元した仮想サーバからウイルスが検知され" (section 2(1), printed p.2, July 5 timeline).  As of 2023-07-05 21:00 approximately. Committee repeats Nagoya Port Transport Association hearing chronology; hearing record not separately read. Times remain as stated in the source. ^f3
- Around 07:15 on July 6, components restored individually from backup still had a CS/CTMS integration failure. Exact excerpt: "CS/CTMS の連携に障害が発生" (section 2(1), printed p.3, July 6 timeline).  As of 2023-07-06 07:15 approximately. Committee repeats Nagoya Port Transport Association hearing chronology; hearing record not separately read. Times remain as stated in the source. ^f4
- The integration failure was resolved around 14:15 on July 6; data/physical-inventory consistency checking then began. Exact excerpt: "14:15 頃 連携障害が解消" (section 2(1), printed p.3, July 6 timeline). Additional excerpt: "データと実在庫情報の整合性の確認を開始" (same timeline entry). As of 2023-07-06 14:15 approximately. Committee repeats Nagoya Port Transport Association hearing chronology; hearing record not separately read. Times remain as stated in the source. ^f5
- The last listed group of terminals restarted work at 18:15 on July 6, following earlier progressive reopening. Exact excerpt: "18:15 NCB、飛島ふ頭北、飛島ふ頭南コンテナターミナル作業再開" (section 2(1), printed p.3, July 6 timeline).  As of 2023-07-06 18:15. Committee repeats Nagoya Port Transport Association hearing chronology; hearing record not separately read. Times remain as stated in the source. ^f6

## Views
- MLIT committee: The committee assessed pre-restart verification of information-system soundness as insufficient: "健全性の確認・評価が十分ではなかった". This is the committee’s assessment, rather than a later corrective-action test. (section 2(3), printed p.5). ^v1
- MLIT committee: Before restarting after a cyberattack, operators should check that appropriate information-security measures are in place; restore procedures should be shared in advance with developers/maintainers, and cyber specialists should be consulted. (§2(3)エ–オ, printed p.5; §4(3)イ, printed pp.10–11). ^v2

## Summary
The committee's reconstruction separates hardware restoration, virtual-server restore, malware detection/removal, application integration and operational-data reconciliation. Restored virtual servers still contained malware; software components later restored individually did not initially interoperate. Operations resumed progressively after integration and inventory checks. The document criticizes inadequate verification before restart and recommends advance recovery procedures and specialist advice. It also records that encrypted logs prevented a firm entry-route determination, while treating VPN access as the leading hypothesis. This is one incident reconstructed from operator hearings, not an independent forensic test or evidence of subsequent corrective-action effectiveness. Technical restoration and safe operational restart are distinct milestones.

The hearing chronology gives concrete clocks and equipment counts. Eight physical servers were restored around 02:00 on July 5; 45 virtual servers were restored by noon, followed by malware detection around 21:00 (printed p.2). On July 6, integration still failed around 07:15; it recovered around 14:15, before inventory reconciliation and progressive terminal reopening (p.3). These events are reported by the committee from operator hearings, not independently measured by the importer. No subsequent remediation test or current readiness result was read. The committee’s criticism and proposed safeguards are assessments and recommendations, distinct from that incident chronology.

## Key numbers
- Around 02:00 on July 5, 2023, all eight physical servers were restored and restoration of 45 virtual servers began. (section 2(1), printed p.2, July 5 timeline).
- Virtual-server restoration finished around noon on July 5, after which virus checking began. (section 2(1), printed p.2, July 5 timeline).
- Malware was detected in restored virtual servers around 21:00 on July 5; completed restoration had not established cleanliness. (section 2(1), printed p.2, July 5 timeline).
- Around 07:15 on July 6, components restored individually from backup still had a CS/CTMS integration failure. (section 2(1), printed p.3, July 6 timeline).
- The integration failure was resolved around 14:15 on July 6; data/physical-inventory consistency checking then began. (section 2(1), printed p.3, July 6 timeline).
- The last listed group of terminals restarted work at 18:15 on July 6, following earlier progressive reopening. (section 2(1), printed p.3, July 6 timeline).

## Methods and limits
- Operator hearings and committee analysis; no confirmed entry route, clean-backup guarantee, subsequent retest or present readiness was established. Restoration milestones are recorded separately; the committee’s soundness assessment appears in Views.
