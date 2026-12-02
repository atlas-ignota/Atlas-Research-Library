---
type: topic
title: "Rapid software dependency assessment and incident scoping"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Rapid software dependency assessment and incident scoping

**Scope.** SBOM validation, product and exposed-host inventories, discovery clocks and incident scoping, with supplier patching and victim/data notification distinguished. Neighbours include [[Infrastructure attribution, contacts and physical dependencies]], [[Shared-provider compromise and cascading service failure]] and [[Cyber Safety Review Board investigations]].

## Overview

- **Cisco’s Arkin describes reaching a qualified code-location assessment within about 72 hours after Log4Shell information arrived.** [United States Senate Committee on Homeland Security and Governmental Affairs et al. 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Responding%20to%20and%20Learning%20from%20the%20Log4Shell%20Vulnerability%20-%20Senate%20hearing%202022.md)
- **Artifact checks and tool-version comparisons supply bounded evidence of SBOM omissions; runtime snapshots measure a different inventory.** JBomAudit checks Java declarations against JARs, Wang and colleagues compare SBOM tool versions, and MEM-SBOM inventories resident Python modules. Their reference populations do not establish complete deployed inventories. [JBomAudit f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/JBomAudit%20-%20Declared%20Dependencies%20and%20Artifact%20Cross-Checks.md); [SBOM adherence study f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/SAP%20SBOM%20Study%20-%20Longitudinal%20Drift%20and%20Ground-Truth%20Boundaries.md); [MEM-SBOM f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/MEM-SBOM%20-%20Runtime%20Residency%20and%20Inventory%20Boundaries.md).
- **Censys warns that exposed MOVEit hosts could not be assigned exact software versions from its scans.** [Censys 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/MOVEit%20Transfer%20Vulnerability%20-%20Censys%202023.md)
- **Qualys’ reported 17-day remediation clock starts after detection, leaving time to discover every instance unresolved.** [Revankar 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Qualys%20Study%20Reveals%20How%20Enterprises%20Responded%20to%20Log4Shell.md)

- **Direct-account scope can hide much larger connected exposure.** 23andMe’s account distinguishes about 14,000 compromised accounts from millions of connected profiles. [23andMe Blog Team 2023 f2](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20disclosure%20updates%20-%20Direct%20accounts%20and%20connected-profile%20exposure.md)

- **Early mitigation and final platform closure have different clocks.** Unit 42 records AWS initial hotpatch fixes, reported bypasses and later public fixes as separate events. [Avrahami 2022 f2](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Log4Shell%20hotpatch%20vulnerabilities%20-%20Researcher%20findings%20and%20delayed%20final%20fixes.md)

## Facts

### Producer scoping and release clocks

- **United States Senate Committee on Homeland Security and Governmental Affairs et al. (2022-02-08).** Arkin dates initial information to December 9 and says Cisco understood relevant code locations by that weekend: "within about 72 hours we had a good sense" (p. 15). As of 2022-02-08; original participant testimony, about Cisco-maintained code/products, including upstream components. This is a qualified assessment, not a measured zero-miss inventory. [United States Senate Committee on Homeland Security and Governmental Affairs et al. 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Responding%20to%20and%20Learning%20from%20the%20Log4Shell%20Vulnerability%20-%20Senate%20hearing%202022.md)

- PyTorch scopes its dependency-confusion exposure to Linux nightly installs on December 25–30, 2022; execution required importing the malicious dependency, which was not default behavior. [PyTorch Foundation 2022 f1](../sources/AI%20infrastructure%20security/2026-10-15/PyTorch-nightly%20torchtriton%20dependency%20compromise%20-%20December%202022.md)

- AWS’s April 19, 2022 advisory describes hotpatch 1.1-16 inheriting its target Java process’s Linux capabilities and cgroups; vendor fix publication does not demonstrate installation across customer hosts. [Amazon Web Services 2022 f1](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Linux%20ALAS2-2022-1773%20-%20Hotpatch%20security%20correction%20April%202022.md)

- AWS’s retained hotpatch announcement says JDK packages on Amazon Linux 1/2 automatically installed the hotpatch from December 17, 2021; package dependency policy does not prove every running instance was updated then. [Amazon Web Services 2021 f1](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Linux%20Log4j%20hotpatch%20-%20Default%20JDK%20dependency%2C%20opt-out%20and%20performance%20faults.md)

- Unit 42’s AWS hotpatch chronology separates initial notification on December 21, 2021, initial fixes on December 23 and bypass reporting on December 27 from April 19, 2022 AWS fixes/public disclosure; that date does not establish closure for every platform. [Avrahami 2022 f2](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Log4Shell%20hotpatch%20vulnerabilities%20-%20Researcher%20findings%20and%20delayed%20final%20fixes.md)

### Inventory validation and completeness

- Xiao and colleagues' JBomAudit collected 47,042 Maven Central SBOMs, paired 25,882 with JAR artifacts and flagged 7,907 as missing direct dependencies. On 30 expert-annotated Java projects, missing-dependency detection averaged 91.74% precision and 92.30% recall. These author-run artifact checks do not measure runtime execution or estate-wide completeness. [JBomAudit f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/JBomAudit%20-%20Declared%20Dependencies%20and%20Artifact%20Cross-Checks.md).
- Ali, Case and Ahmed evaluated MEM-SBOM on 51 applications in isolated Ubuntu VMs, taking snapshots after initialization and at steady execution. Their installed reference uses pip freeze; their runtime reference uses sys.modules in benign deployments with shared filtering/grouping. Loaded modules in a snapshot do not constitute a continuous execution history or a hostile-interpreter ground truth. [MEM-SBOM f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/MEM-SBOM%20-%20Runtime%20Residency%20and%20Inventory%20Boundaries.md).
- Wang and colleagues compared six SBOM tools' October 2024 and October 2025 versions on the same 3,287 C/C++, Java and Python repositories. Their accuracy reference is a separate 100-repository Python subset under 10 MB, containing 660 dependent packages checked by two authors. Broad cross-tool consistency and standards compliance therefore have a narrower accuracy denominator. [SBOM adherence study f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/SAP%20SBOM%20Study%20-%20Longitudinal%20Drift%20and%20Ground-Truth%20Boundaries.md).

- **Xia et al. (2023-01-13).** 13 interviewees raised inadequate validation; finding says "SBOM data validation is generally neglected" (§IV-A). As of v3; original qualitative analysis, not a measured SBOM error rate. [Xia et al. 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/An%20Empirical%20Study%20on%20Software%20Bill%20of%20Materials%20-%20Xia%20et%20al%202023.md)

- **Bergquist (2025-08-19).** The article attributes to Bressers a customer's Log4j search completing "in five minutes" (The CUPS Case Study). As of 2025-08-19; primary record of the vendor's assertion, not independent verification of the customer's complete environment. [Bergquist 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Minutes%20vs%20Months%20-%20The%20SBOM%20Advantage%20in%20Zero-Day%20Response.md)

- The SBOM study’s manual analysis uses the union of Grype and Trivy alerts: nine confirmed among 113 alerts, or the same nine among 42 after filtering. This is not complete estate discovery or an independent vulnerability census. [A Reality Check on SBOM-based Vulnerability Management: An Empirical Study and A Path Forward c2imp20261015-25-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/A%20Reality%20Check%20on%20SBOM-based%20Vulnerability%20Management%20An%20Empirical%20Study%20and%20A%20Path%20Forward.md).

### Exposed hosts and unresolved versions

- **Censys (2023-06-02).** Censys cautions: "the exact version of the software cannot be determined with scans" (main analysis). As of 2023-06-02; original measurement limitation. These are not counts of confirmed unpatched or compromised installations. [Censys 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/MOVEit%20Transfer%20Vulnerability%20-%20Censys%202023.md)

### Detection and remediation clocks

- **Revankar (2025-03-27).** Mean remediation after detection was "17 days"; remotely exploitable systems averaged 12 days (Remediation Trends). As of early 2022; original telemetry, not time to find every instance. [Revankar 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Qualys%20Study%20Reveals%20How%20Enterprises%20Responded%20to%20Log4Shell.md)

### Victim scoping and containment chronology

- **Nova Scotia Department of Cyber Security and Digital Solutions (2024-05-29).** A staff member recognized the vulnerability June 1; patching and service restoration occurred that day. CCCS requested further investigation June 2 and the province took the system offline again: "a new major incident was declared" (p. 2). As of May 2024; original operator chronology, not a claim that the June 1 containment assessment was complete. [Nova Scotia Department of Cyber Security and Digital Solutions 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Cyber%20Security%20Attack%20on%20Nova%20Scotia's%20MOVEit%20System.md)

- 23andMe’s December 5, 2023 account says about 14,000 directly compromised accounts exposed about 5.5 million DNA Relatives and 1.4 million Family Tree profiles; the direct-account denominator does not describe all linked exposure. [23andMe Blog Team 2023 f2](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20disclosure%20updates%20-%20Direct%20accounts%20and%20connected-profile%20exposure.md)

- ICO’s 2025 findings describe further scope work after 23andMe’s December investigation-completion claim, following January information about ungenotyped sharing accounts; the regulator says how that information emerged was not confirmed. [Information Commissioner's Office 2025 f2](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20ICO%20findings%20-%20Scope%20estimates%20logs%20and%20independent%20challenge.md)

- 23andMe’s December 1 SEC amendment reports 0.1% directly accessed accounts plus health-related information for a subset and files about other users; it gives no total linked-profile count. [23andMe Holding Co. 2023 f2](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20SEC%20breach%20disclosure%20-%20October%20filing%20and%20December%20amendment.md)

### Incident scoping and retained evidence

- GAO reports six of 23 civilian agencies lacked telemetry sufficient to reconstruct SolarWinds activity; this measures scoping limitations, not inventory-completion duration. [Cybersecurity: Federal Response to SolarWinds and Microsoft Exchange Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cybersecurity%20Federal%20Response%20to%20SolarWinds%20and%20Microsoft%20Exchange%20Incidents.md).

- ISC2’s Log4j poll covered 269 professionals and disclaims representativeness; its remediation-duration responses cannot supply a population discovery-time estimate. [ISC2 Poll Exposes Hidden Toll of Log4j on Cybersecurity Readiness f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ISC2%20Poll%20Exposes%20Hidden%20Toll%20of%20Log4j%20on%20Cybersecurity%20Readiness.md).

- Saskatchewan’s MOVEit oversight report still could not establish the exact affected-person count despite about 168,000 letters; notification and complete impact accounting remain separate endpoints. [Investigation Report IR25-01: MOVEit File Transfer System Privacy Breach f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/MOVEit%20File%20Transfer%20System%20Privacy%20Breach%20-%20Nova%20Scotia%20IR25-01.md).

### Final scope can shrink from an earlier potential-exposure population

- Okta’s April 2022 final account reports that its commissioned investigation found 25 consecutive minutes of attacker control and access to two active customer tenants. This supersedes a broader potential-exposure set, but remains the provider’s account of a forensic report rather than independently published underlying findings. [Okta final investigation f1](../sources/AI%20security%20and%20control/2026-10-15/Okta%20January%202022%20final%20investigation%20-%20Narrowing%20from%20366%20to%20two%20tenants.md)

### Initial incident accounts can revise both access and affected scope

- Okta’s March 22, 2022 statement initially described an unsuccessful attempt despite acknowledged contractor-device access, then estimated that approximately 2.5% of customers potentially had data viewed or acted upon. This was a revised potential-exposure estimate, rather than a count of confirmed tenant takeovers. [Okta initial statement f2](../sources/AI%20security%20and%20control/2026-10-15/Okta%20LAPSUS%20statement%20-%20Same-day%20scope%20expansion%20in%20March%202022.md)

### External evidence can expand a supplier-defined incident boundary

- GTIG’s August 28, 2025 update expanded the Salesloft Drift compromise beyond its Salesforce integration after confirming Drift Email token compromise and access to some connected Workspace accounts. These original platform findings distinguish confirmed additional exposure from the broader precautionary recommendation to treat every connected token as compromised. [GTIG Drift scope update f1](../sources/AI%20security%20and%20control/2026-10-15/Salesloft%20Drift%20-%20GTIG%20evidence%20overturns%20Salesforce-only%20scope.md)

### Continuing provider notices can broaden earlier product exclusions

- Salesloft’s continuing notices initially excluded Drift customers without its Salesforce integration, then broadened instructions to customer-managed API-key replacement and investigation findings involving GitHub and AWS access. The portal’s later metadata migration dates are not incident dates, and precautionary integration-wide scope does not prove exploitation of every connection. [Salesloft Drift notices f2](../sources/AI%20security%20and%20control/2026-10-15/Salesloft%20Drift%20-%20Successive%20security%20notices%20and%20expanded%20integration%20scope.md)

### Later quantification need not overturn an earlier access-boundary claim

- Snowflake’s preserved CISO crosspost initially referred to a limited customer set while distinguishing an accessed former employee demo account from a platform breach. Its June 10 update linked Mandiant’s broader campaign findings; this continuing operator account should not be converted automatically into multiple substantive correction events. [Snowflake customer access update f1](../sources/AI%20security%20and%20control/2026-10-15/Snowflake%202024%20disclosures%20-%20Scope%20growth%20without%20a%20verified%20platform%20reversal.md)

### Observed service dependencies and inventory-completeness tests

- **Bahl et al.** Administrators corroborated graphs for "fifteen production web and ﬁle servers" (§6.1). The overall deployment monitored 40 servers, 34 routers, 54 IP links and two LANs for three weeks, with agents on 23 of roughly 1,500 clients (§6). As of the 2007 experiment; original evaluation, without a reported TP/FP/FN dependency census. [Towards highly reliable enterprise network services via inference of multi-level dependencies f1](../sources/AI%20infrastructure%20security/2026-10-16/Sherlock%20-%20Inference%20of%20multi-level%20enterprise%20service%20dependencies.md)

- **Barham et al.** The labeled experiment uses "forwarded HTTP trafﬁc" at a caching proxy (§5, p.8), with payload inspection matching requests. A one-hour subset of a 3.5-week 2005 trace was filtered so each of 95 clients used only four or five of nine upstream proxies; otherwise almost every pair would be a true dependency. Original constructed evaluation subset. [Constellation: automated discovery of service and host dependencies in networked systems f1](../sources/AI%20infrastructure%20security/2026-10-16/Constellation%20-%20Automated%20discovery%20of%20service%20and%20host%20dependencies.md)

- **Popa et al.** Data came from "52 employee laptops" over "11 weeks" (§4, p.233); the introduction instead says 53 end-hosts. Only traces captured inside the corporate network were analyzed. The endpoint tracer samples process/connection associations and joins them to packet data (§3). Original study, published 2009; exact collection dates not given. [Macroscope: End-Point Approach to Networked Application Dependency Discovery f1](../sources/AI%20infrastructure%20security/2026-10-16/Macroscope%20-%20End-point%20approach%20to%20networked%20application%20dependency%20discovery.md)

- **NASA Office of Inspector General.** "Four of the 13 systems were not properly recorded" and could not be traced in the Application Security Registry (printed p.12). Auditors selected systems from April 2018 DHS vulnerability scans and Caltech/NASA/JPL critical-system reports, then compared them to ITSDB/ASR. Original audit test; **4/13 is a sample discrepancy fraction, not population device or dependency recall**. [Cybersecurity Management and Oversight at the Jet Propulsion Laboratory f1](../sources/AI%20infrastructure%20security/2026-10-16/Cybersecurity%20Management%20and%20Oversight%20at%20the%20Jet%20Propulsion%20Laboratory.md)

- **U.S. Postal Service Office of Inspector General.** Auditors verified physical location for "674 of the 677 (99.6 percent) hardware assets" at fifteen selected facilities (p.4). Two active devices could not be physically located/typed; another lacked a label, which staff added during the audit. Original 2016 audit result. **This is location verification conditional on the sampled active assets, not recall of all installed devices.** [Nationwide Information Technology Hardware Inventory f1](../sources/AI%20infrastructure%20security/2026-10-16/Nationwide%20Information%20Technology%20Hardware%20Inventory%20-%20USPS%20OIG.md)

- **Amazon Web Services.** The agent collects process data and "Transmission Control Protocol (TCP) network connections" (Data collected). It runs on each host/VM with root privileges (overview). As of October 16, 2026; original product specification. [AWS Application Discovery Agent f1](../sources/AI%20infrastructure%20security/2026-10-16/AWS%20Application%20Discovery%20Agent%20-%20Collection%20cadence%20and%20scope.md)

- **Microsoft.** Current new visualization and CSV output omit unresolved connections: "the unresolved connections between discovered or undiscovered servers are omitted" (Unable to view all the connections...). This includes connections to undiscovered servers or connections whose endpoint process/application information was not obtained. As read October 16, 2026; original product documentation. [Troubleshoot dependency visualization f1](../sources/AI%20infrastructure%20security/2026-10-16/Azure%20Migrate%20-%20Unresolved%20connections%20omitted%20from%20dependency%20visualization%20and%20export.md)

- **Google Cloud.** Reports give "monthly aggregated data" about observed server/database connections (overview). Collection duration affects what can be seen; unknown external addresses may expose missing inventory assets. As of October 16, 2026; original product specification. [Generate and analyze network dependencies report f1](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Migration%20Center%20-%20Network%20dependencies%20report%20collection%20boundary.md)

- **Peddycord III et al.** The test uses 46 days of traffic, approximately 378 million flows, 26 servers, 43 services and 108 reference dependencies (§4.1, p.188). Reference labels involve IT staff, with possible "rare non-obvious ones" missed. Original dataset reused from NSDMiner, not a new capture. [On the Accurate Identification of Network Service Dependencies in Distributed Systems f1](../sources/AI%20infrastructure%20security/2026-10-16/On%20the%20Accurate%20Identification%20of%20Network%20Service%20Dependencies%20in%20Distributed%20Systems.md)

- **U.S. Department of Commerce Office of Inspector General.** Against the April 2024 official FISMA system inventory, "Only 23 percent (69 of 303)" systems had hardware assets associated in ECDM (p.5). Only 5/32 high-impact systems and 4/40 high-value assets had associations. Original audit test across ten bureau reporting groups; **these are system-association coverage figures, not device recall or dependency-edge recall**. [Data Quality Challenges and Ineffective Program Management Hinder the Department’s Enterprise Cybersecurity Capabilities f1](../sources/AI%20infrastructure%20security/2026-10-16/Commerce%20ECDM%20-%20Data%20quality%20challenges%20and%20ineffective%20program%20management.md)

- **Zand et al.** Deployment ran for "four months" (abstract) and selected the 54 most frequently used services; 133 GB of NetFlow represented 12.5 billion connections (§VI). Host delayers introduced 500 ms delay after a central delay-injection location was unavailable. Original 2014 study; exact capture calendar not stated. [Rippler: Delay injection for service dependency detection f1](../sources/AI%20infrastructure%20security/2026-10-16/Rippler%20-%20Delay%20injection%20for%20service%20dependency%20detection.md)

- **Landau et al.** Table I tests nine combinations: three applications × NAT-free, internal-NAT and external-NAT networking. The reference graph includes "all potential service relationships defined in the application architecture" (§VI-A). It is therefore stricter about unexercised architectural edges than a traffic-only reference. Original v1 experiment, October 2025. [Retrofitting Service Dependency Discovery in Distributed Systems f1](../sources/AI%20infrastructure%20security/2026-10-16/Retrofitting%20Service%20Dependency%20Discovery%20in%20Distributed%20Systems.md)

- **Chen et al.** The observation covered "2,048 clients" in nine LANs and two production servers over two weeks in January 2008 (§7). Application owners supplied the ground truth for five client applications and two server applications (§7.1). Original study; client aggregation also used host-cluster naming/configuration knowledge (§5.3.2). [Automating Network Application Dependency Discovery: Experiences, Limitations, and New Solutions f1](../sources/AI%20infrastructure%20security/2026-10-16/Orion%20-%20Automating%20network%20application%20dependency%20discovery.md)

- Natarajan and colleagues tested NSDMiner on departmental production flows, using administrator-assisted ground truth; their nested-flow approach targets live service dependencies, but the single-network study does not establish completeness across enterprises or rare dependencies. [Natarajan 2012 f1, v1](../sources/AI%20infrastructure%20security/2026-10-16/NSDMiner%20-%20Automated%20discovery%20of%20network%20service%20dependencies.md).

## Views

- **United States Senate Committee on Homeland Security and Governmental Affairs et al. (2022-02-08).** Arkin attributes faster response to previous lessons, automation and security investment (p. 7); source-code visibility and product ownership enabled locating relevant dependencies (p. 15). He warns that understanding the full inventory remains hard for other organizations (p. 26). Confidence unquantified; he does not isolate standardized SBOMs as the cause. [United States Senate Committee on Homeland Security and Governmental Affairs et al. 2022 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Responding%20to%20and%20Learning%20from%20the%20Log4Shell%20Vulnerability%20-%20Senate%20hearing%202022.md)
- **Xia et al. (2023-01-13).** Authors call for better generation, consumption and sharing tools (§VII); confidence not quantified. [Xia et al. 2023 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/An%20Empirical%20Study%20on%20Software%20Bill%20of%20Materials%20-%20Xia%20et%20al%202023.md)

## Contradictions

- Nova Scotia restored service after June 1 patching, then declared a new major incident and took the system offline again on June 2. Initial patching was not complete incident assessment. [Nova Scotia Department of Cyber Security and Digital Solutions 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Cyber%20Security%20Attack%20on%20Nova%20Scotia's%20MOVEit%20System.md)

## Key numbers

| Measure | Quantity and boundary | Source |
|---|---|---|
| Cisco code scoping | Qualified assessment within about 72 hours | [United States Senate Committee on Homeland Security and Governmental Affairs et al. 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Responding%20to%20and%20Learning%20from%20the%20Log4Shell%20Vulnerability%20-%20Senate%20hearing%202022.md) |
| SBOM study sample | 17 interviewees / 65 survey respondents | [Xia et al. 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/An%20Empirical%20Study%20on%20Software%20Bill%20of%20Materials%20-%20Xia%20et%20al%202023.md) |
| Qualys remediation | Mean 17 days after detection; 12 days for remotely exploitable systems | [Revankar 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Qualys%20Study%20Reveals%20How%20Enterprises%20Responded%20to%20Log4Shell.md) |

## Open questions

No directly matching existing Q-note was identified in this organizing pass.

## Gaps

The vendor five-minute query anecdote has no independently checked complete-environment denominator. Public host counts, producer code inventories and victim data scoping measure different populations.

## Sources

- [Amazon Linux Hotpatch Announcement for Apache Log4j — Announcement 2021-001](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Linux%20Log4j%20hotpatch%20-%20Default%20JDK%20dependency%2C%20opt-out%20and%20performance%20faults.md) · tier 1 · webpage · 2021
- [Automating Network Application Dependency Discovery: Experiences, Limitations, and New Solutions](../sources/AI%20infrastructure%20security/2026-10-16/Orion%20-%20Automating%20network%20application%20dependency%20discovery.md) · tier 1 · paper · 2008
- [AWS's Log4Shell Hot Patch Vulnerable to Container Escape and Privilege Escalation](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Log4Shell%20hotpatch%20vulnerabilities%20-%20Researcher%20findings%20and%20delayed%20final%20fixes.md) · tier 1 · post · 2022
- [Cybersecurity Management and Oversight at the Jet Propulsion Laboratory](../sources/AI%20infrastructure%20security/2026-10-16/Cybersecurity%20Management%20and%20Oversight%20at%20the%20Jet%20Propulsion%20Laboratory.md) · tier 1 · report · 2019
- [Cybersecurity: Federal Response to SolarWinds and Microsoft Exchange Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cybersecurity%20Federal%20Response%20to%20SolarWinds%20and%20Microsoft%20Exchange%20Incidents.md) · tier 1 · report · 2022
- [Data Quality Challenges and Ineffective Program Management Hinder the Department’s Enterprise Cybersecurity Capabilities](../sources/AI%20infrastructure%20security/2026-10-16/Commerce%20ECDM%20-%20Data%20quality%20challenges%20and%20ineffective%20program%20management.md) · tier 1 · report · 2024
- [NSDMiner: Automated discovery of Network Service Dependencies](../sources/AI%20infrastructure%20security/2026-10-16/NSDMiner%20-%20Automated%20discovery%20of%20network%20service%20dependencies.md) · tier 1 · paper · 2012
- [On the Accurate Identification of Network Service Dependencies in Distributed Systems](../sources/AI%20infrastructure%20security/2026-10-16/On%20the%20Accurate%20Identification%20of%20Network%20Service%20Dependencies%20in%20Distributed%20Systems.md) · tier 1 · paper · 2012
- [The Cyber Security Attack on Nova Scotia’s MOVEit System: Public Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Cyber%20Security%20Attack%20on%20Nova%20Scotia's%20MOVEit%20System.md) · tier 1 · report · 2024
- [JBomAudit: Assessing the Landscape, Compliance, and Security Implications of Java SBOMs](../sources/AI%20infrastructure%20security/2026-10-20/JBomAudit%20-%20Declared%20Dependencies%20and%20Artifact%20Cross-Checks.md) · tier 1 · paper · 2025
- [What You See Is Not What You Execute: Memory-Based Runtime SBOM Generation for Supply Chain Security](../sources/AI%20infrastructure%20security/2026-10-20/MEM-SBOM%20-%20Runtime%20Residency%20and%20Inventory%20Boundaries.md) · tier 1 · paper · 2026
- [A Large Scale Empirical Analysis on the Adherence Gap between Standards and Tools in SBOM](../sources/AI%20infrastructure%20security/2026-10-20/SAP%20SBOM%20Study%20-%20Longitudinal%20Drift%20and%20Ground-Truth%20Boundaries.md) · tier 1 · paper · 2026
- [23andMe Holding Co. Form 8-K/A: Supplemental information regarding the 2023 security incident](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20SEC%20breach%20disclosure%20-%20October%20filing%20and%20December%20amendment.md) · tier 2 · report · 2023
- [A Reality Check on SBOM-based Vulnerability Management: An Empirical Study and A Path Forward](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/A%20Reality%20Check%20on%20SBOM-based%20Vulnerability%20Management%20An%20Empirical%20Study%20and%20A%20Path%20Forward.md) · tier 2 · paper · 2025
- [Addressing Data Security Concerns – Action Plan](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20disclosure%20updates%20-%20Direct%20accounts%20and%20connected-profile%20exposure.md) · tier 2 · post · 2023
- [An Empirical Study on Software Bill of Materials: Where We Stand and the Road Ahead](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/An%20Empirical%20Study%20on%20Software%20Bill%20of%20Materials%20-%20Xia%20et%20al%202023.md) · tier 2 · paper · 2023
- [Compromised PyTorch-nightly dependency chain between December 25th and December 30th, 2022.](../sources/AI%20infrastructure%20security/2026-10-15/PyTorch-nightly%20torchtriton%20dependency%20compromise%20-%20December%202022.md) · tier 2 · post · 2022
- [Constellation: automated discovery of service and host dependencies in networked systems](../sources/AI%20infrastructure%20security/2026-10-16/Constellation%20-%20Automated%20discovery%20of%20service%20and%20host%20dependencies.md) · tier 2 · paper · 2008
- [Detecting and Preventing Unauthorized User Access](../sources/AI%20security%20and%20control/2026-10-15/Snowflake%202024%20disclosures%20-%20Scope%20growth%20without%20a%20verified%20platform%20reversal.md) · tier 2 · post · 2024
- [Investigation Report IR25-01: MOVEit File Transfer System Privacy Breach](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/MOVEit%20File%20Transfer%20System%20Privacy%20Breach%20-%20Nova%20Scotia%20IR25-01.md) · tier 2 · report · 2025
- [ISC2 Poll Exposes Hidden Toll of Log4j on Cybersecurity Readiness](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ISC2%20Poll%20Exposes%20Hidden%20Toll%20of%20Log4j%20on%20Cybersecurity%20Readiness.md) · tier 2 · post · 2022
- [Macroscope: End-Point Approach to Networked Application Dependency Discovery](../sources/AI%20infrastructure%20security/2026-10-16/Macroscope%20-%20End-point%20approach%20to%20networked%20application%20dependency%20discovery.md) · tier 2 · paper · 2009
- [MOVEit Transfer Vulnerability](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/MOVEit%20Transfer%20Vulnerability%20-%20Censys%202023.md) · tier 2 · post · 2023
- [Nationwide Information Technology Hardware Inventory](../sources/AI%20infrastructure%20security/2026-10-16/Nationwide%20Information%20Technology%20Hardware%20Inventory%20-%20USPS%20OIG.md) · tier 2 · report · 2016
- [Okta Concludes its Investigation Into the January 2022 Compromise](../sources/AI%20security%20and%20control/2026-10-15/Okta%20January%202022%20final%20investigation%20-%20Narrowing%20from%20366%20to%20two%20tenants.md) · tier 2 · post · 2022
- [Penalty Notice: 23andMe, Inc.](../sources/AI%20security%20and%20control/2026-10-15/23andMe%20ICO%20findings%20-%20Scope%20estimates%20logs%20and%20independent%20challenge.md) · tier 2 · report · 2025
- [Qualys Study Reveals How Enterprises Responded to Log4Shell](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Qualys%20Study%20Reveals%20How%20Enterprises%20Responded%20to%20Log4Shell.md) · tier 2 · post · 2025
- [Responding to and Learning from the Log4Shell Vulnerability](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Responding%20to%20and%20Learning%20from%20the%20Log4Shell%20Vulnerability%20-%20Senate%20hearing%202022.md) · tier 2 · testimony · 2022
- [Retrofitting Service Dependency Discovery in Distributed Systems](../sources/AI%20infrastructure%20security/2026-10-16/Retrofitting%20Service%20Dependency%20Discovery%20in%20Distributed%20Systems.md) · tier 2 · paper · 2025
- [Rippler: Delay injection for service dependency detection](../sources/AI%20infrastructure%20security/2026-10-16/Rippler%20-%20Delay%20injection%20for%20service%20dependency%20detection.md) · tier 2 · paper · 2014
- [Salesloft Drift security notices and Mandiant investigation updates](../sources/AI%20security%20and%20control/2026-10-15/Salesloft%20Drift%20-%20Successive%20security%20notices%20and%20expanded%20integration%20scope.md) · tier 2 · post · undated
- [Towards highly reliable enterprise network services via inference of multi-level dependencies](../sources/AI%20infrastructure%20security/2026-10-16/Sherlock%20-%20Inference%20of%20multi-level%20enterprise%20service%20dependencies.md) · tier 2 · paper · 2007
- [Widespread Data Theft Targets Salesforce Instances via Salesloft Drift](../sources/AI%20security%20and%20control/2026-10-15/Salesloft%20Drift%20-%20GTIG%20evidence%20overturns%20Salesforce-only%20scope.md) · tier 2 · post · 2025
- [Amazon Linux 2 Security Advisory: ALAS2-2022-1773](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Linux%20ALAS2-2022-1773%20-%20Hotpatch%20security%20correction%20April%202022.md) · tier 3 · webpage · 2022
- [AWS Application Discovery Agent](../sources/AI%20infrastructure%20security/2026-10-16/AWS%20Application%20Discovery%20Agent%20-%20Collection%20cadence%20and%20scope.md) · tier 3 · webpage · undated
- [Generate and analyze network dependencies report](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Migration%20Center%20-%20Network%20dependencies%20report%20collection%20boundary.md) · tier 3 · webpage · undated
- [Minutes vs. Months: The SBOM Advantage in Zero-Day Response](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Minutes%20vs%20Months%20-%20The%20SBOM%20Advantage%20in%20Zero-Day%20Response.md) · tier 3 · post · 2025
- [Troubleshoot dependency visualization](../sources/AI%20infrastructure%20security/2026-10-16/Azure%20Migrate%20-%20Unresolved%20connections%20omitted%20from%20dependency%20visualization%20and%20export.md) · tier 3 · webpage · 2024
- [Updated Okta Statement on LAPSUS$](../sources/AI%20security%20and%20control/2026-10-15/Okta%20LAPSUS%20statement%20-%20Same-day%20scope%20expansion%20in%20March%202022.md) · tier 3 · post · 2022
