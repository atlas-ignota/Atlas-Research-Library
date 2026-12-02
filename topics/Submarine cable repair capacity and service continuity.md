---
type: topic
title: "Submarine cable repair capacity and service continuity"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Submarine cable repair capacity and service continuity

**Scope.** Telecom and power subsea-cable repair fleets, spares, mobilization, transit, permits/weather, testing, partial-core recovery, service and restored redundancy. Neighbors: [[Physical infrastructure sabotage and remote coordination]], [[Service restoration and backup readiness after infrastructure failures]], [[Electricity restoration after physical attacks]] and [[Shared infrastructure suppliers and fallback capacity]].

**Read this first.** This topic organizes source notes, mainly operator reports with some secondary accounts and an industry-sponsored fleet study. Fault detection, port/site arrival, physical repair, testing, customer service and redundancy are distinct endpoints. The evidence does not estimate repair queues under simultaneous deliberate faults.

## Overview

- **Operator records identify mobilization, transit, permits and weather as separate constraints.** Cinia and LVRTC supply dated incident diaries rather than one undifferentiated repair-time number ([Cinia f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20ship%20departure%20and%20arrival%20-%20Cinia%20November%202024.md); [LVRTC f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LVRTC%20Gotland%20cable%20-%20repair%20diary%20January-February%202025.md)).
- **Spares and vessel adaptation can accelerate preparation, according to operators.** Elering says adapting a general-purpose vessel avoided waiting until year-end for a dedicated ship; this is its counterfactual assessment ([Elering f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EstLink%202%20vessel%20substitution%20and%20repair%20preparation%20-%20Elering%20April%202025.md)).
- **Traffic can remain available while redundancy or physical repair is incomplete.** Elisa reports continuity through redundancy; Taiwan records distinguish normal traffic on one cable, dual-cable transmission and remaining core repairs ([Elisa f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Elisa%20Gulf%20of%20Finland%20cable%20repair%20-%20October%202023.md); [Chunghwa f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20dual-cable%20service%20restored%20-%20Chunghwa%20March%2014%202025.md); [MODA f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20cable%20repair%20scope%20corrections%20-%20MODA%20June%202025%20minutes.md)).
- **Fleet counts and advertised call-out targets do not measure immediately free repair capacity.** A 62-vessel headline has a 61-vessel functional breakdown; Global Marine's 24-hour target excludes transit/restoration ([Fleet f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Future%20of%20Submarine%20Cable%20Maintenance%20-%20TeleGeography%202025.md); [Global Marine f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Global%20Marine%20standby%20mobilization%20and%20maintenance%20zones.md)).

## Facts

### Repair clocks and prerequisites

- Reuters quotes Arelion's spokesperson saying the Sweden–Lithuania link had resumed full-capacity traffic by November 28, 2024; this is an operator interview, not a ship log ([Reuters f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/BCS%20East-West%20service%20restored%20-%20Reuters%20November%202024.md)).
- Cinia dates its November 2024 detection to November 18 at 04:04, departure from Calais to November 21 at 21:00 Finnish time and site arrival/start to early November 25 ([Cinia mobilization f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20ship%20departure%20and%20arrival%20-%20Cinia%20November%202024.md)).
- Cinia records that separate repair completed at 21:00 Finnish time November 28, with Cable Vigilance and equipment from outside the Baltic ([Cinia November completion f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20restoration%20-%20Cinia%20November%202024.md)).
- Cinia detects the December fault at 18:44 December 25, 2024, with departure December 29 and site arrival January 3. January 10 was then a forecast; the detection timezone is unspecified ([Cinia December fault f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20December%20cut%20-%20Cinia%20vessel%20timeline%20January%202025.md)).
- Cinia records actual completion at 13:37 Finnish time January 6, 2025 and specialized equipment brought from outside the Baltic ([Cinia January completion f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20restoration%20-%20Cinia%20January%202025.md)).
- Elering's April 2025 plan identifies February–April preparations and previously delivered spare cable/joints, estimates EUR50–60m total cost and attributes acceleration to a general-purpose vessel adaptation ([Elering plan f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EstLink%202%20vessel%20substitution%20and%20repair%20preparation%20-%20Elering%20April%202025.md)).
- Its June 18 bulletin describes Deep Cygnus, about one kilometre of replacement cable, two repair joints and installation/load testing. June 20 availability remained a forecast in that bulletin ([Elering repair f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EstLink%202%20repair%20complete%20and%20testing%20-%20Elering%20June%202025.md)).
- LVRTC's diary describes a February 1 permit/weather wait, over 24 hours of unsuccessful retrieval, another weather retreat and full service restoration by February 28 while seabed lowering continued ([LVRTC f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LVRTC%20Gotland%20cable%20-%20repair%20diary%20January-February%202025.md)).
- Matsu Daily reports approximate vessel arrival around March 24, 2023 and partial improvement March 29; neither establishes completed-cable repair ([Matsu Daily f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20Cable%20Retriever%20arrival%20-%20Matsu%20Daily%20March%202023.md)).
- Chunghwa dates Matsu No.3 completion to 03:20 March 2, 2025, with traffic switched back from microwave ([Chunghwa No.3 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20No%203%20restored%20-%20Chunghwa%20March%202%202025.md)).
- CNA relays cuts on February 2 and 8, 2023 and one cable restored at 16:50 March 31; the other still awaited repair ([CNA f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20normal%20service%20returns%20after%20one%20cable%20repair%20-%20CNA%20March%202023.md)).
- Chunghwa records Taiwan–Penghu No.3 completion at 03:07 May 11, 2025 and restored dual-cable operation ([Chunghwa Penghu f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Penghu%20No%203%20restored%20-%20Chunghwa%20May%202025.md)).

### Traffic continuity and restoration of redundancy

- Yle relays Elisa's January 6, 2025 statement that two Christmas-damaged cables worked again and supplementary systems prevented customer problems ([Yle f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Elisa%20December%20cables%20restored%20by%20January%206%20-%20Svenska%20Yle%202025.md)).
- Elisa's October 24, 2023 release reports restoration following October 7–8 damage, weather effects on timing and no service impact because of redundancy. The source note used indexed release text after live retrieval returned a shell ([Elisa f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Elisa%20Gulf%20of%20Finland%20cable%20repair%20-%20October%202023.md)).
- Chunghwa's March 14, 2025 release describes No.2's February 16 full break, a vessel proceeding there after No.3 and morning repair restoring dual-cable transmission, with full-bandwidth microwave backup ([Chunghwa No.2 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20dual-cable%20service%20restored%20-%20Chunghwa%20March%2014%202025.md)).
- MODA's February 17 release separates No.3's January 15 full break, No.2's February 16 full break and February 2 port arrival. Its claimed microwave capacity is 12.6 Gbps against 9.5 Gbps normal peak demand ([MODA February f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20No%202%20full%20break%20and%20ship%20sequencing%20-%20MODA%20February%202025.md)).
- Chunghwa's January 23 release records a No.2 fault at 05:34 and partial-core service at 11:40 January 22; separately it reports TPE S3S damage January 3 and repair January 20 ([Chunghwa January f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20partial%20cores%20and%20TPE%20restoration%20-%20Chunghwa%20January%202025.md)).
- Chunghwa's February 16, 2023 release forecasts April 20 as earliest repair-ship arrival and plans microwave expansion from 2.2 to 3.8 Gbps, acknowledging slow service under limited bandwidth ([Chunghwa 2023 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20repair-ship%20wait%20and%20microwave%20capacity%20-%20Chunghwa%20February%202023.md)).
- MODA's June 13, 2025 minutes date No.3 full restoration to March 2, No.2 partial-core service to March 14 with remaining work forecast late June, and Penghu restoration to May 11. They give March 20 for complete TPE repair, differing from the earlier Chunghwa record ([MODA minutes f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20cable%20repair%20scope%20corrections%20-%20MODA%20June%202025%20minutes.md)).

### Fleet availability and maintenance arrangements

- The SubOptic-sponsored study inventories 62 active telecom installation/maintenance vessels, while its 26/19/16 functional groups sum to 61. A 60% utilization cap is a modeling assumption rather than measured spare availability ([Fleet study f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Future%20of%20Submarine%20Cable%20Maintenance%20-%20TeleGeography%202025.md)).
- Global Marine advertises 24-hour call-out mobilization in two maintenance arrangements and separately tracks transit speed. The commercial targets are not observed fault-to-restoration times ([Global Marine f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Global%20Marine%20standby%20mobilization%20and%20maintenance%20zones.md)).
- The Reporter quotes Chunghwa's maintenance-zone access to six ships, without establishing six Taiwan-dedicated vessels. Its interview gives four months and 23 days for No.2's 2023 repair without exact endpoint clocks; some explanations use unnamed sources ([The Reporter f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20repair%20queues%20and%20access%20constraints%20-%20The%20Reporter%20February%202025.md)).

## Views

- Elering attributes the faster planned schedule to vessel adaptation and delivered spares; the avoided year-end delay is its assessment, not a tested alternative timeline ([Elering f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EstLink%202%20vessel%20substitution%20and%20repair%20preparation%20-%20Elering%20April%202025.md)).
- Chunghwa describes a single repaired cable as sufficient for normal traffic while the second repair restores redundancy; microwave capacity statements are operator assurances rather than independently measured usable throughput ([CNA f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20normal%20service%20returns%20after%20one%20cable%20repair%20-%20CNA%20March%202023.md); [Chunghwa f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20dual-cable%20service%20restored%20-%20Chunghwa%20March%2014%202025.md)).

## Contradictions

- Chunghwa gives January 20, 2025 for TPE S3S repair; MODA gives March 20 for complete TPE repair. The notes do not resolve whether editions, sections or endpoints differ ([Chunghwa f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20partial%20cores%20and%20TPE%20restoration%20-%20Chunghwa%20January%202025.md); [MODA f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20cable%20repair%20scope%20corrections%20-%20MODA%20June%202025%20minutes.md)).
- March 14 dual-cable transmission does not establish every core repaired: later minutes say partial cores restored then, with remaining work still forecast ([Chunghwa f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20dual-cable%20service%20restored%20-%20Chunghwa%20March%2014%202025.md); [MODA f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20cable%20repair%20scope%20corrections%20-%20MODA%20June%202025%20minutes.md)).
- The fleet study's headline 62 versus functional total 61 remains unreconciled ([Fleet f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Future%20of%20Submarine%20Cable%20Maintenance%20-%20TeleGeography%202025.md)).

## Key numbers

- Fleet headline 62, functional sum 61; 60% utilization cap is assumed ([Fleet f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Future%20of%20Submarine%20Cable%20Maintenance%20-%20TeleGeography%202025.md)).
- MODA's February 2025 microwave claim: 12.6 Gbps capacity against 9.5 Gbps peak demand; a different episode's 2023 expansion plan was 2.2 to 3.8 Gbps ([MODA f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20No%202%20full%20break%20and%20ship%20sequencing%20-%20MODA%20February%202025.md); [Chunghwa 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20repair-ship%20wait%20and%20microwave%20capacity%20-%20Chunghwa%20February%202023.md)).

## Open questions

Neighboring service-restoration and supplier topics retain wider infrastructure-recovery questions; this intake creates no shared Q-note.

## Gaps

Repair contracts/priorities, contemporaneous vessel positions, spare compatibility, staffing, actual surviving throughput and queues under simultaneous faults remain missing. Several operator timelines do supply actual repair/service endpoints.

## Sources

- [One of two damaged Baltic Sea cables back online, operator says](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/BCS%20East-West%20service%20restored%20-%20Reuters%20November%202024.md) · tier 3 · article · 2024
- [Fault Detected in Cinia C-Lion1 Submarine Cable](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20December%20cut%20-%20Cinia%20vessel%20timeline%20January%202025.md) · tier 2 · webpage · 2024
- [C-Lion1-merikaapeli on korjattu ja jälleen toiminnassa](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20restoration%20-%20Cinia%20January%202025.md) · tier 3 · webpage · 2025
- [Cinian C-Lion1-merikaapeli on korjattu ja jälleen toiminnassa](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20restoration%20-%20Cinia%20November%202024.md) · tier 2 · webpage · 2024
- [Vikatilanne Suomen ja Saksan välisessä C-Lion1-merikaapelissa](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/C-Lion1%20ship%20departure%20and%20arrival%20-%20Cinia%20November%202024.md) · tier 3 · webpage · 2024
- [Elisas sjökablar som skadades under julen har nu reparerats](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Elisa%20December%20cables%20restored%20by%20January%206%20-%20Svenska%20Yle%202025.md) · tier 3 · article · 2025
- [Fault in submarine cable used by Elisa in Gulf of Finland repaired](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Elisa%20Gulf%20of%20Finland%20cable%20repair%20-%20October%202023.md) · tier 3 · webpage · 2023
- [Smooth repair work brings EstLink 2 connection back to market already on Friday](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EstLink%202%20repair%20complete%20and%20testing%20-%20Elering%20June%202025.md) · tier 2 · webpage · 2025
- [Repair Works on the Estonia–Finland Power Link EstLink 2 to Begin in May](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EstLink%202%20vessel%20substitution%20and%20repair%20preparation%20-%20Elering%20April%202025.md) · tier 2 · webpage · 2025
- [The Future of Submarine Cable Maintenance: Trends, Challenges, and Strategies](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Future%20of%20Submarine%20Cable%20Maintenance%20-%20TeleGeography%202025.md) · tier 2 · report · 2025
- [Subsea Cable Maintenance](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Global%20Marine%20standby%20mobilization%20and%20maintenance%20zones.md) · tier 3 · webpage
- [Submarine Fiber Optic Cable Repair Work (updated 28.02. at 10.25)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LVRTC%20Gotland%20cable%20-%20repair%20diary%20January-February%202025.md) · tier 2 · webpage · 2025
- [台馬第三海纜修復有進展　近日通訊可望大幅提升](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20Cable%20Retriever%20arrival%20-%20Matsu%20Daily%20March%202023.md) · tier 3 · article · 2023
- [中華電信完成台馬第二海纜修復 台馬通信恢復雙海纜傳送，微波全頻寬備援](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20dual-cable%20service%20restored%20-%20Chunghwa%20March%2014%202025.md) · tier 2 · webpage · 2025
- [臺馬二號海纜全斷 數發部啟動微波備援並加速修復作業](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20No%202%20full%20break%20and%20ship%20sequencing%20-%20MODA%20February%202025.md) · tier 2 · webpage · 2025
- [台馬第三海纜修復說明](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20No%203%20restored%20-%20Chunghwa%20March%202%202025.md) · tier 3 · webpage · 2025
- [台馬海纜提前修復一條 中華電信：台馬通信恢復正常](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20normal%20service%20returns%20after%20one%20cable%20repair%20-%20CNA%20March%202023.md) · tier 2 · article · 2023
- [中華電信積極作為，台馬第二海纜及TPE國際海纜恢復提供服務!](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20partial%20cores%20and%20TPE%20restoration%20-%20Chunghwa%20January%202025.md) · tier 2 · webpage · 2025
- [中華電信積極爭取國際海纜船提前抵台搶修台馬海纜 同步緊急擴增微波備援系統中](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Matsu%20repair-ship%20wait%20and%20microwave%20capacity%20-%20Chunghwa%20February%202023.md) · tier 2 · webpage · 2023
- [台澎第三海纜修復說明](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Penghu%20No%203%20restored%20-%20Chunghwa%20May%202025.md) · tier 3 · webpage · 2025
- [數位發展部 第13次主管會議紀錄](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20cable%20repair%20scope%20corrections%20-%20MODA%20June%202025%20minutes.md) · tier 2 · report · 2025
- [海底電纜斷裂危機下，台灣維繫「數位生命線」的應變挑戰](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Taiwan%20repair%20queues%20and%20access%20constraints%20-%20The%20Reporter%20February%202025.md) · tier 2 · article · 2025
