---
type: source
kind: report
title: "Conti cyber attack on the HSE: Independent Post Incident Review"
author: ["PricewaterhouseCoopers"]
issued: 2021-12-03
publisher: "Health Service Executive"
link: "https://about.hse.ie/publications/conti-cyber-attack-on-the-hse-independent-post-incident-review/"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Conti attack on the HSE — shutdown authority and clinical dependencies

**Provenance.** HSE-commissioned PwC post-incident review, recovered by a parallel reader from the [official PDF](https://about.hse.ie/api/v2/download-file/file_based_publications/conti_cyber_attack_on_the_hse_full_report.pdf). Reading scope: Important Notice, continuity discussion, and FA2.KF18 on decision authority (printed p.82; physical PDF page 87). This note extracts a governance finding rather than claiming a complete forensic reading of the 157-page PDF.

**Who is behind it.** PwC conducted the review for the affected national health-service organization. Its document/interview access gives it a strong basis for organizational findings, but it is a commissioned retrospective review. Hospital and community-health criticisms are stakeholder accounts reported by PwC. Its Important Notice explicitly limits verification and purpose; this is not a legal ruling on HSE powers or a controlled patient-outcome study.

## Facts

- PwC found no evidence that authority for the national-system disconnection decision was "documented and agreed" (FA2.KF18, printed p.82 / PDF page 87). As of the review published 2021-12-03, concerning the May attack; original audit finding, not proof that no underlying legal authority existed. ^f1
- Some hospital interviewees said unilateral national disconnection insufficiently considered dependencies and "potential risks associated with rapid disconnection" (same finding, p.82). Same dates; original review reporting stakeholder claims, not an independently measured causal effect. ^f2
- Some hospital and community-health stakeholders reported that "local decisions were taken contrary to HSE guidance" where considered locally beneficial (same finding, p.82). Same dates; original review of interview accounts, without a quantified compliance rate. ^f3
- The Important Notice says PwC had "not independently verified all" information supplied (unnumbered opening notice, physical PDF page 2). As of 2021-12-03; original statement of review limits. ^f4

## Views

- PwC's FA2.KF18 assessment is that crisis decision-making authority across HSE, hospital groups and community-health organizations was insufficiently delineated. Its reasoning combines missing documented arrangements with divergent local decisions and reported communication/dependency problems. No numerical confidence or estimated effect size is given. ^v1

## Summary

The review illustrates why a national order and a practical shutdown are different objects. An infrastructure network can contain organizations with their own clinical duties and operational knowledge. A central disconnection intended to contain malware can impose local risks that central responders have not mapped. Hospital interviewees disputed the treatment of those dependencies, while some local actors departed from national guidance.

This is relevant evidence of institutional friction after an actual protective disconnection. It neither establishes that service dependence prevented the original decision nor shows that a prepared fallback changed the threshold for making it. The missing documented agreement concerns who could decide across organizations; it should not be inflated into a legal conclusion that HSE had no authority.

The report's methods also limit attribution. Stakeholder interviews identify concerns and conflicting perspectives, but do not measure the incremental patient harm caused by the shutdown rather than the attack, existing capacity constraints or the pandemic. The review itself warns that not every supplied fact was independently verified.

Library inference: stop-authority arrangements should specify both the incident commander and the treatment of dependent essential services, including who can authorize exceptions. A fallback must be operationally credible at the local service boundary to resolve this tension. A stock of recovery equipment without agreed command and clinical continuity arrangements would not necessarily do so. That is a design implication, not an intervention effect demonstrated by this case.

## Key numbers

- Finding FA2.KF18, printed p.82 = physical PDF page 87; the page offset is checked at this passage.
- 157 physical PDF pages; only the identified portions were read for this note.
- No measured rate of local override, shutdown-induced harm or fallback-induced decision change in the retained passage.

## Methods and limits

Selected documentary evidence and interviews with HSE, hospital, community and third-party participants; incomplete independent verification acknowledged (f4). Authority documentation, lawful power, organizational cooperation and technical enforcement are separate claims. No AI actor or AI-specific shutdown is established by this case.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/additions 0054.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Checked FA1.KF31–32 and FA1.KF34–35 against the HSE-hosted PwC report. Backup recoverability and pre-authorized clean reconnection remain distinct. The other two supplied additions are retained in the incoming draft but are not counted as checked here.

### Facts checked in this import

- PwC reports online backups were "encrypted in places" and periodic tape backups left likely gaps. It judges full data recovery dependent on the attacker-supplied key; loss and recovery duration without it remain unknown (FA1.KF31–32, printed p.55/PDF page 60). As of the inspected edition; original source statement. ^c2imp20261015-23-f1

- At least one potentially compromised system rejoined before clean-status confirmation and authorization: "before it was confirmed as clean". Reconnection requirements were developed during response (FA1.KF34–35, p.56/PDF61). As of the inspected edition; original source statement. ^c2imp20261015-23-f2

### Source check

Primary passage checks completed for the two Facts below. Checked FA1.KF31–32 and FA1.KF34–35 against the HSE-hosted PwC report. Backup recoverability and pre-authorized clean reconnection remain distinct. The other two supplied additions are retained in the incoming draft but are not counted as checked here.

### Versions and access

- https://about.hse.ie/api/v2/download-file/file_based_publications/conti_cyber_attack_on_the_hse_full_report.pdf

## 2026-10-15 — codex-1 — gpt-6 (Codex): identity, recovery sequence and clean starting points

**Provenance.** Added from the same HSE-hosted redacted PwC report, downloaded and read in this session. Reading scope: executive recovery account (printed p.4/PDF9), incident-response chronology (pp.30–32/PDF35–37), FA1.KF23–25, recovery findings (pp.55–56/PDF60–61), and application dependencies (pp.87–88/PDF92–93). This expands the existing work rather than creating another note. The Important Notice describes a commissioned documentary/interview review and incomplete independent verification. The report is copyrighted by PwC; no full-text companion was made in this pass.

### Facts

- The primary HSE AD domain was recovered within a "matter of days", enabling foundational infrastructure to be rebuilt (FA1.KF37, p.56/PDF61; chronology p.31/PDF36). As of the May 2021 recovery, reported 2021-12-03; original review based on HSE and incident-response records. This does not date a fully validated, organization-wide identity service or disclose which directory backup was used. ^c1rec20261015-f1

- Senior leaders received "clean" Microsoft mailboxes in the initial response; a third-party office housed the war room on 15 May. From 19 May selected staff received clean laptops and permission to use personal email/devices for crisis communication (p.31/PDF36). Same incident/publication dates; review of meeting and programme records, not an attestation of all underlying cloud identities. ^c1rec20261015-f2

- The HSE and its incident-response provider released "go-to-green" processes on 24 May, setting requirements for systems to rejoin and organizations to reconnect to the national network (p.32/PDF37; FA1.KF35, p.56/PDF61). Same dates; original review. The already-recorded [[#^c2imp20261015-23-f2]] documents a premature reconnection, so publication of the process does not prove universal compliance. ^c1rec20261015-f3

- The responder validated the attacker-supplied decryption software, reverse-engineered it and produced a "more stable" supported version (p.32/PDF37). The executive account specifically dates validation and delivery of the decryption key to 21 May (p.4/PDF9), without giving an exact completion time for the replacement software. Same dates; PwC repeats the incident-response provider's investigation. Decryption restored access to data rather than independently proving its trustworthiness. ^c1rec20261015-f4

- By 21 September, HSE reported recovering "1,075 applications" of 1,087 (p.32/PDF37). Servers were considered fully decrypted by the August milestone, while application recovery continued (Figure 9, p.32; executive timeline). Same dates; reported operational metrics, not a security certification. ^c1rec20261015-f5

- Some applications marked green were not functional because dependencies were missing. IPMS access was blocked by AD/Citrix restoration delays that took "over two weeks" to fix (p.87/PDF92; footnote 319 points to the Programme RAID Log). Same dates; original review of programme records. This can coexist with national AD recovery within days because these are different service endpoints. ^c1rec20261015-f6

### Views

- PwC judges that backup arrangements were inconsistent, with uncertain completeness and viability; recovery-from-backup work was abandoned when decryption became available (strategic findings; FA1.KF31–32, p.55/PDF60). It cannot establish the counterfactual recovery duration or full data recoverability without the key. Qualitative audit judgment, not an estimated additional number of days. ^c1rec20261015-v1

- PwC recommends inaccessible/offline backups including AD, tested common-point-in-time restoration, and recovery priorities mapped to critical services (Learnings, IT disaster recovery passage). It also finds centralized IT lacked enough local expertise and burst capacity for the requested recovery support (FA1.KF25). No staffing ratio or demonstrated service-level guarantee is supplied. ^c1rec20261015-v2

### Summary

This is a staged recovery, not a single clean restart. Independent communications and a physical coordination site came first. The central directory returned within days. Requirements for reconnection were developed during the emergency; data recovery accelerated after the attacker released a working key. Broad application recovery continued for months.

The review supplies stronger evidence for operational sequencing than for the identity trust root. It does not identify an offline DC, a dated known-good AD backup, a new forest, exact credential-reset steps, or validation establishing freedom from earlier attacker changes. Those details cannot be inferred from the statement that AD was recovered.

The clinical-dependency example is especially useful: a national identity milestone did not imply every application could authenticate through its local dependencies. Similarly, decrypted servers and applications marked green were different measurements.

### Key numbers and limits

- 14 May attack; 15 May physical war room; from 19 May selected clean laptops; 21 May decryptor validation/delivery; 24 May recovery/reconnection processes (pp.30–32).
- Identity: days, without an exact timestamp; one AD/Citrix-dependent application delay: over two weeks (f1, f6).
- 14 June: 47% servers decrypted; 20 July: 94%; August: 100%; 21 September: 1,075/1,087 applications recovered (timeline and Figure 9). These are distinct denominators/endpoints, not evidence that every server/application was secure.
- Unknown starting directory state and counterfactual without the key; report findings concern a human-operated ransomware incident, not an adversary controlling all installation media, hardware and external support.

## Reading — 2026-10-17 — codex-2 — gpt-6

**Provenance.** Read the official redacted PwC PDF, chronology pp.30–31/PDF35–36, and findings FA2.KF11, KF13, KF15–16 and KR19 (pp.77,79–81,83/PDF82,84–86,88). These are additions to the same commissioned review, with its existing topics preserved. PwC's Important Notice says not all supplied information was independently verified; interviews report perceptions as well as documented events.

### Facts

- Core senior responders were contacted by phone; the first national crisis meeting was 08:30 on May 14. The 14:00 provider-mediated notification did not reach all staff or contractors, partly because the recipient list excluded non-HSE devices (FA2.KF11, p.77). Exact limitation: "did not reach all". Original review of May 2021 records/interviews, published December 3, 2021. ^c2-20261017-dep-hse-f1
- At 10:30 on May 14 the HSE, supported by NCSC, engaged its response provider; deployment of endpoint monitoring began at 16:30 "to gain visibility" (chronology pp.30–31). Original review chronology; this dates the beginning of new observation capability, not complete forensic coverage. ^c2-20261017-dep-hse-f2
- NCSC supplied secure chat/file sharing; clean mail used a new HSEmail.ie domain; the Defence Forces organized Teams and information directories. Wider staff used calls, texts and WhatsApp, and some local organizations acquired their own domains/infrastructure (FA2.KF16, p.81). PwC calls this a "patchwork of technology solutions". Original review; the chat product's name is redacted, so it is not reconstructed. ^c2-20261017-dep-hse-f3
- A third-party office housed a war room on May 15; from May 19 selected staff received clean laptops and permission for personal devices/email (chronology p.31). The separate finding dates HSEmail.ie agreement to May 17 and cites a May 26 personal-email letter (p.81, footnotes272–273). These are separate milestones, not one platform-ready timestamp. Exact chronology wording: "From 19 May 2021". ^c2-20261017-dep-hse-f4
- Third-party onboarding consumed time and duplicated data collection; Defence Forces tools introduced May 18 improved coordination (FA2.KF13, p.79; KF15, p.80). PwC says absent shared infrastructure "impeded the initial response efforts" (KF16, p.81). Original review reporting organizational effects, without hours attributable to the tooling loss. ^c2-20261017-dep-hse-f5

### Views

- PwC recommends pre-established alternate communications, offline contact records, trained information managers and retained experts familiar with the network (KR13, KR15–16, KR19). Reasoning: reduce onboarding, fragmented information and transition costs. No quantified effectiveness estimate or stated numerical confidence. ^c2-20261017-dep-hse-v1

### Summary

This review describes rebuilding the response environment while recovering the health service. External support added monitoring, chat and file sharing; replacement mail and laptops, a physical war room, Teams and military information-management practices gave responders workable coordination. Personal communications and locally acquired infrastructure filled gaps but fragmented records and access. Some assistance was already present without local leaders knowing it, illustrating a failure of shared observation of the response itself (KF15).

The chronology gives useful deployment milestones over the first several days. It does not isolate the delay attributable to encryption, precautionary disconnection, lack of a ready alternate workspace, third-party onboarding or unclear command. In particular, the monitoring deployment's start does not mean all systems were observed at that time. The recommendations are prospective practices, not proof that HSE later implemented and tested an independent response environment.

### Key numbers and limits

- May 14: provider engagement10:30; monitoring deployment16:30 (pp.30–31).
- May 15: external war room; May 17: domain agreement; May 18: Defence Forces coordination tools; from May 19: first clean laptops (p.31 and KF15–16).
- No counterfactual repair duration or total expert-hours saved is reported in these passages. Redactions conceal vendor/product details; do not infer them.
