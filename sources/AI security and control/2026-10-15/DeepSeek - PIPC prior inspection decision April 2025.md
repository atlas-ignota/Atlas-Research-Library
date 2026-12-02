---
type: "source"
kind: "legislation"
title: "DeepSeek 서비스 사전 실태점검 결과에 관한 건"
author: ["Personal Information Protection Commission"]
issued: "2025-04-23"
publisher: "Personal Information Protection Commission"
link: "https://pipc.go.kr/np/default/agenda.do?mCode=E030020000&op=view&idxId=2025-0339"
report-number: "2025-009-026; case 2025-조일-0019"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DeepSeek 서비스 사전 실태점검 결과에 관한 건

**Provenance.** Public Korean decision PDF, located through the PIPC agenda page and downloaded from its attachment endpoint. Read operative orders, methods/territorial findings and review/remedy sections, with the [24 April official explanatory release](https://pipc.go.kr/eng/user/ltn/new/noticeDetail.do?bbsId=BBSMSTR_000000000001&nttId=2819), an unofficial English translation posted 30 April. This release is a companion version, not a second independent investigation.

**Who is behind it.** South Korea's PIPC, with KISA technical analysis. The record includes company explanations, regulator traffic tests and legal assessment. Public redactions obscure some company data and recipients. A September 2026 SEUM lawyer commentary helped locate legal distinctions; claims below were checked against the original decision and official release.

## Facts

- The prior inspection proceeded under PIPA Article 63-2(1), with corrective recommendations under Article 63-2(2) and improvement recommendations under Article 61(2). "제63조의2 제2항" (printed pp. 19–20). As of 2025-04-23; original legal act, without a fine or compulsory whole-service suspension. ^f1
- The authority found deficient cross-border-transfer arrangements under Article 28-8(1), and missing Korean policy/statutory disclosures under Article 30(1)–(2). "제30조 제1항 및 제2항 위반" (p. 15; pp. 19–20 for transfer basis). As of 2025-04-23; original legal findings. ^f2
- Its analysis confirmed that prompt input no longer flowed to the examined destination after the 10 April fix. "volces.com" (p. 17 packet-comparison caption; explanation p. 16). As of 2025-04-23; original before/after technical check, not proof all data flows or historical copies were removed. ^f3
- Recommendations required lawful overseas-transfer arrangements, deletion of unnecessary transferred data and a Korean policy; additional measures covered training safeguards, children, system vulnerabilities and domestic representation. "60일 이내" (operative pp. 1–2; pp. 19–20). As of 2025-04-23; original implementation-report deadline of 60 days after notification. ^f4
- The decision required notification of acceptance within ten days; silence counts as nonacceptance and refusal/nonimplementation can lead to inspection under Article 63(2). "수락하지 않은 것으로 본다" (p. 21). As of 2025-04-23; original procedure. The English release's abbreviated ten-day sentence is less precise. ^f5

## Views

- PIPC treated training on prompts as potentially beyond permitted grounds but chose enhanced-safeguard recommendations rather than deciding illegality, considering the new opt-out, deletion capability and brief service history (p. 18). Its security analysis also distinguished weak safeguards from establishing an actual statutory breach on those facts alone (p. 19). These qualified assessments should not be flattened into categorical findings of a data leak. ^v1

## Summary

The April inspection supplies legal and technical detail missing from the February download-pause announcement. PIPC reviewed policies, terms, company responses, and app/web traffic. It found Korean jurisdiction from the local app-market release, Korean service/training data and actual Korean users, despite no stated service territory. The English release dates the first inquiry to 31 January and the local app launch to 15 January.

Documented changes accumulated during the pause: training opt-out from 17 March, a Korean policy submitted 28 March, and cessation of the unnecessary prompt transfer from 10 April. The release identifies the recipient as Beijing Volcano Engine and explains that device/network/app information and user input had been transferred. The original decision redacts names in some passages but retains volces.com in its packet comparison. This is a concrete example of regulator testing of one repaired data flow, rather than reliance solely on a policy promise.

The recommendations required deletion of historical unnecessarily transferred data as well as changed future processing. They also called for checking and deleting children's data where appropriate, stronger system safeguards and a local agent. The public decision did not impose a fine. Its refusal/escalation route led to further inspection, and its report deadline was separate from product availability.

Reuters recorded new downloads resuming on 28 April after at least partial implementation, so the 60-day reporting period must not be treated as a mandatory service hold. Nor does return to the store prove every deletion, safeguard or follow-up check completed.

## Key numbers

- 23 April decision; 24 April release; 30 April English posting (document/page metadata).
- 17 March opt-out, 28 March Korean-policy submission, 10 April prompt-transfer change (official release; decision pp. 15–18).
- 10-day acceptance notification; 60-day implementation report from notification (pp. 1–2, 20–21).

## Methods and limits

Publicly redacted original; translations/paraphrases here are working English descriptions. The packet screenshot itself is preserved in the source PDF; Markdown conversion carries its extracted caption, not an independent image analysis. No complete nationwide access/usage measure or final historical-data-deletion audit. No claim that the later recommendations retroactively make February a compulsory stop.
