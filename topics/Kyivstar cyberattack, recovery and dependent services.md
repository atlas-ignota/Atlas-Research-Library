---
type: topic
title: "Kyivstar cyberattack, recovery and dependent services"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Kyivstar cyberattack, recovery and dependent services

**Scope.** The December 2023 Kyivstar compromise, attributed access chronology, recovery by service and network component, downstream municipal effects and post-attack controls. [[Shared-provider compromise and cascading service failure]] covers comparisons across providers; [[Gas and telecommunications during prolonged blackouts]] covers power/telecom endurance.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **Restoration had multiple milestones.** VEON reported partial fixed-line service on December 12, voice restoration beginning December 13 and more than 90% of base stations operating December 14. [VEON December 12 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20partial%20fixed-network%20recovery%20-%20VEON%2012%20December%202023.md) [December 13 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20voice%20recovery%20begins%20-%20VEON%2013%20December%202023.md) [December 14 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20voice%20and%20fixed%20connectivity%20-%20VEON%2014%20December%202023.md)
- **Service category availability did not establish unrestricted performance.** The December 19 operator checkpoint still described mobile speed and roaming work. [Kyivstar checkpoint f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20residual%20service%20restrictions%20-%20operator%20FAQ%20December%202023.md)
- **Dependent services suffered bounded effects.** Dnipro's water utility lost station communications and used vehicle rounds; Cherkasy reported a small portion of city sirens disabled. These do not establish stopped water production or all-siren failure. [Dnipro f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Dnipro%20water-station%20communications%20and%20municipal%20fallbacks%20-%20December%202023.md) [Cherkasy f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20outage%20effects%20on%20Cherkasy%20and%20Uman%20sirens%20-%2012%20December%202023.md)

- **Downstream service recovery can lag carrier checkpoints.** Prescription SMS returned for prescriptions created from December 26, 2023, a separate health-service endpoint. [Prescription notice f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Prescription%20SMS%20workflow%20restored%20after%20Kyivstar%20outage%20-%20eHealth%20December%202023.md)

## Facts

### Access, attribution and response actors

- SBU's April 2024 statement attributes the attack to Russian military-intelligence Sandworm, continuing its earlier attribution rather than providing an independent second investigation. [SBU April 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20attribution%20investigation%20update%20-%20SBU%20April%202024.md)
- Ukraine's communications-security service says CERT-UA investigated with SBU and Kyivstar on December 13; this records responder participation. [CERT-UA account f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20CERT-UA%20response%20and%20national-roaming%20block%20-%20December%202023.md)
- In Reuters' interview, Vitiuk dates confirmed access to at least May 2023 and probable full access to at least November; the latter has lower stated certainty. [Reuters Vitiuk interview f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20intrusion%20dwell%20and%20destruction%20-%20Reuters%20January%202024.md)
- SBU says it supported recovery and prevented further damaging attempts, without specifying their number or timing. [SBU January 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20Sandworm%20attribution%20and%20follow-on%20attacks%20-%20SBU%20January%202024.md)
- Komarov's May 2024 interview claims damage to 70% of virtual infrastructure, correcting the interviewer's 40%; neither figure is a physical-network damage share. [Komarov interview f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20virtual%20infrastructure%20damage%20and%20redesign%20-%20Komarov%20May%202024.md)

- Komarov's February 2024 interview describes likely account compromise, privilege escalation and Active Directory control; initial access remains qualified. [Komarov February 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20Active%20Directory%20compromise%20and%20segmentation%20plans%20-%20February%202024.md)
- SSSCIP's second-half-2023 report describes at least eleven providers affected by UAC-0165 between May 11 and September 29; that campaign's dates/counts are not Kyivstar's dwell time or victims. Its Kyivstar/missile-strike coordination hypothesis is an analytical judgment. [SSSCIP f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Russian%20cyber%20operations%20H2%202023%20-%20CERT-UA%20telecom%20cases.md)

### Recovery by service and network component

- VEON reported all named service categories active across Ukraine by December 19, without making each service's availability a customer-success percentage. [VEON December 19 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20all%20service%20categories%20-%20VEON%2019%20December%202023.md)
- Kyivstar Business's December 21 checkpoint lists multiple restored services while describing MyKyivstar as mostly restored, with some functions and faults outstanding. [Kyivstar Business f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20business%20services%20recovery%20updates%20-%20December%202023%20to%20January%202024.md)
- VEON's December 15 release reports mobile-internet restoration across standards including 4G, retaining its service-quality qualifications. [VEON December 15 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20mobile%20internet%20and%20roaming%20-%20VEON%2015%20December%202023.md)
- VEON reports partial fixed-line restoration at 20:00 Kyiv time on December 12 without a population or percentage. [VEON December 12 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20partial%20fixed-network%20recovery%20-%20VEON%2012%20December%202023.md)
- Kyivstar's December 19 checkpoint still lists lifting mobile speed restrictions and high-speed roaming among remaining tasks. [Kyivstar checkpoint f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20residual%20service%20restrictions%20-%20operator%20FAQ%20December%202023.md)
- Interfax repeats Kyivstar's SMS restoration milestone of December 18 at 11:00, including international roaming; this predates VEON's December 19 category summary. [Interfax SMS account f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20SMS%20recovery%20and%20initial%20M2M%20restart%20-%2018%20December%202023.md)
- VEON reports more than 90% of mobile base stations operating on Ukrainian-controlled territory on December 14; base stations are the denominator. [VEON December 14 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20voice%20and%20fixed%20connectivity%20-%20VEON%2014%20December%202023.md)
- VEON dates the start of voice restoration to December 13 at 18:00 Kyiv time, without making it a national completion time. [VEON December 13 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20voice%20recovery%20begins%20-%20VEON%2013%20December%202023.md)

- A December 17 spokesperson account lists VPN among restored services; this is a by-date checkpoint rather than an exact recovery timestamp. [Economic Pravda f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20VPN%20restored%20and%20M2M%20restart%20-%20operator%20interview%2017%20December%202023.md)

### Dependent services and later remediation

- Suspilne's December 13 briefing account identifies eleven Dnipropetrovsk communities dependent on Kyivstar warning communications, three wholly dependent; these are dependency counts rather than failed-siren counts. [Suspilne f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Dnipro%20warning-system%20fallback%20after%20Kyivstar%20attack%20-%20December%202023%20briefing.md)
- Dniprovodokanal lost communications with stations and used vehicle rounds, according to December 12 local reporting; the account does not establish halted water output or compromised plant controllers. [Dnipro report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Dnipro%20water-station%20communications%20and%20municipal%20fallbacks%20-%20December%202023.md)
- NCEC recommended suspending Kyivstar-related number porting until January 2, 2024 at 09:00 to prevent recovery-period fraud; the recommendation is not a verified resumption timestamp. [NCEC recommendation f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20number-porting%20suspension%20and%20recovery%20tests%20-%20NCEC%20decision%20503.md)
- Cherkasy's December 12 authority statement reports a small portion of city sirens disabled, without claiming most or all failed. [Cherkasy authority f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20outage%20effects%20on%20Cherkasy%20and%20Uman%20sirens%20-%2012%20December%202023.md)
- VEON's January 2024 financial-impact release describes one month of free services for specified contracts; this is a loyalty offer rather than measured outage cost to society. [VEON January 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20preliminary%20cyberattack%20financial%20impact%20-%20VEON%20January%202024.md)
- In November 2024, Kyivstar's CTO says a large cyber-defence modernization programme began after the attack; this is a programme-start claim. [CTO interview f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20security%20modernization%20program%20-%20CTO%20November%202024.md)
- NCEC's 2023 annual report documents contingency discussions about spectrum redistribution, without establishing a completed transfer to other operators. [NCEC annual report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NCEC%20annual%20report%202023%20-%20Kyivstar%20contingency%20spectrum%20planning.md)
- The Ukrainian health-service notice restores normal prescription SMS for prescriptions created from December 26, 2023. That downstream recovery date is separate from carrier voice or radio-network milestones. [Prescription notice f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Prescription%20SMS%20workflow%20restored%20after%20Kyivstar%20outage%20-%20eHealth%20December%202023.md)
- VEON's 2023 annual report attributes UAH0.8bn/US$23m revenue loss and UAH0.9bn/US$24m EBITDA loss to the attack/retention programme. These are company financial impacts, without a general recovery-duration measure. [VEON annual report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/VEON%20annual%20report%202023%20-%20Kyivstar%20incident%20and%20remediation.md)

## Views

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- No common independently verified customer-success or service-quality series accompanies the releases. Many reports repeat the same operator or official account.
- No retained source here establishes AI assistance, wholesale water-control compromise or a completed spectrum transfer to substitute operators.

## Sources
- [Про висловлення рекомендацій постачальникам послуг перенесення номерів](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20number-porting%20suspension%20and%20recovery%20tests%20-%20NCEC%20decision%20503.md) · tier 1 · legislation · 2023
- [СБУ допомогла відбити нові кібератаки рф на «Київстар», – Ілля Вітюк](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20Sandworm%20attribution%20and%20follow-on%20attacks%20-%20SBU%20January%202024.md) · tier 1 · post · 2024

- [Збій в \"Київстар\": як на Дніпропетровщині працюватиме система оповіщення про повітряну тривогу](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Dnipro%20warning-system%20fallback%20after%20Kyivstar%20attack%20-%20December%202023%20briefing.md) · tier 2 · article · 2023
- [Масштабний збій «Київстар»: як вплинула аварія на роботу міських служб Дніпра](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Dnipro%20water-station%20communications%20and%20municipal%20fallbacks%20-%20December%202023.md) · tier 3 · article · 2023
- [CEO of Ukraine's largest telecom operator describes Russian cyberattack that wiped thousands of computers](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20Active%20Directory%20compromise%20and%20segmentation%20plans%20-%20February%202024.md) · tier 2 · article · 2024
- [Kyivstar restores services in all categories, brings 99% of mobile network back on air](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20all%20service%20categories%20-%20VEON%2019%20December%202023.md) · tier 2 · post · 2023
- [СБУ ідентифікувала хакерів російського гру, які атакували «Київстар», і передасть матеріали справи в Гаагу, – Ілля Вітюк](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20attribution%20investigation%20update%20-%20SBU%20April%202024.md) · tier 3 · post · 2024
- [Як працюють сервіси Київстар для бізнесу: актуальний апдейт](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20business%20services%20recovery%20updates%20-%20December%202023%20to%20January%202024.md) · tier 2 · webpage · 2024
- [Фахівці CERT-UA досліджують кібератаку на мережу телеком-оператора Київстар](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20CERT-UA%20response%20and%20national-roaming%20block%20-%20December%202023.md) · tier 2 · post · 2023
- [Russian hackers were inside Ukraine telecoms giant for months - cyber spy chief](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20intrusion%20dwell%20and%20destruction%20-%20Reuters%20January%202024.md) · tier 2 · article · 2024
- [Kyivstar restores mobile internet across Ukraine, reactivates international roaming](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20mobile%20internet%20and%20roaming%20-%20VEON%2015%20December%202023.md) · tier 3 · post · 2023
- [Ігор Табурець про систему оповіщення на Черкащині (ПРЯМА МОВА)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20outage%20effects%20on%20Cherkasy%20and%20Uman%20sirens%20-%2012%20December%202023.md) · tier 3 · post · 2023
- [Kyivstar Provides Update on Cyber-Attack Recovery; Reports Partial Restoration of Connectivity on its Fixed Network](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20partial%20fixed-network%20recovery%20-%20VEON%2012%20December%202023.md) · tier 3 · post · 2023
- [Kyivstar Completes Preliminary Assessment of the Financial Impact of the Cyberattack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20preliminary%20cyberattack%20financial%20impact%20-%20VEON%20January%202024.md) · tier 2 · post · 2024
- [Робимо все, щоб відновити наші сервіси після хакерської атаки](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20residual%20service%20restrictions%20-%20operator%20FAQ%20December%202023.md) · tier 2 · webpage · 2023
- [«Київстар» інвестує в майбутнє: як телеком-гігант будує енергонезалежну мережу та покращує зв’язок в Україні під час війни. Інтерв’ю з CTO компанії](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20security%20modernization%20program%20-%20CTO%20November%202024.md) · tier 2 · article · 2024
- [\"Київстар\" з 11:00 відновив доступ до послуг SMS](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20SMS%20recovery%20and%20initial%20M2M%20restart%20-%2018%20December%202023.md) · tier 3 · article · 2023
- [Шок, який усі пережили на початку повномасштабного вторгнення, еволюціонував у новий рівень комерційних відносин - президент \"Київстару\"](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20virtual%20infrastructure%20damage%20and%20redesign%20-%20Komarov%20May%202024.md) · tier 2 · article · 2024
- [Kyivstar restores voice services across Ukraine, starts the reactivation of mobile data services](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20voice%20and%20fixed%20connectivity%20-%20VEON%2014%20December%202023.md) · tier 3 · post · 2023
- [Kyivstar starts restoring voice services on its network following widespread cyber-attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20voice%20recovery%20begins%20-%20VEON%2013%20December%202023.md) · tier 3 · post · 2023
- [\"Київстар\" відновлює ще 2 послуги після атаки та готується включити SMS](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Kyivstar%20VPN%20restored%20and%20M2M%20restart%20-%20operator%20interview%2017%20December%202023.md) · tier 3 · article · 2023
- [Звіт про діяльність НКЕК за 2023 рік](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NCEC%20annual%20report%202023%20-%20Kyivstar%20contingency%20spectrum%20planning.md) · tier 3 · report · 2024
- [Е-рецепт знову відпускатимуть за номером і кодом погашення в СМС-повідомленні](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Prescription%20SMS%20workflow%20restored%20after%20Kyivstar%20outage%20-%20eHealth%20December%202023.md) · tier 2 · post · 2023
- [Російські кібероперації. Аналітика за ІІ півріччя 2023 року](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Russian%20cyber%20operations%20H2%202023%20-%20CERT-UA%20telecom%20cases.md) · tier 2 · report
- [VEON Ltd. Annual Report on Form 20-F for the fiscal year ended December 31, 2023](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/VEON%20annual%20report%202023%20-%20Kyivstar%20incident%20and%20remediation.md) · tier 2 · report · 2024