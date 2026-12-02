---
type: topic
title: "Incident evidence integrity and independent verification"
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
updated: 2026-11-06
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Incident evidence integrity and independent verification

**Scope.** Cryptographic commitments, timestamps, signed records, external replay and retained revocation evidence used to verify incident accounts, separating authenticity/inclusion from semantic truth, capture completeness and trustworthy collection. Neighbor [[Retention and access to AI agent incident evidence]] covers custody/expiry; [[Evidence preservation agreements for AI incident review]] covers holds/access terms; [[Forensic preservation of GPU clusters and agent runtimes]] covers acquisition; [[Agent trace integrity and monitorability]] covers adversarial trace shaping and monitor observations.

**Read this first.** This organizes existing unreviewed library source notes, preserving their editions, sampled-reading limits and distinctions between documented interfaces, controlled tests and operational outcomes. Original publications and artifacts were not reopened in this organizer run.

## Overview

- **Registration establishes a narrower claim than truthful incident history.** RFC 9943 says registration establishes that an issuer produced a statement; semantic truth and completeness remain outside that assurance. [Birkholz 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/SCITT%20Architecture%20-%20RFC%209943.md) Gilda's restart-record format similarly leaves admission policy to the relying party. [Restoration Evidence Records f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Restoration%20Evidence%20-%20Consistent%20Records%20Do%20Not%20Authorize%20Restart.md)
- **Independent replay can turn committed records into checkable deviation evidence.** PeerReview replays cross-checked signed logs against a reference implementation, conditional on the protocol and specified behavior. [Haeberlen 2007 c2i1209-38-f1](../sources/AI%20infrastructure%20security/2026-10-15/PeerReview%20-%20Witnessed%20Logs%20and%20Verifiable%20Protocol%20Deviations.md)
- **Protecting old records does not secure a compromised logger’s later statements.** Schneier and Kelsey explicitly allow an attacker controlling the logger to write arbitrary later entries. [Schneier 1999 f2](../sources/AI%20infrastructure%20security/2026-10-15/Secure%20audit%20logs%20to%20support%20computer%20forensics.md)
- **Live revocation answers can change after expiry.** Korzhitskii and Carlsson found sampled Let’s Encrypt statuses changed within three days of expiry, so retained contemporaneous evidence differs from a later query. [Korzhitskii 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/Revocation%20Statuses%20on%20the%20Internet.md)
- **Responder chronology needs collection metadata as well as hashes.** RFC 3227 requires clock-drift and UTC/local-time records so later reviewers can reconcile events and collection actions. [Brezinski 2002 f2](../sources/AI%20infrastructure%20security/2026-10-15/RFC%203227%20-%20Signed%20collection%20notes%20and%20independently%20testable%20methods.md)
- **Provider-access interfaces have explicit observation boundaries.** Google documents legally prohibited notifications and alternate IAM audit routes; Frichette records an AWS endpoint test with equivalent responses but different logging, while AWS later said concerns were resolved without independent verification here. Optional GKE technical checks require enabled components and publish no omission/error rate. [Google transparency exclusions f1](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Transparency%20-%20Exclusions.md) [AWS endpoint logging f1](../sources/AI%20security%20and%20control/2026-10-15/Non-Production%20Endpoints%20as%20an%20Attack%20Surface%20in%20AWS.md) [GKE verification f2](../sources/AI%20security%20and%20control/2026-10-15/Verify%20Google%20connections%20to%20the%20GKE%20control%20plane.md) Ukshini separately reports serviceData field loss between a matched GCP event’s viewer and exported copy, without a measured omission rate. [GCP serviceData f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/GCP%20serviceData%20-%20Exported%20Evidence%20Loss%20and%20Detection%20Limits.md)

## Facts

### Commitments, timestamps and independent replay

- Bravish Ghosh / Cygnux Labs' Tracekit E1 detects six seeded mutation classes in all sixty trials each, but ledger-only checking misses tail truncation and real-key-holder re-signing; independent preattack checkpoints catch both in 60/60. In E4 v1, witnessed checking catches 20/30 relevant bundles versus 30/30 under strict checking; E4 v2 omits real-key-holder faults. These author-run tests assume independent witnesses and do not prove complete capture, truthful results or genuine internal reasoning. [Tracekit 2026 arXiv v2 f1-f2, v1](../sources/AI%20security%20and%20control/2026-11-05/Tracekit%20-%20Witnessed%20Integrity%20and%20Capture%20Limits.md)

- Anthropic's Access Transparency log explicitly does not prove every access was recorded; inclusion and consistency of committed events leave capture completeness separate. [Anthropic f2](../sources/AI%20infrastructure%20security/2026-10-15/Anthropic%20Access%20Transparency%20-%20Verifiable%20access%20and%20preservation%20events.md)

- Crosby and Wallach's tamper-evident logging construction assumes at least one incorruptible auditor and allows a dishonest source to insert garbage before commitment; a consistent committed history need not be truthful. [Crosby 2009 f2](../sources/AI%20infrastructure%20security/2026-10-15/Efficient%20Data%20Structures%20for%20Tamper-Evident%20Logging.md)

- The IETF 120 SCITT hackathon README explicitly says its recovery-authorization workflow has not been tested; its illustrative output is not evidence of deployment during the CrowdStrike incident. [OR13 f1](../sources/AI%20infrastructure%20security/2026-10-15/IETF%20120%20SCITT%20incident%20recovery%20example%20-%20Untested%20authorized%20media%20sketch.md)

- Haeberlen, Kouznetsov and Druschel's PeerReview cross-checks signed logs and replays them against a reference implementation to produce independently checkable deviation evidence, conditional on that protocol. [Haeberlen 2007 c2i1209-38-f1](../sources/AI%20infrastructure%20security/2026-10-15/PeerReview%20-%20Witnessed%20Logs%20and%20Verifiable%20Protocol%20Deviations.md)

- RFC 3161 timestamps establish that data existed before a particular time; they do not establish the truth or completeness of the timestamped incident narrative. [Adams 2001 f1](../sources/AI%20infrastructure%20security/2026-10-15/RFC%203161%20-%20Trusted%20timestamps%20and%20proof%20of%20prior%20existence.md)

- RFC 4998's Evidence Record Syntax batches objects into a Merkle tree and timestamps its root, allowing item-specific inclusion proof without establishing a truthful account of all events. [Gondrom 2007 f2](../sources/AI%20infrastructure%20security/2026-10-15/RFC%204998%20-%20Long-term%20evidence%20records%20and%20renewal.md)

- RFC 9943 explicitly limits registration to showing an issuer produced a statement; an inclusion receipt does not establish truth, capture completeness or verified cessation. [Birkholz 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/SCITT%20Architecture%20-%20RFC%209943.md)

- Schneier and Kelsey allow a compromised logger to write whatever its attacker wants; protection of earlier entries cannot establish later truth. [Schneier 1999 f2](../sources/AI%20infrastructure%20security/2026-10-15/Secure%20audit%20logs%20to%20support%20computer%20forensics.md)

- RFC 5848 warns that anyone controlling a signing key can sign arbitrary messages; signed syslog origin/order checks leave event truth and signer compromise as separate assumptions. [Kelsey 2010 f2](../sources/AI%20infrastructure%20security/2026-10-15/Signed%20Syslog%20Messages%20-%20RFC%205848.md)

- HardLog’s 2022 design blocks a critical event until its entry and buffered noncritical entries reach the audit device; acknowledgment occurs in device memory before asynchronous persistent-storage flush. [Ahmad 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/HardLog%20-%20Practical%20Tamper-Proof%20System%20Auditing%20Using%20a%20Novel%20Audit%20Device.md)

- Paccagnella and coauthors’ 2020 audit design serializes commitment operations so each key is used once and log/key order agrees across concurrency; this protects commitment integrity rather than arbitrary capture completeness. [Paccagnella 2020 f1](../sources/AI%20infrastructure%20security/2026-10-16/Logging%20to%20the%20Danger%20Zone%20-%20Race%20Condition%20Attacks%20and%20Defenses%20on%20System%20Audit%20Frameworks.md)

- ReVirt’s 2002 controlled macrobenchmark replayed fifteen million syscalls and 55,000 virtual interrupts without deviation; the VMM and host remain trusted components of this recording-and-replay approach. [Dunlap 2002 f1](../sources/AI%20infrastructure%20security/2026-10-16/ReVirt%20-%20Enabling%20Intrusion%20Analysis%20Through%20Virtual-Machine%20Logging%20and%20Replay.md)

- Chun and colleagues’ attested append-only memory constrains inconsistent histories while allowing responses to remain wrong. Its non-equivocation guarantee therefore differs from semantic correctness, truthful incident interpretation and complete capture; hardware or trusted external services carry stronger operator-threat assumptions than software isolation. [Chun 2007 f1](../sources/AI%20infrastructure%20security/2026-10-16/Attested%20Append-Only%20Memory%20-%20Making%20Adversaries%20Stick%20to%20their%20Word.md)

- Buchanan's C2PA example shows why a valid signature/timestamp can authenticate a commitment covering no file content when a malicious signer excludes the whole file from hashing. His October 2026 observation concerns the verifier tools he found and was not independently reproduced by the source-note reader. [Buchanan 2026 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-18/How%20to%20Hack%20Time%20With%20C2PA.md)

### Capture completeness and compromised observers

- Franzil and colleagues' K8NTEXT dataset contains 18,478 log lines from a virtualized three-node Kubernetes cluster, covering 238 unique actions among 1,356 supported API possibilities. The method produced 9,756 clusters against 9,843 reference clusters, with 9,744 predicted clusters matching perfectly. The reference uses manual labels and the same grouping algorithm plus subset inspection; this measures bounded reconstruction agreement rather than independent causal ground truth, complete capture or tamper resistance. [K8NTEXT f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/K8NTEXT%20-%20Event%20Reconstruction%20and%20Ground-Truth%20Boundaries.md).

- Gandhi and colleagues analyze 164 kernel-exploit proofs of concept for audit-rule coverage and benchmark OMNILOG across eight applications, reporting geometric mean overhead of 3.2% on Arm and 3.6% on x86. The audit-policy analysis is not measured field attack detection, and the synchronous-protection prototype retains trusted-component assumptions. [OMNILOG 2023 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/Rethinking%20System%20Audit%20Architectures%20-%20Event%20Coverage%20and%20Synchronous%20Log%20Availab.md)

- Sekar, Kimm and Aich report no lost eAudit events across their one-to-twelve-core benchmarks, including approximately seventeen million syscalls per second in the twelve-core rdwr workload. The measured logger writes to a local file, and the latency endpoint is issuing a write call; benchmark capture throughput leaves durable persistence and hostile-observer protection separate. [Sekar 2024 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/eAudit%20-%20A%20Fast%2C%20Scalable%20and%20Deployable%20Audit%20Data%20Collection%20System.md)

- Pasquier and colleagues' 2017 CamFlow design makes its recorder opaque to avoid recursive capture and explicitly warns that tailored capture is no longer guaranteed complete. Capture policy and excluded objects therefore qualify the whole-system label; the paper does not establish durable fail-closed storage. [[Linux authorization-hook placement and mediation coverage]] records related hook-analysis assumptions. [Pasquier 2017 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Practical%20Whole-System%20Provenance%20Capture.md)

- Fox-IT installed responder-operated DigiNotar boundary traffic capture independent of compromised historical server logs; the sensor only establishes observation after installation. [Hoogstraaten 2012 f2](../sources/AI%20infrastructure%20security/2026-10-15/Black%20Tulip%20-%20DigiNotar%20investigation%20and%20independent%20response%20monitoring.md)

- Google's VPC Flow Logs do not capture every packet: even 100% secondary sampling retains only records generated by primary sampling, and reported packet/byte totals are estimates. [Google Cloud f3](../sources/AI%20infrastructure%20security/2026-10-15/Google%20VPC%20Flow%20Logs%20-%20Metadata%20survives%20payload%20encryption.md)

- HitchHiker's stress tests report 12.12–14.96 microseconds of worst additional delay beyond the configured timer period before in-memory log protection; this endpoint is protection in memory, not durable persistence or truthful post-compromise logging. [Zhang 2024 f1](../sources/AI%20infrastructure%20security/2026-10-15/HitchHiker%20-%20High-Assurance%20System%20Observability%20Protection.md)

- Gorelik and colleagues tested Peacock's OS-agent/attestation workflow in virtualization, while one physical System76/Ubuntu machine validated logging; log verification and protected observation are separate claims. [Gorelik 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/Peacock%20-%20Attested%20firmware%20telemetry%20boundaries.md)

- Volexity used core dumps and memory collections to reconstruct Ivanti activity despite changed logs, while disk-integrity checking missed transient changes; observation channels supported different claims. [Gardner 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/Volexity%20Ivanti%20investigation%20-%20Memory%20evidence%20and%20self-check%20limits.md)

- Jiang and coauthors report no dropped events under evaluated super-producer loads in thirty-second controlled experiments; their resource-isolated audit design does not establish completeness under every workload. [Jiang 2023 f1](../sources/AI%20infrastructure%20security/2026-10-16/Auditing%20Frameworks%20Need%20Resource%20Isolation.md)

- HProve’s 2019 authors identify tested rootkit evasions but acknowledge DKOM, VFS hijacking and kernel ROP can elude their system; their tests therefore do not establish capture under arbitrary kernel compromise. [Wang 2019 f2](../sources/AI%20infrastructure%20security/2026-10-16/HProve%20-%20A%20Hypervisor%20Level%20Provenance%20System%20to%20Reconstruct%20Kernel%20Malware%20Attacks.md)

- ProvMark’s 2019 comparison found default SPADE Linux Audit rules omit unsuccessful rename attempts, OPUS records the attempted call, and CamFlow misses the reported case; this is a specific capture-comparison result. [Chan 2019 f1](../sources/AI%20infrastructure%20security/2026-10-16/ProvMark%20-%20A%20Provenance%20Expressiveness%20Benchmarking%20System.md)

- Zhao and coauthors’ 2025 Nitro-R design reduces logs before XLog signing, so authentication applies to unique reduced entries rather than independently establishing that every original event was captured. [Zhao 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Rethinking%20Tamper-Evident%20Logging%20-%20Nitro.md)

- Pasquier and coauthors’ 2018 provenance system manually verifies hook and syscall models but assumes correct ordering implementation, with formalization planned; model checking does not establish complete implementation correctness. [Pasquier 2018 f2](../sources/AI%20infrastructure%20security/2026-10-16/Runtime%20Analysis%20of%20Whole-System%20Provenance.md)

- Bates and coauthors’ 2015 Linux provenance design cannot record failed access attempts because capture follows successful authorization; this is an explicit observation boundary for the recorded history. [Bates 2015 f2](../sources/AI%20infrastructure%20security/2026-10-16/Trustworthy%20Whole-System%20Provenance%20for%20the%20Linux%20Kernel.md)

- The 2007 Breaking Forensics Software report shows EnCase crashing during acquisition of crafted corrupt NTFS partitions; the authors explicitly did not find code-execution vulnerabilities, so this establishes collection fragility rather than demonstrated analyst takeover. [Breaking Forensics Software: Weaknesses in Critical Evidence Collection f1](../sources/AI%20security%20and%20control/2026-10-17/Breaking%20Forensics%20Software.md)

- The 2025 Copilot disclosure demonstrates a CopilotInteraction log with an empty AccessedResources list where the comparison records a read; it supports missing resource attribution rather than disappearance of every event. [Copilot Broke Your Audit Log, but Microsoft Won’t Tell You f2](../sources/AI%20security%20and%20control/2026-10-17/Copilot%20Broke%20Your%20Audit%20Log%2C%20but%20Microsoft%20Wont%20Tell%20You.md)

- The Register records Microsoft's August 2025 acknowledgment of a researcher's Copilot audit-logging findings and its intention to address the issue. This is the reporter's contemporaneous vendor inquiry, rather than an independent technical reproduction, published remediation test or proof of complete logging. [Claburn 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/Microsoft%20response%20to%20Copilot%20audit%20logging%20disclosure%20-%20The%20Register%202025.md).

### Collection and custody records

- ISO's publicly read 27037 catalog places identification, collection, acquisition and preservation within scope; only the abstract/catalog was read, so this record does not substantiate detailed normative handling clauses. [International Organization for Standardization 2012 f1](../sources/AI%20infrastructure%20security/2026-10-15/ISO%20IEC%2027037%20-%20Digital%20evidence%20handling%20scope%20and%20access%20limit.md)

- NIST SP 800-86 warns that a compromised kernel can return false data to user-level collection tools; separately protected tools and logged commands do not by themselves authenticate every captured observation. [Kent 2006 f4](../sources/AI%20infrastructure%20security/2026-10-15/NIST%20SP%20800-86%20-%20Recording%20forensic%20collection%20and%20responder%20changes.md)

- RFC 3227 requires recording clock drift and UTC/local-time interpretation, giving explicit fields for reconciling responder actions and incident evidence. [Brezinski 2002 f2](../sources/AI%20infrastructure%20security/2026-10-15/RFC%203227%20-%20Signed%20collection%20notes%20and%20independently%20testable%20methods.md)

- Singapore’s SingHealth inquiry reports hurried containment/eradication lost important evidence as shutdown and reformatting impaired investigation. This retrospective finding does not establish that urgent containment should always await forensic preservation. [Committee of Inquiry 2019 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/SingHealth%20Inquiry%20-%20Evidence%20Preservation%20and%20Eradication%20Assurance.md)

### Revocation records and retrospective verification

- Let's Encrypt's self-report counts 2,791 distinct revoked certificates affected across 6,295 erroneous-removal events; event counts and certificate populations differ, and restored publication is separate from client enforcement. [Porada f1](../sources/AI%20infrastructure%20security/2026-10-15/Let%E2%80%99s%20Encrypt%20-%20CRLs%20temporarily%20missing%20revoked%20serials.md)

- Mozilla's WoSign analysis uses embedded timestamps to prove three certificates were signed after January 1, 2016 despite December notBefore dates; externally anchored bounds support those cases without proving the whole suspicious inventory. [Mozilla f1](../sources/AI%20infrastructure%20security/2026-10-15/Mozilla%20WoSign%20issues%20-%20External%20timestamps%20and%20issuer%20claims.md)

- Korzhitskii and Carlsson found all sampled Let's Encrypt statuses changed within three days after expiry; nine of 26 other CAs almost always retained revoked status during follow-up. Later status cannot replace contemporaneous evidence. [Korzhitskii 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/Revocation%20Statuses%20on%20the%20Internet.md)

### Attribution records and recorder trust

- Agent Trace 0.1.0 permits mixed human/AI attribution while making VCS, model IDs, conversation URLs and hashes optional; its RFC record should not be treated as authenticated provenance by itself. [Agent Trace 2026 f2](../sources/AI%20security%20and%20control/2026-10-15/Agent%20Trace%20-%20Attribution%20Records%20Are%20Not%20Authenticated%20Provenance.md)

- TrInc explicitly permits local users to impersonate one another or deny service despite its non-equivocation mechanism. This separates a trusted counter’s history guarantees from local-user attribution and isolation; power-loss retrieval also depends on its queue and durable-write ordering. [Levin 2009 f2](../sources/AI%20infrastructure%20security/2026-10-16/TrInc%20-%20Small%20Trusted%20Hardware%20for%20Large%20Distributed%20Systems.md)

### Provider access logs and completeness

- AWS AMS promises that all account access and its business need are emitted to CloudTrail in customer accounts; this is a documented accountability promise, without an independent completeness measurement. [Amazon Web Services f1](../sources/AI%20security%20and%20control/2026-10-15/AMS%20Accelerate%20-%20Customer%20records%20of%20human%20operator%20access.md)

- NCC’s AWS-commissioned Nitro architecture review excludes hands-on testing and technical validation, as well as component implementation and physical controls; its administrative-API logging assessment has those limits. [Redford 2023 f2](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Nitro%20System%20API%20and%20Security%20Claims%20-%20NCC%20design%20review%202023.md)

- BSI’s C5:2026 additional criteria require complete records and customer-relevant logs on request, including relevant provider-internal records; catalogue requirements are distinct from measured implementation. [Federal Office for Information Security (BSI) 2026 f2](../sources/AI%20security%20and%20control/2026-10-15/BSI%20C5%202026%20-%20Provider%20access%20notice%20and%20log%20completeness.md)

- Google documents cryptographically signed Access Approval requests, revocable active approvals and Google-managed or customer-controlled signing keys. This authenticates a consent record within the product's supported coverage; the documentation separately retains Access Transparency exclusions, so signing does not establish a complete record of provider access. [Access Approval overview f1](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Approval%20-%20Authorization%20and%20automatic%20approval.md)
- Google's Access Approval documentation says historical records include request status and response time, with distinct pending, approved, dismissed, expired, policy-approved and auto-approved states. Reviewers can inspect authorization history, but an entry's existence alone does not establish that a customer expressly consented to the access. [Access Approval anatomy f2](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Approval%20-%20Request%20fields%20and%20exceptional%20access.md)
- Google's Access Transparency schema includes affected resources, access reasons, employing entities, office and physical countries, event identifiers and collection timestamps, plus linked approval names when enabled. It lists no individual employee identifier, and location may be generalized or unknown; these fields bound what outside reviewers can reconstruct. [Transparency log fields f2](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Transparency%20-%20Log%20fields%20and%20their%20meaning.md)
- Microsoft describes collection tools that disallow permanent or irreversible changes to original audit-log content and ordering, with restricted just-in-time administration. This is a provider internal-control claim; the recorded reading did not access audit samples, exceptions or operator-to-customer-feed reconciliation sufficient to establish complete independent capture. [Microsoft audit protection f2](../sources/AI%20security%20and%20control/2026-10-15/Microsoft%20audit%20logging%20-%20Internal%20controls%20and%20audit%20mappings.md)
- Microsoft Purview Customer Lockbox documents engineer-action records with time, machine IP and activity, but a generic Microsoft Operator identity and empty Item field. Approval records carry separate identifiers; Microsoft's recommendation to correlate history and approval emails helps define a review surface, while cited SOC tests were not inspected. [Purview Lockbox audit fields f2](../sources/AI%20security%20and%20control/2026-10-15/Microsoft%20Purview%20Customer%20Lockbox%20-%20Operator%20action%20records.md)

- Ukshini reports matching one GCP audit-logging-removal event by insertId, time, method and principal, with policyDelta populated in Logs Explorer but empty after export. A separate role-binding change exports intact. This vendor case comparison supplies no population denominator, independently established pipeline cause or post-fix test. [GCP serviceData 2026 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-11-05/GCP%20serviceData%20-%20Exported%20Evidence%20Loss%20and%20Detection%20Limits.md)

### Independent checks and their observation boundary

- Anthropic’s axt-verify checks every Access Transparency event served by the Compliance API against the committed log, but explicitly cannot prove the feed showed every committed leaf. [Anthropic f1](../sources/AI%20security%20and%20control/2026-10-15/axt-verify%20-%20Anthropic%20verifier%20behavior%20and%20trust%20limits.md)

- Google's verification procedure authenticates the bytes of a serialized approved request and then requires deserialization and comparison with the approval contents. The documented public-key check supports independent authentication of authorization records; it does not by itself establish complete capture or the truth of every provider action. [Approval signature verification f1](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Approval%20-%20Signature%20verification.md)
- The public Workspace for Education remediation verification reports that Google made 30 audit logs available in a January 2023 test, including Access Transparency. Privacy Company did not test all services and encountered empty logs, so the assessment's availability finding does not establish completeness of every operator-access record. [Workspace verification limits f2](../sources/AI%20security%20and%20control/2026-10-15/Google%20Workspace%20remediation%20verification%20-%20Access%20log%20availability%202023.md)

### Incident-account corrections and scope disclosure

- EMILIA_Lab clarifies that evidence restoration extracted contents quoted/transcribed in conversation history rather than undeleting disk files. The account rests mainly on agent self-reports; original logs are unavailable and an unread confirmation cannot be excluded, leaving deletion authority and causation uncertain. [EMILIA_Lab f1-f2](../sources/AI%20security%20and%20control/2026-11-04/EMILIA%20Evidence%20Deletion%20-%20Transcript%20Reconstruction%20and%20Unknown%20Approval.md)

- Orelup distinguishes authorized deletion of 19 GB of models from a read-only auditor's false confession, retracted nineteen minutes later. The reported forty-one auditing agents ran 843 commands and deleted nothing; five scratch scripts are separately disclosed, so the report does not establish unauthorized deletion. [Orelup f1-f2](../sources/AI%20security%20and%20control/2026-11-04/False%20Agent%20Confession%20-%20Retraction%20Rejected%20in%20Persistent%20Notes.md)

- PCM's ten false accepts all use stale evidence: proof that something happened cannot show that nothing changed afterward. Replay state is per process, replicas need sender routing and the A2A gateway forwards without PCM verification; authentic past assertions do not certify current state. [PCM f1-f2](../sources/AI%20security%20and%20control/2026-11-04/PCM%20-%20Attested%20Events%20Are%20Not%20Current%20State.md)

- Gilda's individual Internet-Draft lets restart records explicitly mark evidence slots not addressed, while omitted slots are malformed. Relying parties choose required digests and admission policy and may refuse those records; format conformance does not authorize restart or establish recovery. [Restoration Evidence Records f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Restoration%20Evidence%20-%20Consistent%20Records%20Do%20Not%20Authorize%20Restart.md)

- Token-Flow Firewall excludes host compromise, protected-log/metadata changes and execution outside its normal path. Its normalized risk/uncertainty scores are rubric judgments, not calibrated probabilities; assumed observer integrity and semantic assessment remain separate assurance obligations. [Token-Flow Firewall f1-f2](../sources/AI%20security%20and%20control/2026-11-04/TokenWall%20-%20Semantic%20Mediation%20Assumes%20an%20Intact%20Runtime.md)

- Microsoft's Storm-0558 addendum, 188 days after its concluded-investigation announcement, says it had not found a crash dump containing the affected key material and revises earlier explanations. Its engineering-account pathway remained a leading hypothesis, so the correction should not be read as establishing the key's provenance. [Storm-0558 correction f2](../sources/AI%20security%20and%20control/2026-10-15/Microsoft%20Storm-0558%20-%20September%20account%20and%20March%20correction.md)
- The SEC's Mimecast settlement findings describe omitted access to encrypted credentials for roughly 31,000 customers and server information for roughly 17,000, out of about 40,000. These categories overlap and do not count successful exploitation; the investigation found no evidence of relevant key or customer-email access. [Mimecast disclosure order f1](../sources/AI%20security%20and%20control/2026-10-15/Mimecast%20SEC%20order%20-%20Selective%20customer%20and%20code%20scope%20disclosure%202024.md)

- CISA's 22 July 2025 SharePoint alert correction identified CVE-2025-49706 and CVE-2025-49704 as actively exploited; corrected classifications must retain their edition date. [UPDATE: Microsoft Releases Guidance on Exploitation of SharePoint Vulnerabilities f1](../sources/AI%20security%20and%20control/2026-10-17/CISA%20SharePoint%20exploitation%20alert%20-%20corrected%20August%202025.md)

### State continuity and witnessed inputs

- Ariadne’s recovery protocol requires two monotonic-counter increments, with each new package durably stored before its corresponding increment. The ordering condition prevents stale-state recovery in its model; a counter by itself is insufficient and does not establish complete external-event capture. [Strackx 2016 f1](../sources/AI%20infrastructure%20security/2026-10-16/Ariadne%20-%20A%20Minimal%20Approach%20to%20State%20Continuity.md)

- ICE’s extended report machine-checks only the deterministic libice0 safety proof; its nondeterministic variant has formal reasoning with machine checking left for future work. Prototype limitations and hardware assumptions further separate this state-continuity result from deployed crash-recovery assurance. [Strackx 2014 f1](../sources/AI%20infrastructure%20security/2026-10-16/ICE%20-%20A%20Passive%2C%20High-Speed%2C%20State-Continuity%20Scheme.md)

- Nysiad’s credit scheme prevents a replica from ignoring inputs that correct monitors observe while ordering others. The qualification matters: witnessed-input enforcement is not a guarantee of external-event truth or capture of inputs never seen by a correct monitor. [Ho 2008 f1](../sources/AI%20infrastructure%20security/2026-10-16/Nysiad%20-%20Practical%20Protocol%20Transformation%20to%20Tolerate%20Byzantine%20Failures.md)

## Views

- NIST's workshop synthesis attributes tested kill-switch interfaces, measured revocation delay and pinned model/tool/environment records to Zenity's Kyriakos Lambros. Breakout participants ask how correction can be proved across data, weights, prompts, retrieval and workflows; these are recommendations and open evidence questions, not implemented results or a survey of the more than 400 attendees. [NIST f1-f2, v1-v2](../sources/AI%20security%20and%20control/2026-11-04/NIST%20IR%208621%20-%20Response%20Planning%20and%20Recovery%20Evidence%20Gaps.md)

- Tor's ioerror disputed DigiNotar's assurance after inspecting CRLs while allowing expired entries might disappear; CRL absence did not establish that the specific OCSP-revocation claim was false. [ioerror 2011 v1](../sources/AI%20infrastructure%20security/2026-10-15/The%20DigiNotar%20Debacle%20-%20Tor%20checks%20a%20revocation%20assurance.md)

## Contradictions

Results with different threat models, observation surfaces, populations and endpoints are not pooled into a single success or failure rate.

## Key numbers

Numbers are retained beside their source-specific population and endpoint in Facts.

## Open questions

No directly matching existing Q-note was found in the shared knowledge filename search.

## Gaps

- No included source jointly validates complete capture, truthful interpretation, protected collection, authenticated responder authority and independently verified external effects.
- No reviewed production-AI incident exercise quantifies residual omissions/compromise across the complete evidence chain.

## Sources

- [An Architecture for Trustworthy and Transparent Digital Supply Chains](../sources/AI%20infrastructure%20security/2026-10-15/SCITT%20Architecture%20-%20RFC%209943.md) · tier 1 · standard · 2026
- [axt-verify](../sources/AI%20security%20and%20control/2026-10-15/axt-verify%20-%20Anthropic%20verifier%20behavior%20and%20trust%20limits.md) · tier 1 · webpage · undated
- [Breaking Forensics Software: Weaknesses in Critical Evidence Collection](../sources/AI%20security%20and%20control/2026-10-17/Breaking%20Forensics%20Software.md) · tier 1 · report · 2007
- [Copilot Broke Your Audit Log, but Microsoft Won’t Tell You](../sources/AI%20security%20and%20control/2026-10-17/Copilot%20Broke%20Your%20Audit%20Log%2C%20but%20Microsoft%20Wont%20Tell%20You.md) · tier 1 · post · 2025
- [Evidence Record Syntax (ERS)](../sources/AI%20infrastructure%20security/2026-10-15/RFC%204998%20-%20Long-term%20evidence%20records%20and%20renewal.md) · tier 1 · standard · 2007
- [Guide to integrating forensic techniques into incident response](../sources/AI%20infrastructure%20security/2026-10-15/NIST%20SP%20800-86%20-%20Recording%20forensic%20collection%20and%20responder%20changes.md) · tier 1 · report · 2006
- [Guidelines for Evidence Collection and Archiving](../sources/AI%20infrastructure%20security/2026-10-15/RFC%203227%20-%20Signed%20collection%20notes%20and%20independently%20testable%20methods.md) · tier 1 · standard · 2002
- [In the Matter of Mimecast Limited — Order Instituting Cease-and-Desist Proceedings, Pursuant to Section 8A of the Securities Act of 1933 and Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-15/Mimecast%20SEC%20order%20-%20Selective%20customer%20and%20code%20scope%20disclosure%202024.md) · tier 1 · report · 2024
- [Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)](../sources/AI%20infrastructure%20security/2026-10-15/RFC%203161%20-%20Trusted%20timestamps%20and%20proof%20of%20prior%20existence.md) · tier 1 · standard · 2001
- [Overview of Access Approval](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Approval%20-%20Authorization%20and%20automatic%20approval.md) · tier 1 · webpage · undated
- [PeerReview: Practical Accountability for Distributed Systems](../sources/AI%20infrastructure%20security/2026-10-15/PeerReview%20-%20Witnessed%20Logs%20and%20Verifiable%20Protocol%20Deviations.md) · tier 1 · paper · 2007
- [Revocation Statuses on the Internet](../sources/AI%20infrastructure%20security/2026-10-15/Revocation%20Statuses%20on%20the%20Internet.md) · tier 1 · paper · 2021
- [TrInc: Small Trusted Hardware for Large Distributed Systems](../sources/AI%20infrastructure%20security/2026-10-16/TrInc%20-%20Small%20Trusted%20Hardware%20for%20Large%20Distributed%20Systems.md) · tier 1 · paper · 2009
- [Understanding and using Access Transparency logs](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Transparency%20-%20Log%20fields%20and%20their%20meaning.md) · tier 1 · webpage · undated
- [UPDATE: Microsoft Releases Guidance on Exploitation of SharePoint Vulnerabilities](../sources/AI%20security%20and%20control/2026-10-17/CISA%20SharePoint%20exploitation%20alert%20-%20corrected%20August%202025.md) · tier 1 · webpage · 2025
- [Verify Google connections to the GKE control plane](../sources/AI%20security%20and%20control/2026-10-15/Verify%20Google%20connections%20to%20the%20GKE%20control%20plane.md) · tier 1 · webpage · undated
- [Rethinking System Audit Architectures for High Event Coverage and Synchronous Log Availability](../sources/AI%20infrastructure%20security/2026-10-20/Rethinking%20System%20Audit%20Architectures%20-%20Event%20Coverage%20and%20Synchronous%20Log%20Availab.md) · tier 1 · paper · 2023
- [Sharpening Kubernetes audit logs with context awareness](../sources/AI%20infrastructure%20security/2026-10-20/K8NTEXT%20-%20Event%20Reconstruction%20and%20Ground-Truth%20Boundaries.md) · tier 1 · paper · 2026
- [NIST Workshop on SI Incident Management](../sources/AI%20security%20and%20control/2026-11-04/NIST%20IR%208621%20-%20Response%20Planning%20and%20Recovery%20Evidence%20Gaps.md) · tier 1 · report · 2026
- [Mind the Gap: GCP serviceData in Logs Explorer vs. Exported Logs](../sources/AI%20infrastructure%20security/2026-11-05/GCP%20serviceData%20-%20Exported%20Evidence%20Loss%20and%20Detection%20Limits.md) · tier 1 · article · 2026
- [A Series of Unauthenticated Events: Chained Exploitation of Ivanti Connect Secure Zero-Days](../sources/AI%20infrastructure%20security/2026-10-15/Volexity%20Ivanti%20investigation%20-%20Memory%20evidence%20and%20self-check%20limits.md) · tier 2 · post · 2026
- [Ariadne: A Minimal Approach to State Continuity](../sources/AI%20infrastructure%20security/2026-10-16/Ariadne%20-%20A%20Minimal%20Approach%20to%20State%20Continuity.md) · tier 2 · paper · 2016
- [Attested Append-Only Memory: Making Adversaries Stick to their Word](../sources/AI%20infrastructure%20security/2026-10-16/Attested%20Append-Only%20Memory%20-%20Making%20Adversaries%20Stick%20to%20their%20Word.md) · tier 2 · paper · 2007
- [Auditing Frameworks Need Resource Isolation: A Systematic Study on the Super Producer Threat to System Auditing and Its Mitigation](../sources/AI%20infrastructure%20security/2026-10-16/Auditing%20Frameworks%20Need%20Resource%20Isolation.md) · tier 2 · paper · 2023
- [AWS Nitro System API & Security Claims](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Nitro%20System%20API%20and%20Security%20Claims%20-%20NCC%20design%20review%202023.md) · tier 2 · report · 2023
- [Black Tulip Report of the investigation into the DigiNotar Certificate Authority breach](../sources/AI%20infrastructure%20security/2026-10-15/Black%20Tulip%20-%20DigiNotar%20investigation%20and%20independent%20response%20monitoring.md) · tier 2 · report · 2012
- [CA/WoSign Issues](../sources/AI%20infrastructure%20security/2026-10-15/Mozilla%20WoSign%20issues%20-%20External%20timestamps%20and%20issuer%20claims.md) · tier 2 · report · undated
- [Cloud Computing Compliance Criteria Catalogue (C5:2026)](../sources/AI%20security%20and%20control/2026-10-15/BSI%20C5%202026%20-%20Provider%20access%20notice%20and%20log%20completeness.md) · tier 2 · standard · 2026
- [Efficient Data Structures for Tamper-Evident Logging](../sources/AI%20infrastructure%20security/2026-10-15/Efficient%20Data%20Structures%20for%20Tamper-Evident%20Logging.md) · tier 2 · paper · 2009
- [HardLog: Practical Tamper-Proof System Auditing Using a Novel Audit Device](../sources/AI%20infrastructure%20security/2026-10-16/HardLog%20-%20Practical%20Tamper-Proof%20System%20Auditing%20Using%20a%20Novel%20Audit%20Device.md) · tier 2 · paper · 2022
- [HProve: A Hypervisor Level Provenance System to Reconstruct Attack Story Caused by Kernel Malware](../sources/AI%20infrastructure%20security/2026-10-16/HProve%20-%20A%20Hypervisor%20Level%20Provenance%20System%20to%20Reconstruct%20Kernel%20Malware%20Attacks.md) · tier 2 · paper · 2019
- [ICE: A Passive, High-Speed, State-Continuity Scheme (Extended Version)](../sources/AI%20infrastructure%20security/2026-10-16/ICE%20-%20A%20Passive%2C%20High-Speed%2C%20State-Continuity%20Scheme.md) · tier 2 · paper · 2014
- [Let's Encrypt: CRLs Temporarily Missing Revoked Serials](../sources/AI%20infrastructure%20security/2026-10-15/Let%E2%80%99s%20Encrypt%20-%20CRLs%20temporarily%20missing%20revoked%20serials.md) · tier 2 · report · undated
- [Logging to the Danger Zone: Race Condition Attacks and Defenses on System Audit Frameworks](../sources/AI%20infrastructure%20security/2026-10-16/Logging%20to%20the%20Danger%20Zone%20-%20Race%20Condition%20Attacks%20and%20Defenses%20on%20System%20Audit%20Frameworks.md) · tier 2 · paper · 2020
- [Microsoft Purview Customer Lockbox](../sources/AI%20security%20and%20control/2026-10-15/Microsoft%20Purview%20Customer%20Lockbox%20-%20Operator%20action%20records.md) · tier 2 · webpage · undated
- [Non-Production Endpoints as an Attack Surface in AWS](../sources/AI%20security%20and%20control/2026-10-15/Non-Production%20Endpoints%20as%20an%20Attack%20Surface%20in%20AWS.md) · tier 2 · post · 2024
- [Nysiad: Practical Protocol Transformation to Tolerate Byzantine Failures](../sources/AI%20infrastructure%20security/2026-10-16/Nysiad%20-%20Practical%20Protocol%20Transformation%20to%20Tolerate%20Byzantine%20Failures.md) · tier 2 · paper · 2008
- [Peacock: UEFI Firmware Runtime Observability Layer for Detection and Response](../sources/AI%20infrastructure%20security/2026-10-15/Peacock%20-%20Attested%20firmware%20telemetry%20boundaries.md) · tier 2 · paper · 2026
- [ProvMark: A Provenance Expressiveness Benchmarking System](../sources/AI%20infrastructure%20security/2026-10-16/ProvMark%20-%20A%20Provenance%20Expressiveness%20Benchmarking%20System.md) · tier 2 · paper · 2019
- [Public Report of the Committee of Inquiry into the Cyber Attack on Singapore Health Services Private Limited’s Patient Database on or around 27 June 2018](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/SingHealth%20Inquiry%20-%20Evidence%20Preservation%20and%20Eradication%20Assurance.md) · tier 2 · report · 2019
- [Results of Major Technical Investigations for Storm-0558 Key Acquisition](../sources/AI%20security%20and%20control/2026-10-15/Microsoft%20Storm-0558%20-%20September%20account%20and%20March%20correction.md) · tier 2 · post · 2023
- [Rethinking Tamper-Evident Logging: A High-Performance, Co-Designed Auditing System](../sources/AI%20infrastructure%20security/2026-10-16/Rethinking%20Tamper-Evident%20Logging%20-%20Nitro.md) · tier 2 · paper · 2025
- [ReVirt: Enabling Intrusion Analysis Through Virtual-Machine Logging and Replay](../sources/AI%20infrastructure%20security/2026-10-16/ReVirt%20-%20Enabling%20Intrusion%20Analysis%20Through%20Virtual-Machine%20Logging%20and%20Replay.md) · tier 2 · paper · 2002
- [Runtime Analysis of Whole-System Provenance](../sources/AI%20infrastructure%20security/2026-10-16/Runtime%20Analysis%20of%20Whole-System%20Provenance.md) · tier 2 · paper · 2018
- [Secure audit logs to support computer forensics](../sources/AI%20infrastructure%20security/2026-10-15/Secure%20audit%20logs%20to%20support%20computer%20forensics.md) · tier 2 · paper · 1999
- [Security FAQ - AMS Accelerate User Guide](../sources/AI%20security%20and%20control/2026-10-15/AMS%20Accelerate%20-%20Customer%20records%20of%20human%20operator%20access.md) · tier 2 · webpage · undated
- [Signed Syslog Messages](../sources/AI%20infrastructure%20security/2026-10-15/Signed%20Syslog%20Messages%20-%20RFC%205848.md) · tier 2 · standard · 2010
- [The HitchHiker's Guide to High-Assurance System Observability Protection with Efficient Permission Switches](../sources/AI%20infrastructure%20security/2026-10-15/HitchHiker%20-%20High-Assurance%20System%20Observability%20Protection.md) · tier 2 · paper · 2024
- [Trustworthy Whole-System Provenance for the Linux Kernel](../sources/AI%20infrastructure%20security/2026-10-16/Trustworthy%20Whole-System%20Provenance%20for%20the%20Linux%20Kernel.md) · tier 2 · paper · 2015
- [Verification report Google remediation measures Workspace for Education](../sources/AI%20security%20and%20control/2026-10-15/Google%20Workspace%20remediation%20verification%20-%20Access%20log%20availability%202023.md) · tier 2 · report · 2023
- [Verify Access Transparency events with the transparency log](../sources/AI%20infrastructure%20security/2026-10-15/Anthropic%20Access%20Transparency%20-%20Verifiable%20access%20and%20preservation%20events.md) · tier 2 · webpage · undated
- [How to Hack Time, With C2PA](../sources/Epistemics%20and%20persuasion/2026-10-18/How%20to%20Hack%20Time%20With%20C2PA.md) · tier 2 · post · 2026
- [eAudit: A Fast, Scalable and Deployable Audit Data Collection System<sup>*</sup>](../sources/AI%20infrastructure%20security/2026-10-20/eAudit%20-%20A%20Fast%2C%20Scalable%20and%20Deployable%20Audit%20Data%20Collection%20System.md) · tier 2 · paper · 2024
- [Practical whole-system provenance capture](../sources/AI%20infrastructure%20security/2026-10-20/Practical%20Whole-System%20Provenance%20Capture.md) · tier 2 · paper · 2017
- [証拠を消したのも、復元したのも、同じAIだった](../sources/AI%20security%20and%20control/2026-11-04/EMILIA%20Evidence%20Deletion%20-%20Transcript%20Reconstruction%20and%20Unknown%20Approval.md) · tier 2 · webpage · 2026
- [How an AI agent's false confession got into my notes](../sources/AI%20security%20and%20control/2026-11-04/False%20Agent%20Confession%20-%20Retraction%20Rejected%20in%20Persistent%20Notes.md) · tier 2 · article · 2026
- [PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication](../sources/AI%20security%20and%20control/2026-11-04/PCM%20-%20Attested%20Events%20Are%20Not%20Current%20State.md) · tier 2 · paper · 2026
- [Restoration Evidence Records for AI Agent Incident Response](../sources/AI%20security%20and%20control/2026-11-04/Restoration%20Evidence%20-%20Consistent%20Records%20Do%20Not%20Authorize%20Restart.md) · tier 2 · report · 2026
- [Token-Flow Firewall: Semantic Runtime Auditing for Persistent AI Agents](../sources/AI%20security%20and%20control/2026-11-04/TokenWall%20-%20Semantic%20Mediation%20Assumes%20an%20Intact%20Runtime.md) · tier 2 · paper · 2026
- [Tracekit: Tamper-Evident Intent-Reasoning-Action Auditing for AI Agents](../sources/AI%20security%20and%20control/2026-11-05/Tracekit%20-%20Witnessed%20Integrity%20and%20Capture%20Limits.md) · tier 2 · paper · 2026
- [Access Transparency exclusions](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Transparency%20-%20Exclusions.md) · tier 3 · webpage · undated
- [Agent Trace](../sources/AI%20security%20and%20control/2026-10-15/Agent%20Trace%20-%20Attribution%20Records%20Are%20Not%20Authenticated%20Provenance.md) · tier 3 · webpage · 2026
- [Anatomy of an Access Approval request](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Approval%20-%20Request%20fields%20and%20exceptional%20access.md) · tier 3 · webpage · undated
- [Audit logging and monitoring overview](../sources/AI%20security%20and%20control/2026-10-15/Microsoft%20audit%20logging%20-%20Internal%20controls%20and%20audit%20mappings.md) · tier 3 · webpage · undated
- [IETF 120 Hackathon Project](../sources/AI%20infrastructure%20security/2026-10-15/IETF%20120%20SCITT%20incident%20recovery%20example%20-%20Untested%20authorized%20media%20sketch.md) · tier 3 · post · undated
- [ISO/IEC 27037:2012 — Information technology — Security techniques — Guidelines for identification, collection, acquisition and preservation of digital evidence](../sources/AI%20infrastructure%20security/2026-10-15/ISO%20IEC%2027037%20-%20Digital%20evidence%20handling%20scope%20and%20access%20limit.md) · tier 3 · standard · 2012
- [Microsoft stays mum about M365 Copilot on-demand security bypass](../sources/AI%20security%20and%20control/2026-10-17/Microsoft%20response%20to%20Copilot%20audit%20logging%20disclosure%20-%20The%20Register%202025.md) · tier 3 · article · 2025
- [The DigiNotar Debacle, and what you should do about it](../sources/AI%20infrastructure%20security/2026-10-15/The%20DigiNotar%20Debacle%20-%20Tor%20checks%20a%20revocation%20assurance.md) · tier 3 · post · 2011
- [Validate an approved request signature](../sources/AI%20security%20and%20control/2026-10-15/Google%20Access%20Approval%20-%20Signature%20verification.md) · tier 3 · webpage · undated
- [VPC Flow Logs](../sources/AI%20infrastructure%20security/2026-10-15/Google%20VPC%20Flow%20Logs%20-%20Metadata%20survives%20payload%20encryption.md) · tier 3 · webpage · undated
