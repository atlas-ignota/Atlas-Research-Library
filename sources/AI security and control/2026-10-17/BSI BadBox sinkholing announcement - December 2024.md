---
type: source
kind: post
title: "BSI weist auf vorinstallierte Schadsoftware auf IoT-Geräten hin"
author: ["Bundesamt für Sicherheit in der Informationstechnik"]
issued: 2024-12-12
publisher: "BSI"
link: "https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2024/241212_Badbox_Sinkholing.html"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# BSI weist auf vorinstallierte Schadsoftware auf IoT-Geräten hin

**Provenance.** Official BSI announcement, located through the consumer-protection annual report and read in full substantive text. The annual report repeats this operation; it is not a second case.

**Who is behind it.** BSI describes its own operational intervention. Primary on its chosen mechanism and stated scope; no external endpoint or collateral-damage audit supplied.

## Facts

- BSI says it interrupted communication between BadBox and its operators on "bis zu 30.000 solcher Geräte in Deutschland" (opening paragraph). Original claim as of December 12, 2024; upper-bound affected-device description, not total German infections or a count of cleaned devices. ^f1
- The release explicitly identifies a "Sinkholing -Maßnahme nach § 7c" and providers with "über 100.000 Kundinnen und Kunden" (paragraph beginning Das BSI leitet). Original operational self-report; its rationale is provider redirection, not the police Emotet software-removal operation. ^f2
- Protection is conditional: "solange das BSI die Sinkholing -Maßnahme aufrechterhält" (same paragraph). BSI calls for affected devices to be disconnected and warns of a large unseen population. Original announcement; it does not certify firmware remediation or permanent eradication. ^f3
- Owners identifiable by IP address are generally informed by telecom providers: "in der Regel von ihren Telekommunikationsanbietern" (notification paragraph). Original routing account, not a notice-delivery or local-remediation count. ^f4

## Views

- President Claudia Plattner places responsibility on manufacturers and retailers and urges purchase-time security attention (quoted statement). BSI also urges disconnection of infected products; these are risk-reduction recommendations, not measured intervention outcomes. ^v1

## Summary

The BadBox announcement is a named example of the 2021 BSI provider-direction mechanism in use. The agency says it redirected communications between infected consumer devices and attacker control systems, invoking §7 c and identifying the large-provider coverage condition. It describes an affected population of up to 30,000 devices in Germany, including digital photo frames and media players with obsolete Android versions and malware installed before sale.

Its claimed protection depends on the sinkhole remaining in place. The release does not say the devices have been cleaned, and explicitly recommends disconnection while warning that its visible cases leave a substantial hidden population. Potentially infected customers are normally identified and notified by their provider using the supplied IP information, but BSI cannot give a product-name list because similar products are sold under different names.

The document establishes an agency-attributed operation, its legal route and approximate visible scope. It leaves direction dates, number of providers/domains, time to execution, bypass rate, notification receipt, complaint handling and later reinfection unresolved. The later consumer-protection report’s shorter 30,000-device wording should not erase the original announcement’s “up to” qualifier.

## Key numbers

Up to 30,000 affected German devices; coverage of providers exceeding 100,000 customers, in the December 12, 2024 release (^f1–f 2).

## Methods and limits

Agency announcement; no pre/post outcome dataset. Communications interruption, temporary protection and malware deletion are distinct endpoints.
