---
type: topic
title: "Datacentre outages and downstream service restoration"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Datacentre outages and downstream service restoration

**Scope.** Facility-outage surveys and operator/downstream service histories, keeping power, regional availability, customer guidance and full feature restoration distinct. [[Service restoration and backup readiness after infrastructure failures]] covers broader readiness and [[Recovery of damaged field devices]] covers replacement.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Selected outage surveys.** Uptime's survey identifies power as primary cause for 54% of 97 respondents' most recent impactful facility outages. That selected endpoint differs from all IT-service outages and a comprehensive outage census. [Annual outage analysis 2025 - Uptime Institute f1](../sources/AI%20infrastructure%20security/2026-10-17/Annual%20outage%20analysis%202025%20-%20Uptime%20Institute.md).
- **Regional escalation.** AWS's evolving Gulf incident record describes a second impaired UAE availability zone increasing S3 failures after strike disruption. Inconsistent initial timing and absent hardware inventories limit exact damage and custody conclusions. [AWS Gulf drone strikes - Health Dashboard March to September 2026 f3](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20Gulf%20drone%20strikes%20-%20Health%20Dashboard%20March%20to%20September%202026.md).
- **Customer guidance.** CockroachDB reported remediation guidance for all directly affected customers while AWS Gulf power remained incompletely restored. Guidance and possible cross-region recovery do not establish that every cluster resumed service. [CockroachDB Gulf outage - customer remediation versus power restora f2](../sources/AI%20infrastructure%20security/2026-10-17/CockroachDB%20Gulf%20outage%20-%20customer%20remediation%20versus%20power%20restoration.md).
- **Feature recovery.** OpenAI's March 2023 status updates record restored service while chat history remained unavailable. Restored interaction and full feature recovery are distinct provider endpoints and do not date initial security discovery. [ChatGPT Web Interface Incident - OpenAI March 2023 f2](../sources/AI%20infrastructure%20security/2026-10-17/ChatGPT%20Web%20Interface%20Incident%20-%20OpenAI%20March%202023.md).
- **Administrative closure** MongoDB's 2026 regional-impact notices state Bahrain workloads could not operate, migrate or restore region-only data; a September resolved label explicitly left the underlying issue ongoing, showing status-page closure without a demonstrated workload or data-recovery endpoint. [MongoDB 2026 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/MongoDB%20Gulf%20AWS%20incident%20-%20migration%20limits%20and%20administrative%20closure.md).

- **October 2026 Yandex records distinguish load shifting from restoration.** Yandex confirms full Sasovo shutdown and partial Kaluga loss; status records and October 19 guidance retain zonal, capacity and feature limits, while Nopaper describes a failed reserved-capacity failover ([Yandex f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/What%20is%20happening%20to%20our%20data%20centers%20-%20Yandex%20October%209%20statement.md), [Status f1-f10](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20Cloud%20October%202026%20-%20incident%20history%20and%20failover%20limits.md), [Guidance f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20Cloud%20recovery%20recommendations%20-%20October%2019%20restrictions.md), [Nopaper f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Nopaper%20October%2011-12%20outage%20-%20failed%20capacity%20allocation%20and%20recovery.md)).

## Facts

### Survey populations and outage causes

- Uptime's survey identifies power as primary cause for 54% of 97 respondents' most recent impactful facility outages. That selected endpoint differs from all IT-service outages and a comprehensive outage census. [Annual outage analysis 2025 - Uptime Institute f1](../sources/AI%20infrastructure%20security/2026-10-17/Annual%20outage%20analysis%202025%20-%20Uptime%20Institute.md).
- Uptime identifies UPS systems, transfer switches and generators as dominant components in impactful power outages. The public excerpt omits the detailed component chart; broader service-outage percentages use a different question and denominator. [Annual outage analysis 2026 - Uptime Institute f2](../sources/AI%20infrastructure%20security/2026-10-17/Annual%20outage%20analysis%202026%20-%20Uptime%20Institute.md).

### Regional dependencies and customer recovery

- AWS's evolving Gulf incident record describes a second impaired UAE availability zone increasing S3 failures after strike disruption. Inconsistent initial timing and absent hardware inventories limit exact damage and custody conclusions. [AWS Gulf drone strikes - Health Dashboard March to September 2026 f3](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20Gulf%20drone%20strikes%20-%20Health%20Dashboard%20March%20to%20September%202026.md).
- CockroachDB reported remediation guidance for all directly affected customers while AWS Gulf power remained incompletely restored. Guidance and possible cross-region recovery do not establish that every cluster resumed service. [CockroachDB Gulf outage - customer remediation versus power restora f2](../sources/AI%20infrastructure%20security/2026-10-17/CockroachDB%20Gulf%20outage%20-%20customer%20remediation%20versus%20power%20restoration.md).
- Elastic removed Bahrain from new-deployment selection on April 2, 2026 after reported power/connectivity problems. The downstream availability endpoint differs from strike timing or demonstrated restoration of existing deployments. [Elastic Bahrain outage - deployments inaccessible through September f2](../sources/AI%20infrastructure%20security/2026-10-17/Elastic%20Bahrain%20outage%20-%20deployments%20inaccessible%20through%20September%202026.md).

- Google attributed its July 2022 London incident to simultaneous redundant-cooling failures and heat, then powered down equipment protectively; an erroneous routing change also avoided healthy zones, extending impact beyond the failed building. [Google Cloud 2022 f1, f2, f5](../sources/AI%20infrastructure%20security/2026-10-17/Google%20London%20cooling%20failure%20-%20July%202022%20incident%20report.md).
- MongoDB's 2026 regional-impact notices state Bahrain workloads could not operate, migrate or restore region-only data; a September resolved label explicitly left the underlying issue ongoing, showing status-page closure without a demonstrated workload or data-recovery endpoint. [MongoDB 2026 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/MongoDB%20Gulf%20AWS%20incident%20-%20migration%20limits%20and%20administrative%20closure.md).

- Yandex's October 9, 2026 statement confirms serious damage/full Sasovo shutdown after October 7-8 and partial Kaluga infrastructure loss October 9, with no employee injuries reported. It quantifies neither destroyed accelerators nor physical repair time ([Yandex 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/What%20is%20happening%20to%20our%20data%20centers%20-%20Yandex%20October%209%20statement.md)).
- Yandex's October incident histories announce initial load shifting about 6h55m after incident 2092 onset while the zone remains unavailable. Vladimir's later failure leaves partial/read-only services and limited mode through October 16; administrative resolved labels/null end dates do not establish full recovery ([Yandex status f1-f10](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20Cloud%20October%202026%20-%20incident%20history%20and%20failover%20limits.md)).
- Yandex's October 19 guidance gives no restoration deadline and distinguishes saved snapshots from usable BareMetal restore targets, SingleMaster from restored HA, and constrained AI/security services. Kafka has no automated backup in the described service; these limits do not prove destroyed weights or logs ([Yandex guidance f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20Cloud%20recovery%20recommendations%20-%20October%2019%20restrictions.md)).
- Nopaper dates its own outage October 11 at 06:00 MSK to October 12 at 16:00, a thirty-four-hour span despite its about-thirty-hour summary. It attributes failed failover to undelivered previously confirmed Timeweb capacity and further transport trouble, then claims recovery without data loss; carrier/replica logs are absent ([Nopaper f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Nopaper%20October%2011-12%20outage%20-%20failed%20capacity%20allocation%20and%20recovery.md)).
- RBC quotes Minister Shadayev on key Yandex systems moved to prepared sites with remaining migration ongoing, and Yandex confirms independent external backup sites. The October 14 statements disclose no workload inventory, transfer duration or all-customer recovery endpoint ([RBC October 14 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Ministry%20assistance%20and%20Yandex%20external%20backup%20sites%20-%20RBC%20October%2014.md)).
- DCD relays Parkovyi's critical-damage/site-closure statement by October 1, 2026 and EU backup deployment, without a restore time or customer test. Its Tier III uniqueness claim and whole-building damage were not independently established in the source reading ([Gooding 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Parkovyi%20October%201%20closure%20and%20EU%20backups%20-%20DCD%20report.md)).

### Service and feature restoration

- VA OIG records an approximately 22-hour Hines IT-center outage on May 4, 2023 affecting more than 10,000 VA employees. Power returned without coordination and recovery ran out of sequence; annual exercises had omitted simulated power loss. The report's June 25, 2025 closure date establishes recommendation tracking, without a measured recovery-time retest. [VA OIG Hines f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Evaluation%20of%20the%20May%202023%20Power%20Outage%20at%20Hines%20Information%20Technology%20Center.md)

- OpenAI's March 2023 status updates record restored service while chat history remained unavailable. Restored interaction and full feature recovery are distinct provider endpoints and do not date initial security discovery. [ChatGPT Web Interface Incident - OpenAI March 2023 f2](../sources/AI%20infrastructure%20security/2026-10-17/ChatGPT%20Web%20Interface%20Incident%20-%20OpenAI%20March%202023.md).

- Oracle's July 2022 London incident attributes protective compute shutdown to cooling units exceeding design limits, then records cooling restoration before manual VM and final service recovery; the documented recovery interval does not establish destroyed-server counts, permanent customer-data loss or a deliberate attack. [Oracle Cloud Infrastructure 2022 f1, f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Oracle%20London%20cooling%20failure%20-%20CN-764094%20July%202022.md).

- RBC's evolving October 14-19 roundup records two successful taxi rides, partial Pay availability and incomplete Drive/Direct features. Product interaction returns before complete histories, statistics or all-user access, and the mutable article is not a frozen October 14 snapshot ([Nafikova 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20service%20restoration%20by%20feature%20-%20RBC%20October%2014-19%20record.md)).
- The Moscow Times reporter could not access full taxi ride history October 19 and reports Pay only partially available. Historical-state or feature unavailability does not itself establish current booking failure or destroyed account data ([Moscow Times 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20customer%20access%20still%20incomplete%20on%20October%2019%20-%20Moscow%20Times.md)).

### Concurrent incidents and attribution limits

- CNews relays Curator's separate October 8 maintenance-related segment failure beginning 15:30 MSK and claimed containment within half an hour, alongside newsroom service problems. This concurrent event confounds broad complaint attribution without negating the confirmed Sasovo outage ([Efremov 2026 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-19/Curator%20October%208%20network%20failure%20-%20separate%20from%20Sasovo%20outage.md)).
- TASS quotes Sberbank's October 14 acknowledgment of the Balakovo attack and assertion all services operated normally with no employee injuries. The statement provides no measured recovery interval, GigaChat test or hardware-damage inventory ([TASS 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Sberbank%20confirms%20Balakovo%20strike%20-%20Vedyakhin%20statement%20via%20TASS.md)).
- The Moscow Times describes a Balakovo facility under construction and concurrent Sberbank/GigaChat complaints, expressly saying their causal link to attacks was not established. Construction status does not establish all campus production traffic ([Moscow Times October 14 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Balakovo%20strike%20and%20Sberbank%20GigaChat%20outage%20reports%20-%20Moscow%20Times.md)).
- Reuters reports neither Yandex nor Sberbank disclosed whether training supercomputers were damaged and repeats a 2027 planned Balakovo commissioning date. Announced capacity cannot establish strike-day operational inventory ([Fabrichnaya and Bryanski 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Balakovo%20strike%20and%20AI%20hardware%20uncertainty%20-%20Reuters%20October%2014.md)).

## Views

- Rostelecom's Ermakov advocates geographic dispersion, spare capacity/backups and communications investment after the strikes. His claimed backbone congestion/age and promoted TEA NEXT project are provider assessments without a measured comparative resilience test ([RBC Ermakov 2026 f1, v1-v2](../sources/AI%20infrastructure%20security/2026-10-19/Rostelecom%20backup%20dispersion%20proposal%20-%20Ermakov%20at%20RBC%20Tech.md)).
- IStories attributes replacement, relocation and offshore-backup constraints to named experts and repeats a VSK drone-insurance condition through Kommersant. Neither the underlying policy nor localization legislation was checked; this is not a demonstrated blast-resistance rating or established legal prohibition ([Feoktistov 2026 f1, v1-v2](../sources/AI%20infrastructure%20security/2026-10-19/Russia%20Has%20Backed%20Itself%20into%20a%20Corner%20-%20IStories%20October%2012.md)).

## Contradictions

## Key numbers

- Power accounted for 54% of 97 respondents' most recent impactful facility outages in Uptime's selected 2024 survey. [Annual outage analysis 2025 - Uptime Institute f1](../sources/AI%20infrastructure%20security/2026-10-17/Annual%20outage%20analysis%202025%20-%20Uptime%20Institute.md).

## Open questions

None linked.

## Gaps

Matched physical damage, repair, customer-state availability and independently verified service-restoration clocks remain incomplete; selected surveys do not establish population outage rates.

## Sources

- [AWS Health Dashboard: UAE and Bahrain Region Availability, March–September 2026](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20Gulf%20drone%20strikes%20-%20Health%20Dashboard%20March%20to%20September%202026.md) · tier 1 · webpage · 2026
- [Impaired Cluster Operations – AWS me-central-1 (United Arab Emirates) and AWS me-south-1 (Bahrain)](../sources/AI%20infrastructure%20security/2026-10-17/MongoDB%20Gulf%20AWS%20incident%20-%20migration%20limits%20and%20administrative%20closure.md) · tier 1 · webpage · 2026
- [Multiple Cloud products experiencing elevated error rates, latencies or service unavailability in europe-west2](../sources/AI%20infrastructure%20security/2026-10-17/Google%20London%20cooling%20failure%20-%20July%202022%20incident%20report.md) · tier 1 · report · 2022
- [Multiple Services | UK South (London) | CN-764094](../sources/AI%20infrastructure%20security/2026-10-17/Oracle%20London%20cooling%20failure%20-%20CN-764094%20July%202022.md) · tier 1 · report · 2022
- [Сбой Nopaper 11-12 октября: причины, восстановление и меры по защите от повторения](../sources/AI%20infrastructure%20security/2026-10-19/Nopaper%20October%2011-12%20outage%20-%20failed%20capacity%20allocation%20and%20recovery.md) · tier 1 · post
- [Yandex Cloud Platform Component Status: October 2026 incidents 2092 and 2136](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20Cloud%20October%202026%20-%20incident%20history%20and%20failover%20limits.md) · tier 1 · webpage
- [Recommendations for restoring resources to stabilize service operations](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20Cloud%20recovery%20recommendations%20-%20October%2019%20restrictions.md) · tier 1 · webpage
- [Evaluation of the May 2023 Power Outage at the Hines Information Technology Center in Illinois](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Evaluation%20of%20the%20May%202023%20Power%20Outage%20at%20Hines%20Information%20Technology%20Center.md) · tier 1 · report · 2024
- [Annual outage analysis 2025](../sources/AI%20infrastructure%20security/2026-10-17/Annual%20outage%20analysis%202025%20-%20Uptime%20Institute.md) · tier 2 · report · 2025
- [Annual outage analysis 2026](../sources/AI%20infrastructure%20security/2026-10-17/Annual%20outage%20analysis%202026%20-%20Uptime%20Institute.md) · tier 2 · report · 2026
- [Cluster unavailability and degraded cluster operations in AWS me-central...](../sources/AI%20infrastructure%20security/2026-10-17/CockroachDB%20Gulf%20outage%20-%20customer%20remediation%20versus%20power%20restoration.md) · tier 2 · webpage · 2026
- [Connectivity disruption for AWS Bahrain (me-south-1)](../sources/AI%20infrastructure%20security/2026-10-17/Elastic%20Bahrain%20outage%20-%20deployments%20inaccessible%20through%20September%202026.md) · tier 2 · webpage · 2026
- [ChatGPT Web Interface Incident](../sources/AI%20infrastructure%20security/2026-10-17/ChatGPT%20Web%20Interface%20Incident%20-%20OpenAI%20March%202023.md) · tier 3 · webpage · 2023
- [Ukrainian drones hit Russia's top data centre in attack on AI ambitions](../sources/AI%20infrastructure%20security/2026-10-19/Balakovo%20strike%20and%20AI%20hardware%20uncertainty%20-%20Reuters%20October%2014.md) · tier 2 · article · 2026
- [Ukrainian Drones Hit Sberbank Data Center After Yandex Attacks](../sources/AI%20infrastructure%20security/2026-10-19/Balakovo%20strike%20and%20Sberbank%20GigaChat%20outage%20reports%20-%20Moscow%20Times.md) · tier 3 · article · 2026
- [Найден неожиданный виновный в гигантском сбое Рунета. И это не атака БПЛА на «Яндекс»](../sources/AI%20infrastructure%20security/2026-10-19/Curator%20October%208%20network%20failure%20-%20separate%20from%20Sasovo%20outage.md) · tier 3 · article · 2026
- [Минцифры заявило о помощи «Яндексу» после атаки](../sources/AI%20infrastructure%20security/2026-10-19/Ministry%20assistance%20and%20Yandex%20external%20backup%20sites%20-%20RBC%20October%2014.md) · tier 2 · article · 2026
- [Data center in Kyiv, Ukraine, suffers \"critical damage\" and goes offline after Russian bomb attack](../sources/AI%20infrastructure%20security/2026-10-19/Parkovyi%20October%201%20closure%20and%20EU%20backups%20-%20DCD%20report.md) · tier 2 · article · 2026
- [Зампред «Ростелекома» заявил о потребности в «ЦОДе судного дня»](../sources/AI%20infrastructure%20security/2026-10-19/Rostelecom%20backup%20dispersion%20proposal%20-%20Ermakov%20at%20RBC%20Tech.md) · tier 2 · article · 2026
- [“Russia Has Backed Itself into a Corner”](../sources/AI%20infrastructure%20security/2026-10-19/Russia%20Has%20Backed%20Itself%20into%20a%20Corner%20-%20IStories%20October%2012.md) · tier 2 · article · 2026
- [Сбербанк подтвердил атаки на ЦОД](../sources/AI%20infrastructure%20security/2026-10-19/Sberbank%20confirms%20Balakovo%20strike%20-%20Vedyakhin%20statement%20via%20TASS.md) · tier 2 · article · 2026
- [What is happening to our data centers, the iron heart of Yandex](../sources/AI%20infrastructure%20security/2026-10-19/What%20is%20happening%20to%20our%20data%20centers%20-%20Yandex%20October%209%20statement.md) · tier 2 · post · 2026
- [From Banking to Taxis, Ukraine’s Data Center Strikes Disrupt Everyday Life in Russia](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20customer%20access%20still%20incomplete%20on%20October%2019%20-%20Moscow%20Times.md) · tier 2 · article · 2026
- [Восстановление сервисов «Яндекса» сегодня: что уже работает и когда восстановят остальные](../sources/AI%20infrastructure%20security/2026-10-19/Yandex%20service%20restoration%20by%20feature%20-%20RBC%20October%2014-19%20record.md) · tier 2 · article · 2026
