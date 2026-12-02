---
type: topic
title: "Certificate transparency, CA failures and trust enforcement"
areas: ["AI security and control"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Certificate transparency, CA failures and trust enforcement

**Scope.** Public certificate logs, CA incident reporting, auditor opinions, revocation, root-trust decisions and continuity tradeoffs. Neighbours: [[Incident evidence integrity and independent verification]], [[Third-party evaluation and audit of frontier AI]] and [[Blocking errors, appeals and service restoration]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **Cloudflare's October 2026 eMudhra account distinguishes deployed service mitigations from unfinished application-level remediation.** It reports eight compromised intermediates and no identified active exploitation on its own services as of the account, with separate client, Tunnel and server-side rollout milestones. The authors recommend checking each application's verifier rather than inferring protection from browser behavior. [Cloudflare 2026 f1-f6, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/8%20eMudhra%20certificates%20are%20compromised%20-%20What%20you%20need%20to%20know.md)

- **Google says Certificate Transparency logs exposed an unauthorized September 2015 google.com precertificate; this is an affected outsider’s documented discovery route.** [Improved Digital Certificate Security f2](../sources/AI%20security%20and%20control/2026-10-17/Improved%20Digital%20Certificate%20Security%20-%20CT%20detects%20Symantec%202015.md)

- **Gasser and colleagues found about 907,000 nonexpired certificates violating baseline requirements among 70.2 million nonexpired CT certificates; 600 million log entries is a different denominator.** [In Log We Trust: Revealing Poor Security Practices with Certificate Transparency Logs and Internet Measurements f2](../sources/AI%20security%20and%20control/2026-10-17/In%20Log%20We%20Trust%20-%20CT%20logs%20and%20Internet%20measurements.md)

- **Deloitte's May 2024 Entrust EV SSL report is qualified and explicitly references public certificate-defect and revocation-delay bugs; it is not a clean opinion that ignored those disclosures.** [Independent Assurance Report to Entrust Corporation: WebTrust Extended Validation SSL, 1 March 2023–29 February 2024 f3](../sources/AI%20security%20and%20control/2026-10-17/Deloitte%20Entrust%20EV%20SSL%20audit%20-%20Qualified%20opinion%20May%202024.md)

- **Chrome's February 2025 retrospective confirms Entrust distrust took effect November 12, 2024, following the revised September schedule; actual enforcement should be distinguished from the earlier October 31 plan.** [\[INFORMATIONAL\] Upcoming change for Entrust CAs included in the Chrome Root Store f3](../sources/AI%20security%20and%20control/2026-10-17/Chrome%20Entrust%20distrust%20decision%20-%20June%202024%20and%20revised%20cutoff.md)

- **bunny.net distinguishes routing removal, CRL publication and client rejection.** Its certificate-response outcome remains conditional on client revocation checks. [bunny.net f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Bunny%20CDN%20-%20Node%20Removal%20and%20Certificate%20Revocation%20Boundaries.md)

## Facts

### Incident populations and reporting sources

- Hadan, Serrano and Camp's 557-incident 2001–January 2020 PKI corpus contains 352 third-party and 205 self disclosures (36.80%); this public-source sample is not an audited failure-detection rate. [A holistic analysis of web-based public key infrastructure failures: comparing experts' perceptions and real-world incidents f2](../sources/AI%20security%20and%20control/2026-10-17/A%20holistic%20analysis%20of%20web-based%20PKI%20failures%20-%20Hadan%20et%20al%202021.md)

### Trust withdrawal and remediation conditions

- Mozilla's February 4, 2021 Camerfirma decision proposed turning off website trust for two roots in Firefox 88; separate S/MIME trust and older-certificate cohorts remained subject to different rules. [Action on Camerfirma Root CAs f1](../sources/AI%20security%20and%20control/2026-10-17/Action%20on%20Camerfirma%20Root%20CAs.md)

### Remediation claims, revocation powers and implementation limits

- bunny.net reports stopping routing through an affected server within twenty minutes of its provider's alert. Later publication of affected certificate revocations in CRLs yields rejection only by clients that check revocation; routing removal, certificate withdrawal and enforced rejection have separate endpoints. [bunny.net f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Bunny%20CDN%20-%20Node%20Removal%20and%20Certificate%20Revocation%20Boundaries.md)

- Cloudflare reports learning of eight compromised eMudhra intermediates on October 19, 2026 at approximately 17:00 UTC. Its October 20 account dates client/WARP updates to 02:00 UTC, Tunnel to 09:15 UTC and completed CDN/server-side Zero Trust mitigations to 19:20 UTC; One Agent iOS review remained pending. It reports no identified active exploitation on Cloudflare services and further remediation still outstanding. These are distinct responder-reported rollout endpoints, without independent global exploitation or application-verifier checks. [Cloudflare 2026 f1-f6, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/8%20eMudhra%20certificates%20are%20compromised%20-%20What%20you%20need%20to%20know.md)

- Matt Palmer's selected DigiCert history analysis finds 116 of 147 certificates nominally revoked within 24 hours missed that window at effective publication. DigiCert reports an OCSP-generation path that failed to publish to origin until a batch; generation, origin delivery and CDN visibility are separate endpoints, and the dataset was not rerun. [DigiCert incident 2020 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/DigiCert%20-%20Delayed%20Publication%20of%20Revocation%20Information.md)
- Google Trust Services reports an older batch overwriting valid revocation data for two subordinate CAs on April 8, 2020. Correct CRLs finished rolling out April 17 at 18:31 UTC, with OCSP responses following April 18 at 01:25; operator completion claims preserve these separate clocks. [GTS incident 2020 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Google%20Trust%20Services%20-%20Revocation%20Data%20Overwritten%20by%20an%20Older%20Batch.md)

- Camerfirma's December 19, 2020 response says it strengthened contractual revocation rights in October 2019 and began using a mass revocation/substitution tool in June 2020; these are the CA's implementation claims rather than verified coverage of every profile. [Re: Summary of Camerfirma's Compliance Issues f2](../sources/AI%20security%20and%20control/2026-10-17/Camerfirma%20response%20to%20compliance%20issues%20-%20December%202020.md)

### Public incident-reporting triggers and corrective accountability

- CCADB Incident Reporting Guidelines v3.2, effective March 20, 2026, start a 72-hour initial-disclosure clock when a CA owner becomes aware; this current trigger must not be projected backward onto earlier CA incidents. [Incident Reporting Guidelines (CCADB): version 3.2 and archived version 2.0 f1](../sources/AI%20security%20and%20control/2026-10-17/CCADB%20Incident%20Reporting%20Guidelines%20-%20Versions%203.2%20and%202.0.md)

- Mozilla Root Store Policy 3.1 permits demanding an additional audit at the CA operator's expense and a different auditor when an existing audit is inadequate. Effective July 2026, these are institutional powers, rather than evidence of how often Mozilla exercised them or their measured effectiveness. [Mozilla 2026 f4](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Root%20Store%20Policy%20-%20Incident%20and%20audit%20accountability%20v3.1.md).

### Trust withdrawal, revised schedules and verified enforcement

- Chrome's February 2025 retrospective confirms Entrust distrust took effect November 12, 2024, following the revised September schedule; actual enforcement should be distinguished from the earlier October 31 plan. [\[INFORMATIONAL\] Upcoming change for Entrust CAs included in the Chrome Root Store f3](../sources/AI%20security%20and%20control/2026-10-17/Chrome%20Entrust%20distrust%20decision%20-%20June%202024%20and%20revised%20cutoff.md)

### Trust withdrawal and staged successor migration

- Chrome's Symantec transition plan required new issuance under DigiCert infrastructure by December 1, 2017 and planned Chrome 70 distrust of the old infrastructure with specified independent-subordinate exceptions; the plan alone does not establish migration completion. [Chrome's Plan to Distrust Symantec Certificates f3](../sources/AI%20security%20and%20control/2026-10-17/Chromes%20Plan%20to%20Distrust%20Symantec%20Certificates.md)

### Audit opinions incorporate externally discovered failures

- Koen Tange's Fortanix certificate-policy report discloses that the auditor is a Fortanix employee and covers the listed CAs from February 3, 2025 to January 21, 2026. Its claimed role separation and qualified compliance opinion should therefore be distinguished from external organizational independence; the source reading did not test live certificates or present infrastructure. [Fortanix 2026 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-19/Fortanix%20Certificate%20Policy%20Audit%20-%20Employee%20Review%20and%20Attestation%20Scope.md)

- Deloitte's May 2024 Entrust EV SSL report is qualified and explicitly references public certificate-defect and revocation-delay bugs; it is not a clean opinion that ignored those disclosures. [Independent Assurance Report to Entrust Corporation: WebTrust Extended Validation SSL, 1 March 2023–29 February 2024 f3](../sources/AI%20security%20and%20control/2026-10-17/Deloitte%20Entrust%20EV%20SSL%20audit%20-%20Qualified%20opinion%20May%202024.md)

- Mozilla's Symantec dossier reports that the 2016 audit opinions lacked qualifications concerning GeoRoot or registration-authority partners' audit status. This is a specific comparison of audit scope and findings, distinct from the earlier qualified opinions and insufficient to estimate auditors' population-wide sensitivity. [Mozilla undated f3](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Symantec%20Issues%20-%20Audits%20and%20delegated%20issuance.md).

### Corrective-action registers expose claims rather than validated effectiveness

- Entrust's 26 November 2024 action-register update marks TLS and S/MIME pre-sign linting deployment complete; this is a CA completion claim with public tracking rather than independent evidence of effectiveness. [Entrust: Action Items from June 2024 Report (Bug 1901270) f1](../sources/AI%20security%20and%20control/2026-10-17/Entrust%20action%20items%20from%20June%202024%20report%20-%20Public%20progress%20record.md)

- Mozilla's Camerfirma dossier records a technical fix promised for 25 October 2019 but completed on 18 November, followed by recurrence in 2020 after overlooked profiles and an unchanged lint check. This is Mozilla's synthesis of incident exchanges, rather than a population-wide remediation failure rate. [Mozilla undated f5](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Camerfirma%20Issues%20-%20Recurrence%20reporting%20and%20audit%20gaps.md).

### Outside discovery, publication and operational containment differ

- Entrust's updated timeline says it stopped mis-issuing certificates and fixed the EV profile at 21:40 UTC on 18 March 2024; that operational containment endpoint came after external notice, confirmation and public reporting. [Entrust: EV TLS Certificate cPSuri missing (Bug 1883843) f5](../sources/AI%20security%20and%20control/2026-10-17/Entrust%20cPSuri%20incident%20-%20Outside%20discovery%20and%20delayed%20containment.md)

- Andrew Ayer's January 2017 report says the listed Symantec certificates had already been revoked when he discovered them. Issuance, outsider discovery and revocation are therefore different endpoints; the report does not date revocation or establish that its later suspected cases were confirmed misissuances. [Ayer 2017 f2](../sources/AI%20security%20and%20control/2026-10-17/Misissued%20Suspicious%20Symantec%20Certificates%20-%20Ayer%20January%202017.md).

- SECOM's owner report identifies sixteen duplicate final certificates, eight issuer/serial pairs, with four still valid. Cybertrust Japan ended issuance September 14, 2026 before the third-party problem report on October 19; revocation completed October 23 at 09:13:34 UTC and CRL publication followed at 14:55:01 UTC. Existing oversight had missed the duplicates. A residual-risk action was still ongoing in the November 5 account; its November 6 deadline is not evidence of completion. [SECOM 2026 f1-f7](../sources/AI%20infrastructure%20security/2026-11-05/SECOM%20Duplicate%20Certificates%20-%20External%20Detection%20and%20Residual%20Oversight.md)

### Reported-incident populations and coding

- Hadan and colleagues code disclosure by the responsible entity or root CA, a broader definition than self-reporting by the immediate actor; their 210-incident sample is reported cases, not certificates. [Human and Organizational Factors in Public Key Certificate Authority Failures f2](../sources/AI%20security%20and%20control/2026-10-17/Human%20and%20Organizational%20Factors%20in%20Public%20Key%20CA%20Failures.md)

### Public logs, detection and independent checking

- Google says Certificate Transparency logs exposed an unauthorized September 2015 google.com precertificate; this is an affected outsider’s documented discovery route. [Improved Digital Certificate Security f2](../sources/AI%20security%20and%20control/2026-10-17/Improved%20Digital%20Certificate%20Security%20-%20CT%20detects%20Symantec%202015.md)

- Gasser and colleagues found about 907,000 nonexpired certificates violating baseline requirements among 70.2 million nonexpired CT certificates; 600 million log entries is a different denominator. [In Log We Trust: Revealing Poor Security Practices with Certificate Transparency Logs and Internet Measurements f2](../sources/AI%20security%20and%20control/2026-10-17/In%20Log%20We%20Trust%20-%20CT%20logs%20and%20Internet%20measurements.md)

- Google reports finding additional questionable Symantec certificates using Certificate Transparency logs and sharing the findings with other root operators on October 6, 2015. This is an observed outside check of the incident population, rather than an assumption that Symantec's initial investigation established complete scope [Sleevi 2015 f2](../sources/AI%20security%20and%20control/2026-10-17/Sustaining%20Digital%20Certificate%20Security%20-%20CT%20checks%20Symantec%20scope%202015.md).
- Kumar and colleagues' official ZLint errata attribute falsely high certificate-error rankings for seven organizations to an ASN.1 parser defect and an ExplicitText check. Both checker errors were corrected; these revisions concern measurement correctness, rather than demonstrating that the named certificate authorities remediated operational failures [Kumar et al. 2018 f6](../sources/AI%20security%20and%20control/2026-10-17/Tracking%20Certificate%20Misissuance%20in%20the%20Wild%20-%20Corrected%20ZLint%20study.md).

## Views

### Distrust rollout balances security and service disruption

- Mozilla delayed a further Symantec distrust rollout in October 2018 because many sites had not replaced certificates, judging delay in users' overall interests despite extra security risk; it supplied no quantified tradeoff. [Delaying Further Symantec TLS Certificate Distrust v1](../sources/AI%20security%20and%20control/2026-10-17/Delaying%20Further%20Symantec%20TLS%20Certificate%20Distrust.md)

### Trust withdrawal and remediation conditions

- Mozilla judged Entrust's 2024 commitments insufficiently different from promises made in 2020 and broken in 2024. Its distrust decision required credible root causes and objectively measurable progress to restore trust; this is a browser-program judgment, without a quantified confidence or independent outcome estimate. [Wilson 2024 v1](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Entrust%20distrust%20decision%20-%20July%202024.md).

## Contradictions

## Key numbers

## Open questions

## Gaps

Reported incidents and logged certificates have different denominators. Complete undisclosed-failure capture and the causal effectiveness of audits or distrust rules are not measured here.

## Sources

- [(INFORMATIONAL) Upcoming change for Entrust CAs included in the Chrome Root Store](../sources/AI%20security%20and%20control/2026-10-17/Chrome%20Entrust%20distrust%20decision%20-%20June%202024%20and%20revised%20cutoff.md) · tier 1 · webpage · 2024
- [A holistic analysis of web-based public key infrastructure failures: comparing experts' perceptions and real-world incidents](../sources/AI%20security%20and%20control/2026-10-17/A%20holistic%20analysis%20of%20web-based%20PKI%20failures%20-%20Hadan%20et%20al%202021.md) · tier 1 · paper · 2021
- [Action on Camerfirma Root CAs](../sources/AI%20security%20and%20control/2026-10-17/Action%20on%20Camerfirma%20Root%20CAs.md) · tier 1 · webpage · 2021
- [CA/Camerfirma Issues](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Camerfirma%20Issues%20-%20Recurrence%20reporting%20and%20audit%20gaps.md) · tier 1 · webpage · undated
- [CA/Symantec Issues](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Symantec%20Issues%20-%20Audits%20and%20delegated%20issuance.md) · tier 1 · webpage · undated
- [Chrome's Plan to Distrust Symantec Certificates](../sources/AI%20security%20and%20control/2026-10-17/Chromes%20Plan%20to%20Distrust%20Symantec%20Certificates.md) · tier 1 · webpage · 2017
- [Improved Digital Certificate Security](../sources/AI%20security%20and%20control/2026-10-17/Improved%20Digital%20Certificate%20Security%20-%20CT%20detects%20Symantec%202015.md) · tier 1 · webpage · 2015
- [In Log We Trust: Revealing Poor Security Practices with Certificate Transparency Logs and Internet Measurements](../sources/AI%20security%20and%20control/2026-10-17/In%20Log%20We%20Trust%20-%20CT%20logs%20and%20Internet%20measurements.md) · tier 1 · paper · 2018
- [Incident Reporting Guidelines (CCADB): version 3.2 and archived version 2.0](../sources/AI%20security%20and%20control/2026-10-17/CCADB%20Incident%20Reporting%20Guidelines%20-%20Versions%203.2%20and%202.0.md) · tier 1 · standard · 2026
- [Independent Assurance Report to Entrust Corporation: WebTrust Extended Validation SSL, 1 March 2023–29 February 2024](../sources/AI%20security%20and%20control/2026-10-17/Deloitte%20Entrust%20EV%20SSL%20audit%20-%20Qualified%20opinion%20May%202024.md) · tier 1 · report · 2024
- [Mozilla Root Store Policy, version 3.1: incidents, audits and detailed controls reports](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Root%20Store%20Policy%20-%20Incident%20and%20audit%20accountability%20v3.1.md) · tier 1 · standard · 2026
- [Mozilla's Decision on Entrust's Root CA Certificates used for TLS](../sources/AI%20security%20and%20control/2026-10-17/Mozilla%20Entrust%20distrust%20decision%20-%20July%202024.md) · tier 1 · webpage · 2024
- [Sustaining Digital Certificate Security](../sources/AI%20security%20and%20control/2026-10-17/Sustaining%20Digital%20Certificate%20Security%20-%20CT%20checks%20Symantec%20scope%202015.md) · tier 1 · webpage · 2015
- [Tracking Certificate Misissuance in the Wild](../sources/AI%20security%20and%20control/2026-10-17/Tracking%20Certificate%20Misissuance%20in%20the%20Wild%20-%20Corrected%20ZLint%20study.md) · tier 1 · paper · 2018
- [DigiCert: delayed publication of revocation information](../sources/AI%20infrastructure%20security/2026-10-20/DigiCert%20-%20Delayed%20Publication%20of%20Revocation%20Information.md) · tier 1 · report · 2020
- [Google Trust Services: Incorrect revocation data temporarily served for GTS Y3 & Y4](../sources/AI%20infrastructure%20security/2026-10-20/Google%20Trust%20Services%20-%20Revocation%20Data%20Overwritten%20by%20an%20Older%20Batch.md) · tier 1 · report · 2020
- [SECOM: Multiple Final Certificates with the Same Issuer and Serial Number Issued by Cybertrust Japan](../sources/AI%20infrastructure%20security/2026-11-05/SECOM%20Duplicate%20Certificates%20-%20External%20Detection%20and%20Residual%20Oversight.md) · tier 1 · report · 2026
- [Delaying Further Symantec TLS Certificate Distrust](../sources/AI%20security%20and%20control/2026-10-17/Delaying%20Further%20Symantec%20TLS%20Certificate%20Distrust.md) · tier 2 · webpage · 2018
- [Entrust: Action Items from June 2024 Report (Bug 1901270)](../sources/AI%20security%20and%20control/2026-10-17/Entrust%20action%20items%20from%20June%202024%20report%20-%20Public%20progress%20record.md) · tier 2 · webpage · 2024
- [Entrust: EV TLS Certificate cPSuri missing (Bug 1883843)](../sources/AI%20security%20and%20control/2026-10-17/Entrust%20cPSuri%20incident%20-%20Outside%20discovery%20and%20delayed%20containment.md) · tier 2 · webpage · 2024
- [Human and Organizational Factors in Public Key Certificate Authority Failures](../sources/AI%20security%20and%20control/2026-10-17/Human%20and%20Organizational%20Factors%20in%20Public%20Key%20CA%20Failures.md) · tier 2 · paper · 2021
- [Re: Summary of Camerfirma's Compliance Issues](../sources/AI%20security%20and%20control/2026-10-17/Camerfirma%20response%20to%20compliance%20issues%20-%20December%202020.md) · tier 2 · webpage · 2020
- [Misissued/Suspicious Symantec Certificates](../sources/AI%20security%20and%20control/2026-10-17/Misissued%20Suspicious%20Symantec%20Certificates%20-%20Ayer%20January%202017.md) · tier 3 · webpage · 2017
- [Fortanix Certificate Policy Audit Report](../sources/AI%20infrastructure%20security/2026-10-19/Fortanix%20Certificate%20Policy%20Audit%20-%20Employee%20Review%20and%20Attestation%20Scope.md) · tier 2 · report · 2026
- [8 eMudhra certificates are compromised. Here's what you need to know](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/8%20eMudhra%20certificates%20are%20compromised%20-%20What%20you%20need%20to%20know.md) · tier 2 · article · 2026
- [Security update regarding one of our infrastructure providers](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Bunny%20CDN%20-%20Node%20Removal%20and%20Certificate%20Revocation%20Boundaries.md) · tier 2 · webpage · 2026
