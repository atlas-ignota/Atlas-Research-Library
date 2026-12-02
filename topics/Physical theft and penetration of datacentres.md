---
type: topic
title: "Physical theft and penetration of datacentres"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Physical theft and penetration of datacentres

**Scope.** Reported thefts, authorized physical tests, disputed authorization and contractor-test claims, preserving building versus protected-room access and claimed versus independently observed outcomes. [[Adversary testing of nuclear and guarded-facility security]] covers regulated adversary testing; [[Attacks on AI infrastructure and model weights]] covers broader compromise.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Reported stolen equipment.** The Register quotes Chicago police reporting at least twenty servers stolen in October 2007. The figure includes operator and customer equipment and is a reported police statement, rather than an examined inventory. [C I Host Chicago robbery - Police and customer accounts 2007 f2](../sources/AI%20infrastructure%20security/2026-10-17/C%20I%20Host%20Chicago%20robbery%20-%20Police%20and%20customer%20accounts%202007.md).
- **Corrected facility description.** Contemporary Cable & Wireless reporting identifies the 2008 theft site as an unmanned network facility, rather than the actual datacentre. The correction and reported absence of customer-data theft limit later penetration claims. [Cable and Wireless Watford theft - Unmanned network site 2008 f2](../sources/AI%20infrastructure%20security/2026-10-17/Cable%20and%20Wireless%20Watford%20theft%20-%20Unmanned%20network%20site%202008.md).
- **A boundary that held.** Vandeven recounts authorized testers entering a building but failing repeated datacentre-admission requests before security intervened. The firsthand test shows distinct physical boundaries without access to protected equipment. [BHIS Lets Get Physical - Building entry but datacentre boundary hel f3](../sources/AI%20infrastructure%20security/2026-10-17/BHIS%20Lets%20Get%20Physical%20-%20Building%20entry%20but%20datacentre%20boundary%20held.md).
- **Participant-reported entry.** Dave Kennedy recounts copying a badge and entering a retail datacentre at night after returning two days later. Authorized-test participant testimony differs from an independently verified hostile intrusion. [Darknet Diaries 42 - Dave Kennedy retail datacentre test f2](../sources/AI%20infrastructure%20security/2026-10-17/Darknet%20Diaries%2042%20-%20Dave%20Kennedy%20retail%20datacentre%20test.md).

## Facts

### Reported theft and the facility boundary

- C I Host's counsel acknowledged a security-system flaw after the 2007 Chicago incident while disputing earlier robbery counts. The press account does not independently verify later improvements or compensation. [C I Host Chicago robbery - Operator response 2007 f2](../sources/AI%20infrastructure%20security/2026-10-17/C%20I%20Host%20Chicago%20robbery%20-%20Operator%20response%202007.md).
- The Register quotes Chicago police reporting at least twenty servers stolen in October 2007. The figure includes operator and customer equipment and is a reported police statement, rather than an examined inventory. [C I Host Chicago robbery - Police and customer accounts 2007 f2](../sources/AI%20infrastructure%20security/2026-10-17/C%20I%20Host%20Chicago%20robbery%20-%20Police%20and%20customer%20accounts%202007.md).
- Contemporary Cable & Wireless reporting identifies the 2008 theft site as an unmanned network facility, rather than the actual datacentre. The correction and reported absence of customer-data theft limit later penetration claims. [Cable and Wireless Watford theft - Unmanned network site 2008 f2](../sources/AI%20infrastructure%20security/2026-10-17/Cable%20and%20Wireless%20Watford%20theft%20-%20Unmanned%20network%20site%202008.md).

- ICO found that an unencrypted NAS was stolen by an authorized insider or contractor and that offline monitoring failed to raise an alarm; broad unescorted access and unsecured equipment distinguish physical presence controls from timely asset-loss detection. [Information Commissioner’s Office 2017 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/ICO%20RSA%20penalty%20-%20Insider%20theft%20from%20server%20room%202017.md).
- New Jersey prosecutors report that a data-security-centre technician stole employer and client equipment for online resale and was convicted of theft; the annual-report entry establishes insider removal and adjudication without detection latency, access-mechanism detail or resulting operator reforms. [New Jersey Office of the Attorney General undated f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/New%20Jersey%20DCJ%202016%20annual%20report%20-%20John%20Large%20data-centre%20theft.md).
- The Register's unnamed sources describe missing SAP SSDs later sold online and absent exit checks, while SAP disputes evidence of confidential data loss; the public report leaves both the data-content disagreement and exact removal/discovery times unresolved. [Clark 2023 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/SAP%20missing%20SSDs%20-%20Reporter%20account%20and%20operator%20response%202023.md).

- Verizon said a former colocation customer entered its space inside Telia's Denmark facility on December 3, 2007 and removed creditor-seized equipment; the press account repeats the operator, rather than an independent inventory. [Verizon Colo Theft in Denmark f1](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%20Denmark%20colo%20theft%20-%20Former%20customer%202007.md)

- Contemporary reporting repeats police's account that men posing as police entered Verizon's King's Cross facility and restrained staff on December 6, 2007; the original police release was not separately recovered. [Police launch hunt for bogus bobbies f1](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%20London%20data-centre%20robbery%20-%20Police%20account%202007.md)

- Vodafone's February 28, 2011 statement put the potential Basingstoke-theft impact at several hundred thousand customers; this operator estimate differs from the contemporaneous 100,000 press estimate. [Vodafone network temporarily wiped out after break-in f1](../sources/AI%20infrastructure%20security/2026-10-17/Vodafone%20Basingstoke%20theft%20-%20Operator%20review%20statement.md)

- Vodafone confirmed switching equipment was stolen in the February 28, 2011 Basingstoke break-in; inventory and entry details were withheld, and reporting delay does not measure unnoticed occupancy. [Midnight theft left Vodafone users bereft f2](../sources/AI%20infrastructure%20security/2026-10-17/Vodafone%20Basingstoke%20theft%20-%20Register%20contemporaneous%20account.md)

### Authorized tests and claimed defence assessments

- Vandeven recounts authorized testers entering a building but failing repeated datacentre-admission requests before security intervened. The firsthand test shows distinct physical boundaries without access to protected equipment. [BHIS Lets Get Physical - Building entry but datacentre boundary hel f3](../sources/AI%20infrastructure%20security/2026-10-17/BHIS%20Lets%20Get%20Physical%20-%20Building%20entry%20but%20datacentre%20boundary%20held.md).
- Dave Kennedy recounts copying a badge and entering a retail datacentre at night after returning two days later. Authorized-test participant testimony differs from an independently verified hostile intrusion. [Darknet Diaries 42 - Dave Kennedy retail datacentre test f2](../sources/AI%20infrastructure%20security/2026-10-17/Darknet%20Diaries%2042%20-%20Dave%20Kennedy%20retail%20datacentre%20test.md).
- Semafor reports G42 commissioning US Defense Department contractors to test defences. Anonymous sourcing omits contractor identity, timing, findings and remediation, so this is distinct from a released assessment report. [G42 data center defenses and contractor testing - Semafor September f1](../sources/AI%20infrastructure%20security/2026-10-17/G42%20data%20center%20defenses%20and%20contractor%20testing%20-%20Semafor%20September%202024.md).

### Authorization disputes and discovery

- Coalfire's CEO says testers deliberately triggered a courthouse alarm and remained for police. This employer account supplies neither a response interval nor an independent determination that every relevant owner consented. [Coalfire Iowa testing - CEO statement October 2019 f2](../sources/AI%20infrastructure%20security/2026-10-17/Coalfire%20Iowa%20testing%20-%20CEO%20statement%20October%202019.md).
- Local reporting says the Coalfire trespass case was dismissed January 30, 2020. This disposition corrects continued-prosecution claims, without directly supplying a judgment or establishing unambiguous original authorization. [Coalfire Iowa testing - Dismissal reporting January 2020 f1](../sources/AI%20infrastructure%20security/2026-10-17/Coalfire%20Iowa%20testing%20-%20Dismissal%20reporting%20January%202020.md).
- The court-commissioned Coalfire investigation reconstructs entry later discovered through a business card and surveillance. It separates entry from discovery and illustrates the consequences of disputed testing and response arrangements. [Coalfire Iowa testing - Outside-counsel investigation 2019 f1](../sources/AI%20infrastructure%20security/2026-10-17/Coalfire%20Iowa%20testing%20-%20Outside-counsel%20investigation%202019.md).

- The Iowa Supreme Court's October 2019 order requires legal review, explicit assessment limits and consultation with local law enforcement after disputed testing; adopted contract controls prohibit physical break-ins, without demonstrating improved facility defenses or resolved authority in earlier events. [Iowa Supreme Court 2019 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Iowa%20Supreme%20Court%20-%20Physical%20testing%20supervisory%20order%202019.md).

## Views

## Contradictions

## Key numbers

- Chicago police were quoted reporting at least twenty stolen servers in the 2007 C I Host case; no direct inventory was inspected. [C I Host Chicago robbery - Police and customer accounts f2](../sources/AI%20infrastructure%20security/2026-10-17/C%20I%20Host%20Chicago%20robbery%20-%20Police%20and%20customer%20accounts%202007.md).

## Open questions

None linked.

## Gaps

Selected incidents and participant accounts lack representative success denominators, released assessment reports, current facility replication and independently checked remediation.

## Sources

- [In the Matter of the Independent Investigation Into Judicial Branch Information Security Testing: Supervisory Order](../sources/AI%20infrastructure%20security/2026-10-17/Iowa%20Supreme%20Court%20-%20Physical%20testing%20supervisory%20order%202019.md) · tier 1 · "report" · 2019
- [Coalfire CEO Tom McAndrew statement](../sources/AI%20infrastructure%20security/2026-10-17/Coalfire%20Iowa%20testing%20-%20CEO%20statement%20October%202019.md) · tier 2 · "post" · 2019
- [Coalfire Investigation Report](../sources/AI%20infrastructure%20security/2026-10-17/Coalfire%20Iowa%20testing%20-%20Outside-counsel%20investigation%202019.md) · tier 2 · "report" · 2019
- [How the UAE got the US to bless its AI ambitions](../sources/AI%20infrastructure%20security/2026-10-17/G42%20data%20center%20defenses%20and%20contractor%20testing%20-%20Semafor%20September%202024.md) · tier 2 · "article" · 2024
- [Let’s Get Physical* Part 1; Defeating Wetware Access Controls](../sources/AI%20infrastructure%20security/2026-10-17/BHIS%20Lets%20Get%20Physical%20-%20Building%20entry%20but%20datacentre%20boundary%20held.md) · tier 2 · "post" · 2016
- [Masked thieves storm into Chicago colocation (again!)](../sources/AI%20infrastructure%20security/2026-10-17/C%20I%20Host%20Chicago%20robbery%20-%20Police%20and%20customer%20accounts%202007.md) · tier 2 · "article" · 2007
- [Midnight theft left Vodafone users bereft](../sources/AI%20infrastructure%20security/2026-10-17/Vodafone%20Basingstoke%20theft%20-%20Register%20contemporaneous%20account.md) · tier 2 · "article" · 2011
- [Mini-Stories: Vol 2](../sources/AI%20infrastructure%20security/2026-10-17/Darknet%20Diaries%2042%20-%20Dave%20Kennedy%20retail%20datacentre%20test.md) · tier 2 · "post" · 2019
- [Monetary Penalty Notice: Royal & Sun Alliance Insurance PLC](../sources/AI%20infrastructure%20security/2026-10-17/ICO%20RSA%20penalty%20-%20Insider%20theft%20from%20server%20room%202017.md) · tier 2 · "report" · 2017
- [Police launch hunt for bogus bobbies](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%20London%20data-centre%20robbery%20-%20Police%20account%202007.md) · tier 2 · "article" · 2007
- [SSD missing from SAP datacenter turns up on eBay, sparking security investigation](../sources/AI%20infrastructure%20security/2026-10-17/SAP%20missing%20SSDs%20-%20Reporter%20account%20and%20operator%20response%202023.md) · tier 2 · "article" · 2023
- [2016 Division of Criminal Justice Annual Report](../sources/AI%20infrastructure%20security/2026-10-17/New%20Jersey%20DCJ%202016%20annual%20report%20-%20John%20Large%20data-centre%20theft.md) · tier 3 · "report" · undated
- [C I Host Responds to Chicago Intrusion](../sources/AI%20infrastructure%20security/2026-10-17/C%20I%20Host%20Chicago%20robbery%20-%20Operator%20response%202007.md) · tier 3 · "article" · 2007
- [Dallas County drops charges against courthouse burglars](../sources/AI%20infrastructure%20security/2026-10-17/Coalfire%20Iowa%20testing%20-%20Dismissal%20reporting%20January%202020.md) · tier 3 · article · 2020
- [Thieves take out Cable & Wireless centre](../sources/AI%20infrastructure%20security/2026-10-17/Cable%20and%20Wireless%20Watford%20theft%20-%20Unmanned%20network%20site%202008.md) · tier 3 · "article" · 2008
- [Verizon Colo Theft in Denmark](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%20Denmark%20colo%20theft%20-%20Former%20customer%202007.md) · tier 3 · "article" · 2007
- [Vodafone network temporarily wiped out after break-in](../sources/AI%20infrastructure%20security/2026-10-17/Vodafone%20Basingstoke%20theft%20-%20Operator%20review%20statement.md) · tier 3 · "article" · 2011
