---
type: topic
title: "Railway radio-stop abuse, authentication and migration"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Railway radio-stop abuse, authentication and migration

**Scope.** Unauthorized railway radio safety commands, their operational effects and replacement-system boundaries: Polish analogue Radio-Stop/GSM-R, US end-of-train protocols and Taiwan's alleged false-alarm case. [[Positive train control implementation and operating reliability]] covers PTC; [[ICS vulnerability disclosure to deployed fix]] covers disclosure; [[Industrial safety-system compromise, bypasses and independence]] covers industrial protection more broadly.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. Alarms received, trains stopped, trains delayed, cases and aggregate delay minutes are distinct. Procedures specify intended behavior; advisories identify potential impact; allegations and judgments retain their procedural status.

## Overview

- **Polish analogue and GSM-R safety calls have different actuation paths.** Ir-5 specifies automatic Radio-Stop braking; Ir-5a requires drivers to stop after REC and expressly says it is not automatic [Ir-5 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Ir-5%20-%20automatic%20Radio-Stop%20and%20verbal%20alarm.md) [Ir-5a f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Ir-5a%20-%20GSM-R%20emergency%20call%20requires%20driver%20stop.md).
- **Observed abuse is documented without a uniform stopped-train count.** Operator, audit and court accounts use different units and selected events [PKP f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Radio-Stop%20Szczecin%20incident%20-%20original%20statement%20August%202023.md) [NIK f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIK%20Radio-Stop%20event%20and%20delay%20counts%20-%20November%202024.md) [final appeal f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20final%20appeal%20report%20-%20received%20versus%20stopped%20trains.md).
- **Migration dates are not proof of universal replacement.** The 2024 plan targets staged 2029/2030 completion; operator and later reporting describe about 1,500 km in 2026 [national plan f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Poland%20CCS%20National%20Implementation%20Plan%202024%20-%20GSM-R%20migration.md) [operator f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20GSM-R%20operational%20rollout%20-%20February%202026.md) [later report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GSM-R%20second-stage%20completion%20reporting%20-%20March%202026.md).

## Facts

### Mechanisms and actuation

- The 2016 Ir-5 instruction specifies immediate automatic braking for equipped vehicles receiving the alarm and a driver-stop duty for a verbal alarm [Ir-5 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Ir-5%20-%20automatic%20Radio-Stop%20and%20verbal%20alarm.md).
- The December 2025 Ir-5a instruction requires immediate driver stopping on REC but says the call does not automatically stop the train [Ir-5a f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Ir-5a%20-%20GSM-R%20emergency%20call%20requires%20driver%20stop.md).
- Niebezpiecznik describes analogue Radio-Stop as unencrypted and unauthenticated. This is the outlet's technical assessment, not a recovered official forensic test [Niebezpiecznik f1/v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20authentication%20explanation%20-%20Niebezpiecznik%20August%202023.md).
- CISA's September 2025 advisory identifies weak authentication in all versions of the named EOT/HOT protocol and possible unauthorized brake commands within RF reach. It reports no known public exploitation targeting this vulnerability at that date [CISA f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EOT%20HOT%20radio%20brake%20command%20vulnerability%20-%20CISA%202025.md).

### Polish events and judicial stages

- PKP dates a Szczecin-area transmission to August 25, 2023 at 21:23, reports more than 20 delayed trains by 23:30 and freight restoration shortly before 02:00. Delays are not a directly braked-train total [PKP f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Radio-Stop%20Szczecin%20incident%20-%20original%20statement%20August%202023.md).
- NIK distinguishes a Gomunice pause from an alarm without stopped traffic at Łódź Kaliska. Its 2023 summary identifies delayed installation in the approximately 14,000-km national project, not absence of all older GSM-R infrastructure [NIK 2023 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIK%20Radio-Stop%20and%20overdue%20GSM-R%20audit%20-%20August%202023.md).
- The 2024 NIK table separately counts cases/delay-minutes: 488/495 in 2020, 440/1,785 in 2021, 482/560 in 2022 and 561/1,494 through September 2023. Cases are not stopped trains [NIK 2024 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIK%20Radio-Stop%20event%20and%20delay%20counts%20-%20November%202024.md).
- Police-confirmed reporting records two Podlasie arrests on August 27, 2023 and seized radio equipment; arrest is separate from conviction and the earlier Szczecin event [police report f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20Podlasie%20arrests%20-%20August%202023.md).
- August 2025 court reporting describes nonfinal two-year/18-month sentences and an indictment covering 18 stopped-or-threatened trains. It reports radio/audio-app findings and rejects describing the system as a teleinformatics network [first-instance report f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20Bialystok%20first-instance%20judgment%20-%20August%202025.md).
- July 10, 2026 appellate reporting replaces those penalties with one year's imprisonment and a PLN16,000 fine and records the changed legal classification [appeal report f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20Bialystok%20appeal%20judgment%20-%20July%202026.md).
- Separate final-appeal reporting says 17 trains received the signal and only some stopped, without quantifying that subset. Its finality and population differ from the earlier indictment [final appeal f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20final%20appeal%20report%20-%20received%20versus%20stopped%20trains.md).
- Prosecutors' April 2025 account alleges at least 66 false alarms in March 2024–April 2025 and describes train 69377 automatically stopping during the April 3 arrest. The suspect denied the charge; no later judgment was established [prosecutor f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Wroclaw%20Radio-Stop%20arrest%20and%20automatic%20stop%20-%20April%202025.md).

### Migration status and residual exposure

- The 2024 national plan assumes project completion by December 31, 2029 and full capability during 2030, subject to progress/approvals. It retains analogue operation in specified remaining contexts and Radio-Stop until analogue withdrawal [national plan f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Poland%20CCS%20National%20Implementation%20Plan%202024%20-%20GSM-R%20migration.md).
- PKP's February 2026 release reports initial full openings in December 2025 but forecasts February/March expansion to about 1,500 km; it does not itself prove the forecast was met [operator rollout f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20GSM-R%20operational%20rollout%20-%20February%202026.md).
- Makowiec's March 9 reporting says the second stage occurred March 8, reaching about 1,500 km. Underlying acceptance records were not read; his SMS/public-SIM argument is not an adversarial test [later report f1/v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GSM-R%20second-stage%20completion%20reporting%20-%20March%202026.md).

### Taiwan case

- Taoyuan prosecutors' October 7, 2026 release alleges an authorization-recognition flaw and false April 5 alarm causing manual stops of three operating and one empty-stock train, with 48 aggregate delay minutes. Two indictments and a requested sentence do not establish conviction or a flaw in every TETRA deployment [Taoyuan prosecutors f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20high-speed%20rail%20false%20radio%20alarm%20-%20indictment%20October%202026.md).

## Views

- PKP calls intended braking successful despite unauthorized triggering; NIK criticizes migration and crisis-governance weaknesses. These assessments concern different aspects of safety [PKP v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Radio-Stop%20Szczecin%20incident%20-%20original%20statement%20August%202023.md) [NIK v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIK%20Radio-Stop%20and%20overdue%20GSM-R%20audit%20-%20August%202023.md).
- CISA describes replacement/mitigation work in progress without a fleet completion date [CISA v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EOT%20HOT%20radio%20brake%20command%20vulnerability%20-%20CISA%202025.md).

## Contradictions

Seventeen receivers, 18 stopped-or-threatened trains and more than 20 delayed trains refer to different records/events or units. The 2025 sentences are superseded by the 2026 appeal, and REC must not be described as a like-for-like automatic brake command.

## Key numbers

- Poland's national plan: conditional completion by end-2029 and full capability during 2030 [national plan f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Poland%20CCS%20National%20Implementation%20Plan%202024%20-%20GSM-R%20migration.md).
- Taiwan: 48 aggregate train-delay minutes, not a common 48-minute standstill [prosecutors f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20high-speed%20rail%20false%20radio%20alarm%20-%20indictment%20October%202026.md).

## Open questions

## Gaps

Route-level accepted commissioning records, full judgments/case numbers, current RF mitigation status, measured adversarial authentication tests and exact stopped-train subsets remain missing.

## Sources

- [End-of-Train and Head-of-Train Remote Linking Protocol (Update C)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EOT%20HOT%20radio%20brake%20command%20vulnerability%20-%20CISA%202025.md) · tier 1 · report · 2025
- [Instrukcja o użytkowaniu urządzeń radiołączności pociągowej Ir-5 (R-12)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Ir-5%20-%20automatic%20Radio-Stop%20and%20verbal%20alarm.md) · tier 1 · standard · 2016
- [Krajowy Plan Wdrożenia Technicznej Specyfikacji Interoperacyjności „Sterowanie”](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Poland%20CCS%20National%20Implementation%20Plan%202024%20-%20GSM-R%20migration.md) · tier 1 · report · 2024
- [Cywilny SMS na kolejowym radiotelefonie. To nie zagrożenie, tylko słaby żart](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GSM-R%20second-stage%20completion%20reporting%20-%20March%202026.md) · tier 3 · article · 2026
- [Radio-stop - kolejne nieuzasadnione użycie systemu](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIK%20Radio-Stop%20and%20overdue%20GSM-R%20audit%20-%20August%202023.md) · tier 2 · article · 2023
- [Luki w systemie zarządzania bezpieczeństwem kolei](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIK%20Radio-Stop%20event%20and%20delay%20counts%20-%20November%202024.md) · tier 2 · article · 2024
- [Nowe odcinki z cyfrową łącznością kolejową. GSM‑R obejmuje kolejne linie w Polsce](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20GSM-R%20operational%20rollout%20-%20February%202026.md) · tier 2 · article · 2026
- [Instrukcja o użytkowaniu urządzeń łączności w sieci GSM-R Ir-5a](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Ir-5a%20-%20GSM-R%20emergency%20call%20requires%20driver%20stop.md) · tier 2 · standard · 2025
- [Nieuprawnione nadanie sygnału radio-stop](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PKP%20Radio-Stop%20Szczecin%20incident%20-%20original%20statement%20August%202023.md) · tier 2 · article · 2023
- [Paraliż polskiej kolei. Ale to nie byli hakerzy](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20authentication%20explanation%20-%20Niebezpiecznik%20August%202023.md) · tier 3 · article · 2023
- [Łagodniejsze kary w sprawie nieuprawnionego nadawania sygnałów radio-stop na kolei](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20Bialystok%20appeal%20judgment%20-%20July%202026.md) · tier 2 · article · 2026
- [Są wyroki w sprawie nieuprawnionego użycia sygnału \"radio-stop\" i zatrzymania pociągów](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20Bialystok%20first-instance%20judgment%20-%20August%202025.md) · tier 2 · article · 2025
- [Łagodniejsze kary za użycie sygnału \"radio-stop\" i zatrzymania pociągów](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20final%20appeal%20report%20-%20received%20versus%20stopped%20trains.md) · tier 3 · article · 2026
- [Podlaska policja zatrzymała dwóch mężczyzn w związku z nadawaniem sygnałów radio-stop](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Radio-Stop%20Podlasie%20arrests%20-%20August%202023.md) · tier 3 · article · 2023
- [1151007桃檢偵結高鐵無線電通訊系統遭入侵案件新聞稿](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20high-speed%20rail%20false%20radio%20alarm%20-%20indictment%20October%202026.md) · tier 2 · report · 2026
- [Zarzuty i areszt dla sprawcy fałszywych alarmów.](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Wroclaw%20Radio-Stop%20arrest%20and%20automatic%20stop%20-%20April%202025.md) · tier 2 · report · 2025
