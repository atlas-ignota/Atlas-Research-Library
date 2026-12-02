---
type: source
kind: report
title: "当社サービスへのサイバー攻撃に関するご報告"
author: ["Ginco Inc."]
issued: 2025-01-28
publisher: "Ginco Inc."
link: "https://www.ginco.co.jp/news/20250128_pressrelease"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 当社サービスへのサイバー攻撃に関するご報告

**Provenance.** Wallet software vendor’s substantive postincident release, found following the NPA/FBI supplier-compromise account. Japanese original read in full; English explanations below are reader translations. No full underlying forensic report is attached.

**Who is behind it.** Ginco provided software and cloud components used by DMM through a systems contractor. It admits supplier-side compromise while emphasizing that it neither held customer private keys nor could operate offline cold-wallet software. These are relevant architectural claims with clear commercial/liability interests.

## Facts

- Ginco reports a compromised employee work device: "当社従業員の業務用端末が侵害され" (attack narrative). The resulting stolen credential could access production Kubernetes: "Kubernetesの本番環境へアクセス可能な認証情報(Credential)" (same paragraph). As of January 28, 2025; original supplier disclosure. ^f1
- Observed unauthorized production access spans "2024年5月24日から31日の間" (next paragraph). As of January 28; original vendor finding. This is a trace interval, not proof the first employee compromise occurred May 24. ^f2
- The attack added fraudulent data to legitimate transaction instructions: "正規のトランザクション指図に対し、不正なデータを追加" using interference with low-layer communications (DMM relationship paragraphs). As of January 28; original vendor finding. ^f3
- Ginco says "不正送金のトランザクションが本ソフトウェアから送信された事実はありません"—it found no fact that the unauthorized transfer transaction was transmitted from its software (same paragraph). As of January 28; original supplier denial with a narrow transmission boundary. It does not deny its compromised communications affected the instructions. ^f4
- Ginco says "当社は暗号資産や秘密鍵を保管・管理しておらず"—it does not hold/manage assets or keys—and describes a cloud-hosted instruction/history interface with customer-managed offline cold-wallet software (architecture paragraph). As of January 28; original supplier description, not independently inspected deployment. ^f5

## Views

- Ginco says investigation is continuing and that it lacks full investigative disclosure/direct access to DMM’s operating environment. Its architectural denials should therefore remain narrower than a complete explanation of the final signing path. ^v1

## Summary

Ginco adds production-system detail to the joint law-enforcement release. The vendor says a malicious Python coding exercise compromised an employee’s work device, exposing credentials for a production Kubernetes environment. It identifies unauthorized accesses from May 24 through May 31 and says the attacker interfered with low-level communications to append fraudulent data to legitimate transaction instructions. These are supplier-side operational failures even though the vendor says it did not hold the asset keys.

The release carefully distinguishes managing instructions and displaying transaction information from controlling offline signing keys or broadcasting the final fraudulent transfer. It says customers held and used the delivered cold-wallet software, and denies that its software transmitted the unauthorized-transfer transaction. Those statements do not establish how many independent approvals DMM actually used, nor rule out an upstream supplier causing the customer to sign unintended instructions.

Ginco reports working on prevention and stronger security, but gives no concrete completed-control inventory or dated validation results. It also limits its knowledge of DMM operations and notes the continuing investigation. Read together with the regulator’s findings, the case supplies evidence about supplier-induced transaction manipulation without establishing theft of a threshold of independently controlled keys.

## Key numbers

- Observed production intrusion May 24–31, 2024 (access-trace paragraph); recruitment approach late March (attack narrative).

## Methods and limits

First-party vendor account with undisclosed forensic artifacts and incomplete customer-side visibility. No threshold, exact first-compromise date, detection latency or validated remediation endpoint.
