---
type: source
kind: report
title: "株式会社DMM Bitcoinに対する行政処分について"
author: ["Kanto Local Finance Bureau"]
issued: 2024-09-26
publisher: "Ministry of Finance, Japan"
link: "https://lfb.mof.go.jp/kantou/kinyuu/pagekthp0270000030.html"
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

# 株式会社DMM Bitcoinに対する行政処分について

**Provenance.** Regulator’s September 26 administrative findings and business-improvement order, read in Japanese. Found while checking whether DMM actually implemented independent signing/key custody. Bibliography from official page.

**Who is behind it.** Japan’s Kanto Local Finance Bureau, reporting on submitted company reports and an on-site inspection. Authoritative for its supervisory findings, but explicitly says the precise theft mechanism was still unresolved. This is a regulatory finding, not proof every control defect caused the theft.

## Facts

- The regulator found signing performed singly without a check: "署名作業を単独で実施しており牽制が図られていない" (§2, asset-outflow-risk subsection). As of September 26, 2024; original supervisory finding. This prevents treating DMM as proven defeat of genuinely independent human approvals. ^f1
- It found "秘密鍵を一括で管理"—keys managed together (§2, same subsection). As of September 26; original supervisory finding. No cryptographic threshold or number of stolen key shares is supplied. ^f2
- DMM had not considered risk-appropriate distribution across multiple wallets despite recognizing concentration risk (§2, same subsection). It also had not considered necessary evidence-log retention: "ログを保存する期間等を検討していない". As of September 26; original supervisory findings. ^f3
- The regulator dates unauthorized outflow of "4,502.9BTC" to May 31, 2024 (§2 opening). As of September 26; original official incident statement. Exact detection time is absent. ^f4
- The order required an improvement plan by "令和6年10月28日" and monthly progress reporting (§1). As of September 26; original administrative requirement. These deadlines are not evidence the controls were implemented. ^f5
- The precise attack method remained undetermined: "未だ具体の手口の究明に至っていない" (final rationale). As of September 26; original regulator status statement, predating the December attribution. ^f6

## Views

- The bureau judged DMM’s governance, system-risk management, wallet-security evaluation and outflow safeguards seriously inadequate. It ordered urgent improvement independently of the still-unknown exact theft mechanism (rationale and §1). ^v1

## Summary

This is the strongest source qualifying the threshold-custody framing of DMM. An on-site supervisory inspection found signing work conducted singly, private keys managed together and insufficient consideration of distributing assets among wallets. The bureau also found concentrated system/security authority with self-monitoring, non-independent internal audit and inadequate scrutiny of the external wallet’s security and failure handling. These findings concern actual operations, not merely the nominal cryptographic features of the purchased software.

The order also identifies inadequate evidence preservation, including unconsidered log-retention periods. That matters for the later absence or uncertainty of public forensic detail. The regulator expressly states that the precise theft method remained unresolved in September, so its control findings should not be rewritten as a complete causal reconstruction. December law-enforcement attribution and Ginco’s January account add mechanism details later.

Required actions include root-cause investigation, customer protection/disclosure, stronger system and asset-outflow risk management, management accountability and effective internal controls. An October 28 plan deadline and monthly reporting create supervisory obligations; they do not certify that remediation was completed or that an independently tested signing arrangement replaced the previous process.

## Key numbers

- 4,502.9 BTC outflow on May 31 (§2 opening).
- September 26 order; October 28 plan deadline and monthly reporting (§1).

## Methods and limits

Supervisory inspection and company reports, with unresolved attack method as of issue date. No numeric signature threshold, stolen-key count or direct proof of causal exploitation for each control defect. Japanese text quoted exactly; English prose is reader translation.
