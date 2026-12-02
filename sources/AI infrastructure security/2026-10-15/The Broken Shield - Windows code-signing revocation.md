---
type: "source"
kind: "paper"
title: "The Broken Shield: Measuring Revocation Effectiveness in the Windows Code-Signing PKI"
author: ["Kim, Doowon","Kwon, Bum Jun","Kozák, Kristián","Gates, Christopher","Dumitraș, Tudor"]
issued: "2018-08"
publisher: "USENIX Association"
container-title: "27th USENIX Security Symposium (USENIX Security 18)"
page: "851–868"
isbn: "978-1-939133-04-5"
link: "https://www.usenix.org/conference/usenixsecurity18/presentation/kim"
original: "https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kim.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kim.pdf"
---

# The Broken Shield: Measuring Revocation Effectiveness in the Windows Code-Signing PKI

## Provenance

Dot Escher draft sampled against the final USENIX Security 2018 PDF, §§3.1 and 4.2. The revocation-delay formula and selected-cohort construction were read; no original malware was executed.

## Who is behind it

University researchers and a Symantec coauthor combine public datasets with vendor telemetry. Access improves visibility but does not make the selected malware/certificate cohort representative.

## Facts

- Seven datasets include "145,582 unique leaf code signing certificates" after deduplication (§3.1, p.856). Original source; as of 2018-08. ^f1

- Selected-cohort mean delay, 171.4 days, runs from observed malware discovery to CRL appearance, not CA notification or backdated effectiveness: "revocation publication date" (§4.2, p.860). Original source; as of 2018-08. ^f2

## Views

- Library assessment: use discovery-to-publication as that exact clock. It cannot establish a regulator-notification delay or complete withdrawal at clients. ^v1

## Summary

The paper treats revocation as a process with multiple evidence requirements: discovering certificate abuse, publishing a revocation and ensuring receiving systems reject it. The sampled delay result compares the earliest observed malware discovery with the date the certificate appears in its revocation list. It is not a measured interval from a CA receiving a report, nor simply the certificate’s backdated effective revocation date. This is a useful precedent for defining agent-withdrawal metrics at the relevant observer and enforcement boundary. The historical averages cannot establish today’s browser or Windows behavior. Independent source visibility and complete dissemination remain separate from a successful issuer-side action.

## Key numbers

145,582 deduplicated leaf certificates (§3.1; f1); mean 171.4-day delay, median 38 days and SD 324.9 days in the selected delay cohort (§4.2; f2).

## Methods and limits

Seven assembled datasets. Delay analysis uses a selected matched telemetry/CRL cohort and earliest observed malicious-sample detection; source visibility limits inference about actual first abuse or CA notification (§4.2).

## 2026-10-15 — codex-2 — gpt-6 (Codex): loss-response comparison

**Provenance.** Parent read the original USENIX PDF at https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kim.pdf, abstract/Table 1, effective-date discussion and §§6.1–6.3, with methods/limits and recommendations. This addition expands the earlier sampled reading; it does not duplicate the paper. Existing topics retained.

**Who is behind it.** The original paper acknowledges NSF award CNS-1564143 and Department of Defense support, VirusTotal access and Symantec WINE data. Academic researchers plus a Symantec coauthor combine institutional knowledge with selected telemetry.

### Facts

- Mis-set effective revocation dates for 62 certificates caused 402 signed malware samples "to remain valid" (Table 1, p.852; §5). Original historical measurement; as of August 2018. An administrative revocation can therefore leave previously timestamped malicious signatures valid. ^c2loss20261015-f1
- The study observed 278 revoked certificates "added and then later removed" from 18 CRLs (Table 1, p.852; §6.3). This is an observed persistence failure in revocation information, not a 278-device infection count. Original measurement; as of August 2018. ^c2loss20261015-f2
- For 19 certificates, OCSP said valid while the CRL said revoked. On tested Windows 7/10 samples, "the Windows platforms present these signed malware as valid" because OCSP was preferred (§6.3, pp.863–864). Original sample-based client validation test; as of August 2018. It does not establish that every sample executed successfully or infected a host. ^c2loss20261015-f3
- The researchers report one CA corrected removal of expired certificates after notification: "thanks to our report" (§6.3, p.863). Original account of CA feedback; no dated universal fix verification follows. ^c2loss20261015-f4

### Views

- Kim and coauthors recommend transparent issuance/signing histories, better maintained revocation distribution and stricter Windows checking (§8, pp.865–866). These respond to independently observed failure modes; they are recommendations, not measured outcomes of a deployed redesign. ^c2loss20261015-v1

### Summary and limits

The paper supplies the strongest independent evidence in this comparison that issuer-side withdrawal and receiving-side effect are different operations. A revocation can be late, have an ineffective historical cutoff, disappear from a list, or disagree with the preferred status service. The source also shows external reporting can trigger a specific maintenance fix, but does not quantify the resulting infection reduction.

Acceptance tests should examine a representative relying client after an action, retain exceptions and repeat after distribution/caching changes. The historical Windows 7/10 results are not a claim about 2026 platforms, nor a demonstration that model weights have an equivalent revocation boundary. The earlier mean 171.4-day discovery-to-publication result remains a selected-cohort statistic, not loss-to-discovery or CA-notification latency.
