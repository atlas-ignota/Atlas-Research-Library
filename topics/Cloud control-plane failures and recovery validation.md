---
type: topic
title: "Cloud control-plane failures and recovery validation"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-11-06
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cloud control-plane failures and recovery validation

**Scope.** Provider configuration, DNS, gateway and management-path failures; disclosed rollout repairs and tests; customer bypasses and the functions they restored. Separates provider completion claims from independent measurements and usable downstream recovery. [[Shared infrastructure suppliers and fallback capacity]] maps dependencies and reserve assumptions; [[Service restoration and backup readiness after infrastructure failures]] covers wider cyber and physical restoration; [[Model and API withdrawal, migration and service continuity]] distinguishes model-specific access and inference endpoints.

## Overview

- **A redundant backend still needs consistency checks.** Cloudflare's August 2025 Workers KV account reports rollback and cache repairs after rapid read/write tests exposed a read-your-own-write regression. Its separate failover-within-minutes statement describes capability, without a measured outage-restoration interval. [Workers KV 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-27/Redesigning%20Workers%20KV%20for%20increased%20availability%20and%20faster%20performance.md)

- **Cloudflare attributes its November 2025 global failure to a shared configuration path.** Extra ClickHouse rows produced an oversized feature file that propagated and exceeded proxy limits. [Prince 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20November%202025%20bot-management%20failure.md)
- **Microsoft reports that delayed failures defeated an apparently valid fallback.** October 2025 Front Door crashes appeared after roughly five minutes, beyond roughly one-minute stage waits, and contaminated Last Known Good. [Microsoft Azure undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20October%202025%20global%20configuration%20failure.md) Discord’s earlier zonal trial similarly missed the cache-recovery condition needed for its next upgrade step. [Discord 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Discord%20Authentication%20Outage%20-%20Test%20Conditions%20and%20Recovery%20Readiness.md).
- **Repair completion and controlled tests supply different evidence.** Cloudflare reports staged packages and automatic rollback through Snapstone; Microsoft reports a January 2026 faulty-configuration exercise stopping updates in about five seconds without customer impact. Both are provider accounts. [Hartman 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20Code%20Orange%20Fail%20Small%20-%20May%202026%20completion%20report.md) [Tiwari 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20March%202026%20recovery%20tests.md)
- **Customer recovery can require both a reachable management path and usable spare capacity.** StatusGator could not disable its WAF through the failed dashboard; Coinbase reports manually allocating fixed capacity while rerouting and shedding load. [Bartlett 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/StatusGator%202025%20outages%20and%20blocked%20fallback%20control%20paths.md) [Coinbase 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Coinbase%20October%202025%20AWS%20outage%20financial-function%20failures.md)
- **A completed bypass restores a defined function.** Blue Triangle reports moving traffic to Fastly; OpusFlow reports direct ingress to a backup cluster. The latter establishes an edge bypass without establishing a cloud-vendor switch. [Blue Triangle undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Blue%20Triangle%20November%202025%20Fastly%20failover.md) [OpusFlow 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpusFlow%20November%202025%20Cloudflare%20ingress%20bypass.md) LLM Gateway's rollback precedes final recovery; Jepsen separately finds completed workflow labels without worker execution. [LLM Gateway f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/LLM%20Gateway%20Outage%20-%20Rollback%20and%20Persistent%20Database%20State.md); [Conductor f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Orkes%20Conductor%205.3.2%20-%20Recovery%20and%20Completion%20Evidence.md)

## Facts

### Shared configuration paths propagate customer impact

- Cloudflare attributed its November 18, 2025 outage to a ClickHouse permissions change producing an oversized feature file that propagated globally and exceeded proxy limits; this is the provider’s postmortem account. [Prince 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20November%202025%20bot-management%20failure.md)

- Cloudflare attributed its December 5, 2025 failure to globally disabling an internal WAF test tool through a path without gradual rollout, exposing an FL1 Lua bug. [Knecht 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20December%202025%20WAF%20killswitch%20outage.md)

- Cloudflare reported withdrawing about 1,100 of 4,306 BYOIP prefixes in February 2026 after an empty deletion flag selected all prefixes; some withdrawals also lost service bindings. [Tuber 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20February%202026%20BYOIP%20outage%20during%20Code%20Orange.md)

- Cloudflare’s January 2026 route-leak postmortem reports a twenty-five-minute leak and around 12 Gbps peak discarded noncustomer traffic; these are provider impact measurements rather than independent observations. [Herdes 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20January%202026%20Miami%20route%20leak%20and%20automation%20safeguards.md)

- Microsoft’s October 2025 Front Door postmortem says incompatible metadata crashed workers after roughly five minutes, exceeding roughly one-minute rollout waits and contaminating the Last Known Good fallback. [Microsoft Azure undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20October%202025%20global%20configuration%20failure.md)

- OpenAI attributes September 3, 2026 ChatGPT/Codex errors to routing misinterpreting a configuration update, followed by overload as traffic returned. This provider account documents a routing failure and recovery bottleneck rather than a proved shared-provider cause. [OpenAI 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpenAI%20September%202026%20routing%20configuration%20outage.md)

- AWS attributes the February 28, 2017 S3 disruption to an authorized maintainer's incorrect input in an established capacity-removal playbook, which removed too many servers from index and placement subsystems; the report does not identify the human approval procedure. [Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region f1](../sources/AI%20security%20and%20control/2026-10-17/Amazon%20S3%20February%202017%20service%20disruption.md)

### Repair commitments and deployment evidence

- Cloudflare's August 8, 2025 Workers KV redesign account says copying data into its own backend enabled manual failover of all operations within minutes, a capability claim. Rapid tests across a few keys and locations then exposed a read-your-own-write regression; rollback and cache changes reportedly restored that behavior. Active-active operation and reconciliation are operator-reported engineering changes; complete removal of the third-party dependency remained future work, and no independent restoration exercise is supplied. [Workers KV 2025 f1-f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-27/Redesigning%20Workers%20KV%20for%20increased%20availability%20and%20faster%20performance.md)

- Sun and colleagues' Sieve perturbation tests found 46 new bugs across ten Kubernetes controllers, with 35 confirmed and 22 fixed by publication. Of 227 test failures, 219 arose from those bugs and eight were false alarms; the authors describe testing as neither sound nor complete, with workloads and visible state bounding coverage. [Sieve 2022 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/Automatic%20Reliability%20Testing%20for%20Cluster%20Management%20Controllers.md)

- Atlassian's November 28, 2022 follow-up reports 90% of internal tooling improvements complete and a completed tabletop, but still schedules an incident-management simulation and next-quarter multi-site/multi-product technical restoration exercise. Its fourteen-day deletion-suspension control remained upcoming. The update therefore advances remediation status without demonstrating completed hands-on restoration validation. [Atlassian 2022 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Atlassian%20November%202022%20-%20Remediation%20and%20Recovery-Test%20Follow-Through.md)

- Cloudflare’s December 2025 resilience plan says Quicksilver reached 90% of servers within seconds while configuration lacked the graduated release gates used for binaries; this was the provider’s description of its existing rollout architecture. [Knecht 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20Code%20Orange%20Fail%20Small%20-%20December%202025%20plan.md)

- Cloudflare reported Snapstone staged configuration packages, health checks and automatic rollback in May 2026; this is a provider completion claim rather than an independently tested fleet-wide guarantee. [Hartman 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20Code%20Orange%20Fail%20Small%20-%20May%202026%20completion%20report.md)

- Microsoft’s December 2025 Front Door update scheduled isolated Food Taster processing for January 2026 and cross-version validation and fuzzing for February; these were forward repair schedules in the live edition. [Tiwari 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20December%202025%20progress.md)

- Microsoft reported a January 2026 faulty-configuration exercise halted updates in about five seconds without affecting customer traffic; this provider test is distinct from a measured worst-case fleet recovery. [Tiwari 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20March%202026%20recovery%20tests.md)

- An inspected AWS re:Invent slide dates the DynamoDB DNS race fix to October 22, 2025 and deployment across first-to-last regions to October 24–28; narration and complete rollout evidence were not independently checked. [Howard 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AWS%20DynamoDB%20October%202025%20repairs%20-%20reInvent%20DAT453%20slides.md)

- Microsoft’s July 2026 Front Door post says all remaining repair pillars, including tenant isolation and sub-ten-minute recovery, were fully deployed; this is a provider completion claim rather than an independently measured worst case. [Tiwari 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20July%202026%20completion%20and%20isolation%20tests.md)

- Yuan and colleagues retrospectively attribute 92% of 48 catastrophic distributed-system failures to mishandled errors and judge 58% trivial or statement-coverage detectable. These counterfactual coding judgments support recovery-path testing, without measuring outage reductions after an intervention. [Yuan 2014 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Simple%20Testing%20Can%20Prevent%20Most%20Critical%20Failures.md)

### Recovery depends on surviving management paths

- Railway's February 11, 2026 anti-abuse rollout begins at 14:33 UTC, with abnormal shutdowns observed at 14:47. Restart permissions return at 16:31, automated recovery starts at 17:29 and completes at 18:31. Its operator account distinguishes restored authority from recovered workloads and describes dashboard status remaining active after termination; staging/dry runs and proposed repairs do not establish later false-positive performance. [Over 2026 f1-f5; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Incident%20Report%20-%20February%2011%2C%202026.md)

- Microsoft’s July 23, 2026 West US postmortem says automated rollback depended on the same datacenter connectivity that maintenance had disconnected, preventing rollback from restoring that path. [Microsoft Azure undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20July%202026%20West%20US%20maintenance%20failure%20and%20blocked%20rollback.md)

- AWS attributes the October 2025 DynamoDB disruption to a stale DNS Enactor overwriting newer state, followed by cleanup yielding an empty DNS record automation could not repair. [Amazon Web Services undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AWS%20October%202025%20DynamoDB%20failure%20and%20cross-region%20dependencies.md)

- Microsoft’s September 2026 gateway postmortem reports recovery using locally stored last-known-good configurations after about thirty minutes of failed retrieval; redundant gateways had simultaneously needed unavailable shared configuration. [Microsoft Azure undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20September%202026%20gateway%20control-plane%20overload%20and%20cached%20recovery.md)

- StatusGator reports that November 18, 2025 Cloudflare control-panel failure prevented engineers disabling its WAF. This customer retrospective documents loss of the fallback control path alongside the service outage. [Bartlett 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/StatusGator%202025%20outages%20and%20blocked%20fallback%20control%20paths.md)

- Coinbase reports EC2/ENI provisioning, support and vendor failures hindered October 20, 2025 recovery; engineers manually allocated fixed capacity alongside rerouting and load shedding. Routing alone did not supply usable replacement capacity. [Coinbase 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Coinbase%20October%202025%20AWS%20outage%20financial-function%20failures.md)

- Parsec's AWS retrospective reports initial IAM problems blocked login, authentication and failover during October 20, 2025. This operator account shows that a planned regional alternative still depends on surviving access and a migration decision. [Parsec 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Parsec%20October%202025%20AWS%20regional%20failover%20and%20IAM%20constraint.md)

- Langfuse's November 18, 2025 report says dashboard loss blocked DNS/proxy changes; on partial recovery, engineers declined an untested bypass because caching/TLS effects were unknown. An available routing change did not establish safe usable fallback. [Deichmann undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Langfuse%20November%202025%20Cloudflare%20outage%20and%20untested%20bypass.md)

- Google's June 2019 postmortem says lost configuration required redistribution after automation stopped; three VPN regions also needed intervention to leave a fail-safe state. Capacity, full service, VPN recovery and the incident header have distinct endpoints, preventing one pooled recovery time. [Google 2019 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Google%20Cloud%20Networking%20Incident%2019009.md)

- Cloudflare’s November 2023 account says Kafka and ClickHouse existed only in PDX-04 despite dependencies from its high-availability cluster. The operator’s postmortem illustrates hidden shared dependencies, without independently auditing the completed recovery or later architectural repair. [Prince 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Post%20mortem%20on%20the%20Cloudflare%20Control%20Plane%20and%20Analytics%20Outage.md)

- Slack reports its dashboarding and alerting service became unavailable during the January 4, 2021 outage, while consoles, logs and direct metric queries remained. Observation and response tools can share production dependencies; proposed monitoring repairs are not completed validation evidence. [Nolan 2021 f1](../sources/AI%20security%20and%20control/2026-10-16/Slack's%20Outage%20on%20January%204th%202021.md)

- Meta reports power-loss testing exposed orphaned services when shutdown events also stopped their orchestrator. Engineers changed control-plane services to ignore power-related shutdown signals; this June 2026 operator account documents a dependency repair, without an independently measured improvement in customer recovery. [Meta 2026 f2](../sources/AI%20security%20and%20control/2026-10-17/Lights%20Out%20Systems%20On%20-%20Meta%20power-loss%20Storm%20tests%202026.md).

- Discord's November 6, 2023 authentication-outage account says a previous zonal trial gave false confidence because the upgrade procedure did not check restarted nodes' recovered cache-hit rate. Detached disks forced approximately 45 minutes of provisioning/RAID rebuild; disabling typing/read-marker events at 11:05 restored authentication to about half of users. The operator distinguishes incomplete test conditions and partial recovery, without later verified remediation readiness. [Discord 2023 f1-f2; v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Discord%20Authentication%20Outage%20-%20Test%20Conditions%20and%20Recovery%20Readiness.md)

### Independent observation and endpoint limits

- LLM Gateway dates its October 19 dashboard/API outage to 18:24-19:12 UTC, while cached gateway paths could continue. API rollback at 19:01 precedes renewed connection exhaustion, a database restart at 19:07 and healthy services at 19:12; rollback is not the final recovery endpoint. [LLM Gateway f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/LLM%20Gateway%20Outage%20-%20Rollback%20and%20Persistent%20Database%20State.md)

- Jepsen finds Conductor workflows that neither waiting nor node restarts reexecute, using worker records rather than orchestration labels. One tested 5.5.0-rc2 run marks three unexecuted workflows completed; Orkes funded the bounded tests, and later reported 5.5.6 fixes were not tested in this analysis. [Kingsbury f1-f2; Summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Orkes%20Conductor%205.3.2%20-%20Recovery%20and%20Completion%20Evidence.md)

- Wikimedia's May 2026 WDQS postmortem reports more than twenty hours of stale data on six nodes and about half of endpoint requests timing out at peak. Service logs exposed scraper traffic missed by the one-in-128 aggregate sample; outage end at 13:50 UTC, backlog catch-up at 15:30 and removal of limits affecting legitimate traffic at 16:40 on May 11 are separate recovery milestones. [Wikimedia 2026 f1-f5](../sources/AI%20infrastructure%20security/2026-10-20/Wikidata%20Query%20Service%20May%202026%20Outage%20-%20Sampling%20Blind%20Spot%20and%20Recovery.md)
- Quad9 attributes its May 8, 2026 authoritative-DNS failure to a validation-pipeline change meeting inaccurately documented legacy configuration. Zone data returned at 16:31 UTC and full recovery was observed at 16:45; other zones/recursive services continued, and existing encrypted connections could survive failures affecting new name-based connections. [Quad9 2026 f1-f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Quad9%20Incident%20Post-Mortem%20-%202026-05-08%20quad9.net%20authoritative%20nameservers.md)

- ThousandEyes’ February 20, 2026 timeline describes a Cloudflare outage affecting a subset of customers for around one hour forty minutes; its measurement population and recovery endpoint are unspecified. [Cisco ThousandEyes undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/ThousandEyes%20outage%20timeline%20-%20Cloudflare%20February%202026%20observation.md)

- The Register's September 3, 2026 update quotes SpaceXAI attributing an outage to its Memphis compute center and apologizing to compute partners. The original post was inaccessible, leaving facility attribution dependent on secondary reporting. [Claburn 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/September%202026%20AI%20outage%20reporting%20and%20Memphis%20attribution.md)

### Customer bypass and function-specific recovery

- Blue Triangle reports rerouting traffic to Fastly during the November 18, 2025 Cloudflare outage. This customer account documents an actual cross-provider switch, without independently measuring replacement capacity or every service's recovery. [Blue Triangle undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Blue%20Triangle%20November%202025%20Fastly%20failover.md)

- OpusFlow's November 18, 2025 report says generation services moved to a backup cluster with direct ingress bypassing Cloudflare. This documents an edge bypass, without establishing a change of cloud vendor. [OpusFlow 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpusFlow%20November%202025%20Cloudflare%20ingress%20bypass.md)

- Cisco ThousandEyes observed destinations move from Cloudflare's network to other networks and become reachable during November 18, 2025. Reachability after bypass does not independently establish preserved application quality or every customer's recovery. [Cisco ThousandEyes Internet Research Team undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/ThousandEyes%20Cloudflare%20November%202025%20DNS%20failover%20measurements.md)

- CAKE's October 20, 2025 RCA reports reporting UI/APIs still failed through primary-region Redshift; workloads shifted at 08:46 PDT but suffered cold-cache slowdown. The operator distinguishes traffic movement from restored application performance. [Olliver 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CAKE%20October%202025%20regional%20failover%20and%20degraded%20reporting.md)

### Downstream essential functions and distinct recovery endpoints

- Alaska Airlines reported standing up backup infrastructure on October 29, 2025, restoring online booking and check-in while other services awaited Microsoft recovery. The statement supplies no measured switching mechanism or independent replacement-throughput result. [Alaska Airlines 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Alaska%20Airlines%20Azure%20outage%20backup%20booking%20and%20check-in.md)

- The Scottish Parliamentary Corporate Body reports October 29, 2025 Azure disruption prevented a planned voting day: supplier response took 15 minutes, while restoration took hours. Fast supplier acknowledgement did not preserve that day's voting function. [McGill 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Scottish%20Parliament%20Azure%20outage%20stopped%20October%202025%20voting.md)

- NHS Blood and Transplant's October 2025 report attributes disruption of several public-facing systems to the October 29 Azure outage. It identifies neither interrupted blood services nor patient effects or successful failover. [NHS Blood and Transplant 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NHSBT%20October%202025%20Azure%20public-facing%20system%20disruption.md)

- Durham Region Transit suspended scheduled On Demand trips on October 20, 2025 because vendor-cloud problems affected customer and staff booking apps. Regular scheduled buses continued; successful manual On Demand dispatch was not documented. [Durham Region Transit 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Durham%20October%202025%20cloud%20outage%20suspended%20On%20Demand%20trips.md)

- Durham Region Transit announced scheduled On Demand trips would resume October 21, 2025 after its booking-app problem resolved. This next-day restoration announcement is not a completed-trip census or evidence of failover during the outage. [Durham Region Transit 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Durham%20October%202025%20On%20Demand%20service%20resumption.md)

- AdvancedMD's October 20, 2025 history separates EHR login restoration at 11:22 MDT from continuing portal and partner disruptions. These distinct function-specific milestones should not be combined into one healthcare recovery time. [AdvancedMD 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AdvancedMD%20October%202025%20AWS%20outage%20health-function%20recovery.md)

### Provider restoration and downstream service endpoints

- Fastly reports 95% of its network operating normally within 49 minutes during the June 8, 2021 outage; its UTC timeline separately dates the start of bug-fix deployment to 17:25. The network percentage has no specified request or customer denominator, and short-term recovery is not completion of the later permanent-fix rollout. [Fastly 2021 f1-f2; Summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Fastly%20June%202021%20Outage%20-%20Detection%20and%20Recovery%20Endpoints.md)

- Datadog reports that AWS recreated tens of thousands of nodes from 06:00–08:00 UTC during the March 8, 2023 recovery; replacement activity is documented without an exact affected-fleet denominator. [Bernaille 2023 f1](../sources/AI%20security%20and%20control/2026-10-15/2023-03-08%20incident%20-%20A%20deep%20dive%20into%20the%20platform-level%20recovery.md)

- Anthropic’s September 10, 2025 status record runs from a 16:28 UTC API/Console/Claude.ai outage announcement to 17:36 resolution; the 68-minute public chronology is not every request’s measured failure duration. [Anthropic 2025 f1](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20September%2010%202025%20API%20console%20and%20Claude%20outage.md)

- Azure’s July 2024 review distinguishes unavailable new fine-tuned deployments in four regions through July 15 from existing deployed models that could still serve inference; restoration endpoints differed by service operation. [Microsoft Azure undated f2](../sources/AI%20security%20and%20control/2026-10-15/Azure%20OpenAI%20July%202024%20multi-region%20resource%20deletion%20outage.md)

- Bolt’s September 10 status account reported unresponsive projects at 16:35, monitoring Anthropic at 16:46 and locally tested restoration at 17:33; these are downstream operator observations. [Bolt.new 2025 f1](../sources/AI%20security%20and%20control/2026-10-15/Bolt%20September%202025%20Anthropic%20outage%20-%20chat%20projects%20unresponsive.md)

- **Prince (2024).** "15:05 UTC": API/dashboard operation returned automatically seven minutes after 14:58 UTC power loss, not universal restoration (How’d we do?, paragraphs 6–7). Original source; as of 2024-04-08. [Prince 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cloudflare%20Code%20Orange%20tested%20-%20March%202024%20power%20failure.md)

- **Santosh Janardhan (2021).** The account reports primary and "out-of-band" access down, alongside DNS-dependent internal-tool failures; engineers went onsite (paras. 11–13). As of 2026-10-15 reading; original source account. [Santosh Janardhan 2021 c2i1209-24-f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Facebook%20Outage%202021%20-%20Recovery%20Access%20and%20Exercise%20Boundaries.md)

- Fly.io's October 22, 2024 timeline reports snapshot restoration/reseeding complete at 23:30 UTC with P99 lag below 2,000 ms; API and dependent-service recovery follows later. Its postmortem says a tested restore runbook existed but higher-level decision criteria and impact expectations were missing. The estimate that an earlier decision could save four hours is counterfactual, not a measured later improvement. [Fly.io 2024 f1-f2; v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Fly%20Orchestration%20Outage%20-%20Restore%20Decisions%20and%20Dependent%20Recovery.md)

## Views

The source positions and requirements are attributed in Facts; no additional comparative assessment is introduced here.

## Contradictions

- Provider restoration, reachable destinations, restored login, recovered application output and downstream service resumption are different endpoints. The reported intervals and populations cannot be pooled into one recovery rate.
- The September 2026 AI outages overlap in time, but the accessible OpenAI account describes routing failure and the Memphis facility attribution remains secondary reporting. Temporal overlap alone does not establish one shared technical cause. [OpenAI 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpenAI%20September%202026%20routing%20configuration%20outage.md) [Claburn 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/September%202026%20AI%20outage%20reporting%20and%20Memphis%20attribution.md)

## Key numbers

- Microsoft reports roughly five-minute delayed crashes against roughly one-minute rollout waits in October 2025. [Microsoft Azure undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20October%202025%20global%20configuration%20failure.md)
- Cloudflare reports withdrawing about 1,100 of 4,306 BYOIP prefixes in February 2026. [Tuber 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20February%202026%20BYOIP%20outage%20during%20Code%20Orange.md)
- Microsoft reports about five seconds to halt updates in its January 2026 faulty-configuration exercise; this is not a worst-case production recovery bound. [Tiwari 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20March%202026%20recovery%20tests.md)

## Open questions

Related operator dependencies and replacement capacity are organized in [[Shared infrastructure suppliers and fallback capacity]]; model-specific continuity is in [[Model and API withdrawal, migration and service continuity]].

## Gaps

- Independent, version-preserved verification of provider completion claims, including correlated fault injection, missed health-check windows and fleet recovery tails.
- Customer-level measurements joining decision time, surviving credentials/control interfaces, substitute capacity, task quality and backlog clearance.
- Complete root-cause evidence connecting the September 2026 AI-provider outages; accessible secondary facility attribution does not settle the causal relationship.
- Denominators for essential services preserved or lost. An operator naming disrupted public systems is not a census of patient, transit or other downstream effects.

## Sources

- [Azure Front Door: Resiliency Series – Part 3: Tenant isolation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20July%202026%20completion%20and%20isolation%20tests.md) · tier 1 · post · 2026
- [Cloudflare outage on November 18, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20November%202025%20bot-management%20failure.md) · tier 1 · post · 2025
- [Code Orange: Fail Small is complete. The result is a stronger Cloudflare network](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20Code%20Orange%20Fail%20Small%20-%20May%202026%20completion%20report.md) · tier 1 · post · 2026
- [Post Incident Review (PIR) – Azure Front Door – Connectivity issues across multiple regions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20October%202025%20global%20configuration%20failure.md) · tier 1 · report · undated
- [Post Incident Review (PIR) – Azure OpenAI Service – Errors in multiple regions](../sources/AI%20security%20and%20control/2026-10-15/Azure%20OpenAI%20July%202024%20multi-region%20resource%20deletion%20outage.md) · tier 1 · report · undated
- [Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AWS%20October%202025%20DynamoDB%20failure%20and%20cross-region%20dependencies.md) · tier 1 · report · undated
- [Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region](../sources/AI%20security%20and%20control/2026-10-17/Amazon%20S3%20February%202017%20service%20disruption.md) · tier 1 · report · undated
- [Incident Report: February 11, 2026](../sources/AI%20infrastructure%20security/2026-10-20/Incident%20Report%20-%20February%2011%2C%202026.md) · tier 1 · post · 2026
- [Automatic Reliability Testing for Cluster Management Controllers](../sources/AI%20infrastructure%20security/2026-10-20/Automatic%20Reliability%20Testing%20for%20Cluster%20Management%20Controllers.md) · tier 1 · paper · 2022
- [Incidents/2026-05-13 wdqs](../sources/AI%20infrastructure%20security/2026-10-20/Wikidata%20Query%20Service%20May%202026%20Outage%20-%20Sampling%20Blind%20Spot%20and%20Recovery.md) · tier 1 · report
- [25% or 6 to 4: The 11/6/23 Authentication Outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Discord%20Authentication%20Outage%20-%20Test%20Conditions%20and%20Recovery%20Readiness.md) · tier 1 · article · 2023
- [October 22 Orchestration Outage Postmortem](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Fly%20Orchestration%20Outage%20-%20Restore%20Decisions%20and%20Dependent%20Recovery.md) · tier 1 · article · 2024
- [10/20/25 - AWS Outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CAKE%20October%202025%20regional%20failover%20and%20degraded%20reporting.md) · tier 2 · report · 2025
- [2023-03-08 incident: A deep dive into the platform-level recovery](../sources/AI%20security%20and%20control/2026-10-15/2023-03-08%20incident%20-%20A%20deep%20dive%20into%20the%20platform-level%20recovery.md) · tier 2 · post · 2023
- [Alaska Airlines’ statement on Azure network availability issues](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Alaska%20Airlines%20Azure%20outage%20backup%20booking%20and%20check-in.md) · tier 2 · post · 2025
- [AWS Outage Impacting EHR, Patient Portal, eRx & Third-party Vendors](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AdvancedMD%20October%202025%20AWS%20outage%20health-function%20recovery.md) · tier 2 · report · 2025
- [AWS re:Invent 2025 - DynamoDB: Resilience & lessons from the Oct 2025 service disruption (DAT453)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AWS%20DynamoDB%20October%202025%20repairs%20-%20reInvent%20DAT453%20slides.md) · tier 2 · webpage · 2025
- [AWS Service Degradation Affecting Parsec](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Parsec%20October%202025%20AWS%20regional%20failover%20and%20IAM%20constraint.md) · tier 2 · report · 2025
- [Azure Front Door: Implementing lessons learned following October outages](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20December%202025%20progress.md) · tier 2 · post · 2025
- [Azure Front Door: Resiliency Series – Part 2: Faster recovery (RTO)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20Front%20Door%20resilience%20repairs%20-%20March%202026%20recovery%20tests.md) · tier 2 · post · 2026
- [Chief Executive’s Report to the SPCB, March 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Scottish%20Parliament%20Azure%20outage%20stopped%20October%202025%20voting.md) · tier 2 · report · 2026
- [Cloudflare Outage Analysis: November 18, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/ThousandEyes%20Cloudflare%20November%202025%20DNS%20failover%20measurements.md) · tier 2 · report · undated
- [Cloudflare outage on December 5, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20December%202025%20WAF%20killswitch%20outage.md) · tier 2 · post · 2025
- [Cloudflare outage on February 20, 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20February%202026%20BYOIP%20outage%20during%20Code%20Orange.md) · tier 2 · post · 2026
- [Code Orange: Fail Small — our resilience plan following recent incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20Code%20Orange%20Fail%20Small%20-%20December%202025%20plan.md) · tier 2 · post · 2025
- [Elevated errors across ChatGPT and Codex](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpenAI%20September%202026%20routing%20configuration%20outage.md) · tier 2 · report · 2026
- [Google Cloud Networking Incident #19009](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Google%20Cloud%20Networking%20Incident%2019009.md) · tier 2 · report · 2019
- [Incident Report for Nov 18, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Langfuse%20November%202025%20Cloudflare%20outage%20and%20untested%20bypass.md) · tier 2 · post · undated
- [Lights Out, Systems On: Validating Instant Power Loss Readiness](../sources/AI%20security%20and%20control/2026-10-17/Lights%20Out%20Systems%20On%20-%20Meta%20power-loss%20Storm%20tests%202026.md) · tier 2 · post · 2026
- [Major data center power failure (again): Cloudflare Code Orange tested](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cloudflare%20Code%20Orange%20tested%20-%20March%202024%20power%20failure.md) · tier 2 · post · 2024
- [More details about the October 4 outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Facebook%20Outage%202021%20-%20Recovery%20Access%20and%20Exercise%20Boundaries.md) · tier 2 · post · 2021
- [Post Incident Review (PIR) – Network Connectivity – Gateway service degradation in multiple regions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20September%202026%20gateway%20control-plane%20overload%20and%20cached%20recovery.md) · tier 2 · report · undated
- [Post Incident Review (PIR) – Network connectivity – Issues accessing resources in West US](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Azure%20July%202026%20West%20US%20maintenance%20failure%20and%20blocked%20rollback.md) · tier 2 · report · undated
- [Retrospective: 10/20/25 AWS Outage - Impact and Coinbase Next Steps](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Coinbase%20October%202025%20AWS%20outage%20financial-function%20failures.md) · tier 2 · post · 2025
- [Root Cause Analysis - Cloudflare Outage - November 18, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Blue%20Triangle%20November%202025%20Fastly%20failover.md) · tier 2 · report · undated
- [Route leak incident on January 22, 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloudflare%20January%202026%20Miami%20route%20leak%20and%20automation%20safeguards.md) · tier 2 · post · 2026
- [Service Incident Report: November 18, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpusFlow%20November%202025%20Cloudflare%20ingress%20bypass.md) · tier 2 · report · 2025
- [Towards a more resilient StatusGator](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/StatusGator%202025%20outages%20and%20blocked%20fallback%20control%20paths.md) · tier 2 · post · 2025
- [An update on the April 2022 outage post-incident review](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Atlassian%20November%202022%20-%20Remediation%20and%20Recovery-Test%20Follow-Through.md) · tier 2 · post · 2022
- [Summary of June 8 outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Fastly%20June%202021%20Outage%20-%20Detection%20and%20Recovery%20Endpoints.md) · tier 2 · post · 2021
- [Quad9 Incident Post-Mortem: 2026-05-08 quad9.net authoritative nameservers disruption](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Quad9%20Incident%20Post-Mortem%20-%202026-05-08%20quad9.net%20authoritative%20nameservers.md) · tier 2 · report · 2026
- [Redesigning Workers KV for increased availability and faster performance](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-27/Redesigning%20Workers%20KV%20for%20increased%20availability%20and%20faster%20performance.md) · tier 2 · post · 2025
- [Incident Report: LLM Gateway Outage on October 19, 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/LLM%20Gateway%20Outage%20-%20Rollback%20and%20Persistent%20Database%20State.md) · tier 2 · webpage · 2026
- [Orkes Conductor5.3.2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Orkes%20Conductor%205.3.2%20-%20Recovery%20and%20Completion%20Evidence.md) · tier 2 · webpage · 2026
- [API, Claude.ai, and Console services impacted](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20September%2010%202025%20API%20console%20and%20Claude%20outage.md) · tier 3 · report · 2025
- [Bolt projects are not responding to chat messages](../sources/AI%20security%20and%20control/2026-10-15/Bolt%20September%202025%20Anthropic%20outage%20-%20chat%20projects%20unresponsive.md) · tier 3 · report · 2025
- [Durham Region Transit to resume On Demand service on Tuesday, October 21 after temporary outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Durham%20October%202025%20On%20Demand%20service%20resumption.md) · tier 3 · post · 2025
- [Durham Region Transit’s On Demand services temporarily disrupted due to service outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Durham%20October%202025%20cloud%20outage%20suspended%20On%20Demand%20trips.md) · tier 3 · post · 2025
- [Internet Outages Timeline](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/ThousandEyes%20outage%20timeline%20-%20Cloudflare%20February%202026%20observation.md) · tier 3 · webpage · undated
- [NHSBT Executive Team & Board Performance & Risk Report, October 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NHSBT%20October%202025%20Azure%20public-facing%20system%20disruption.md) · tier 3 · report · 2025
- [Post mortem on the Cloudflare Control Plane and Analytics Outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Post%20mortem%20on%20the%20Cloudflare%20Control%20Plane%20and%20Analytics%20Outage.md) · tier 3 · post · 2023
- [Simple Testing Can Prevent Most Critical Failures: An Analysis of Production Failures in Distributed Data-Intensive Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Simple%20Testing%20Can%20Prevent%20Most%20Critical%20Failures.md) · tier 3 · paper · 2014
- [Slack’s Outage on January 4th 2021](../sources/AI%20security%20and%20control/2026-10-16/Slack's%20Outage%20on%20January%204th%202021.md) · tier 3 · post · 2021
- [True AI-pocalypse as ChatGPT, Claude, and Grok all go down at once](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/September%202026%20AI%20outage%20reporting%20and%20Memphis%20attribution.md) · tier 3 · article · 2026
