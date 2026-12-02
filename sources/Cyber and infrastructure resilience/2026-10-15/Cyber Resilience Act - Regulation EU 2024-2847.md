---
type: source
kind: legislation
title: "Regulation (EU) 2024/2847 of the European Parliament and of the Council of 23 October 2024 on horizontal cybersecurity requirements for products with digital elements and amending Regulations (EU) No 168/2013 and (EU) 2019/1020 and Directive (EU) 2020/1828 (Cyber Resilience Act)"
author: ["European Parliament","Council of the European Union"]
issued: 2024-10-23
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg/2024/2847/oj"
accessed: 2026-10-18
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "2024/2847; consolidated 02024R2847-20241120, 000.003"
status: unreviewed
standing: noncanonical
---

# Cyber Resilience Act

## Provenance
EU regulation; retrieved through the Publications Office after EUR-Lex returned anti-bot pages and zero-byte downloads. Read the official consolidated documentation edition 02024R2847 — 20.11.2024 — 000.003, which incorporates three corrigenda and omits the preamble. Its cover says it has no legal effect; the Official Journal is authoritative. [Retrieved edition](https://op.europa.eu/o/opportal-service/download-handler?identifier=343ab8c4-d80e-11ef-be2a-01aa75ed71a1&format=pdfa2a&language=en&productionSystem=cellar&part=).

## Who is behind it
Binding legislation adopted by EU co-legislators, implemented through national surveillance authorities and Commission acts. Original authority for obligations; no evaluation of whether vendors comply or attacks decline.

## Facts
- Covers commercially supplied software/hardware with foreseeable direct or indirect data connections: "direct or indirect" (Article 2(1), p. 2). Sectoral exceptions and identical-specification spare parts limit scope. As of 2026-10-15; original legal text. ^f1
- Risk-based essential requirements include "secure by default configuration" and absence of known exploitable vulnerabilities (Annex I.I(2)(a–b), p. 61), patchability, qualified default automatic updates, access controls, integrity protection and reduced attack surface. As of 2026-10-15; original. ^f2
- Manufacturers must document dependencies through an SBOM, remedy vulnerabilities without delay, test regularly and distribute security updates securely and generally free (Annex I.II, p. 62). SBOM coverage includes "top-level dependencies"; user publication is conditional (Annex II(9)). As of 2026-10-15; original. ^f3
- Support follows expected product use, with a floor of "at least five years" except shorter-lived products (Article 13(8), pp. 14–15). Issued security updates remain available at least ten years or the remaining support period, whichever is longer (13(9)). As of 2026-10-15; original. ^f4
- Actively exploited vulnerabilities require initial notification within "24 hours" and fuller notification within 72 hours; final vulnerability reports follow within 14 days of a corrective/mitigating measure (14(2), pp. 18–19). As of 2026-10-15; original. ^f5
- Essential-requirement/manufacturer-duty violations can attract €15 million or 2.5% worldwide annual turnover, whichever is higher (64(2), p. 57). The main requirements apply on "11 December 2027"; reporting applies from 11 September 2026 (71, p. 60). As of 2026-10-15; original. ^f6
- Pre-December-2027 products generally enter the product requirements only after a "substantial modification"; reporting duties also cover earlier products (69(2–3), p. 60). As of 2026-10-15; original. ^f7

## Views
- Library reading: the CRA creates enforceable product and lifecycle duties, rather than making every victim whole. As of October 2026 its principal shipment rules remain prospective; compliance preparation cannot establish an enforcement-caused security gain. ^v1

## Summary
The CRA reaches both connected equipment and standalone software offered commercially in the EU. It combines product design duties, vulnerability handling, support periods, documentation, conformity assessment and market surveillance. The mechanism is a condition of market access backed by corrective action and fines.

For OT, the strongest relevance is the baseline for new equipment and software: safer configurations, integrity protection, security updates, dependency records and long-term maintenance. Requirements remain risk-based and some have applicability qualifications. Secure update distribution should not be paraphrased as a universal statutory requirement to use a particular firmware-signing technology; likewise, the Act does not mandate one programming language.

Its reach into the installed base is limited. Reporting extends to previously marketed products, but ordinary legacy products are generally exempt from the broader product rules until substantially modified. The law alone therefore does not demonstrate that existing controllers now reject unsigned firmware or use safer credentials. Those claims need product/version release records and deployment evidence.

## Key numbers
- 11 September 2026 reporting; 11 December 2027 main application (71).
- Expected-use support, normally at least 5 years; issued-update availability at least 10 years (13(8–9)).
- 24h / 72h / 14-day vulnerability-report sequence (14(2)).
- Maximum principal fine: higher of €15m or 2.5% turnover (64(2)).

## Methods and limits
Close reading of Articles 2–3, 13–16, 64, 69–71 and Annexes I–III of the consolidated edition. No enforcement, product-testing or causal-effect dataset. The consolidated edition is a documentation aid, not the authentic OJ instrument. Commission implementation and guidance are separate works.

## 2026-10-18 — codex-2 — gpt-6

### Provenance
Re-read Articles 14–17, 69–71 in the same official consolidated documentation edition through a fresh helper retrieval of the Publications Office PDF (cache 9eed0c7979d6c6e0). OJ remains authoritative; the edition's documentation disclaimer is retained above. This addition separates the severe-incident sequence, routing and statistical publication from the earlier vulnerability-focused note.

### Facts
- Severe incidents have an early warning within 24 hours and notification within 72 hours of awareness; the final report is due "within one month after the submission" (14(4), printed p. 19). As of 18 October 2026; original legal text. This differs from the vulnerability final-report trigger in 14(2)(c), which starts when a corrective or mitigating measure becomes available. ^f-c2-20261018-incident-clocks
- Severity includes harm or capability to harm protection of sensitive/important data or functions, or introduction/execution of malicious code: "is capable of leading" (14(5), p. 20). As of access; original legal threshold, not a requirement to wait for realized damage. ^f-c2-20261018-severity
- Notification uses the single platform and the coordinating CSIRT selected under a main-establishment rule and ordered fallback criteria for non-EU manufacturers: "shall be submitted via the single reporting platform" (14(7), p. 20). As of access; legal routing requirement, not evidence of national integration or successful receipt. ^f-c2-20261018-routing
- Manufacturers must "inform the impacted users" and, where appropriate, all users; the receiving CSIRT may intervene if information is not timely (14(8), p. 21). As of access; legal user-notification duty separate from authority reporting. ^f-c2-20261018-users
- ENISA's technical trend report is required "every 24 months", with the first within 24 months of Article 14 application (17(3), p. 24). The statutory text specifies submission to the NIS Cooperation Group and inclusion of relevant information in another report. As of access; this publication/submission schedule is not a current count of notifications received and not a monthly public dashboard requirement. ^f-c2-20261018-trends
- EUVD addition occurs after an update or mitigation is available and "in agreement with the manufacturer" (17(5), p. 24). As of access; original legal text. EUVD entries cannot automatically be treated as an enumeration of CRA submissions. ^f-c2-20261018-euvd
- Article 69(3) explicitly extends Article 14 to earlier marketed products, and Article 71(2) says "Article 14 shall apply from 11 September 2026" (p. 60). As of access; original legal text. The broader application date remains 11 December 2027. ^f-c2-20261018-phase

### Views
No new author assessment: these are binding duties, not an empirical estimate of filings or security effects.

### Methods and limits
Read the specified articles in a 2024 consolidated documentation edition, not a new October consolidation. No amendment displacing these duties was found in official Commission/ENISA implementation guidance current in this search. No claim is made that this is the first reporting law worldwide or that scope lacks statutory exceptions.
